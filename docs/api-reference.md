# API Reference

> [!IMPORTANT]
> **TL;DR**: LoopTroop exposes a local REST API for ticket lifecycle actions, artifact access, settings, and real-time SSE streams. The frontend and external tools use the same API; there is no separate internal protocol.

All backend routes are mounted under `/api`.

This page documents the current HTTP surface exposed by `server/index.ts` and the route handlers in `server/routes/*`.

> [!NOTE]
> **Current behavior.** Remote-mode cookie enforcement, strict Origin
> checks, configured development-origin exceptions, and SSE admission
> reservations described below are current. The installed daemon’s credential
> mechanisms remain unchanged.

## Reaching An Installed Daemon

An installed LoopTroop serves the interface and the API from **one address**,
`http://127.0.0.1:3000` by default. There is no separate API port, and no
cross-origin headers are sent in production. The interface and API share the
same origin.

### Authenticating

There are two credentials, for two different callers, and they are not
interchangeable:

| Caller | Credential | How it is obtained |
| --- | --- | --- |
| **A browser** | A session cookie | `looptroop open` prints a signed-in link carrying a single-use code in its fragment; the browser exchanges it for the cookie |
| **A script** | `Authorization: Bearer <token>` | The daemon mints a random token at startup and records it in `daemon.json` in the [configuration directory](configuration.md), owner-readable only |

```bash
TOKEN=$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.config/looptroop/daemon.json')))['apiToken'])")
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:3000/api/projects
```

> [!NOTE]
> `/api/health` is deliberately **not** authenticated on an installed daemon: a
> container health probe holds no credentials, and the response carries nothing
> worth protecting behind a loopback-only bind. It is therefore the one endpoint
> that cannot tell you whether your token works. Use a real route like
> `/api/projects` to check a credential.

> [!IMPORTANT]
> **`LOOPTROOP_API_TOKEN` is not this token.** In a container it is what
> *authorises* a non-loopback bind; the token the API accepts is still the one
> the daemon minted and recorded. Reading `daemon.json` is how you get a
> credential that works.

The session cookie is set `HttpOnly` so no script on the page can read it,
`Path=/api` so it is not attached to requests for the static bundle, and
`SameSite=Strict` so another site cannot drive the control API with it. Sessions
last 12 hours.

There is no way to authenticate by query string, including for `EventSource`.
Requests are also restricted to this machine and to this daemon's own address,
so a page served from a different port on the same loopback interface cannot
drive it with a cookie the browser would otherwise attach. Cookies carry no port
scope of their own.

### Browser cookies and remote mode

Remote browser sessions require an explicit HTTPS
`LOOPTROOP_PUBLIC_ORIGIN` (or `publicOrigin` in `config.json`) alongside remote
API opt-in. The backend may use HTTP internally. Cookie-bearing Origins must
match the configured origin; cookie-bearing requests without Origin require
`Sec-Fetch-Site: same-origin` and the matching public Host. This includes SSE,
so a reverse proxy must preserve Host. Forwarded host and scheme headers do not
establish trust.

A public origin without `LOOPTROOP_ALLOW_REMOTE_API=1` is a startup
configuration error. Remove that origin for local-only access or enable the
remote API opt-in for the proxy deployment.

The configured browser session uses a Secure cookie. Without the setting,
remote browser exchange and ambient cookies are refused; bearer-only scripts
remain supported. A bearer header never bypasses a cookie-origin check. Local
mode keeps its loopback Host requirement, and explicit development origins
remain separate. Origin parsing rejects alternate IPv4 spellings and explicit
port `0`. CLI sign-in links point to the configured public origin, while local
daemon-control requests still use its internal address.

Bearer authentication does not enable arbitrary browser CORS clients. A
request with an `Origin` must pass the origin policy even without a cookie;
command-line scripts that omit that header can still authenticate by token.

The same authentication boundary applies to `/api/stream`. Admission reserves
capacity before the asynchronous stream opens, with six connections per ticket
and 100 connections globally; aborted or failed opens release their reservation
exactly once.

## Conventions

| Convention | Meaning |
| --- | --- |
| Ticket identifiers | Ticket route params such as `:id` and `:ticketId` use the public composite ticket ref `projectId:externalId` (for example `1:AUTH-12`), not the project-local numeric DB id |
| JSON validation | Most write routes validate request bodies with Zod or route-specific parsers |
| Streaming | Live ticket updates use Server-Sent Events from `/api/stream` |
| Error shape | Error responses usually include `error` and sometimes `details` or `message` |
| Content hashes | Human-reviewed artifacts expose lowercase SHA-256 hashes so approval requests can prove which bytes were reviewed |
| Action responses | Most workflow action routes return `message`, `ticketId`, `status`, `state`, and the latest `ticket` snapshot |

Because the public ticket ref contains a colon, callers should URL-encode it whenever it appears in a path or query component. For example, use `/api/tickets/1%3AAUTH-12`, `/api/files/1%3AAUTH-12/logs`, and `/api/stream?ticketId=1%3AAUTH-12`.

> [!IMPORTANT]
> **The paragraph below is the development stack only.** An installed daemon
> uses the credentials in [Reaching An Installed Daemon](#reaching-an-installed-daemon)
> above, and its middleware is a different one with different rules. Do not mix
> the two.

In the development stack (`npm run dev`), when `LOOPTROOP_API_TOKEN` is configured, every `/api/*` route requires either `X-LoopTroop-Token: <token>` or `Authorization: Bearer <token>`. `npm run dev` generates an ephemeral token when needed and keeps it server-side; the Vite dev proxy injects it for same-origin `/api` requests, including `/api/stream`. Query-string authentication is not accepted.

**The installed daemon uses a different authentication path.** Its session middleware accepts a session cookie or a bearer token and nothing else. A same-origin browser `EventSource` sends the session cookie on its own.

The development proxy also preserves the backend's cross-origin protection when the frontend is reached through another same-origin address, such as an HTTPS Tailscale URL. Before proxying to the loopback backend, Vite normalizes the `Origin` header only when the browser marks the request as same-origin and the `Origin` authority exactly matches the incoming frontend `Host`. An `Origin` from an unrelated site stays unchanged, so the backend rejects it with `403`.

Invalid or missing credentials return `401`. If auth is required but no backend token is configured and unauthenticated mode is not allowed, the middleware returns `503`.

API routes use a global per-client rate limit, with separate buckets for read requests, normal write actions, and UI-state autosave writes. The default local-tool budget is 200 reads/minute, 120 normal writes/minute, and 300 autosaves/minute per client. The lightweight `GET /api/health` liveness probe is exempt so reachability checks remain available after the normal read budget is exhausted. On an installed daemon that probe is also unauthenticated; in the development stack the configured token still applies. When another route exceeds its limit, the backend returns `429` with a JSON error body and a `Retry-After` header containing the number of seconds to wait before retrying. Forwarded client IP headers are ignored unless `LOOPTROOP_TRUST_PROXY=1` is set, so local development typically uses a single shared `local` bucket identity.

## Health, Models, Workflow Meta, And Streaming

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/health` | Basic process health; exempt from the normal read-rate bucket |
| `GET` | `/api/health/opencode` | Authenticated OpenCode reachability and version without catalog discovery; retains `models: []` in live mode; after a refused sign-in, also `credentialsSent` and the `advice` the setup screen shows |
| `GET` | `/api/health/startup` | Startup recovery and restore status |
| `GET` | `/api/health/update` | Current/latest release, detected install channel, ordered update steps, and complete latest GitHub release metadata |
| `POST` | `/api/health/startup/restore-notice/dismiss` | Dismiss startup restore notice |
| `GET` | `/api/models` | Models from providers OpenCode reports as available |
| `POST` | `/api/models/refresh` | Ask OpenCode to reload model data and return the current available-model view; may return `409 OPENCODE_BUSY` |
| `GET` | `/api/workflow/meta` | Current workflow groups and phases |
| `GET` | `/api/stream?ticketId=<id>` | Ticket-scoped SSE stream using the composite ticket ref; validates the ticket and enforces stream caps |

`POST /api/models/refresh` uses the same payload shape as `GET /api/models`, but refreshes OpenCode's model data first. It returns HTTP `409` with `code: "OPENCODE_BUSY"` while a prompt is active, while another prompt is waiting for a catalog reload, or when OpenCode reports active work, or pending forms or permissions for LoopTroop sessions. A failed safety check also stops the reload before OpenCode configuration changes. Prompts that arrive during a reload wait under their existing caller signal and workflow deadline. The browser cancels its model query before refresh; a rejected refresh shows an error toast. Busy refreshes do not trigger automatic retries; the browser keeps the model catalog it already has and the user can retry after the work finishes.

A successful model response lists the enabled models of the providers OpenCode reports as available. `costInput`, `costOutput`, `canReason`, `canUseTools`, and `canSeeImages` may be `null` when OpenCode does not provide that metadata. `costTiers`, when present, includes input, output, cache-read, and cache-write prices by tier. `id` is the canonical selection ID; `modelID`, when present, is the provider-facing ID.

Discovery-failure payloads from `POST /api/models/refresh` also include `reloadState`, which reports how far the backend got before the failure:

| `reloadState` | Meaning |
| --- | --- |
| `not_started` | The OpenCode reload request was not dispatched, for example because the server check or a safety check failed. |
| `unknown` | The reload request was dispatched, but completion was not confirmed. An unsuccessful reload response also has this state. |
| `completed` | OpenCode acknowledged the reload, then the catalog refetch failed. |

Successful model responses, GET discovery failures, and HTTP `409 OPENCODE_BUSY` responses omit `reloadState`. Caller cancellation propagates rather than becoming a discovery-failure payload. If a browser deadline expires before a response arrives, no server progress metadata is available.

> [!NOTE]
> **Current behavior.** Model reads share a 25-second backend deadline across
> the server check and catalog requests. Reload shares a
> 55-second backend deadline across safety checks, the server check, reload,
> and catalog refetch. Caller cancellation can stop either operation sooner.
> The browser allows 30 seconds per read and 60 seconds per reload. A backend or
> browser deadline has code `OPENCODE_DISCOVERY_TIMEOUT`. The first timeout gets
> one automatic retry after three seconds, even after startup retries; a second
> timeout is not retried. `OPENCODE_UNREACHABLE` (server cannot be
> reached) and `OPENCODE_DISCOVERY_FAILED` (catalog lookup failed while health
> passes) allow up to eight retries three seconds apart for model reads and
> reloads whose unfinished step is known. Query cancellation, busy refreshes,
> and unrelated HTTP failures do not trigger these retries; English message
> text does not control the retry rule.

The browser uses `reloadState` to retry the unfinished step. `not_started`
permits retrying the reload POST within the discovery retry budget; `completed`
retries only `GET /api/models`. An `unknown` non-timeout failure is not retried.
The first `unknown` timeout permits one bounded GET recovery attempt. Missing
progress metadata is treated as `unknown`. If that read succeeds, recovered
models can remain cached, but the unconfirmed reload still fails and shows
its error toast.

`/api/stream` accepts an optional replay cursor from either the `Last-Event-ID` header or the `lastEventId` query parameter; the header wins when both are present. It does not accept credentials in the query string. In development, the Vite proxy injects the token header server-side; an installed browser uses its same-origin session cookie. Browsers normally send `Last-Event-ID` automatically only for native reconnects; the frontend persists the last event id per ticket and sends the query value after reloads so the backend can replay buffered events when possible.

Unsafe cursor values fail the request before the stream opens: control characters or values longer than 128 characters return `400` with `{ "error": "Invalid lastEventId" }`. A bounded but invalid cursor instead opens the stream and emits `replay_gap` with `reason: "invalid_cursor"`. A well-formed cursor that is no longer available in the replay buffer emits `replay_gap` with `reason: "cursor_unavailable"`. In both replay-gap cases the event is sent with an empty SSE `id:` so the browser resets its native last-event-id state.

The server ends a stream whose client stops reading. When one more event would leave more than about 16 MB waiting for that connection, the server closes it instead of queueing the event; a connection with nothing waiting still gets any single event, however large. A client that reconnects with its last event id gets the missed events from the replay buffer, or a `replay_gap` when they are no longer there.

> [!NOTE]
> **Current behavior.** On the first `open` after a reload with a stored
> cursor, the browser refreshes the affected ticket caches but keeps the cursor
> and live subscription. A `replay_gap` clears the in-memory and durable cursor,
> refreshes the affected caches when that connection has not already recovered,
> and keeps the live subscription while the snapshots load. After a replay gap,
> later reconnects omit `lastEventId` until a new event supplies one. Ordinary
> transport errors
> still invalidate the current ticket and ticket list, but do not trigger the
> broad cache refresh unless the server reports a gap.

The stream route rejects the 7th concurrent client for the same ticket and rejects new streams once the global total reaches 100 active clients.

After a completed assistant turn is recorded, an `ai_metrics` event carries only `ticketId`, `phase`, `phaseAttempt`, `modelId`, and `updatedAt`. It invalidates an already-open AI/model details query; token and cost values remain in the authenticated REST response rather than the SSE replay buffer.

Example health payload:

```json
{
  "status": "ok",
  "timestamp": "2026-04-23T09:00:00.000Z",
  "uptime": 1234.56
}
```

Example models payload:

```json
{
  "models": [],
  "connectedProviders": [],
  "defaultModels": {},
  "code": "OPENCODE_UNREACHABLE",
  "message": "OpenCode server is not reachable. Restart LoopTroop (`looptroop restart`) so it starts OpenCode again, or check the OpenCode URL setting."
}
```

## Profile Routes

LoopTroop uses a singleton profile, not a collection.

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/profile` | Returns the singleton profile or `null` |
| `POST` | `/api/profile` | Creates the singleton profile |
| `PATCH` | `/api/profile` | Updates the singleton profile |

`POST /api/profile` returns `409` when the profile already exists. `PATCH /api/profile` returns `404` when no profile has been created yet.

Creating or changing a profile can also return `409` when a requested OpenRouter
model needs a new OpenCode config entry while active work prevents catalog
reload. LoopTroop checks for a needed config change before writing it. An
unchanged selection or a route already in the OpenCode config does not require
that write or reload.

> [!NOTE]
> **Current behavior.** The browser form snapshot and prompt preview
> handling described in this section are current client behavior.

The browser forms keep a snapshot of the actual values they are editing. A
successful profile, project, or ticket write advances only the submitted
snapshot; a failed write leaves the draft dirty, and later edits remain newer
than the request that is still completing. Hydration and refetch do not replace
values already being edited. This is browser state, not a promise that an
unsaved modal draft survives a reload.

Example profile update payload:

> [!NOTE]
> Timeout and delay fields (`perIterationTimeout`, `executionSetupTimeout`, `councilResponseTimeout`, `opencodeRetryDelay`) are stored and used in **milliseconds**. The values shown below are the current defaults.

```json
{
  "mainImplementer": "openai/gpt-5.4",
  "mainImplementerVariant": "high",
  "councilMembers": "[\"openai/gpt-5.4\",\"anthropic/claude-sonnet-4\"]",
  "councilMemberVariants": "{\"openai/gpt-5.4\": \"high\"}",
  "chatModel": null,
  "chatModelVariant": null,
  "saveChatSessions": true,
  "manualQaEnabled": true,
  "unattendedEnabled": false,
  "fastTrackEnabled": false,
  "fastTrackInterviewEnabled": true,
  "aiQuestionsEnabled": true,
  "aiQuestionWindow": 300000,
  "gitHookPolicy": "validate_advisory",
  "ignoreMode": "local",
  "minCouncilQuorum": 2,
  "perIterationTimeout": 1200000,
  "executionSetupTimeout": 1200000,
  "councilResponseTimeout": 1200000,
  "interviewQuestions": 50,
  "coverageFollowUpBudgetPercent": 20,
  "maxCoveragePasses": 2,
  "maxPrdCoveragePasses": 5,
  "maxBeadsCoveragePasses": 5,
  "structuredRetryCount": 1,
  "maxIterations": 5,
  "opencodeRetryLimit": 10,
  "opencodeRetryDelay": 60000,
  "opencodeSteps": 0,
  "toolInputMaxChars": 4000,
  "toolOutputMaxChars": 12000,
  "toolErrorMaxChars": 6000
}
```

`councilMemberVariants` is a JSON-encoded map of model ID → variant string (e.g. `"high"` or `"low"`) that pins specific effort levels per council member.

`structuredRetryCount` controls automatic structured-output retry prompts after the first invalid or missing structured response. It defaults to `1`, accepts `0` through `5`, and is locked onto each ticket at start; missing locked values on older tickets fall back to the current profile value and then the default.

`opencodeRetryLimit` and `opencodeRetryDelay` control prompt-level OpenCode retry handling for continuable provider interruptions across all phases that use OpenCode. The limit defaults to `10` retry status events and accepts `0` through `50`; the delay defaults to `60000` ms and accepts `0` through `3600000`. Exhaustion of either budget blocks with diagnostics and preserves the active session for Continue when the interruption is resumable.

`opencodeSteps` sets the maximum number of steps OpenCode is allowed to perform per session. When the limit is reached, OpenCode instructs the model to summarize its work and close the session; LoopTroop then starts a fresh session to continue. Defaults to `0` (no limit; OpenCode default), accepts `0` through `500`.

Selected validation ranges that are easy to miss when calling the API directly:

> [!NOTE]
> **Current behavior.** The `maxIterations` continuation scope described
> below applies to automatic bead-response continuations within one bead
> iteration. User-facing Continue across workflow phases is a separate action
> and is not counted by this cap.

| Field(s) | Accepted values | Notes |
| --- | --- | --- |
| `minCouncilQuorum` | `1` to `6` | Must not exceed the practical council size |
| `interviewQuestions` | `0` to `50` | `0` is accepted, though normal runs typically keep a positive interview budget |
| `coverageFollowUpBudgetPercent` | `0` to `100` | Percentage budget for coverage follow-up questions |
| `maxCoveragePasses` | `1` to `10` | Shared generic coverage loop |
| `maxPrdCoveragePasses`, `maxBeadsCoveragePasses` | `2` to `20` | PRD and beads coverage loops have a stricter lower bound |
| `maxIterations` | `0` to `20` | Finite values bound automatic bead-response continuation within each bead iteration; `0` means unlimited for that path |
| `aiQuestionWindow` | `60000` to `3600000` ms, in multiples of `60000` | How long an AI question waits before the run carries on; defaults to `300000` |
| `gitHookPolicy` | `observe_only`, `validate_advisory`, `validate_required`, `use_native_hooks` | Future-project default for LoopTroop-owned Git operations; `validate_advisory` is the built-in default |
| `ignoreMode` | `repo`, `local`, `skip` | Future-project folder-ignore default; `local` is the built-in default |
| `chatModel` | any available model or `null` | Separate model for assistant conversations across dashboard and ticket scopes |
| `chatModelVariant` | available variant string or `null` | Optional effort variant for the assistant model; clearing or changing the model clears its old variant |
| `saveChatSessions` | boolean; default `true` | Whether newly created assistant conversations are kept when closed |
| `toolInputMaxChars`, `toolErrorMaxChars` | `500` to `50000` | Applied to OpenCode tool transcript truncation |
| `toolOutputMaxChars` | `1000` to `100000` | Higher lower bound because tool output is usually larger |

## Assistant Chat Routes

Assistant conversations use the configured `chatModel` and `chatModelVariant`. Creating a conversation without a configured model returns `409`. Errors encountered after a message stream opens arrive in an `error` frame. The assistant is read-only. Responses use `Cache-Control: private, no-store`, including SSE replies.

Every conversation draws on LoopTroop's current published documentation and the installed release's source on official GitHub. Ticket evidence follows the conversation's scope: without `ticketId`, it covers every ticket across attached projects, regardless of dashboard filters; with a ticket's existing public reference as `ticketId`, it covers only that ticket and its project. The public API no longer takes a `mode`. Omit `ticketId` for dashboard conversations. Existing Help conversations remain readable as dashboard conversations, and existing ticket conversations stay bound to their ticket. An unfiltered history list spans all dashboard and ticket conversations.

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/chat/sessions` | Lists all conversation history; use `?scope=dashboard` for dashboard conversations or `?ticketId=<id>` for one ticket |
| `POST` | `/api/chat/sessions` | Creates a dashboard conversation with `{}` or a ticket conversation with `{ "ticketId": "<id>" }` |
| `GET` | `/api/chat/sessions/:id[?ticketId=<id>]` | Returns one conversation and its available messages in the matching scope |
| `PATCH` | `/api/chat/sessions/:id/title` | Renames a conversation with `{ "title": "..." }` for dashboard scope or `{ "ticketId": "<id>", "title": "..." }` for ticket scope |
| `POST` | `/api/chat/sessions/:id/messages` | Sends `{ "message": "..." }` for dashboard scope or `{ "ticketId": "<id>", "message": "..." }` for ticket scope, then streams the reply as SSE |
| `POST` | `/api/chat/sessions/:id/close` | Closes a conversation with `{}` for dashboard scope or `{ "ticketId": "<id>" }` for ticket scope; saved sessions are archived, unsaved sessions are deleted |

Omit `ticketId` for dashboard create, detail, title, close, and message requests. For the list route, no query returns all scopes, `scope=dashboard` filters to dashboard conversations, and `ticketId` filters to one ticket. A global list includes saved conversations from every scope and active temporary conversations owned by the current daemon process. Titles must contain 1 to 100 characters after trimming. The trimmed message must contain 1 to 20,000 characters. Session IDs must belong to the supplied ticket scope; a mismatch returns `404`.

Create and detail responses return an `AssistantSession`: `id`, nullable `ticketId` (`null` for dashboard scope), `title`, `archived`, `createdAt`, `updatedAt`, `messages`, `canResume`, and `saved`. The public response has no `mode` field. Each message has `id`, `role` (`user` or `assistant`), `content`, and `createdAt`. Assistant messages may also include `reasoning`, `modelId`, and `variant` when OpenCode reports them. `modelId` is OpenCode's provider/model ID when available, with the model ID alone as a fallback; `variant` is the reported effort variant. `reasoning` is sanitized before it is returned and omitted when OpenCode does not provide it. The list route returns `id`, `ticketId`, `title`, `archived`, `createdAt`, and `updatedAt` without messages or resume state. The title route returns the updated `AssistantSessionSummary`.

Each message-stream `data:` frame contains one JSON event with one of these shapes:

| Type | Payload fields |
| --- | --- |
| `delta` | `text` contains the next response fragment |
| `status` | `phase` is `preparing` while evidence is gathered or `responding` once the assistant is responding. Optional `modelId` and `variant` identify the configured model and effort. The UI labels these phases **Preparing context** and **Thinking**. |
| `reasoning` | Provides a sanitized snapshot of provider-exposed reasoning so far in `text`, with `streaming: true` and optional `modelId` and `variant`. Replace the previous snapshot when a new frame arrives; updates are sent at most four times per second, with a final update at completion. The completed `done.session` contains the final reasoning. No event is sent when the model supplies no reasoning. |
| `done` | `session` contains the completed `AssistantSession` |
| `error` | `error` contains a message the UI can display |

The server sends a heartbeat comment every 10 seconds while a response is open. Invalid scope or message data returns `400`, and a missing, expired temporary, or mismatched session returns `404` before streaming begins. Model, busy-session, and generation failures after streaming begins use an `error` frame. A conversation can have only one active answer; the server also limits active answers to three. Evidence preparation and answering each have a separate three-minute deadline. A completed answer's final transcript read is not canceled by the answer deadline.

Closing a saved conversation archives it locally; an idle conversation owned by the current daemon can be archived while OpenCode is offline. If a conversation belongs to an earlier daemon run or has an active answer, LoopTroop requires stop confirmation before closing it and reports `503` after a 15-second wait if confirmation is unavailable. The transcript remains in OpenCode and can be resumed while that session exists; LoopTroop stores session metadata, not a second transcript copy. If opening a conversation confirms that OpenCode has removed it, `canResume` is false, its messages are unavailable, and its local history entry is retired. A reply that finishes just before OpenCode loses the session still reaches the current browser with `canResume: false`. Network or authentication failures preserve the entry. Deleting a ticket or deleting/resetting its project removes ticket-scoped conversations and queues remote deletion for retry. Dashboard conversations remain available; older replies may mention deleted tickets, while later questions use refreshed evidence. Legacy Help conversations remain in dashboard scope and use the unified evidence on new messages. The `saveChatSessions` preference is captured when a conversation is created, so changing it affects new conversations only.

## Authentication And Daemon Control

These routes are part of the full daemon surface, but some are mounted only when the host enables session credentials or shutdown control.

| Method | Route | Notes |
| --- | --- | --- |
| `POST` | `/api/auth/exchange` | Exchange a one-time bootstrap nonce for the browser session cookie; unauthenticated by design |
| `POST` | `/api/auth/bootstrap` | Mint a one-time bootstrap nonce for `looptroop open`; available only when session auth is enabled |
| `POST` | `/api/auth/bootstrap/status` | Check whether a minted bootstrap nonce is still outstanding; available only when session auth is enabled |
| `POST` | `/api/daemon/shutdown` | Ask the daemon to stop after the response is flushed; mounted only when the host exposes a shutdown hook |

`POST /api/auth/exchange` expects `{ "nonce": "..." }`. Invalid or expired nonces return `401`. On success, the response sets the HttpOnly session cookie and returns `{ "ok": true }`.

`POST /api/auth/bootstrap` returns `{ "nonce": "..." }`. `POST /api/auth/bootstrap/status` expects `{ "nonce": "..." }` and returns `{ "pending": true|false }`.

`POST /api/daemon/shutdown` is authenticated like the rest of the mounted API, returns `{ "ok": true }` with HTTP `202`, and sets `Connection: close` so the daemon can retire the socket after acknowledging the request.

## Prompt Customization Routes

Prompt IDs can name either editable prompt templates or editable global rule blocks.

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/prompts` | List editable prompt groups, prompt IDs, modification flags, template directory, and load warnings |
| `GET` | `/api/prompts/:id` | Read one editable prompt or global rule, including current and default source |
| `PUT` | `/api/prompts/:id` | Save one prompt or global rule from `{ "source": "..." }` |
| `POST` | `/api/prompts/:id/preview` | Render a preview using the supplied `{ "source": "..." }` or the currently saved source when omitted |
| `POST` | `/api/prompts/:id/revert` | Revert one prompt or global rule to its bundled default |
| `POST` | `/api/prompts/reset-all` | Revert every editable prompt and global rule to defaults |

Unknown prompt IDs return `404`. Save requests require a non-empty `source` string. Preview returns `400` when the supplied text cannot be parsed as a valid prompt or rule block. Revert returns the current defaulted source for the selected ID, and reset-all returns `{ "reset": true, "templatesDir": "..." }`.

The Prompts editor applies preview results only when the prompt ID and draft
still match the request. Current validation or preview errors remain visible;
responses from an older prompt or draft are ignored. **Revert** intentionally
requests the default returned by the server; later edits remain dirty instead of
being replaced by that response.

## Project Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/projects/check-git?path=...` | Validates git/GitHub origin status, reports whether the canonical repository is already attached, and previews existing LoopTroop state |
| `GET` | `/api/projects/ls?path=...` | Directory browser used by the attach-project flow |
| `GET` | `/api/projects` | List attached projects |
| `GET` | `/api/projects/:id` | Get one project |
| `POST` | `/api/projects` | Attach a project |
| `PATCH` | `/api/projects/:id` | Update project settings |
| `DELETE` | `/api/projects/:id` | Delete a project if no active tickets remain |
| `GET` | `/api/projects/:id/worktrees/size` | Get the total disk size of all worktrees for a project |
| `DELETE` | `/api/projects/:id/worktrees` | Delete worktrees for completed and canceled tickets only, including same-user read-only cache trees; active ticket worktrees are left untouched |

`GET /api/projects/check-git` returns attach-flow metadata in addition to simple validity. When relevant, the response also includes `scope` (`root` or `subfolder`), `repoRoot`, `githubRepoSlug`, `hasLoopTroopState`, `existingProject`, `alreadyAttached`, `attachedProject`, and `performanceWarning` for WSL mounted-drive performance warnings. `alreadyAttached` is based on the canonical Git repository root, so a subfolder, symlink, trailing slash, or alternate path for an attached repository reports the same conflict. `attachedProject` contains the attached project's `id`, `name`, `shortname`, and canonical `folderPath`; clients should block the create action when `alreadyAttached` is true. GitHub origin inspection adds `githubOriginWriteAccess` (`writable`, `read_only`, or `unknown`) and `githubViewerPermission`; a confirmed `READ` or `TRIAGE` permission also adds `githubWriteWarning`. This warning is advisory and leaves `status` as `valid`, because the active GitHub CLI identity may differ from the credentials used by Git push. The `existingProject` preview contains the saved `name`, `shortname`, `icon`, `color`, `ticketCounter`, total `ticketCount`, `activeTicketCount`, `gitHookPolicy`, `manualQaOverride`, and `ignoreMode`. `activeTicketCount` counts statuses other than `DRAFT`, `COMPLETED`, and `CANCELED`. This lets clients show exactly which project settings and ticket data each attachment action keeps or removes before submitting.

The folder picker treats a failed Git-check request as a retryable error, not as
the valid response for a non-Git directory. Navigation generations fence late
directory or check responses so an older result cannot replace the current
path.

Example existing-state preview:

```json
{
  "isGit": true,
  "status": "valid",
  "scope": "root",
  "repoRoot": "/home/liviu/MeiliSearch",
  "githubRepoSlug": "meilisearch/meilisearch",
  "githubOriginWriteAccess": "read_only",
  "githubViewerPermission": "READ",
  "githubWriteWarning": "The active GitHub CLI account has READ access to meilisearch/meilisearch, which does not include branch write access. You can attach this project, but LoopTroop's bead pushes may fail unless origin uses writable credentials. Configure a writable fork or repository as origin before starting tickets.",
  "hasLoopTroopState": true,
  "existingProject": {
    "name": "MeiliSearch",
    "shortname": "MESE",
    "icon": "🔎",
    "color": "#a855f7",
    "ticketCounter": 7,
    "ticketCount": 7,
    "activeTicketCount": 2,
    "gitHookPolicy": "validate_advisory",
    "manualQaOverride": false,
    "ignoreMode": "local"
  },
  "message": "Existing LoopTroop project found at repository root"
}
```

Example project attachment payload:

```json
{
  "name": "LoopTroop",
  "shortname": "LOOP",
  "folderPath": "/home/liviu/LoopTroop",
  "icon": "📁",
  "color": "#3b82f6",
  "profileId": 1,
  "manualQaOverride": false,
  "gitHookPolicy": "validate_advisory",
  "ignoreMode": "local",
  "existingStateAction": "restore"
}
```

When the resolved repository root already contains `.looptroop` project state and is not currently registered in the app-level attachment registry, `existingStateAction` controls the attachment:

| Value | Behavior |
| --- | --- |
| `restore` | Keeps tickets, workflow/artifact state, ticket counter, saved short name, and project-level overrides. Applies current form edits to visible project settings. |
| `clear_tickets` | Keeps the project row, saved short name, appearance, creation time, profile association, Advanced choices, and every project-level override; applies current visible form edits; removes all ticket-linked database state, ticket content, and managed worktrees; then resets `ticketCounter` to `0` and advances the update time. |
| `start_fresh` | Removes managed worktrees and the complete `.looptroop` folder, then creates a new project from the submitted form values. |

The field is optional for API compatibility and defaults to `restore` when existing state is found. When the corresponding request fields are omitted, restore and clear-tickets retain the saved `manualQaOverride`, `gitHookPolicy`, and `ignoreMode`, backfilling a legacy missing value from Configuration; explicit form/API values win. Start-fresh uses the submitted choices or current profile defaults. All three existing-state paths update the saved `folderPath` to the repository root resolved on the current machine. Destructive modes remove active tickets as well as terminal tickets, but never delete repository source files, commits, or local/remote branches. Because `clear_tickets` resets numbering, its next ticket is `<SHORTNAME>-1`; an old branch retained in the repository can therefore have the same ticket identifier.

Creating an already-attached repository returns HTTP `409` with `code: "PROJECT_ALREADY_ATTACHED"`. Creating or renaming a project with a name or short name already used by another attached project returns HTTP `409` with `code: "PROJECT_IDENTITY_CONFLICT"`; names compare case-insensitively after trimming, and short names compare in uppercase form. The response includes a `conflicts` array whose entries identify `folder`, `name`, or `shortname` conflicts.

Direct attachment/update validation and mutability rules:

| Field | Create | Patch | Notes |
| --- | --- | --- | --- |
| `name` | required | optional | `1` to `100` characters; unique among attached projects after trimming and case folding |
| `shortname` | required | not accepted | `3` to `5` uppercase letters or digits; unique among attached projects |
| `folderPath` | required | not accepted | Must resolve to a git repository; outside tests, the repository must also have a GitHub `origin` |
| `profileId` | optional | not accepted | Attach-time only |
| `icon`, `color` | optional | optional | `color` must be `#RRGGBB` |
| `ignoreMode` | optional | not accepted | Attach-time project choice: `repo`, `local`, or `skip`; omission uses the profile default, then built-in `local` |
| `existingStateAction` | optional | not accepted | Existing state only: `restore`, `clear_tickets`, or `start_fresh`; defaults to `restore` |
| Project overrides listed below | optional | optional | Apply only to future ticket starts |

Create and update routes also accept optional project-level overrides for future tickets in that project:

```json
{
  "councilMembers": "[\"openai/gpt-5.4\",\"anthropic/claude-sonnet-4\"]",
  "manualQaOverride": true,
  "unattendedOverride": null,
  "fastTrackOverride": null,
  "fastTrackInterviewOverride": null,
  "aiQuestionsOverride": null,
  "aiQuestionWindowOverride": 600000,
  "gitHookPolicy": "use_native_hooks",
  "maxIterations": 7,
  "perIterationTimeout": 1500000,
  "executionSetupTimeout": 1800000,
  "councilResponseTimeout": 1500000,
  "minCouncilQuorum": 2,
  "interviewQuestions": 40
}
```

`unattendedOverride` accepts a boolean or `null`, where `null` inherits the profile's `unattendedEnabled`. See [Unattended mode](configuration.md#unattended-mode). `fastTrackOverride` and `fastTrackInterviewOverride` work the same way. See [Fast Track](configuration.md#fast-track).

`aiQuestionsOverride` and `aiQuestionWindowOverride` are nullable, and `null` means inherit from the profile. They cascade independently, so a project can set its own wait while taking the on/off answer from Configuration. The window accepts `60000` to `3600000` ms in multiples of `60000` (1–60 whole minutes).

The Manual QA and Git-hook choices submitted for a new project are concrete saved project settings. If either is omitted at creation, LoopTroop copies the current profile default; an explicit value wins. Project updates affect future ticket starts, while existing tickets keep their locked values. `ignoreMode` is likewise concrete, but it is attach-time only and controls where LoopTroop appends its runtime-folder rules rather than ticket execution.

Project list/detail responses expose the persisted `manualQaOverride`, `gitHookPolicy`, and effective `ignoreMode`. Newly created or restored projects hold concrete values, so clients do not need to recompute them from the current profile.

Worktree size response:

```json
{ "bytes": 1234567 }
```

Worktree delete response:

```json
{ "success": true, "freedBytes": 1234567 }
```

Project deletion (`DELETE /api/projects/:id`) returns 409 when any ticket in the project is not in `DRAFT`, `COMPLETED`, or `CANCELED` status. Finish or cancel all active tickets before deleting the project. Worktree deletion is narrower: it only removes completed and canceled ticket worktrees and leaves active ticket worktrees untouched. Before removal, LoopTroop safely restores owner permissions throughout each managed worktree without following symlinks, allowing cleanup of read-only outputs created by project tooling while preserving targets outside the worktree.

> [!NOTE]
> **Current behavior.** The worktree housekeeping endpoint also refuses
> removal when ignored files outside `.ticket` and `.looptroop` would be lost,
> or when their presence cannot be checked. This includes ignored configuration,
> dependency folders and build output. Explicit ticket and project deletion do
> not use this housekeeping protection.

This endpoint returns HTTP `200` after processing eligible
worktrees, with `skipped: [{ "externalId": "PROJECT-1", "reason": "..." }]`
for entries it kept. `skipped` is empty when no entries failed or were protected.
`freedBytes` counts only successfully removed worktrees. A failure to inspect
the managed root itself still returns an error before removal starts.

> [!NOTE]
> **Current behavior.** The guarded approval-save and UI-state draft
> retention details in the ticket routes below describe the current implementation.

## Ticket Routes

Ticket routes are implemented using a modular handler architecture located in `server/routes/ticketHandlers/*`. This splits the broad ticket API into focused domains:

- `crudHandlers.ts` for lifecycle creation and basic updates
- `artifactHandlers.ts` for artifact retrieval
- `approvalHandlers.ts` for human approval gates
- `uiStateHandlers.ts` for frontend draft persistence
- `executionSetupHandlers.ts` for environment setup plan routes
- `interviewHandlers.ts` for Q&A persistence
- `lifecycleHandlers.ts` for workflow progression
- `devEventHandlers.ts` and `openCodeQuestionHandlers.ts` for advanced integrations

### CRUD And UI State

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets` | Optionally filtered with `?project=` or `?projectId=` |
| `GET` | `/api/tickets/:id` | Get one ticket by composite ticket ref |
| `GET` | `/api/tickets/:id/size` | Recursively measure the ticket worktree and return logs/artifacts/source breakdown; returns `{ "size": 0, "exists": false }` when no worktree exists yet |
| `POST` | `/api/tickets` | Create a ticket; title max 500 characters, description max 50,000 characters, priority `1` through `5`, with an optional Manual QA choice |
| `PATCH` | `/api/tickets/:id` | Update title, description, priority, or Manual QA; Manual QA is Draft-only |
| `DELETE` | `/api/tickets/:id` | Only allowed for `COMPLETED` or `CANCELED` |
| `GET` | `/api/tickets/:id/ui-state?scope=...` | Read persisted UI state |
| `PUT` | `/api/tickets/:id/ui-state` | Save persisted UI state |

The browser treats a confirmed `DELETE /api/tickets/:id` as a cache boundary.
It settles pending UI-state saves before sending the request, removes the
deleted ticket's ticket-scoped query and local state after success, and
refetches the ticket list. Logs, seen notices, UI-state revisions, rendered
markers, the SSE cursor, question-collapse state, and pending ticket-scoped
invalidations are included; unrelated tickets are left alone. A failed delete
keeps the living ticket's state and releases its pending save queue. If the
server later issues the same ticket id again, this browser tab starts it
without the previous cursor. This behavior is local to the current tab and is
not a cross-tab cleanup guarantee.

Example ticket creation payload:

```json
{
  "projectId": 1,
  "title": "Implement refresh-token rotation",
  "description": "Rotate refresh tokens and invalidate the family on reuse.",
  "priority": 2,
  "manualQaOverride": null,
  "unattendedOverride": null,
  "fastTrackOverride": null,
  "fastTrackInterviewOverride": null,
  "aiQuestionsOverride": null,
  "aiQuestionWindowOverride": null
}
```

Create-ticket validation requires a non-empty title up to 500 characters. The optional description is capped at 50,000 characters, and `manualQaOverride` accepts a boolean or `null`. `unattendedOverride`, `fastTrackOverride`, `fastTrackInterviewOverride` and `aiQuestionsOverride` accept a boolean or `null`, and `aiQuestionWindowOverride` accepts `60000` to `3600000` ms in multiples of `60000`, or `null`; `null` means inherit from the project, then the profile. Update validation is slightly narrower: patched titles are capped at 200 characters, Manual QA, Fast Track, Unattended mode, and AI-question changes return `409` outside Draft, and `status` is API-protected so workflow transitions must go through the action routes below. Ticket create/update payloads do not accept `gitHookPolicy`; Git-hook policy belongs to the project.

Ticket read responses expose `effectiveUnattendedEnabled` / `effectiveUnattendedSource`. An unattended ticket reads Manual QA and AI questions as off.

They also expose `effectiveFastTrackEnabled` / `effectiveFastTrackSource` and `effectiveFastTrackInterviewEnabled` / `effectiveFastTrackInterviewSource`. A Fast Track ticket reads Manual QA as off, and an unattended one reads the Fast Track interview as off.

Ticket read responses expose the resolved values as `effectiveAiQuestionsEnabled` / `effectiveAiQuestionsSource` and `effectiveAiQuestionWindow` / `effectiveAiQuestionWindowSource`, alongside the equivalent Manual QA fields. The source is `ticket`, `project`, or `profile`. Once a ticket has started, these read from the columns frozen at Start rather than from current settings, and a ticket that started before these settings existed resolves to off.

Ticket list and detail responses also carry `pendingQuestions`, which is `null` when nothing is waiting:

```json
{
  "requestCount": 3,
  "questionCount": 6,
  "deadlineAt": "2026-08-28T09:19:02.113Z",
  "stoppedAt": null
}
```

The two counts disagree on purpose: a council of three models asking two things each is 3 requests and 6 questions. Surfaces that speak to a person count questions. There is one `deadlineAt` rather than an earliest-of, because the countdown belongs to the step and every request in it shares one. This is what moves a card into the **Needs Input** board column; the ticket's `status` does not change.

Before Start, ticket responses expose the stored Manual QA choice and its effective fields. Git-hook fields remain read-only workflow data: `effectiveGitHookPolicy` reflects the saved project choice, and Start snapshots it into `lockedGitHookPolicy` with a project source so later project edits do not alter that run. A legacy project whose saved policy is missing may still report `profile` as the fallback source until it is restored or resaved.

All ticket route params shown as `:id` or `:ticketId` use the composite public ticket ref, such as `1:AUTH-12`. The browser URL uses only the external ticket id (`/ticket/AUTH-12`), but API callers should send the composite ref returned by ticket list/detail payloads and URL-encode it when constructing request paths or query strings.

An integration report with `status: "passed"` and `noRepositoryChanges: true` means the audited ticket has no repository changes to deliver. It proceeds directly from integration to cleanup and completion without a candidate commit, push, or PR.

Ticket list/detail payloads also include `isDisplayOnlyMock`, a boolean UI hint for board-only mock/demo tickets. These tickets keep their raw `externalId` for routing and storage, but clients can use the flag to add display-only markers without parsing reserved branch names. Display-only mock/demo tickets that are not terminal expose only the `cancel` action; runnable workflow actions remain hidden and rejected.

Example ticket size response:

```json
{
  "size": 1234567,
  "exists": true,
  "breakdown": {
    "logs": {
      "total": 4096,
      "children": [
        { "name": "execution-log.jsonl", "size": 2048, "isDirectory": false }
      ]
    },
    "artifacts": {
      "total": 8192,
      "children": [
        { "name": "runtime", "size": 8192, "isDirectory": true }
      ]
    },
    "source": {
      "total": 12288,
      "children": [
        { "name": "src", "size": 12288, "isDirectory": true }
      ]
    }
  }
}
```

Example UI-state payload:

```json
{
  "scope": "interview-drafts",
  "expectedRevision": 12,
  "actionId": "autosave:manual-qa-v2:9f5c",
  "data": {
    "draftAnswers": {},
    "skippedQuestions": {},
    "selectedOptions": {}
  }
}
```

Example UI-state response:

```json
{
  "scope": "interview-drafts",
  "exists": true,
  "data": {
    "draftAnswers": {},
    "skippedQuestions": {},
    "selectedOptions": {}
  },
  "updatedAt": "2026-04-23T09:00:00.000Z",
  "revision": 12,
  "clientRevision": 12
}
```

The UI-state channel is server-owned compare-and-set storage. Each mutation supplies an `expectedRevision` and unique `actionId`. Saves are serialized per ticket/scope; an exact revision match increments the server revision, while stale, equal-but-conflicting, or otherwise mismatched writes return `409` with the latest state and revision. Reusing the same action id is idempotent. `clientRevision` remains as a response compatibility alias for `revision`.

The browser may keep a pending or failed local draft while a completed `GET`
records the server revision it observed. That revision is a fence for the next
retry; it does not rebase the unconfirmed local payload or turn it into a
confirmed save. A successful mutation publishes its new revision before the
next queued mutation is sent, and a delayed older response cannot replace a
newer cache entry.

UI-state `scope` must match `^[a-zA-Z0-9:_-]+$` and be at most 80 characters. Stored UI-state payloads are capped at 2 MiB. A successful `PUT` returns the incremented revision; a conflict response includes `conflict: true`, the latest `data`, and the current revision so the caller can reconcile before retrying.

Manual QA live drafts use the sole scope `manual_qa_draft:vN`; only evidence metadata/references enter that state. New items initialize as `pending`; Pass and Waive require no evidence, Pass notes and waiver reasons are optional, and the frontend keeps the five-second debounce plus keepalive flush on `pagehide`/`beforeunload`. There is no separate manual-save endpoint: the workspace derives its relative last-save indicator and exact hover timestamp from the successful UI-state response.

Submit and Skip capture the draft, evidence, and checklist round synchronously
at the click. A later autosave from another tab may be newer, but it does not
replace the submitted checks or cancel follow-up generation. This click-time
snapshot is separate from best-effort unload persistence; an unload request is
not guaranteed to arrive.

### Manual QA Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets/:id/manual-qa` | Round index/current projection: active version plus structured per-version artifact availability, outcome/status, completion time, and matching phase attempt |
| `GET` | `/api/tickets/:id/manual-qa/versions/:version` | Checklist, coverage, results, summary, evidence metadata, hash, read-only state, and any resumable `{ actionId, operationType, state }` journal |
| `PUT` | `/api/tickets/:id/manual-qa/versions/:version/evidence?itemId=...` | Stream one evidence file; filename/media metadata use headers/query fields; 250 MiB per-file limit |
| `GET` | `/api/tickets/:id/manual-qa/versions/:version/evidence/:itemId/:evidenceId` | Secure read/download; `?inline=true` works only for safe raster media types |
| `DELETE` | `/api/tickets/:id/manual-qa/versions/:version/evidence/:itemId/:evidenceId` | Remove one evidence file and metadata record while waiting |
| `POST` | `/api/tickets/:id/manual-qa/submit` | Validate the round; for failures require focused read-only inspection and persist a complete `fix-beads.yaml` candidate before idempotently creating configured improvements and normal QA-fix beads |
| `POST` | `/api/tickets/:id/manual-qa/skip` | Bypass ordinary result/observation/group completeness validation, preserve all entered data plus an optional reason as an immutable draft, create no drafted work, then integrate |
| `POST` | `/api/tickets/:id/manual-qa/workspace-drift/include` | Commit only the selected audited drift files into the QA checkpoint |
| `POST` | `/api/tickets/:id/manual-qa/workspace-drift/discard` | Discard only the selected audited drift files |

Evidence upload/remove calls carry `X-Action-Id`, `X-Checklist-Hash`, and `X-Draft-Revision` (query/body equivalents are supported). The raw upload body is streamed; `X-Checklist-Item-Id`, `X-File-Name`, and optional stable `X-Evidence-Id` identify it. The client publishes a successful upload into the active item immediately and initially discloses five evidence entries, with the rest controlled locally by Show more/Show less. HTTP(S) link evidence is created on demand from separate Link and Details fields rather than from a default blank row.

Submit, skip, and drift decisions carry `actionId`, `expectedChecklistHash`, and `expectedDraftRevision` in JSON. Improvement drafts also carry priority `1–5` and an explicit Manual QA enabled/disabled snapshot. Submit validation permits multi-select merge-group drafts to refer to any checklist item while editing, but returns item number/title diagnostics if a selected member is not Fail. For failures, model/tool/parser errors occur before any child side effect and route to `BLOCKED_ERROR`; Retry resumes the same journal action. Evidence uploads/removals must settle before Submit or Skip. On Submit, the durable evidence index is canonical: stored files and their metadata are retained, dangling optional IDs are omitted, and known cross-item references remain integrity errors that identify both checklist items and the original filename without exposing internal evidence IDs. Skip intentionally ignores incomplete result-specific fields and group membership because it creates neither fix beads nor Improvement tickets; it still archives the entered draft read-only. Action IDs contain 1 to 160 ASCII letters, digits, `.`, `_`, `:` or `-`, start with a letter or digit, and are rejected before any reservation or filesystem mutation if invalid. Mutations are allowed only during `WAITING_MANUAL_QA` and return `409` for stale guards or detected workspace drift. Interrupted Submit/Skip calls must resume the journal's same action and operation type. The client retains upload, removal, and drift action/evidence identities until confirmation, but refreshes the checklist/revision CAS guards on every retry. Ambiguous failures refetch the round, and failed uploads retain the exact selected `File` in an explicit retry state; the server uses the stable identities to reconcile contained file/index/receipt windows without duplicate effects.

Only PNG, JPEG, GIF, WebP, and AVIF may be served inline. SVG, HTML, executable/unknown content, and all other files are sent with `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, and `Cache-Control: private, no-store`. Evidence links in results accept HTTP or HTTPS only.

Ticket projections expose `visitedStatuses`, monotonic `workflowRevision`, and `manualQa`. REST and SSE status fields may include `GENERATING_EXECUTION_SETUP_PLAN` between pre-flight and setup approval, including when regeneration returns immediately in that state; request and response envelopes otherwise remain unchanged. The Manual QA projection distinguishes reservations from checklist-backed versions and maps each available version to its phase attempt, so clients never request an unavailable active reservation and can bind historical artifacts and logs to the same version. These fields also let SSE and polling clients reconcile a deliberate reverse transition (`WAITING_MANUAL_QA → CODING`) without comparing status positions in a linear list.

### Workflow Actions

| Method | Route | Notes |
| --- | --- | --- |
| `POST` | `/api/tickets/:id/start` | Starts a `DRAFT` ticket using locked profile and project settings. Malformed metadata returns `409` and leaves the ticket in `DRAFT` with the file intact; an unreadable file returns `500`. Model selection may also return `409 OPENCODE_BUSY` if OpenCode is active. |
| `POST` | `/api/tickets/:id/approve` | Generic workflow approval endpoint |
| `POST` | `/api/tickets/:id/cancel` | Cancel active work: accepts an optional JSON body (see below) |
| `POST` | `/api/tickets/:id/approve-interview` | Approve interview artifact |
| `POST` | `/api/tickets/:id/approve-prd` | Approve PRD artifact |
| `POST` | `/api/tickets/:id/approve-beads` | Approve bead plan artifact |
| `POST` | `/api/tickets/:id/approve-execution-setup-plan` | Approve execution setup plan |
| `POST` | `/api/tickets/:id/edit-execution-setup-plan` | After UI confirmation, rewind a blocked workspace runtime setup to setup-plan approval |
| `POST` | `/api/tickets/:id/coverage/fix-gaps` | Run one approval-screen extra fix for unresolved PRD or beads coverage gaps |
| `POST` | `/api/tickets/:id/merge` | Merge the delivered PR or reconcile an already-merged PR against the current candidate |
| `POST` | `/api/tickets/:id/close-unmerged` | Finish without merging; leaves the remote PR and branch untouched. Accepts an optional `{ "reason": "..." }` body, stored as `closeReason` on `merge_report`. Unknown fields return `400` |
| `POST` | `/api/tickets/:id/verify` | Alias for the merge handler: both routes call the same handler |
| `POST` | `/api/tickets/:id/retry` | Retry a blocked ticket or failed phase; an optional `{ "note": "..." }` body adds CODING bead guidance or sends one direct message to a preserved execution setup session |
| `POST` | `/api/tickets/:id/continue` | Continue a blocked ticket only when eligible OpenCode/provider diagnostics, including `HTTP 402 Payment Required`, have a matching active preserved OpenCode session |
| `POST` | `/api/tickets/:id/council/members/stop` | Stop one model while a council drafting or voting step runs; the step continues with the other models (see below) |
| `POST` | `/api/tickets/:id/council/members/retry` | Restart one model of a running council drafting or voting step with a full AI response timeout of its own (see below) |
| `POST` | `/api/tickets/:id/dev-event` | Disabled by default; requires `LOOPTROOP_ENABLE_DEV_EVENT=1`, `LOOPTROOP_DEV_EVENT_TOKEN`, and `X-LoopTroop-Dev-Event-Token` |

Merge and Finish Without Merge read the live pull request before making a
decision, then revalidate the same PR under the ticket lock. An initial remote
read failure writes a typed recovery receipt with `step: "refresh_pull_request"`,
the PR number, the error, and null remote state/URL, then leaves the ticket in
`WAITING_PR_REVIEW` without recording success. When GitHub reports that a PR is
already merged, LoopTroop verifies its landed commit on the current remote base,
fetches the exact PR head, and compares that tree with the approved candidate.
Matching trees finish from the original PR and store the candidate and PR tree
proofs in `merge_report`. A different candidate is reconciled as a corrective
delta and returns to `RUNNING_FINAL_TEST`; missing proof or patch conflicts
preserve the candidate and any recovery worktree for manual resolution. On a
patch conflict, resolve files in that checkout, stage them, create one commit
directly on its recorded base, then retry Verify. LoopTroop adopts the clean
commit and reruns final validation; it does not ask an AI to choose the
resolution. If the base advanced, it reapplies that saved resolution to the
latest verified base and stops again if the result conflicts. The same check
runs before a candidate push, so no already-merged PR is updated.
An exact candidate delta already present on the verified base finishes with an
`already_landed` proof. Manual recovery uses `EARLY_MERGE_RECOVERY_MANUAL` in
both the merge route and background detection, with a reason, recovery path,
and conflict paths when available. Local work preventing a clean reset is
reported as `local_work_preserved`, not as a patch conflict. Temporary remote
failures remain retryable. Retrying a saved correction after the base advances
refreshes it on the latest verified base and reruns validation; the earlier
correction is preserved, and a new conflict requires manual recovery. Verified merge history is sufficient even after
later edits or reverts; current content is not an additional completion gate.
Uncommitted or dirty recovery checkouts remain preserved and are not adopted.
If a corrective PR also merges before review, LoopTroop verifies that PR and
repeats recovery for any remaining candidate changes.
If a manual resolution leaves no changes to deliver, the verified merge
completes the ticket without an empty corrective PR.
Verified merge or finish-without-merge decisions resume after an interrupted
dispatch and fence conflicting actions for that PR. Finish Without Merge
records a local workflow decision without closing or merging the remote PR,
and remote uncertainty is not recorded as success.

All approval routes, including the generic `/approve` route, require the hash of the content currently shown to the user:

```json
{
  "expectedContentSha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "gapAcknowledgementReason": "The remaining gap is tracked in a follow-up ticket."
}
```

`gapAcknowledgementReason` is optional and is offered by the interface only when coverage left unresolved gaps. When present it is recorded as a `gap_acknowledgement` block on the `approval_receipt` artifact and in the ticket's skip trail.

Malformed or missing hashes return `400`. If the current server artifact no longer matches the expected hash, the route returns `409` and leaves the workflow paused:

```json
{
  "error": "Stale approval",
  "artifactType": "prd",
  "expectedContentSha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "currentContentSha256": "abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789"
}
```

Successful approvals write durable `approval_receipt` phase artifacts. Approval snapshots and receipts include `content_sha256`; interview and PRD receipts also include `stored_content_sha256` when approval stamping changes the persisted YAML.

`POST /api/tickets/:id/approve-beads` also uses `422` for plans that need repair rather than a generic server error. That includes damaged bead JSONL (the response names the failing line) and syntactically valid saved plans that still fail approval-time validation, such as a bead with empty `testCommands` and no required `testCommandReason`.

`POST /api/tickets/:id/coverage/fix-gaps` accepts `{ "domain": "prd" }` only while the ticket is in `WAITING_PRD_APPROVAL`, or `{ "domain": "beads" }` only while the ticket is in `WAITING_BEADS_APPROVAL`. The server reloads the latest coverage artifact and source artifacts before prompting, ignores stale browser gap text, runs exactly one fresh targeted fix attempt followed by one fresh coverage check, and returns the updated result. Concurrent fix attempts for the same ticket/domain return `409`, and approval routes also return `409` while a matching fix is in progress. If no gaps remain, the route returns a no-op success.

Most action routes in this section respond with the latest machine snapshot so callers can refresh local state without making an immediate follow-up read:

```json
{
  "message": "Start action accepted",
  "ticketId": "1:AUTH-12",
  "status": "SCANNING_RELEVANT_FILES",
  "state": "SCANNING_RELEVANT_FILES",
  "ticket": {
    "id": "1:AUTH-12",
    "status": "SCANNING_RELEVANT_FILES"
  }
}
```

For multi-step coverage and PR drafting failures, `retry_with_note` is advertised only when the exact failed session identifies its step; LoopTroop does not apply guessed guidance to a different step.

The Continue endpoint is available only from `BLOCKED_ERROR`. It requires a known `previousStatus`, an unresolved active error occurrence with a diagnostic `sessionId`, a matching active `opencode_sessions` row for that ticket and previous phase, and an OpenCode session that is still addressable by that exact id with its interrupted turn confirmed stopped. It returns `409` and leaves the ticket blocked when those checks fail. On success it dispatches `CONTINUE`, records the pending session continuation, and the next owned prompt sends exactly `continue please` without creating a fresh phase attempt. LoopTroop can recognize a matching completion notice for a verified model-tool job in the ticket's dedicated managed session. Continue preserves normal tool permissions; completed or abandoned tasks use separate cleanup that restricts native tools and stops their verified running commands. See [Session Ownership](opencode-integration.md#_5-session-ownership) for the scope and limitations.

A known OpenCode-server login or permission rejection (HTTP `401` or `403`) can
use Continue after server login or permissions are repaired, provided the same existing session
passes these ownership and availability checks. A failed session creation with no
session stays Retry-only. Model-provider authentication failures remain ineligible
for Continue.
The server-side exception requires diagnostic `kind: "opencode_session"`,
`source: "opencode"`, and HTTP `statusCode` `401` or `403`; an explicit provider-auth
code still excludes Continue.
Billing, quota, invalid-request, and policy denials do not qualify for this
server-login exception. Model-provider prompt rejections retain provider
diagnostics and follow their existing recovery rules.

Aborts and timeouts retain their existing handling. Other failures while reading
an unsuccessful OpenCode HTTP response body keep the known status, any established
origin, and the original read cause when available. An unreadable `404` does not
prove an existing session is gone, so its ownership remains preserved for later
verification. An unidentified prompt rejection keeps neutral guidance and Retry.

The Retry endpoint accepts an empty body for ordinary recovery. For a live `BLOCKED_ERROR` whose failed AI step advertises `retry_with_note`, it also accepts:

```json
{
  "note": "Check the migration ordering before rerunning the focused tests."
}
```

`note` must contain at least one non-whitespace character and must not exceed 20,000 characters. For coding, LoopTroop first proves it can reset the same failed or paused bead, then appends a structured `userRetryNotes` entry containing the ISO timestamp, iteration, and the user's text unchanged. This keeps the existing fresh-bead recovery behavior.

For workspace setup and other supported AI steps, Retry stops the old session and starts a fresh attempt from saved inputs with the note unchanged. A tracked phase receives a fresh phase attempt, and the note remains visible in the affected work's history. It does not edit approved documents or become context for unrelated phases. Historical errors, unsupported non-AI operations, blank notes, and oversized notes are rejected. Omitting `note` uses ordinary Retry behavior.

Before restarting failed AI work, Retry first stops the old OpenCode sessions. Until OpenCode confirms that stop, it returns `409` with `Retry is not available until the previous OpenCode session stop is confirmed`, preventing a new attempt from reconnecting to a stuck conversation or overlapping old work.

The ticket's advertised `availableActions` are authoritative for recovery UI.
Setup approval does not imply runtime setup editing. Note-bearing Retry is
available only for supported failed AI work. Unknown workflow statuses advertise
no actions.

`POST /api/tickets/:id/edit-execution-setup-plan` is available only for the live `BLOCKED_ERROR` whose `previousStatus` is `PREPARING_EXECUTION_ENV`. The UI opens a confirmation dialog before calling it. Once confirmed, the route archives the failed runtime attempt, preserves it in phase history, and returns the ticket to `WAITING_EXECUTION_SETUP_APPROVAL` with the current plan available for editing or regeneration. Other phases and historical error occurrences return `409`.

Bead API/read-model payloads expose three independent append-only arrays: `failedIterationNotes`, `userRetryNotes`, and `finalizationFailureNotes`. Each entry contains `timestamp`, `iteration`, `content`, and optional `errorCode`. Runtime bead overlays also expose `targetFiles`, derived `externalTargetFiles`, `startedAt`, `updatedAt`, `completedAt`, and typed nullable `qaOrigin` on Manual-QA-created fix beads. `updatedAt` is the live countdown anchor. LoopTroop strips ANSI terminal sequences from machine-generated failed-iteration and finalization content; user retry content is preserved exactly.

Final-test file effects no longer expose include/discard recovery endpoints. The audit preserves explicit candidate intent and tracked or staged changes, keeps recognized untracked generated/cache/setup-local outputs on disk as local-only, and retries classification once for unknown untracked files. The same known generated exclusions apply at merge; arbitrary untracked-file exemptions are not supported. Unresolved tracked changes remain candidates for the later PR audit.

The cancel endpoint accepts an optional JSON request body to trigger cleanup or complete deletion at cancellation time.

```json
{
  "deleteContent": false,
  "deleteLog": false,
  "deleteTicket": false,
  "reason": "Requirements changed before implementation started."
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `deleteContent` | `boolean` | `false` | Permanently removes all AI-generated artifacts (interview Q&A, PRD drafts, beads plan) from the database and deletes the isolated git worktree and its branch |
| `deleteLog` | `boolean` | `false` | Permanently removes the execution log files (`.ticket/runtime/execution-log.jsonl`, `.ticket/runtime/execution-log.debug.jsonl`, and `.ticket/runtime/execution-log.ai.jsonl`) for this ticket. This is only effective when the worktree still exists; if `deleteContent` is also `true` the worktree removal already covers the logs |
| `deleteTicket` | `boolean` | `false` | Permanently deletes the ticket record from the database and removes all related files (equivalent to the DELETE ticket action once canceled) |
| `reason` | `string` | - | Optional. Why the ticket was cancelled, up to 20,000 characters. Stored on the ticket's own `cancel_reason` column, so it survives `deleteContent`. Nothing survives `deleteTicket` |

The body is validated strictly. A malformed or oversized field returns `400` and the ticket is left running. It previously fell back to defaults and cancelled anyway, which silently dropped the rejected field while still performing the destructive part of the request.

The cancel endpoint will return `409` while the ticket is
in `CLEANING_ENV` and after a verified merge has been recorded. In either case,
the ticket remains unchanged.

`POST /api/tickets/:id/council/members/stop` and `POST /api/tickets/:id/council/members/retry` act on one model while a council drafting or voting step runs. The interface asks for confirmation before it calls either one. Both take a JSON body that names the step and the model:

```json
{
  "phase": "COUNCIL_VOTING_PRD",
  "memberId": "anthropic/claude-sonnet-4"
}
```

`phase` is one of `COUNCIL_DELIBERATING`, `COUNCIL_VOTING_INTERVIEW`, `DRAFTING_PRD`, `COUNCIL_VOTING_PRD`, `DRAFTING_BEADS`, or `COUNCIL_VOTING_BEADS`. `memberId` is the model ID of a member of that step's council. Every stop and retry writes a line to the phase log.

Stop closes the model's OpenCode session, marks it `stopped`, discards whatever it had written, and lets the step continue with the other models. It returns `{ "success": true, "phase": "...", "memberId": "...", "outcome": "stopped" }`. `outcome` is usually `stopped`; when the model finished in the moment before the stop landed, it is that model's own outcome instead. A stopped model does not count toward Min Council Quorum, so a step that ends below quorum fails into `BLOCKED_ERROR` as usual. If the stopped model was the last one still working, the step ends right away.

Retry restarts one model with a full AI response timeout of its own. While the step is still running, it accepts a model that is still working, one that ended without a usable result, and one that finished, whose draft or vote is then discarded for good. An optional `part` is read only in `DRAFTING_PRD`: `full_answers` redoes Full Answers and the PRD draft, while `prd_draft`, the default, keeps Full Answers that passed validation and redoes only the PRD draft; without them, or after a stop, it redoes both parts. Naming a `part` for any other step returns `400`. Retry returns `{ "success": true, "phase": "...", "memberId": "..." }` once the old run has stopped and the new one has started.

The member Retry body also accepts an optional `note` for **Retry with extra note...**. It must contain at least one non-whitespace character and be at most 20,000 characters. The selected model starts in a fresh session with its saved inputs and the note unchanged; other models and their completed results are unaffected. The existing `part` boundaries still apply. The note is recorded in the selected member's retry log and captured prompt input and applies to that restart only. A later Retry without `note` does not inherit it. The Stop body does not accept a retry note.

If the model was waiting on an AI question nobody had answered (only Council Drafting Specs and Council Drafting Blueprint can ask), that question closes as soon as the stop or retry is accepted, even if OpenCode then cannot confirm the stop. Its skip receipt records `skippedBy: user` with the expiry reason `member_stopped` or `member_restarted`.

An invalid body returns `400`, and an unknown ticket returns `404`. A refused stop or retry returns `409` with `{ "error": "...", "code": "..." }`. The `error` text is written for people, so match on `code`:

| `code` | Meaning |
| --- | --- |
| `STEP_NOT_RUNNING` | No council step of that status is running for the ticket, for example because every model has already finished |
| `UNKNOWN_MEMBER` | The model is not on this step's council |
| `MEMBER_FINISHED` | Stop was sent for a model that already finished its turn |
| `MEMBER_BUSY` | A stop or retry for that model is already under way |

If OpenCode does not confirm that the model's session stopped, the route returns `500` with `code: "STOP_UNCONFIRMED"`, and `error` says why. The step then fails into `BLOCKED_ERROR` once the other models finish, because two copies of the model could otherwise end up running at once. Until then, another stop or retry of that model returns the same code. A model that times out follows the same rule, and so does a retry whose restart could not be recorded.

### Interview And Planning Editing

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets/:id/interview` | Returns interview payload with `winnerId`, `raw`, `document`, `session`, and `questions` |
| `PUT` | `/api/tickets/:id/interview` | Save raw interview YAML |
| `PUT` | `/api/tickets/:id/interview-answers` | Save structured interview answers during approval or planning restart |
| `POST` | `/api/tickets/:id/answer` | Deprecated, returns `410`; use `answer-batch` |
| `POST` | `/api/tickets/:id/answer-batch` | Submit interview answers |
| `POST` | `/api/tickets/:id/skip` | Skip remaining interview questions |
| `PATCH` | `/api/tickets/:id/edit-answer` | Edit a previously recorded answer while waiting for interview answers |

Interview responses include `contentSha256` for the reviewed raw interview bytes. PRD file responses from `/api/files/:ticketId/prd` include `contentSha256` for the returned file content.

Raw and structured interview/PRD saves must send the `contentSha256` value that
was loaded with the draft as `expectedContentSha256`. A missing baseline returns
HTTP `428`; a baseline that no longer matches returns the typed stale-approval
HTTP `409` with the expected and current hashes. The same precondition is
checked before either save mode writes. A post-approval edit holds the existing
ticket planning claim across the durable write, awaited restart, and downstream
invalidation. A competing live writer can therefore receive `409` before
restart work begins; these requests are protected, not all queued for success.
The claim is renewed only for its exact token after awaited stop work, so an
expired holder cannot apply side effects to a successor's edit.

`POST /api/tickets/:id/skip` accepts the same fields as `answer-batch` plus `bulkSkipReason`, so the client can persist already entered answers before skipping the remaining questions. Both routes are strict and validate the same things, but they are separate schemas: sharing one is how a field added for a single route gets silently ignored on the other.

Interview and PRD approval edits are planning-only. After approval, saving an interview edit is allowed while the ticket is still before `PRE_FLIGHT_CHECK`; if PRD or beads planning already exists, LoopTroop archives the current approved interview version and downstream PRD/beads phase attempts, cancels active downstream sessions as intentional cancellation, clears stale downstream artifacts and approval UI state, writes a `user_edit_receipt:interview` artifact, saves and approves the edited interview as the new active version, and starts `DRAFTING_PRD`. Saving a PRD edit follows the same contract for the current approved PRD version and downstream beads attempts, writes `user_edit_receipt:prd`, then starts `DRAFTING_BEADS`.

Archived versions are read-only approved planning generations backed by phase attempts. Once a ticket reaches `PRE_FLIGHT_CHECK` or any later execution-band status, interview and PRD edit saves return `409`. Intentional downstream session aborts during these planning restarts are cancellation, not blocked errors, and existing tickets/projects such as `PCKM-22` are not migrated or repaired.

Current batch-answer payload:

> [!NOTE]
> **Current behavior.** Batch identity, durable claim recovery, delayed
> timeout fencing, and same-tick answer/skip guarding in this section describe
> the current implementation.

```json
{
  "batchNumber": 2,
  "answers": {
    "q-auth-1": "Support both password login and SSO."
  },
  "selectedOptions": {
    "q-auth-2": ["option-password", "option-sso"]
  },
  "skipReasons": {
    "q-auth-3": "Already answered in the ticket description."
  }
}
```

`skipReasons` is keyed by question ID and is optional. Each entry must belong to a question the submission will actually skip; a reason attached to a question the user answered returns `400` naming the offending IDs, because it would otherwise record an explanation for a decision nobody made.

`POST /api/tickets/:id/skip` additionally accepts `bulkSkipReason`, a single reason applied only to questions that action skipped and left unexplained. It never overwrites a per-question reason and never reaches an answer submitted in an earlier batch.

`selectedOptions` is checked against the question it answers. An option ID the question does not offer, more than one option on a single-choice question, or any selection at all on a free-text question returns `400` listing what was wrong. Repeated IDs are collapsed rather than rejected.

A ticket processes one answer batch at a time. Both answer and skip submissions carry a positive `batchNumber` for the active batch. A missing or schema-invalid `batchNumber` returns `400`; a valid but stale batch number returns `409`, both before claim acquisition or mutation. Unknown question, option, or skip-reason IDs return `400`. A submission that arrives while one is still in flight returns `409` and changes nothing. The claim is recorded in the project database rather than daemon memory, so two daemons opened on one project cannot both accept the same submission. A foreign claim can be reclaimed after its ordinary lease expires, even when liveness cannot be checked. It can also be reclaimed when its recorded PID is proven gone. A live lease protects live, invalid, or otherwise unverified owners. A pending-stop marker is separate non-expiring safety ownership and cannot be bypassed by lease expiry. A timeout that cannot confirm its remote stop restores the durable current batch and keeps it retryable. The marker carries the exact claim token observed before the remote await, so a delayed callback cannot promote a newer generation. `POST /api/tickets/:id/skip` takes the same claim and returns the same `409`: skipping the remaining questions rewrites the interview session and moves the ticket on, so a batch still running underneath cannot overwrite that transition.

Possible `answer-batch` response shapes:

`202 { "accepted": true }` means the user answers were accepted and asynchronous AI processing is continuing in the background. A non-complete batch response keeps the ticket in `WAITING_INTERVIEW_ANSWERS` with another batch to answer. When `isComplete` is `true`, the backend dispatches interview completion and the workflow advances to coverage.

```json
{
  "accepted": true
}
```

```json
{
  "questions": [
    {
      "id": "q-auth-3",
      "question": "What session lifetime should SSO tokens use?",
      "type": "free_text"
    }
  ],
  "progress": {
    "current": 4,
    "total": 8
  },
  "isComplete": false,
  "isFinalFreeForm": false,
  "aiCommentary": "Need one more clarification about session lifetime.",
  "batchNumber": 2,
  "source": "coverage",
  "roundNumber": 1
}
```

Structured interview-answer approval payload:

```json
{
  "questions": [
    {
      "id": "q-auth-1",
      "answer": {
        "skipped": false,
        "selected_option_ids": [],
        "free_text": "Support password login and SSO."
      }
    }
  ]
}
```

Edit-answer payload:

> [!NOTE]
> **Current behavior.** Answer edits must also include the active positive
> `batchNumber`. A missing or invalid identity returns `400`; a stale batch or
> concurrent edit returns `409`. The answer is written only while its claim
> and saved session version still match.

```json
{
  "batchNumber": 2,
  "questionId": "q-auth-1",
  "answer": "Support password login and SSO."
}
```

### Execution Setup Plan Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets/:id/execution-setup-plan` | Read the current setup plan |
| `POST` | `/api/tickets/:id/edit-execution-setup-plan` | Return a blocked workspace runtime setup to setup-plan approval |
| `PUT` | `/api/tickets/:id/execution-setup-plan` | Save setup plan as raw content or structured plan |
| `POST` | `/api/tickets/:id/regenerate-execution-setup-plan` | Persist regeneration input and enter setup-plan drafting |

Execution setup plan read response:

```json
{
  "exists": true,
  "artifactId": 42,
  "updatedAt": "2026-04-23T09:00:00.000Z",
  "contentSha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "raw": "{\"schemaVersion\":1,\"ticketId\":\"AUTH-12\",\"artifact\":\"execution_setup_plan\",\"status\":\"draft\",\"summary\":\"Prepare the workspace before implementation.\"}",
  "plan": {
    "schemaVersion": 1,
    "ticketId": "AUTH-12",
    "artifact": "execution_setup_plan",
    "status": "draft",
    "summary": "Prepare the workspace before implementation.",
    "readiness": {
      "status": "ready",
      "actionsRequired": false,
      "evidence": ["Dependencies are already installed."],
      "gaps": []
    },
    "tempRoots": [".looptroop/worktrees/AUTH-12"],
    "workspaceInputs": [],
    "workspaceProbes": [
      {
        "id": "workspace-test",
        "command": "npm test -- --runInBand",
        "purpose": "Prove the repository test runner can load the project."
      }
    ],
    "gitHooks": {
      "policy": "validate_advisory",
      "detected": [
        {
          "name": "pre-commit",
          "path": ".husky/pre-commit",
          "source": "core.hooksPath",
          "executable": true,
          "managerHint": "husky"
        }
      ],
      "validationCommands": []
    },
    "steps": [
      {
        "id": "setup-1",
        "title": "Install dependencies",
        "purpose": "Ensure commands run with the expected packages.",
        "commands": ["npm install"],
        "required": true,
        "rationale": "The project uses npm scripts for verification.",
        "cautions": ["Do not update unrelated dependencies."]
      }
    ],
    "projectCommands": {
      "prepare": ["npm install"],
      "testFull": ["npm test"],
      "lintFull": ["npm run lint"],
      "typecheckFull": ["npm run typecheck"]
    },
    "qualityGatePolicy": {
      "tests": "Run targeted tests first, then the full suite before handoff.",
      "lint": "Run the project linter after code changes.",
      "typecheck": "Run TypeScript typecheck after code changes.",
      "fullProjectFallback": "If targeted checks are inconclusive, run all required project checks."
    },
    "cautions": ["Keep generated artifacts out of source control."]
  }
}
```

Execution setup plan reads may select archived versions with `phaseAttempt`. Drafting attempts preserve the generated candidate, generation report, and diagnostics; approval attempts hold the separately published, potentially user-edited copy used by runtime setup. Archived reads stay available, but explicit writes to non-current phase attempts return `409` because archived versions are read-only. Invalid `phaseAttempt` values return `400`. Successful manual saves write `user_edit_receipt:execution_setup_plan`.

Successful `PUT /execution-setup-plan` responses return the saved `raw`, normalized `plan`, `contentSha256`, and current route state (`status`, `state`, `ticket`) so the client does not need an immediate follow-up fetch.

Approval-time and runtime evidence refreshes also compare
the loaded plan's hash before writing. A concurrent user edit is preserved;
the approval request returns `409` and requires the current plan to be reloaded.

> [!NOTE]
> **Current behavior.** Raw and structured setup-plan saves include
> `expectedContentSha256` from the plan the draft was built on. Replacing an
> existing plan without that hash returns `428`; a stale hash returns `409`.
> The route serializes edits and, when runtime setup must stop, checks the hash
> again after the confirmed stop and before archiving attempts or saving.

`workspaceInputs`, `workspaceProbes`, and `gitHooks.validationCommands` are ordered editable lists. Each workspace input contains `path`, `kind`, `sourceStatus`, and `reason`; the server checks it against the original checkout before accepting the plan. `gitHooks.detected` is refreshed from repository/Git evidence and cannot be changed through the plan editor. `gitHooks.policy` is also backend-authoritative: both raw and structured saves replace an attempted policy edit with the ticket's locked project value. An empty validation-command list is valid; no waiver field or secondary confirmation is required.

`PUT /execution-setup-plan` and `POST /regenerate-execution-setup-plan` are normally accepted only while the ticket is in `WAITING_EXECUTION_SETUP_APPROVAL`. A manual save stays at approval. Regeneration parses the request before entering the ticket lock, then re-reads the current ticket and status under that lock. It durably preserves the commentary plus the supplied structured or raw baseline, archives the current drafting/approval attempts, creates fresh attempts, and immediately returns `GENERATING_EXECUTION_SETUP_PLAN`; a stale or competing request is rejected rather than silently losing content. The runner later publishes the new plan/report into approval through normal artifact, log, and SSE updates. The request reference survives backend restart and blocked-error retry so one requested version is neither lost nor duplicated.

Both routes are also accepted from `PREPARING_EXECUTION_ENV` as a runtime rewind. LoopTroop stops active runtime setup, archives the relevant setup-plan/runtime attempts, clears stale setup profile/runtime outputs, and preserves `.ticket/runtime/execution-setup/tool-cache`. Manual editing uses the `execution_setup_runtime_rewind` archival reason and returns directly to `WAITING_EXECUTION_SETUP_APPROVAL` with the supplied plan. Regeneration uses `execution_setup_runtime_regenerate`, enters `GENERATING_EXECUTION_SETUP_PLAN`, and returns to approval only after the fresh version is produced. These routes still reject from `CODING` and later statuses. Host or Git-hook evidence refresh during approval remains in `WAITING_EXECUTION_SETUP_APPROVAL` because it updates the existing plan without model generation.

Regeneration payload:

```json
{
  "commentary": "Tighten the temp-root cleanup steps and add the full lint command.",
  "plan": {
    "schemaVersion": 1,
    "ticketId": "AUTH-12",
    "artifact": "execution_setup_plan",
    "status": "draft",
    "summary": "Prepare the workspace before implementation.",
    "readiness": {
      "status": "ready",
      "actionsRequired": false,
      "evidence": [],
      "gaps": []
    },
    "tempRoots": [],
    "workspaceInputs": [],
    "steps": [],
    "projectCommands": {
      "prepare": [],
      "testFull": ["npm test"],
      "lintFull": ["npm run lint"],
      "typecheckFull": ["npm run typecheck"]
    },
    "qualityGatePolicy": {
      "tests": "Run full tests before handoff.",
      "lint": "Run lint before handoff.",
      "typecheck": "Run typecheck before handoff.",
      "fullProjectFallback": "Run all required project checks when unsure."
    },
    "cautions": []
  }
}
```

### OpenCode Question Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/opencode/questions` | Aggregate pending OpenCode question requests across active tickets |
| `GET` | `/api/tickets/:id/opencode/questions` | List pending OpenCode question requests |
| `POST` | `/api/tickets/:id/opencode/questions/:requestId/reply` | Submit question answers |
| `POST` | `/api/tickets/:id/opencode/questions/:requestId/reject` | Skip a question request, with an optional reason |
| `POST` | `/api/tickets/:id/opencode/question-timer/stop` | Stop the countdown for a ticket because a person is dealing with it |

`GET /api/tickets/:id/opencode/questions` returns `{ "questions": [...], "timer": ... }`. The aggregate route returns `{ "questions": [...], "timers": {...} }`, keyed by ticket ID, and may also include `{ "errors": [...] }` when some tickets fail question discovery. Each question entry carries a `timerKey` naming the countdown it belongs to; several entries can share one.

Both list routes reconcile against OpenCode before answering. A poll that succeeds prunes anything OpenCode no longer lists and arms a countdown for anything OpenCode has that LoopTroop is not yet tracking. A poll that fails prunes nothing, because an unreachable server is not evidence that a question went away.

In OpenCode question forms, a field's description is the prompt text and its title
is the short header. Missing descriptions fall back to the title or field key;
missing titles use the form title. A string field without `options` accepts
text when `custom` is omitted or false. If `options` is present, free-text
answers require `custom: true`. Single-select answers contain one value, and
multiselect answers contain an array of values.

> [!NOTE]
> **Current behavior.** After the browser receives a resolution for a
> question, it keeps that `(sessionId, requestId)` identity closed until a
> successful snapshot omits it. A stale successful response containing the same
> identity cannot reopen the question; a later request with a new identity can
> still appear.

Timer shape, which appears as `timer` on the per-ticket route, as a value in `timers` on the aggregate route, and inside the `needs_input` SSE payload:

```json
{
  "timerKey": "CODING:1",
  "windowMs": 300000,
  "armedAt": "2026-08-28T09:14:02.113Z",
  "deadlineAt": "2026-08-28T09:19:02.113Z",
  "stoppedAt": null,
  "stoppedBy": null,
  "resetCount": 0,
  "revision": 1,
  "serverNow": "2026-08-28T09:14:31.007Z"
}
```

There is one countdown per `<phase>:<attempt>`, shared by every model asking inside that step, not one per question and not one per request. `resetCount` records how many times a new model arriving pushed a running clock back to full; a stopped clock is never restarted. `revision` increases on every transition, so a late SSE frame cannot undo a newer one. `serverNow` is the server's clock at the moment the state was built, and is what lets a client correct for skew without owning the deadline. A non-null `stoppedAt` means the countdown will never expire.

Reply payload:

```json
{
  "answers": [
    ["yes"],
    ["postgres", "redis"]
  ]
}
```

The outer `answers` array must stay in the same order as the returned `questions` array for that request. Each inner array carries the answer values for one question, which lets multi-select prompts submit more than one string.

Reject payload, where `reason` is optional and capped at 20,000 characters:

```json
{ "reason": "Answered in the ticket description already." }
```

There is deliberately no `skippedBy` field. A client claiming `timeout` would forge a machine decision into the audit trail, so this route always records `user`. A question the wait ran out on is refused by the server under `timeout`, and one refused because a restart could not re-attach its session is refused under `system`. A question refused because you stopped or retried the council model that asked it is recorded under `user`.

`POST /api/tickets/:id/opencode/question-timer/stop` takes an empty object and returns `{ "success": true, "timers": [...], "timer": ... }`. Every way of engaging goes through it: switching model tabs, moving between questions, focusing an answer field, and pressing **Stop timer**. It is idempotent, and a second call returns the same state rather than an error. There is no matching resume; the ways out of a stopped countdown are answering and skipping.

Reply, reject, and expiry all race for the same request. Whichever arrives first claims it; a loser gets `409` with `That question was already resolved` while the claim is still in flight, and `404` once the request has been cleared. Neither sends a second verdict for a question that already has one. A reply or reject that fails to reach OpenCode hands its claim back, so the request stays answerable. One whose question was closed while OpenCode took it, because its session ended or its council model was stopped, returns `409` with `That question was closed before your answer was recorded` (or `skip`); the record that close wrote is the only one kept.

See [Configuration → AI Questions](configuration.md#ai-questions) for the settings that decide whether a model may ask and how long it waits.

### Artifact And History Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets/:id/artifacts` | List ticket artifacts, optionally filtered |
| `GET` | `/api/tickets/:id/artifacts/manifest` | List lightweight artifact metadata and previews without artifact bodies |
| `GET` | `/api/tickets/:id/artifacts/:artifactId/content` | Read one ticket-isolated artifact body; supports SHA-256 ETags and `304 Not Modified` |
| `POST` | `/api/tickets/:id/artifacts/content/batch` | Read up to 20 artifact bodies, capped at approximately 2 MB of content per response |
| `GET` | `/api/tickets/:id/phases/:phase/attempts` | List phase attempt history |
| `GET` | `/api/tickets/:id/logs` | Read a projected log page; defaults to the newest 20 rows and accepts an older-page cursor |
| `GET` | `/api/tickets/:id/logs/export` | Export the complete matching log history as plain text for Copy all |
| `GET` | `/api/tickets/:id/ai-details` | Aggregate completed AI-turn cost, tokens, and timing for a phase attempt or the ticket lifecycle |
| `GET` | `/api/tickets/:id/skips` | Every skip recorded for the ticket, with counts |

`GET /api/tickets/:id/artifacts` accepts optional `phase` and `phaseAttempt` query filters. When `phaseAttempt` is omitted, the backend resolves the current active attempt for that phase; supplying `phaseAttempt=1` is how clients intentionally read archived planning generations after an edit/retry/regenerate flow.

Both list routes also accept a repeatable `type` filter that returns only artifacts whose type matches one of the given values exactly, for example `?type=prd_votes&type=prd_drafts`. It combines with `phase` and `phaseAttempt`. Repeated values count once; more than 50 distinct values, a blank value, or a value longer than 200 characters gets `400`. Both routes return artifacts oldest first. Screens use it to load only the artifacts they show instead of every artifact the ticket has produced.

The manifest route accepts the same filters and returns `{ "artifacts": [...] }`. Every entry includes its identity, phase and attempt, type, timestamps, `contentByteCount`, lowercase `contentSha256`, availability, and a compact scalar preview. It never includes the raw artifact body. Fetch bodies from the content routes after selecting the artifact; batch requests use `{ "artifactIds": [1, 2] }` and return unavailable or byte-budget-deferred IDs in `omittedIds`.

The projected log route accepts `scope=phase|lifecycle`, `view=overview|system|command|ai|error|debug|activity`, optional `phase`, `phaseAttempt`, and `modelId`, `limit=1..500`, and an opaque `before` cursor. When `limit` is omitted, it defaults to 20 so ticket and status views can paint the latest activity quickly; the frontend then requests older cursor pages in batches of up to 250 as the user scrolls upward. Overview excludes command-classified rows before applying the page limit because commands have their own view and are not rendered in ALL. The newest-page response returns chronological `entries`, `olderCursor`, `hasOlder`, cursor-independent `totalEntries`, and `totalTextLines` for the complete matching filter; older cursor pages omit the unchanged totals to avoid repeating the aggregate work. Empty content contributes zero text lines; non-empty content contributes one plus its newline count. These totals are aggregated in SQLite and do not load historical entry bodies into the application or browser. The AI channel includes model-scoped error rows so provider recovery information is also visible beside that model; the same durable event remains available from the ERROR view. Projection catch-up reads unindexed JSONL suffixes cooperatively and deduplicates concurrent catch-up requests; it does not change the live SSE or durable log-writing paths.

The `activity` view supplies the warning strip with prompts, application milestones, session states, errors, and model activity from the selected phase attempt. It merges normal rows, AI detail rows, and direct debug errors, deduplicating channel mirrors without reading native OpenCode logs. Failed command summaries are excluded even when classified as errors. Lifecycle rows remain complete; model details retain only the first and last row in each session prompt turn, including continuations. Rows without session identity remain uncollapsed. Prompt and model-activity bodies are limited to 256 characters in this response; ordinary log views retain their full content. Session, model, bead, timeout, and attempt metadata remain intact. Activity pages use chronological cursors across channels, with append ordinal and identity preserving order for equal timestamps within a channel. Activity exports contain the same selected rows with their full, untruncated bodies. The query uses an index for ticket, phase, and phase attempt before reducing model details. The frontend loads the complete current-attempt evidence, 500 rows per request, before displaying a warning; it does not infer a state from a partial page.


Both log routes accept optional `errorOccurrenceId`, a positive integer identifying
an error belonging to the requested ticket. The server selects that occurrence's
failed phase and the time window from its latest phase entry through its failure
timestamp. This overrides phase, attempt, model, and bead filters so later retries
cannot appear as evidence for the selected error. An invalid id returns `400`;
an occurrence outside the ticket returns `404`. The page's `boundary` includes
`errorOccurrenceId`, `startedAt`, and `endedAt` when this filter is used.

Both routes also accept `startedAt` and `endedAt` ISO timestamps with a UTC marker
or explicit offset. The server normalizes them to UTC and applies the window
before pagination. Invalid timestamps or a start after the end return `400`.
This lets errors without a saved occurrence request the records preceding the
failure, rather than filter a page of newer records in the browser. A saved
`errorOccurrenceId` takes precedence over supplied bounds. Cursors belong to the
complete request scope, including its time window; reusing one with a different
scope returns `409` with `code: "LOG_CURSOR_EXPIRED"`.

Native session ownership is discovered before applying the record time window,
within the requested ticket, phase, attempt, and bead scope. An ownership record
before the window can therefore identify a matching native error inside it.
Foreign sessions and records outside the window remain excluded from the evidence.

Technical details requests the last five Debug-view records from this window,
shows them newest first, and starts each record collapsed.
Each record retains its complete structured data after credential redaction;
separate persisted error records remain distinct even when their display
identifiers match. Native cookie secrets are redacted while preserving
unambiguous neighboring log fields and valid structured formatting.
Occurrence- or time-window-filtered entries are sanitized before the response
leaves the backend. Their export sanitizes each evidence entry separately.
Cursor and boundary metadata are preserved. Ordinary log pages and exports keep
their existing content; the added native OpenCode `rawLine` field is sanitized in
the common reader for every consumer. Existing source log files are not rewritten.
New debug events from every workflow phase redact recognized credentials before
formatting, shortening, live broadcasts, and durable writes. History and exports
receive those already-redacted records. Model, session, process, timing, and numeric
token-count metadata remain. Existing persistence and mirroring choices are preserved.
This includes debug-classified diagnostic rows emitted through the phase logger;
ordinary AI, normal, and command transcripts keep their existing logging behavior.
Exceptionally deep nested diagnostic data has an explicit omission marker.

Ticket error-occurrence diagnostics also expose available `errorName`, sanitized
`stackTrace` bounded to 12,000 characters, and `failedChecks` entries containing
`name`, `category`, and `message`. These compact summaries use the existing
diagnostic JSON payload. Detailed check evidence remains in sanitized debug
records and the pre-flight report instead of being copied into every ticket
response.

> [!NOTE]
> **Current behavior.** Complete `DEBUG` history and export use the full
> available native OpenCode history, including older files beyond the bounded
> diagnostic defaults. Initial pages remain bounded; Go to top, bead navigation,
> and complete exports perform action-triggered full drains. A native cursor
> that falls outside the four retained snapshots returns HTTP `409` with
> `code: "LOG_CURSOR_EXPIRED"`; it is never returned as a silently partial
> page. Complete metadata, read, and index failures surface to the caller.

Native history keeps stable file/line identities through JSON serialization and
uses incremental index ranges for appends. A cold or previously unseen session
still scans the needed file prefix, and upstream-deleted files cannot be
recovered. Returned native rows are bounded by the page `LIMIT`, while lineage
visibility checks grow with ancestry depth; the route does not promise constant
total query work or a bounded archive.

File growth is treated as an append only after verifying
the previously indexed prefix. A larger rewrite creates a fresh generation;
retained cursors keep their earlier rows. This verification reads the indexed
prefix, so its cost grows with that prefix even though returned pages remain
bounded. Unchanged files reuse their existing index.

The newest-page response includes `modelIds`: sorted distinct model IDs across the requested ticket, phase, attempt, and bead scope, independent of `view`, `modelId`, and the page limit. Older pages omit this metadata with the totals. AI history includes attributed system milestones and matches source-only model identity when no explicit model ID exists. Missing audience and kind fields are inferred before indexing with the same rules used by raw log reads, so plain model output remains in ALL counts, pages, and exports. Sparse OpenCode session rows retain their session kind for activity detection. Explicit source, audience, and kind fields take precedence. AI history also recovers entries saved only in the AI file when the normal-file append was interrupted, deduplicating mirrored copies before pagination, counts, and exports. Repeated anonymous appends remain distinct; canonical updates use the latest surviving revision. AI and activity history sort by timestamp with a stable logical-entry tie-breaker; other views retain file order. Cursors remain opaque and must be reused with the same scope and filter.

`GET /api/tickets/:id/ai-details` accepts `scope=phase|lifecycle` and an optional `modelId`. Phase scope requires `phase`; `phaseAttempt` selects an archived attempt or defaults to the active attempt using the same resolver as phase logs. Lifecycle scope ignores phase boundaries. The response contains completed turn/session counts, nullable cost and token aggregates, nullable total/average/longest duration, per-metric reporting coverage, and `updatedAt`. A nullable aggregate means OpenCode did not report that metric; it is not equivalent to zero.

`GET /api/tickets/:id/skips` returns the append-only skip trail for a ticket, oldest first, with optional `phase` and comma-separated `surfaces` filters. An unknown surface returns `400`. It is deliberately not filtered by phase attempt: the artifact routes hide archived attempts, which is right for what a phase is working from and wrong for an audit trail, because a receipt from a retried attempt is still a decision somebody made. Each event carries its receipt and action IDs, surface, item, phase and attempt, timestamp, reason, and whether a later action on the same item superseded it. `counts` reports actions and items separately, so a forty-question Interview Skip All is one action and forty items rather than forty-one skips.

The AI question panel's **Skip all** sends a separate reject call for each OpenCode request. Each successful rejection has its own action ID, summary row, and question rows, written together in one transaction. The counts therefore include one action per rejected request and one item per question in those requests. Rejections can fail independently; completed requests keep their receipts while failed requests remain pending for retry.

Every event also carries `skippedBy`, one of `user`, `timeout`, or `system`. Receipts written before this field existed report `user`, which is what they meant: a person was the only actor there was. Events on the `opencode_question` surface additionally carry `questionContext` with the request and session IDs, the asking model, the question count, the configured `window_ms`, `armed_at` and `deadline_at`, `reset_count`, `stopped_at` / `stopped_by`, `elapsed_wall_ms` and `elapsed_active_ms`, the `sibling_request_ids` the same refusal covered, an `expiry_reason`, and a `quorum_impact` line when the refusal cost a council round its quorum. `elapsed_active_ms` is wall time minus what the wait credited back, so a question that ran its full window reports zero: the wait cost the step nothing.

```json
{
  "ticketId": "1:LOOP-42",
  "events": [
    {
      "receiptId": "skip-4f2a91c0d3b57e68",
      "actionId": "interview_all-9c1d0f2b7a4e6851",
      "parentActionId": null,
      "surface": "interview_all",
      "itemId": "Q07",
      "itemType": "interview_question",
      "isActionSummary": false,
      "phase": "WAITING_INTERVIEW_ANSWERS",
      "phaseAttempt": 1,
      "skippedAt": "2026-08-27T10:14:02.113Z",
      "reason": "Already answered in the ticket description.",
      "supersedes": null,
      "superseded": false
    }
  ],
  "counts": {
    "actions": 1,
    "items": 2,
    "itemsWithReason": 1,
    "itemsWithoutReason": 1
  }
}
```

```json
{
  "scope": "phase",
  "phase": "CODING",
  "phaseAttempt": 1,
  "modelId": "openai/gpt-5.4",
  "summary": {
    "turns": 3,
    "sessions": 1,
    "costUsd": 0.089462,
    "tokens": {
      "total": 45479,
      "input": 43117,
      "output": 409,
      "reasoning": 33,
      "cacheRead": 1920,
      "cacheWrite": 0
    },
    "timingMs": {
      "total": 8421,
      "average": 2807,
      "longest": 4210
    },
    "coverage": {
      "costTurns": 3,
      "tokenTurns": 3,
      "timingTurns": 3
    }
  },
  "updatedAt": "2026-07-23T12:00:00.000Z"
}
```

Example artifact list item:

```json
{
  "id": 84,
  "ticketId": "1:AUTH-12",
  "phase": "WAITING_PRD_APPROVAL",
  "phaseAttempt": 1,
  "artifactType": "approval_receipt",
  "filePath": null,
  "content": "{\"content_sha256\":\"...\"}",
  "createdAt": "2026-04-23T09:00:00.000Z",
  "updatedAt": "2026-04-23T09:00:00.000Z"
}
```

Example phase-attempt list item:

```json
{
  "ticketId": "1:AUTH-12",
  "phase": "WAITING_PRD_APPROVAL",
  "attemptNumber": 2,
  "state": "active",
  "archivedReason": null,
  "createdAt": "2026-04-23T09:00:00.000Z",
  "archivedAt": null
}
```

Ticket list and detail responses include a cleanup summary derived from the latest `cleanup_report` artifact:

```json
{
  "cleanup": {
    "status": "warning",
    "errorCount": 2,
    "latestReportArtifactId": 123
  }
}
```

`cleanup.status` is `clean`, `warning`, or `null`. Cleanup warnings do not change the ticket's terminal `COMPLETED` status.

## File Routes

These routes are intentionally narrow.

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/files/:ticketId/logs` | Read folded normal execution logs from `.ticket/runtime/execution-log.jsonl` |
| `GET` | `/api/files/:ticketId/logs?channel=debug` | Read folded debug/forensic execution logs from `.ticket/runtime/execution-log.debug.jsonl`; the same `status`, `phase`, and `phaseAttempt` filters apply |
| `GET` | `/api/files/:ticketId/logs?channel=ai` | Read folded AI detail logs from `.ticket/runtime/execution-log.ai.jsonl`; loaded by AI/model log views |
| `GET` | `/api/files/:ticketId/logs?channel=all` | Merge all three LoopTroop log files plus OpenCode native server log lines filtered by the ticket's session IDs; used by the DEBUG tab to show every log line |
| `GET` | `/api/files/:ticketId/:file` | Only `interview` or `prd`; returns `{ content, exists }` and adds `contentSha256` when the file exists |
| `PUT` | `/api/files/:ticketId/:file` | Only `interview` or `prd`; delegates to the dedicated interview/PRD save handlers rather than exposing a generic file write route |
| `POST` | `/api/files/open-path` | Reveal a file or folder in the user's native file explorer; file paths open their containing folder |

Log routes accept optional `status`, `phase`, and `phaseAttempt` filters. The same filters apply to the default normal log channel, `channel=debug`, and `channel=ai`. The `channel=all` endpoint merges and deduplicates entries from all channels server-side, then sorts by timestamp. OpenCode native server rows are included only for the ticket's known session IDs, and once included they go through the same normalization and `status`/`phase`/`phaseAttempt` filters as the file-backed rows. Matching completed log entries are returned from the durable log files without an entry-count cap; streaming partial upserts are folded so the UI receives the latest completed or current streaming row for each stable entry. Live `log` and `state_change` SSE payloads carry the resolved `phaseAttempt` used for the durable JSONL row so active multi-attempt phase views can keep streaming while filtering to the selected attempt.

When `GET /api/files/:ticketId/:file` cannot find the requested artifact file, it returns:

```json
{
  "content": "",
  "exists": false
}
```

`POST /api/files/open-path` expects:

```json
{
  "path": "/absolute/path/to/file-or-folder"
}
```

Path validation is strict. The supplied path must be absolute, must already exist, and after canonical real-path resolution must remain inside either an attached project root or the LoopTroop application configuration directory. Authorization is containment-based, not string-prefix-based, so symlink aliases and alternate spellings are resolved before the route decides whether the path is allowed.

LoopTroop resolves file targets to their containing directory before launch. It then re-checks the resolved target and refuses it with HTTP `400` if it disappeared, became a symlink, escaped containment, or otherwise changed between validation and launch. Invalid request bodies and refused paths therefore return `400` JSON errors rather than partial success. Unexpected opener failures return `500` with `{ "error": "Failed to open path", "details": "..." }`.

Before launch, LoopTroop resolves the platform opener through its trusted executable resolver rather than blindly running the first checkout-controlled `PATH` hit. On WSL it uses trusted `wslpath` plus `powershell.exe` with `explorer.exe` fallback; on Windows it uses `explorer.exe`; on macOS `open`; on Linux `xdg-open`.

There is no generic filesystem browser or arbitrary file read route under `/api/files`.

## Bead Routes

| Method | Route | Notes |
| --- | --- | --- |
| `GET` | `/api/tickets/:id/beads` | Read bead plan; accepts optional safe relative `?flow=` |
| `GET` | `/api/tickets/:id/beads/raw` | Read the exact stored JSONL plus parsed items and line diagnostics; accepts optional safe relative `?flow=` |
| `PUT` | `/api/tickets/:id/beads` | Replace bead plan only while the ticket is in `WAITING_BEADS_APPROVAL`; accepts optional safe relative `?flow=` |
| `GET` | `/api/tickets/:id/beads/:beadId/diff` | Read diff artifact for a bead |

The `flow` value must be a safe relative branch/flow name. Absolute paths, backslashes, `.` segments, and `..` traversal segments are rejected. When `flow` is omitted, the route falls back to the ticket's base branch.

The read routes and successful PUT responses add `externalTargetFiles` to a parsed bead when any target is external or cannot be resolved safely. This read-only metadata combines conservative written-path checks with server resolution of existing targets or their nearest existing parent, including symbolic links. A missing worktree falls back to written-path checks. The metadata does not alter stored JSONL or its hash, and structured approval saves remove the derived field. PUT requires an explicit `targetFiles` array, accepts `[]`, and rejects blank paths and control characters before saving.

Both read routes expose the canonical on-disk plan hash through `X-Content-Sha256`, even when the tracker is empty or damaged. `GET /api/tickets/:id/beads` returns every row that parsed successfully, not an all-or-nothing failure, and can therefore succeed even when other JSONL lines are malformed or cannot be represented as editable bead objects. The route reports those file-line diagnostics through:

- `X-Malformed-Line-Count` / `X-Malformed-Lines` for lines that did not parse as JSON
- `X-Unrepresentable-Line-Count` / `X-Unrepresentable-Lines` for lines that parsed as JSON but are not representable bead rows

The `...-Count` headers are exact. The `...-Lines` headers list file line numbers, counting blank lines, and are capped to the first 50 numbers so a badly damaged tracker does not overflow response headers.

`GET /api/tickets/:id/beads/raw` returns the repair-oriented payload below. `content` is the exact stored JSONL bytes, while `items` contains only the rows that parsed:

```json
{
  "content": "{\"id\":\"B-1\"}\n{\"id\": \"B-2\", \n",
  "items": [{ "id": "B-1" }],
  "malformedLines": [2],
  "unrepresentableLines": []
}
```

The JSONL editor may send `X-Source-Lines` with one comma-separated file line for
each edited row. The server requires exactly one strictly increasing positive
safe integer per row, then keeps the mapping as diagnostic metadata only. It
does not use that header to invent or rewrite source text. Unknown top-level and
dependency keys survive canonicalization and save.

Each bead's `testCommands` field is a `CommandSpec[]`. A process command carries
an explicit `mode`, `program`, and `args`; a shell command carries an explicit
`mode`, `shell`, and `script`, with optional repository-relative `cwd`, `env`,
and timeout fields. A bare command string is not inferred into a shell command.

`PUT /api/tickets/:id/beads` rewrites the tracker atomically only while the ticket is in `WAITING_BEADS_APPROVAL`. On the first write to a missing tracker no concurrency hash is required. When a tracker already exists, the request must include `X-Content-Sha256` from the read it was built on; missing it returns `428`, and a stale hash returns `409` with both the expected and current hashes. Manual saves write `user_edit_receipt:beads`, record `X-Edit-Surface` as `jsonl` only when the client sent exactly that value, and otherwise record the `structured` surface. The input alias `dependencies.blockedBy` is normalized to canonical `dependencies.blocked_by`; the server derives `blocks` from those authoritative edges and rejects dangling references or cycles before writing. `GET /api/tickets/:id/beads/:beadId/diff` returns `{ "diff": "", "captured": false }` when no diff artifact exists yet.

> [!NOTE]
> **Current behavior.** Repairing a stored plan with malformed or
> unrepresentable rows requires `X-Edit-Surface: jsonl`, as well as the existing
> plan's `X-Content-Sha256`. Omitting the surface header or supplying another
> value returns `422` without writing the file. The surface header remains
> optional for a clean plan. Malformed JSON or an empty PUT body returns `400`.

The damaged-plan `422` response is:

```json
{
  "error": "Damaged bead plan must be repaired in JSONL mode",
  "details": "The structured editor cannot preserve every stored row.",
  "malformedLines": [2],
  "unrepresentableLines": []
}
```

Read-only ticket projections retain valid bead rows when the JSONL file is
damaged and expose the affected lines through `runtime.beadsDiagnostics`. The
board and workspace display a repair warning and suppress completion summaries
while those diagnostics are present.

## SSE Events

The stream endpoint emits two categories of events:

**Stream control events:** sent directly by the stream handler, not through the broadcaster:

| Event type | When emitted | Key payload fields |
| --- | --- | --- |
| `connected` | The SSE connection is established | `ticketId`, `clientId`, `timestamp` |
| `heartbeat` | Every 30 seconds while the connection stays open | `timestamp` |
| `replay_gap` | The requested replay cursor cannot be used | `ticketId`, `reason` (`invalid_cursor` or `cursor_unavailable`); sent with an empty SSE `id:` to reset cursor state |

**Typed ticket events:** broadcast through `server/sse/broadcaster.ts` and defined in `server/sse/eventTypes.ts`:

| Event type | When emitted | Key payload fields |
| --- | --- | --- |
| `state_change` | Ticket transitions between workflow phases | `ticketId`, `from`, `to`, `phaseAttempt`, `previousStatus` |
| `log` | A new execution log entry is written | flat `LogEvent` fields: `ticketId`, `type`, `content`, `kind`, `op`, `phase`, `entryId`, … (no `logEntry` wrapper) |
| `bead_complete` | A single bead finishes execution | `ticketId`, `beadId`, `title`, `completed`, `total` |
| `needs_input` | A pending question or interview batch needs the user | `ticketId`, `type`, plus a shape that varies by source (interview batch: `batch`; OpenCode question: `requestId`, `questions`, `answers`, `tool`, …) |
| `artifact_change` | A phase artifact is created or updated | `ticketId`, `phase`, `artifactType`, `artifact` |
| `ai_metrics` | Completed assistant-turn metrics were recorded | `ticketId`, `phase`, `phaseAttempt`, `modelId`, `updatedAt` |

Phase debug log events redact recognized credentials before formatting,
shortening, broadcasting, or saving, including coding, council, and readiness
events. Their model, session, process, timing, and numeric token-count metadata
remain available; event names, payload keys, and existing persistence and
mirroring choices are unchanged. Readiness probe event copies are also sanitized
before other log views are derived from them.

`needs_input` carries three OpenCode question shapes, told apart by `type`:

| `type` | When | Added fields |
| --- | --- | --- |
| `opencode_question` | A model asked | `action: "asked"`, `sessionId`, `requestId`, `questions`, `questionCount`, `phase`, `modelId`, `tool` |
| `opencode_question_updated` | The countdown was armed, reset, or stopped | `timer`, `requests`, `phase`, `phaseAttempt` |
| `opencode_question_resolved` | A request was answered or refused | `action: "replied"` or `"rejected"`, `requestId`, `sessionId`, and on a refusal `resolution` (`user_skipped`, `window_elapsed`, `ticket_canceled`, `session_lost`, `daemon_restart`) plus `rejectFailed` when OpenCode could not be told |

`timer` uses the shape shown under [OpenCode Question Routes](#opencode-question-routes). `requests` lists every request still outstanding on that countdown, each with its `sessionId`, `requestId`, `memberId`, `questions`, `questionCount`, and `timerKey`. Both are additive; the fields the browser already read are unchanged.

The compatibility event-name contract still includes `progress` and `app_error`, and frontend hooks understand them, but this page documents only the events the current backend emits.

SSE replay is an optimization, not the only recovery path. After a reconnect with a remembered event id, the frontend also invalidates the ticket, list, artifacts, interview, setup-plan, bead, and server-log queries so missed events outside the replay buffer are reconciled from durable storage.

Example `state_change` event payload:

```json
{
  "ticketId": "1:AUTH-12",
  "from": "DRAFTING_PRD",
  "to": "WAITING_PRD_APPROVAL",
  "phaseAttempt": 1,
  "previousStatus": "VERIFYING_PRD_COVERAGE",
  "timestamp": "2026-04-23T09:00:00.000Z"
}
```

Example `bead_complete` event payload:

```json
{
  "ticketId": "1:AUTH-12",
  "beadId": "session-store-foundation",
  "title": "Session store foundation",
  "completed": 3,
  "total": 8
}
```

Example `log` event payload (flat `LogEvent`, no wrapper):

```json
{
  "ticketId": "1:AUTH-12",
  "type": "session",
  "kind": "session",
  "op": "append",
  "phase": "CODING",
  "entryId": "log-1742839200-001",
  "content": "Bead session-store-foundation started (iteration 1)"
}
```

Example `artifact_change` event payload:

```json
{
  "ticketId": "1:AUTH-12",
  "phase": "CODING",
  "artifactType": "bead_diff:api-refresh-endpoint",
  "artifact": {
    "id": 84,
    "ticketId": "1:AUTH-12",
    "phase": "CODING",
    "phaseAttempt": 1,
    "artifactType": "bead_diff:api-refresh-endpoint",
    "filePath": null,
    "content": "diff --git a/server/routes/auth.ts b/server/routes/auth.ts\n...",
    "createdAt": "2026-04-23T09:00:00.000Z",
    "updatedAt": "2026-04-23T09:00:00.000Z"
  },
  "timestamp": "2026-04-23T09:00:00.000Z"
}
```

## Related Docs

- [Frontend](frontend.md)
- [OpenCode Integration](opencode-integration.md)
- [Ticket Flow & State Machine](ticket-flow.md)
- [System Architecture](system-architecture.md)
