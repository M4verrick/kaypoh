# Kaypoh architecture

## What it is

Kaypoh is a web-research assistant for a university student in Singapore. A user talks to it through iMessage or a local terminal, and it can search and read the web, use a read-only browser for difficult pages, prepare a confirmed site action without completing payment, and monitor a page for a condition. This checkout is a local-only `0.1.0` application configured to run as one process on macOS; source inspection does not establish what is deployed or healthy now, so dated live evidence belongs in the workspace's [project state](../../docs/PROJECT-STATE.md).

## System overview

The runtime is Bun with strict TypeScript. `spectrum-ts` provides the terminal and Photon-managed iMessage transports, `@anthropic-ai/sdk` runs the Claude tool loop and watch judge, Bun's SQLite API stores local state, and plain `fetch()` calls TinyFish Search, Fetch, and Agent. The process also calls the macOS `sips` executable to normalize inbound photos.

```mermaid
flowchart LR
    User[User] -->|text, link, photo| Providers[Spectrum providers<br/>terminal or Photon iMessage]
    Providers --> Index[src/index.ts<br/>ingest, debounce, serialize, deliver]
    Index --> Agent[src/agent.ts<br/>Claude tool runner]
    Agent <--> Anthropic[Anthropic API<br/>Claude]
    Agent --> TinyFish[src/tinyfish.ts<br/>Search, Fetch, Agent]
    TinyFish --> Web[Public web pages]
    Index <--> DB[(SQLite<br/>kaypoh.sqlite)]
    Watcher[src/watches.ts<br/>scheduler and judge] <--> DB
    Watcher --> TinyFish
    Watcher <--> Anthropic
    Watcher --> Index
    Index -->|reply, rich link, contact card| Providers
```

External services and programs used by the checkout are:

| Dependency | Use | Called from |
| --- | --- | --- |
| Anthropic API | Main conversation model, tool selection, and structured watch-condition judgement | `src/agent.ts` `runTurn()`; `src/watches.ts` `judgeWithClaude()` |
| Photon managed iMessage provider through Spectrum | Receives and sends iMessages, typing/read state, reactions, rich links, and a native contact card | `src/index.ts` main block |
| Spectrum terminal provider | Local interactive message transport | `src/index.ts` main block |
| TinyFish Search | Live search results | `src/tinyfish.ts` `search()` |
| TinyFish Fetch | Markdown extraction for up to ten URLs per call and watch probes/checks | `src/tinyfish.ts` `fetchPages()` |
| TinyFish Agent | Fresh-session browser automation for blocked or interactive sites | `src/tinyfish.ts` `runAgent()` |
| Public web, including Google Flights when the model follows its flight rule | Research input reached through TinyFish; arbitrary page text is treated as untrusted data | `src/agent.ts` system prompt and tools |
| macOS `sips` | Converts HEIC/HEIF and resizes supported photos to a maximum 1600-pixel JPEG | `src/index.ts` `toImageBlock()` |

## How a request or run flows

### Process startup

1. Bun loads `.env` automatically and enters the `import.meta.main` block in `src/index.ts`.
2. `openDb()` in `src/db.ts` opens `KAYPOH_DB` (default `kaypoh.sqlite`), enables write-ahead logging, creates missing tables and indexes, and applies the one inline `watches.mode` migration.
3. `src/index.ts` enables the terminal provider unless `KAYPOH_TERMINAL=0`. It also enables iMessage when `SPECTRUM_PROJECT_ID` is present. Startup fails if neither transport is enabled.
4. `Spectrum({ providers })` starts the selected transports. The Spectrum iMessage integration reads the project ID and secret from the environment.
5. `startWatcher()` starts a watch tick immediately and then every 60 seconds. `SIGINT` and `SIGTERM` stop the watcher and Spectrum before exiting.
6. The process consumes `app.messages` until the transport stops. The optional `--knock=<phone>` argument attempts one iMessage opener; provider rules can reject it.

### Inbound message and reply

1. The `app.messages` loop in `src/index.ts` ignores outbound events and passes every inbound message ID through `db.isDuplicate()`. This inserts the ID into `seen` before processing.
2. `ingest()` handles text and rich links directly. It expands grouped iMessage content recursively, converts supported attachments with `toImageBlock()`, tells the user that voice notes and other files are unsupported, and ignores reaction/read/typing events.
3. `createDebouncer()` groups items from the same Spectrum space after `KAYPOH_DEBOUNCE_MS` of quiet. The first item triggers best-effort typing state and, on iMessage, a read receipt.
4. `serialize()` maintains one promise chain per space so two turns in the same conversation cannot run concurrently. Different spaces may run at the same time.
5. `handle()` joins the burst's text, collects images, and calls `runTurn()` inside Spectrum's `space.responding()` typing lifecycle. Browser work calls `onLongJob()`, which best-effort reacts with `👀` and sends a delay notice once.
6. `runTurn()` loads the last 20 `history` rows for that space and the sender's durable notes. It creates an Anthropic tool runner with at most 12 tool iterations and exposes seven tools: `web_search`, `fetch_page`, `run_agent`, `set_watch`, `cancel_watch`, `list_watches`, and `remember`.
7. Tool results from the web are fenced as untrusted content. `ensureSources()` adds source host names when the model omitted them and names a user-supplied page that could not be read.
8. `sendText()` sends the Markdown reply. On iMessage, `splitForPlatform()` replaces the first URL in the text with its host name and sends the URL separately as a rich-link preview.
9. Only after the main reply is delivered does `TurnResult.commit()` append the user and assistant messages to `history`. On the second exchange, `firstContact()` causes a best-effort native contact card send.

### Web research and browser fallback

1. The model calls `web_search` for TinyFish Search and `fetch_page` for TinyFish Fetch. Search has a 30-second client timeout; Fetch has a 150-second client timeout.
2. `fetchPages()` limits a call to ten URLs and a combined 15,000 characters, divided across returned pages with a 1,500-character minimum per page.
3. If TinyFish Fetch cannot read a URL supplied by the user, `fetch_page` tries one read-only TinyFish Agent run for the first failed user URL, subject to the per-sender rolling 24-hour browser-run budget.
4. `run_agent` also handles pages that require dates, filters, or other interaction. Each TinyFish Agent call starts a fresh browser session; no login, selection, or cart carries to another run.
5. `src/tinyfish.ts` starts the browser run asynchronously and waits five seconds before each poll, with an additional five-second backoff after a 429 or 5xx response. It tolerates up to eight consecutive poll/network/server failures and best-effort cancels a run that exceeds its start/queue/grace deadline.

### Confirmation-gated site action

1. A model request whose action is `act`, or whose goal contains an action word matched by `ACT_WORDS`, enters the confirmation gate in `runTurn()`.
2. Without an existing confirmation, `db.requestConfirm()` invalidates older unconsumed confirmations for that sender and stores the exact URL, goal, and summary. The tool returns `NEEDS_CONFIRMATION`, and the model must ask a question ending in `yes/no?`.
3. A whole-message affirmative or negative reply is recognized before the next model turn. Confirmations expire after ten minutes.
4. After an affirmative reply, `db.takeConfirmed()` atomically marks the confirmation consumed and returns the stored URL and goal. Only an Agent run in the same turn as the yes can consume it (`gateAct()`); an approval left unused when that turn ends cannot be spent by a later turn. One confirmation permits one Agent run. When the confirmation stored a URL and goal, they replace any newly proposed values; a confirmation inferred from an assistant-authored `yes/no?` question stores neither and uses the tool call's proposed values.
5. The Agent instruction stops at the final confirmation or checkout page and forbids payment, order placement, message sending, and unprovided credentials. The resulting browser session is not shared with the user's phone.

### Watches

1. `set_watch` in `runTurn()` first checks for an active watch with the same normalized URL for that sender. It probes the page once with TinyFish Fetch and stores the watch as `fetch` mode when a page is returned or `agent` mode otherwise.
2. Fetch-mode watches default to every 60 minutes with a 15-minute minimum. Agent-mode watches default to every six hours and cannot run more often than every six hours. A watch defaults to 14 days and is capped at 30 days.
3. `startWatcher()` invokes `tick()` immediately and every minute. `tick()` visits active watches plus inactive watches that still have a queued notice, claims a due check by writing `last_check_at`, and reads through Fetch or a read-only Agent run according to the stored mode.
4. Unchanged page text, detected with `Bun.hash()`, skips the Anthropic judgement. Changed text goes to `judgeWithClaude()`, which returns `met`, a bounded current value, and a bounded note.
5. `decide()` sends a notice on the first true judgement. A later false judgement re-arms it; later true judgements can notify again, up to three notifications over the watch's lifetime.
6. `notify()` writes `pending_notice` before sending. Unless `any_time` is true, notices during 23:00-08:00 in `KAYPOH_TZ` wait until the computed next morning. A failed send leaves the notice queued for a later tick.
7. Expiry deactivates the watch and queues or sends one closing message. Cancellation deactivates the watch and discards any queued notice.

## Data

Persistent state lives in one local SQLite file selected by `KAYPOH_DB`. SQLite write-ahead logging can create adjacent `-wal` and `-shm` files. The default `kaypoh.sqlite`, other `*.sqlite` files, and their adjacent files are ignored by Git; a custom `KAYPOH_DB` name with another suffix is not automatically ignored. There is no remote application database or separate cache in this checkout.

| Table | Key fields | What it holds |
| --- | --- | --- |
| `users` | `address` primary key, `notes`, `greeted_at` | Per-sender durable notes and whether the one-time contact-card send has been attempted |
| `history` | integer `id`, `space_id`, `role`, `content`, `ts`; index on `(space_id, id)` | Delivered conversation history, scoped to a Spectrum space |
| `seen` | `message_id` primary key, `ts` | Inbound message IDs used for duplicate suppression |
| `confirms` | integer `id`, `sender`, summary/URL/goal, creation/confirmation/consumption times | Ten-minute, single-use action confirmations |
| `watches` | integer `id`, sender/space/platform, URL/condition/schedule, read state, notification state, errors, `active`, `mode` | Watch definitions, last observed state, queued delivery, and lifecycle |
| `agent_runs` | integer `id`, `sender`, `ts`, `steps` | Interactive and blocked-page-fallback TinyFish Agent use for the rolling per-sender 24-hour budget; scheduled watch runs are not recorded |

`src/db.ts` `openDb()` is the schema source of truth. It uses `create table if not exists` for the base schema and currently has one column-existence migration that adds `watches.mode`. There is no migration command, version table, or rollback mechanism. The source comment says to replace the one-off migration with a versioned list when more migrations are added.

Inbound image bytes are written only to a temporary `kaypoh-*` directory while `sips` runs; the directory is removed in `finally`. The base64 image is sent in the current Anthropic request but history stores only `[photo]` plus the accompanying text. TinyFish and Anthropic may maintain provider-side state according to their services, but this repository does not define or verify it.

## Code map

| Path | Responsibility |
| --- | --- |
| `src/index.ts` | Process entry point; Spectrum provider setup, inbound parsing, image normalization, debouncing, per-space serialization, reply delivery, watch delivery, and shutdown |
| `src/agent.ts` | Claude system instructions, seven tool definitions, confirmation gate, source enforcement, and conversation-history commit |
| `src/tinyfish.ts` | TinyFish Search/Fetch/Agent HTTP client, timeouts, Agent polling/cancellation, and readable Fetch error descriptions |
| `src/watches.ts` | Watch scheduling, page reads, Claude condition judgement, quiet hours, notification persistence, expiry, and retry behavior |
| `src/db.ts` | SQLite schema, inline migration, and all persistence operations |
| `src/agent.test.ts` | Tests for message batching, citations, confirmations, database scoping, deduplication, images, and platform-specific links |
| `src/watches.test.ts` | Tests for quiet hours, watch state transitions, delivery retries/cancellation/expiry, Agent-mode reads, and Agent polling/timeouts |
| `.env.example` | Secret and runtime-variable names with defaults; copy to untracked `.env` |
| `package.json` | Bun scripts and direct dependency declarations |
| `bun.lock` | Locked dependency resolution |
| `tsconfig.json` | Strict, no-emit TypeScript configuration for `src/` |
| `.gitignore` | Excludes dependencies, `.env`, `*.sqlite` files and their adjacent files, `kaypoh.log`, demos, and macOS metadata |
| `README.md` | Short product introduction and quick-start instructions; this document owns implementation detail |
| `AGENTS.md` | Entry instructions and invariants for a new coding agent |

## Configuration and secrets

Copy `.env.example` to `.env`; Bun loads `.env` automatically. Secret values come from the Anthropic, TinyFish, and Photon/Spectrum accounts and must not be committed.

| Name | Required/default | Controls |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Required for conversation turns and watch judgements | Authentication used implicitly by `new Anthropic()` |
| `TINYFISH_API_KEY` | Required for Search, Fetch, Agent, and watch page reads | `X-API-Key` sent by `src/tinyfish.ts` |
| `SPECTRUM_PROJECT_ID` | Optional; unset means no iMessage provider | Photon/Spectrum project identifier and the iMessage enable switch |
| `SPECTRUM_PROJECT_SECRET` | Required with the project ID | Photon/Spectrum project secret read by the provider library |
| `KAYPOH_MODEL` | `claude-opus-5-5` | Main Claude model |
| `KAYPOH_JUDGE_MODEL` | Main model | Claude model for structured watch judgements |
| `KAYPOH_DEBOUNCE_MS` | `2000` | Quiet period used to batch consecutive inbound items |
| `KAYPOH_MAX_AGENT_RUNS_PER_DAY` | `30` | Maximum interactive and blocked-page-fallback TinyFish Agent runs per sender in a rolling 24-hour window; it does not limit scheduled watch runs |
| `KAYPOH_AGENT_MAX_SECONDS` | `180` | TinyFish Agent run duration used by interactive turns; scheduled Agent watches use a fixed 240 seconds |
| `KAYPOH_TZ` | `Asia/Singapore` | Log timestamps and watch quiet hours |
| `KAYPOH_DB` | `kaypoh.sqlite` | SQLite file path |
| `KAYPOH_TERMINAL` | enabled unless exactly `0` | Whether to add the terminal provider |

`package.json`, `bun.lock`, and `tsconfig.json` configure the runtime and build-time tooling. There are no checked-in deployment, CI, container, or process-manager configuration files.

## Error handling and failure modes

| Boundary | Behavior |
| --- | --- |
| Startup/provider setup | Missing both transports throws immediately. Database or Spectrum startup errors are not caught, so the process exits with the error. |
| Main Anthropic/tool turn | Search, Fetch, Agent, and watch-creation tool bodies use `safe()`, which returns an `error:` string to the model. The `remember`, `cancel_watch`, and `list_watches` tool bodies do not use `safe()`. A failure that escapes the tool runner is caught by `handle()`, logged, and replaced with `Something broke on my side. Try again in a bit.` |
| Anthropic model refusal | `runTurn()` returns `I can't help with that one.` and does not commit the turn to history. Server-side model fallback is enabled for safety-classifier declines. |
| Tool-iteration limit | After 12 iterations, one tools-disabled Anthropic call summarizes completed work and says what remains unfinished. |
| TinyFish Search/Fetch | 30-second and 150-second timeouts respectively. HTTP 402 and 429 receive specific messages. There is no client retry for a failed Search or Fetch call. |
| TinyFish Agent | Polls async state; network, 429, and 5xx poll failures are retried up to eight times. It includes a queue allowance and grace period, then best-effort cancels and returns `TIMEOUT`. A browser run that throws before a terminal result is not written to `agent_runs`. |
| Fetching a user's blocked page | Tries one browser fallback for the first failed user URL when budget remains. A thrown fallback failure is reported to the model with an instruction not to retry it in that turn, but the code does not track the attempt, so a later `fetch_page` call could retry it. |
| Message delivery | Conversation history is committed only after the Markdown reply succeeds. Rich-link, reaction, typing, read-receipt, and contact-card failures are intentionally swallowed. A generic-error reply failure propagates to the per-space chain, which logs it. |
| Attachments | `sips` failure falls back to raw bytes only for JPEG/PNG/GIF/WebP at or below 4,500,000 bytes. Other or larger files get a user-facing unsupported-file message. Voice notes get a user-facing text-only message. |
| Watch read with a returned per-URL error | Increments `error_count`; the third consecutive unreadable result deactivates the watch and queues or sends an explanation. |
| Watch read/judge that throws | The outer catch logs it, advances `last_check_at`, and increments `error_count`, so the next attempt waits for the configured interval. See the known issue below: this path does not deactivate at three errors. |
| Watch notification send | The notice is persisted before send. A failed send remains queued and is retried on the next one-minute tick. |
| Process sleep or stop | Timers run only while the process runs. A due watch is checked on the immediate startup tick; state is preserved in SQLite. |

## Running, testing and releasing

The application requires Bun and, for photo conversion, macOS `sips`.

| Task | Command |
| --- | --- |
| Install locked dependencies | `bun install` |
| Create local configuration | `cp .env.example .env` and fill the required values |
| Start terminal plus configured iMessage | `bun run start` |
| Start through the entry file directly | `bun run src/index.ts` |
| Start headless iMessage only | `KAYPOH_TERMINAL=0 bun run start` with both Spectrum variables set |
| Attempt an iMessage opener | `bun run start --knock=<registered-phone-number>` |
| Run unit tests | `bun test` |
| Run the TypeScript check | `bun run typecheck` |

The tests use in-memory SQLite and mocked TinyFish Agent HTTP calls; they do not exercise a live Anthropic, TinyFish, Photon, or iMessage connection. No release process is documented, and the checkout contains no release or deployment configuration. Running it is a manual process start on the host.

## Known issues and gotchas

### A deduplicated message is not automatically retried after processing fails

- **What happens:** `seen` records an inbound ID before attachment conversion, model work, or delivery. If later work fails, a provider redelivery with the same ID is skipped; the user must send another message.
- **Where:** `src/index.ts`, the `app.messages` loop calling `db.isDuplicate()`; `src/db.ts` `isDuplicate()`.
- **Why it matters:** A transient model, provider, or delivery failure can turn at-least-once transport delivery into a permanently dropped turn.
- **Likely fix:** Separate an in-progress claim from a completed marker, or remove the `seen` row when processing and the fallback reply both fail.

### A transient watch probe failure permanently selects expensive browser mode

- **What happens:** `set_watch` catches every Fetch probe exception as an empty result and stores `mode = "agent"`. The mode is never probed again, so a temporary TinyFish/network problem can make every later check use a metered browser run at intervals of at least six hours.
- **Where:** `src/agent.ts`, the `set_watch` tool in `runTurn()`.
- **Why it matters:** The watch can cost more, check less often, and hide the original setup failure.
- **Likely fix:** Choose Agent mode only for an explicit unreadable-page result; return or retry transient probe errors instead of persisting a mode.

### Thrown watch errors never trigger the three-error stop

- **What happens:** A returned unreadable page deactivates on the third error, but an exception from Fetch, Agent, or the Anthropic judge only increments `error_count` in the outer catch. It keeps retrying indefinitely at the normal interval and never tells the user it stopped.
- **Where:** `src/watches.ts`, the `catch` at the end of `tick()`.
- **Why it matters:** A broken external boundary can consume calls forever while the user receives no explanation.
- **Likely fix:** Apply the same third-error deactivation and queued notification in the exception path, while preserving the existing interval backoff.

### Quiet-hour delivery is not exact in every configurable time zone

- **What happens:** `nextMorning()` advances in whole-hour steps. It is exact for `Asia/Singapore` and other whole-hour offsets, but a zone with a half-hour or quarter-hour offset can produce an 08:30/08:45-style delivery rather than exactly 08:00.
- **Where:** `src/watches.ts` `nextMorning()` and the configurable `KAYPOH_TZ`.
- **Why it matters:** The environment variable appears general, but notification timing has a hidden offset constraint.
- **Likely fix:** Compute the next local 08:00 with a time-zone-aware conversion rather than stepping UTC epoch hours.

### A watch may notify more than once

- **What happens:** A true condition sends once and stays quiet while true. A later false condition clears `notified_at`, and a later true condition sends again, with a lifetime cap of three notices.
- **Where:** `src/watches.ts` `decide()`.
- **Why it matters:** “Text once” means once per true episode in the implementation, not once for the whole watch.
- **Likely fix:** If product behavior should be one lifetime alert, deactivate the watch after the first successful notice and remove re-arming. Intent is otherwise unknown.

### Agent-mode watches bypass the per-person browser-run budget

- **What happens:** Interactive Agent calls and blocked-page fallbacks check and write `agent_runs`, but scheduled Agent-mode watches call `runAgent()` directly without checking or recording that table.
- **Where:** `src/agent.ts` `runTurn()` tool paths compared with `src/watches.ts` `tick()` and its `readPage()` helper.
- **Why it matters:** `KAYPOH_MAX_AGENT_RUNS_PER_DAY` does not cap metered scheduled browser checks; multiple Agent-mode watches can exceed the expected daily allowance.
- **Likely fix:** Check and record a watch-specific or shared budget around scheduled Agent runs, with an explicit user-visible policy for deferred checks.

### Schema evolution has only a one-off migration

- **What happens:** The base schema uses `create table if not exists`, and only the presence of `watches.mode` is migrated. There is no ordered migration ledger or rollback.
- **Where:** `src/db.ts` `openDb()`.
- **Why it matters:** A second schema change can be applied inconsistently unless startup order and partial upgrades are handled explicitly.
- **Likely fix:** Before the next schema change, replace the one-off check with an ordered, transactional schema-version list as the source comment recommends.
