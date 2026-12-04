# OpenCode Integration

> [!IMPORTANT]
> **TL;DR**: OpenCode is LoopTroop's only interface to AI models. LoopTroop creates and owns sessions, assembles phase-specific prompt context, applies tool policy, streams and normalizes events, and decides when retries or human recovery are required. It never calls model providers directly.

LoopTroop uses OpenCode as the model-execution layer, but it wraps that layer heavily so ticket state, retries, approvals, and recovery remain durable outside any one model transcript.

LoopTroop detects the authenticated OpenCode server protocol and uses the matching live transport. v1 keeps its SDK transport; v2 uses LoopTroop's runtime HTTP transport and adds no OpenCode SDK dependency. The in-process mock adapter is available for tests and offline development.

> [!NOTE]
> **Current behavior.** The step-cap/root-configuration recovery in §6.1
> and the durable ownership, marker fallback, and restart limits described below
> are current. A conflicting marker can refuse destructive recovery; a missing
> marker after restart does not provide ownership evidence.

## 1. Core Modules

| Area | Modules | Responsibility |
| --- | --- | --- |
| Adapter bootstrap | `server/opencode/adapter.ts`, `connection.ts`, `v1Transport.ts`, `v2Transport.ts`, `factory.ts`, `mockAdapter.ts`, `runtimeConfig.ts`, `types.ts` | Detect the authenticated server protocol, resolve the base URL, apply auth headers, and expose the typed OpenCode surface |
| Session lifecycle | `server/opencode/sessionCreation.ts`, `sessionManager.ts`, `sessionContinuation.ts`, `permissions.ts` | Retry session creation, persist ownership in the project DB, manage reconnect/completion/abandonment, and decide whether Continue may reuse a preserved session |
| Prompt execution | `server/opencode/contextBuilder.ts`, `toolPolicy.ts`, `assistantMessageAnalysis.ts`, `server/workflow/runOpenCodePrompt.ts` | Build phase context, apply tool restrictions, stream prompt events, reconcile streamed output with durable assistant messages, and produce attempt metadata |
| Catalog and selection | `server/opencode/providerCatalog.ts`, `modelValidation.ts` | Discover OpenCode models, normalize provider-catalog responses, and validate saved model selections against connected providers |
| Diagnostics and recovery | `server/opencode/retryPolicy.ts`, `errorDetails.ts`, `blockedErrorDiagnostics.ts`, `logDiagnostics.ts` | Classify retryable interruptions, sanitize provider errors, enrich generic failures from local OpenCode logs, and surface blocked-error diagnostics to the UI |

> [!NOTE]
> **Current behavior.** The browser model-picker announcements described
> below are current client behavior.

The browser's `ModelPicker` keeps the committed model separate from the
keyboard-active option: `aria-selected` names the saved selection and
`aria-activedescendant` follows movement until the user commits a choice.
During manual reload, closed pickers keep their selection and expose `aria-busy`.
Loading and catalog failures are announced as status or alert content rather
than being presented as an empty provider list. Credential failures name the
OpenCode password settings to check. Busy refreshes tell the user to wait for
prompts and questions to finish, then retry; the cached model list stays visible
while a refresh is refused.

## 2. Adapter Surface

The `OpenCodeAdapter` interface currently exposes:

| Method | Purpose |
| --- | --- |
| `createSession()` | Create a new OpenCode session for a project path |
| `promptSession()` | Send prompt parts into an existing session |
| `getSession()` | Verify and read one remote session by exact id |
| `listSessions()` | Enumerate remote sessions |
| `getSessionMessages()` | Read session message history |
| `subscribeToEvents()` | Stream OpenCode events |
| `listPendingQuestions()` | Read pending human-input requests |
| `replyQuestion()` | Answer a pending request |
| `rejectQuestion()` | Reject a pending request |
| `abortSession()` | Abort a remote session |
| `deleteSession()` | Delete a remote session; optional for custom adapters, implemented by both live transports and the mock adapter |
| `assembleBeadContext()` | Build bead-context prompt parts |
| `assembleCouncilContext()` | Build council prompt parts |
| `checkHealth()` | Health and availability check |

`getOpenCodeAdapter()` returns a singleton. In live mode it detects OpenCode v1 or v2 from the authenticated server API. v2 uses LoopTroop's HTTP transport; v1 uses the retained `@opencode-ai/sdk` transport. Mock mode returns `MockOpenCodeAdapter`, which also supplies a mock health result and provider catalog for the rest of the app.

Assistant conversations use dedicated sessions outside ticket-phase ownership. Session creation and each prompt limit read, list, and glob tools to prepared evidence and deny external directories. Grep and other tools are denied because OpenCode checks grep permissions against the search expression instead of the file path. OpenCode v1 confirms the requested rules at creation and after updates, where it appends new rules to the existing policy. OpenCode v2 reads the session back after a permission update. Missing or changed rules stop prompt dispatch with upgrade guidance. Closing a temporary conversation confirms that its active answer stopped, deletes its OpenCode session, and removes its local metadata. Confirmed missing sessions count as already deleted; other deletion failures retain the metadata for retry. Saved conversations keep their OpenCode transcripts. Idle saved tabs owned by the current daemon can be archived while OpenCode is offline; tabs from an earlier daemon run require a stop confirmation. Deleted ticket and project scopes use separate retry receipts. See [Assistant Chat routes](api-reference.md#assistant-chat-routes).

Requests use Basic auth when a nonblank password is configured. v2 fixes the username to `opencode`; it uses `OPENCODE_PASSWORD` when that variable is nonblank, otherwise `OPENCODE_SERVER_PASSWORD`, preserving the supplied v2 password exactly. v1 uses `OPENCODE_SERVER_USERNAME` and `OPENCODE_SERVER_PASSWORD`, with `opencode` as the default username. Prompt dispatch passes OpenCode options such as `model`, `agent`, and `variant`. Tool access is controlled by LoopTroop's ordered session permission policy immediately before dispatch.

Session creation, exact session lookup, session listing, and message reads accept `AbortSignal`s and are wrapped with bounded transport-operation timeouts. Session creation also runs through a shared retry wrapper: after the initial failure, LoopTroop waits 1 s, 3 s, and 7 s before the three retry attempts. Each failed create attempt collects lightweight OpenCode health diagnostics, but the health probe is diagnostic-only and never replaces the actual session-create result.

Communication errors preserve the original cause and identify the failed
OpenCode operation, including when session creation exhausts its retries or an
AI retry error wraps the connection failure. Terminal session failures also
retain their known operation. Available connection codes and sanitized cause messages
appear in the error page's collapsed **Technical details**, with the captured
model and session. If the runtime provides only `fetch failed`, the message says
the underlying cause was not reported. Non-connection codes stay separate from
**Connection code**. Diagnostic text removes URL credentials, query strings,
and fragments before persistence. Prompt retries and deadlines stay unchanged;
same-session recovery follows the ownership checks below.

Aborts and timeouts retain their existing handling. Other failures while reading
an unsuccessful HTTP response body keep the known status, any established origin,
and the original read cause when available. An unreadable `404` does not prove an
existing session is gone, so its ownership remains preserved for later verification.
An unidentified prompt rejection keeps neutral guidance and Retry.

Known server failures retain OpenCode-server attribution. Prompt-dispatch
rejections keep reported provider evidence, including provider identity, HTTP
status, error type, and response preview. An error arriving through OpenCode is
not sufficient to classify it as a server-login failure. Provider-login guidance
requires actual provider evidence; generic expired-token text alone cannot
identify which login failed. Structured model-step errors retain their reported
`type`, `status`, `message`, and `response.body` for classification and display.
Explicit billing or payment-method evidence in a provider `401` prevents
login-refresh advice, even when the reported error type is `provider.auth`.
The original type, status, and response preview remain available, and recovery
stays Retry-only. The existing provider `402` Continue rule is unchanged.

A prompt rejection reporting only `Unauthorized` or `Forbidden`, with no
explicit server or provider evidence, keeps its captured status, cause, and
metadata with neutral guidance and Retry. It does not infer a provider identity,
recommend a particular login refresh, or qualify for Continue.

For every ticket error, Technical details also shows the last five matching
Debug-view records newest first, with each record collapsed by default. Expanding
a record shows its complete structured data after credential redaction. Repeated
session-error events remain separate physical records even when their display
identifiers match.
The failed occurrence's phase and time window excludes later retries, including
retries that reused the same session. Errors without a saved occurrence send
their phase and time bounds before the five-record page is selected. Native
session ownership is discovered first within the selected ticket, phase,
attempt, and bead scope. An earlier ownership record can identify native errors
inside the window; foreign sessions and out-of-window records stay excluded.
Native OpenCode records accept both `time` and `timestamp` fields and retain a sanitized
copy of their original log line in structured `rawLine` data when available.
Cookie redaction keeps unambiguous neighboring log fields and valid structured
formatting while removing actual cookie secrets.
That added field is sanitized in the common reader for every consumer. Additional
diagnostic redaction applies to failure-evidence requests; ordinary history and
exports keep their existing content. The separate phase log retains the full
history, and existing source log files are not rewritten. Debug events from every
workflow phase redact recognized credentials before formatting, shortening,
live broadcasts, or durable storage. Redaction uses a log copy and retains model,
session, process, timing, and numeric token-count metadata, along with existing
persistence and mirroring choices. Readiness probe event copies are also sanitized
before other log views are derived from them.
The completed doctor report is sanitized separately before check logs and artifact storage.

LoopTroop creates sessions with a session-scoped allow-all permission rule, then refreshes the complete policy before every prompt so reused sessions cannot retain a previous phase's restrictions. If the connected OpenCode server is too old to support session-scoped permissions, session creation or policy application fails with an explicit upgrade message instead of silently degrading behavior.

## 3. Base URL And Modes

| Setting | Meaning |
| --- | --- |
| `LOOPTROOP_OPENCODE_BASE_URL` | Base URL for the OpenCode server; defaults to `http://127.0.0.1:4096`. Left unset, an installed daemon starts its own OpenCode on the next free port when that address is held by a server it cannot use. An address you set is never moved |
| `LOOPTROOP_OPENCODE_MODE=mock` | Use the mock adapter instead of a live OpenCode transport |
| `LOOPTROOP_OPENCODE_PERMISSION_MODE=inherit` | Do not override the OpenCode server permission mode during `npm run dev`; by default LoopTroop starts its managed OpenCode server with `OPENCODE_PERMISSION='"allow"'` |
| `LOOPTROOP_OPENCODE_LOGS=all` | Direct watcher fallback for `npm run dev:opencode`; when it starts a managed server, logging flags are selected from the resolved CLI's `serve --help` output |
| `LOOPTROOP_OPENCODE_LOG_DIR` | Optional OpenCode log directory used to enrich generic provider errors from an external or nonstandard OpenCode server |
| `OPENCODE_PASSWORD` | v2 Basic auth password; takes precedence when nonblank and is passed exactly as provided |
| `OPENCODE_SERVER_USERNAME` | v1 Basic auth username; defaults to `opencode`. v2 always uses `opencode` |
| `OPENCODE_SERVER_PASSWORD` | v1 Basic auth password and v2 fallback when `OPENCODE_PASSWORD` is blank or unset |

The backend keeps these passwords to authenticate OpenCode requests. Project and tool subprocesses, and the development web process, do not inherit `OPENCODE_PASSWORD` or `OPENCODE_SERVER_PASSWORD`; the managed OpenCode server receives the configured aliases it needs. When the development stack starts a managed server and neither password variable has a nonblank value, LoopTroop generates an ephemeral password for the backend and server. The standalone OpenCode launcher prints a new password for manual sharing and never prints configured passwords. For an external server, configure matching credentials. Set `OPENCODE_PASSWORD` for v2, or `OPENCODE_SERVER_PASSWORD` and optionally `OPENCODE_SERVER_USERNAME` for v1. An OpenCode v2 `opencode serve` started without `OPENCODE_PASSWORD` makes up a new password every time it starts and prints it, so LoopTroop cannot sign in to it. To have LoopTroop use a server you start yourself, give that server and LoopTroop the same `OPENCODE_PASSWORD`. When LoopTroop sends no password and the server asks for one, the error says so: `OpenCode requires a password, and none is configured (HTTP 401).`

LoopTroop does not require a major-version change. It detects the running v1 or v2 server automatically and uses the matching API.

Base-URL resolution depends on the mode:

- **Loopback URL:** `npm run dev` probes the configured address first. If OpenCode is already responding there, LoopTroop reuses that instance.
- **Default local URL with a conflicting process:** if another process occupies the default OpenCode port, returns an unrecognized HTTP response (including a 5xx response), or rejects the configured credentials, `npm run dev` scans for the next free port and starts managed OpenCode there instead.
- **Explicit local URL:** the configured port is treated as authoritative. If another process occupies it, startup asks you to choose another URL. If OpenCode returns an unrecognized response or rejects the configured credentials, startup stops instead of silently moving to another port.
- **Remote URL:** the launcher treats the server as external and never tries to start or port-shift it.
- **Mock mode:** no network probe happens at all.

### 3.1 The installed daemon supervises OpenCode itself

Everything above describes the development stack. An **installed** LoopTroop does
not rely on `npm run dev` for any of it: `server/opencode/supervisor.ts` runs
inside the daemon and resolves one of four states at startup, before the daemon
binds its port.

| State | When | What the daemon does |
| --- | --- | --- |
| **adopted** | An OpenCode that LoopTroop can sign in to is already answering at the configured base URL | Uses it, and never tries to start or stop it |
| **managed** | Nothing is answering, or the default address is held by a server LoopTroop cannot use, and LoopTroop can resolve a trusted OpenCode CLI | Starts `opencode serve` in its own process group, restarts it if it crashes, and stops it when the daemon stops |
| **mock** | `LOOPTROOP_OPENCODE_MODE=mock` | Skips OpenCode entirely, which is enough to look around the interface but not to run a ticket |
| **degraded** | Neither reachable nor launchable | The daemon refuses to start, rather than serving an interface that cannot run a single coding operation |

LoopTroop also finds canonical installations absent from `PATH`, including
explicit Windows names such as `opencode.exe`. See [tool lookup](configuration.md#where-looptroop-looks-for-its-tools)
for directory hints, priority, overrides, and refusal rules.

When you have not set an OpenCode address, the default `http://127.0.0.1:4096`
can be held by a server LoopTroop cannot use: one that rejects LoopTroop's
password, such as an OpenCode v2 `opencode serve` started by hand, or one that
is not OpenCode at all. Other tools built on OpenCode take 4096 as well.
LoopTroop leaves that server alone and starts its own OpenCode on the next free
port after it, and a restart after a crash stays on that port. A server that
answers with a 5xx error still counts as an OpenCode that is starting up, so
LoopTroop waits for it instead of moving, then judges it by what it answers once
it is up. An address you set with
`LOOPTROOP_OPENCODE_BASE_URL` or `opencodeBaseUrl` is never moved: if LoopTroop
cannot use the server there, it stops with a message that names the password or
the setting to change.

The default address also moves when LoopTroop's own address is the one OpenCode
would use, as with `looptroop start --port 4096`. The daemon binds its port only
after OpenCode is up, so OpenCode starts on the next free port instead. An
address you set on that port and host stops the start, even when a server
already answers there, with a message that names both settings.

After a move, `looptroop start` and `looptroop open` print where OpenCode runs
and why, `looptroop status` shows the address in use, and `looptroop doctor`
reports it. The daemon log has a line naming both addresses. Before the first
start, `doctor` reports a held default address as a warning, because the start
will move past it.

Restarts are bounded at three consecutive attempts; after that the supervisor
reports the state rather than restarting forever.
`looptroop doctor` names which of the four applies, and
`looptroop status` repeats it.

If the daemon crashes while its managed OpenCode child is still running, the
next start checks the retained owned-server record before probing or adopting
OpenCode. A verified live child is recorded as incomplete startup cleanup, so
run `looptroop stop` and retry `looptroop start`. `looptroop stop` ends that
child whether or not a start has recorded it yet, and only then clears the
daemon record. It does the same after killing a daemon that would not shut
down, because that kill does not reach OpenCode's own process group. While the
child or anything it started is still running, or its identity cannot be
confirmed, `stop` keeps the record and exits with an error. That includes a
child that has exited while processes it started still run in its process
group: `stop` does not signal those, because nothing proves the group still
belongs to LoopTroop, and `start` refuses the record until they are gone. An unverifiable live identity
keeps startup blocked and the record is preserved. Startup can proceed if the
recorded OpenCode child is confirmed dead or its PID now belongs to another
process. A stored PID alone never authorizes a signal.

This is why an installed user is never told to run `opencode serve` by hand. See
the [Operations Guide](operations.md#opencode-is-managed-for-you).

## 4. OpenCode Configuration Pass-Through

LoopTroop sends work through your OpenCode server rather than replacing OpenCode's provider layer. Configure provider credentials, model availability and agent settings in OpenCode's native configuration; LoopTroop selects from the models the authenticated server reports.

OpenCode v2 uses its native `providers` and `agents` config sections. LoopTroop
preserves those fields and applies v2 settings there; v1 remains supported with
its v1 schema.

| Layer | Owned by | Notes |
| --- | --- | --- |
| Provider credentials, MCP tools, skills, and server configuration | OpenCode | Whatever you configured in OpenCode remains available to LoopTroop sessions |
| Session ownership, prompt assembly, timeout/retry policy, blocked-error routing, question APIs, and ticket-log projection | LoopTroop | This is the orchestration layer that makes OpenCode durable inside the ticket workflow |

For full local OpenCode logs in your terminal, use the existing `npm run dev --opencode-logs=all` option. The launcher checks the resolved CLI's `serve --help` output, adds `--print-logs`, and adds `--log-level` only when the CLI advertises a debug value, using that spelling. A CLI that advertises only a generic level parameter keeps the `DEBUG` spelling used by v1; a CLI without a supported debug level receives no `--log-level` flag. When daemon logging is not enabled, daemon-managed startup adds no logging flags and skips this help probe. The launcher also passes `LOOPTROOP_OPENCODE_LOGS=all` to the watcher. These settings affect only a server LoopTroop starts; reused, remote, and mock servers keep their own logging configuration. OpenCode's [troubleshooting docs](https://opencode.ai/docs/troubleshooting/) describe DEBUG logs as detailed diagnostic output. Treat them as sensitive local data because they may contain request or provider details.

When OpenCode emits only a generic `Provider returned error` stream event, LoopTroop best-effort scans the newest local OpenCode log files for the same `session.id` and surfaces the exact provider cause in the ticket log and blocked-error diagnostics. The enrichment keeps compact fields only: HTTP status, retryability, OpenCode provider/model, request model, provider error type/title/message, and a short response-body preview. It discards prompt bodies, raw request payloads, headers, cookies, authorization values, and URL query strings before persisting anything. Recognized credential assignments are redacted even when their keys and values appear on separate lines in formatted JSON. By default it reads OpenCode's documented local log directory; set `LOOPTROOP_OPENCODE_LOG_DIR` when LoopTroop is attached to an external server with logs stored elsewhere.

> [!NOTE]
> **Current behavior.** Complete `DEBUG` history and export use all
> available native OpenCode history, while provider-error enrichment remains a
> bounded diagnostic read of ten candidate files at 5 MiB per file. The two
> paths do not share a limit. Complete reads surface metadata, read, and index
> failures; diagnostic enrichment remains best effort.

The complete history path is loaded only for an explicit history action. It
uses incremental native index ranges, scans a needed prefix for a cold or
unseen session, and keeps stable file/line identities through JSON
serialization. Four recent native snapshots keep cursors stable across append
and rotation; an expired cursor returns `LOG_CURSOR_EXPIRED` rather than a
partial page. Native page materialization is bounded by the requested `LIMIT`,
but lineage visibility work grows with ancestry depth, and upstream-deleted
files cannot be recovered.

For trusted local LoopTroop sessions, the managed OpenCode server is permissive by default: `scripts/dev-opencode.ts` sets `OPENCODE_PERMISSION='"allow"'` when it starts `opencode serve`, unless `LOOPTROOP_OPENCODE_PERMISSION_MODE=inherit` is set. LoopTroop also applies a complete ordered SDK permission policy to each session immediately before prompting. The unrestricted baseline explicitly allows all actions, `external_directory`, and `doom_loop`, including absolute-path patterns needed by system inspection and temporary tool provisioning; prompt-specific restrictions are appended afterward so read-only, tool-disabled, and web-access policies remain authoritative.

External folders require no allowlist or separate approval. A bead may target ordinary external files available to the host account. Approval and execution flag absolute or repository-escaping target paths with an External files warning. Server checks also flag relative targets whose existing file or nearest existing parent resolves through a symbolic link outside the ticket worktree. Unresolvable targets warn conservatively. If the worktree is missing, warnings use the written path alone; the marker does not restrict access or guarantee the filesystem will stay unchanged. Planning sessions may read any external folder available to the host account, even before bead approval; Manual QA fix-bead planning can also inspect relevant external files with read-only tools. Read-only policies still prohibit edits. Execution permits external reads and writes. Existing original-checkout, managed-state, and Git-delivery protections remain in force. Git recovery covers repository work, not external changes.


Unexpected permission requests are treated as a headless-runtime compatibility fallback rather than user input. LoopTroop replies `reject` when the session policy or managed workflow guard blocks an operation, and includes the reason when available. Other requests receive a one-time `once` approval; LoopTroop no longer grants an unexpected request `always` approval. If OpenCode clears other pending requests after a successful refusal, their not-found replies do not interrupt the prompt. Each reply gets 15 s. When that runs out, LoopTroop asks OpenCode whether the request is still pending: a request that is gone means the reply landed, and one still pending gets the reply again, up to three attempts. The check also runs after the third attempt. Other reply failures abort the session immediately and returns an actionable prompt failure so the workflow's retry or blocked-error path can take over instead of appearing idle. These controls remove approval stalls from trusted unattended automation, but they do not bypass normal OS privileges or make passworded `sudo` a dependency of setup.

### 4.1 Tool Policy Layer

Prompt templates choose from four OpenCode tool policies:

| Policy | Effect |
| --- | --- |
| `default` | Leaves the normal OpenCode tool surface intact, but forces `webfetch` and `websearch` off |
| `disabled` | Explicitly disables all tools for prompts that should be pure reasoning/structured output |
| `read_only` | Allows only read-style tools (`codesearch`, `glob`, `grep`, `list`, `lsp`, `read`) |
| `execution_setup_online` | Re-enables `webfetch` and `websearch` for setup prompts that may need official installer or launcher lookup |

That policy layer is resolved into a complete ordered session permission ruleset and applied at the `runOpenCodePrompt()` / `runOpenCodeSessionPrompt()` boundary before each prompt. Explicit restrictions follow the permissive baseline and therefore win for read-only and tool-disabled phases. For the prompt-to-policy mapping, see [Prompt Inventory](prompts.md).

#### Managed workflow guard

The guard applies to every workflow prompt, including retries and continuations. When managed project, worktree, and ticket paths are available, it checks requests against those roots. It follows ordinary command wrappers, the `watch` command string, the `script -- command` form, inline shells, Git global options and aliases explicitly set by the command, native Windows mutation commands, in-place text edits, archive extraction, and file synchronization destinations. It reads `sed -f` script files before checking their writes or external commands. Commands that change executable lookup or loader settings, invoke Git or GitHub through a custom path, or start an uninspected interactive shell receive a refusal. It resolves existing symlink ancestors and home paths before checking protected destinations. Shell substitutions or command structures it cannot inspect safely receive a refusal with guidance to use separate literal commands. The guard refuses GitHub writes, remote Git writes, and writes to the original project checkout. A push to a local path is allowed only when the current Git configuration can be read and does not rewrite that path to a remote URL. Fetch checks use the selected remote's effective refspecs, including configured remote groups and `--refmap`, before allowing changes to LoopTroop refs. It blocks destructive changes to the managed worktree, its `.git`, `.ticket`, and `.looptroop` state, including local Git operations that can overwrite managed contents or redirect the index into protected metadata. It also blocks removing `.ticket/runtime` or changing its execution logs and approved setup profile. Writes to runtime setup and tool-cache paths remain available, along with ordinary local edits and deletions in the assigned ticket worktree and local scratch repositories.

Custom GitHub pager settings from inherited or command-level environment and options are refused unless they use `cat`. Commands that can create a terminal are refused unless their pager is explicitly safe, so saved GitHub CLI pager settings cannot launch a helper through those wrappers. Forced GitHub terminal output and every browser-opening option are refused. Git trace destinations are checked against protected paths, and fetches are refused when their effective refspec targets LoopTroop refs. Ordinary read-only GitHub commands remain available.

A refusal includes its reason and leaves the current workflow session open so the model can try to continue local work. On OpenCode v2, permission requests from helpers whose ancestry is proved by session events are answered for that helper without mixing its output into the parent transcript. Shell working directories are correlated with the originating tool call; a mutation with an unverified directory is refused when its safety cannot be established. OpenCode v1 uses the session directory for relative shell paths because it does not report each call's working directory. OpenCode helper or subagent sessions may use independent permissions. Saved OpenCode "always allow" rules can bypass this request-time guard, so keep their scopes narrow. The guard does not inspect arbitrary script bodies or inline interpreter evaluation such as `python -c`, other custom executables, or network clients, so it is not a process sandbox. LoopTroop's own GitHub and Git operations run outside this model-session guard. See [Prompt Inventory](prompts.md) for the shared delivery instruction added to workflow prompts.

The `question` tool is the one exception to the table above: none of the four policies decides it any more. It is set from the ticket's AI-questions setting, except under `disabled`, which never asks whatever the setting says. See [Who May Ask](#_9-1-who-may-ask).

Planning prompts that can make or preserve repository-specific claims use `read_only` selectively: they review their supplied context first and inspect the repository only when they need concrete evidence. This covers Full Answers, PRD and beads drafting, refinement, and coverage, plus blueprint expansion and the non-voting interview workflow. Council voting remains tool-disabled; no planning prompt receives shell execution or mutation tools through this policy.

## 5. Session Ownership

LoopTroop does not treat OpenCode sessions as anonymous chat handles. It tracks who owns a session in the project database.

Ownership is keyed by the workflow slot that is allowed to use that session. In practice that means `phase` plus an ownership tuple that can include:

```json
{
  "ticketId": "AUTH-12",
  "phaseAttempt": 1,
  "memberId": null,
  "beadId": "api-refresh-endpoint",
  "iteration": 2,
  "step": null
}
```

This is what lets the backend distinguish:

- one council member's vote session from another
- the first execution attempt for a bead from the second
- a planning session from a coding session on the same ticket

`keepActive` and `forceFresh` are prompt-runner controls layered on top of this ownership model; they are not part of the persisted ownership key itself.

LoopTroop recognizes a background shell completion for a pending managed session only when its typed notice matches a verified model-tool job observed for that session. Matching text or source labels alone do not prove ownership; unrelated or unverifiable session input remains blocked.

Continue preserves the active session and its normal tool permissions. For OpenCode v2, finishing, abandoning, retrying, or cancelling a task uses a separate cleanup path: LoopTroop first disables native tools in that session and its child sessions, confirms the restriction, interrupts their current work, and stops running shell commands identified by verified model-tool receipts. A late completion notice can still add conversation text, but native permission-checked tools cannot make further edits or start commands. Session transcripts and saved ticket logs remain available. Stopping a running shell removes its native command handle and retained output; it does not delete the conversation.

Cleanup reads older messages when a command's receipt predates the normal response-history window, within the overall cleanup timeout. LoopTroop withholds completion or worktree reset when it cannot confirm cleanup. Commands from other sessions are left alone; an unverified running command claiming the managed session blocks cleanup instead of being terminated. Use LoopTroop-managed sessions only through LoopTroop. Plugin tools must enforce OpenCode permissions to receive the same restriction.

Automatic completion cleanup follows ticket ownership. Callers using unowned sessions control their own session lifetime, so interactive sessions remain available between questions and during response validation.

## 6. Prompt Runner

`runOpenCodePrompt()` is the main orchestration helper. It resolves session ownership, timeout budget, tool policy, and prompt dispatch in one place.

It currently does the following:

1. Resolve or create the session, retrying session-creation failures before the prompt is sent.
2. If `sessionOwnership` is present, call `SessionManager.validateAndReconnect()` first.
3. Resolve and apply the complete session permission policy for the prompt.
4. Dispatch the prompt with model, agent, variant, and timeout settings. Before dispatch, the adapter checks the session's history and opens its event streams. OpenCode gets 30 s to start each stream. If OpenCode times out or drops the connection during these checks, or while the adapter sets the session's model, agent and instructions just before the prompt, the adapter waits 2 s and tries the prompt once more, because the model has not received anything yet. Deliberate refusals are not retried, and neither is a prompt whose own request has been sent.
5. Subscribe to stream events, automatically answering unexpected permission requests once per request ID.
6. Track OpenCode `session.status` retry events against the profile retry budget and grace window.
7. Reconcile the streamed reply with assistant messages and stream status.
8. Mark the session completed, keep it active, or preserve/abandon it depending on the outcome.

`runOpenCodeSessionPrompt()` is the lower-level helper for prompting a known session.

When a prompt has already produced usable streamed text, a failed final
assistant-message read does not discard that completed reply. The runner falls
back to the accumulated stream text, while abort errors still propagate so a
cancelled prompt cannot look successful.

Retry-status handling uses OpenCode stream events as well as log text. The runner watches `session.status` retry events across OpenCode-backed phases and treats matching rate-limit, usage-limit, resource-exhaustion, overload/capacity, temporary-unavailability, timeout/deadline, fetch, network, and socket-reset messages as continuable provider interruptions. The profile's `OpenCode Retry Limit` blocks after a configured number of matching retry events, and `OpenCode Retry Grace Window` blocks when a matching retry state produces no progress for the configured window. A zero retry limit blocks on the first matching retry event; a zero grace window disables the timer.

When a ticket is blocked by a resumable OpenCode/provider interruption, the prompt runner can preserve the active owned session instead of abandoning it. Eligible interruptions include retryable diagnostics, HTTP 402/408/429/500/502/503/504/529, rate or usage limits, overload/capacity messages, timeouts, and transport failures. `HTTP 402 Payment Required` is treated as externally clearable, so Continue can resume the same session after payment or workspace access is restored. A known OpenCode-server login or permission rejection (HTTP `401` or `403`) can also preserve an existing session for Continue after server login or permissions are repaired, with the usual exact-session ownership and availability checks. Billing, quota, invalid-request, and policy denials do not qualify for that server-login exception. Failed session creation without an existing session stays Retry-only. Model-provider auth, invalid request, request-size, provider permission, missing API key, model-not-found, non-402 insufficient-quota signals, and v2 prompt POSTs without a verifiable inbox receipt remain non-continuable. Missing replay payloads alone do not block continuation when LoopTroop has verified a starting boundary and continuously observed the later event sequence.

CODING also carries the latest meaningful OpenCode retry/session/output-limit diagnostic forward when a bead later blocks for completion-marker or bead retry-budget reasons, so the Error view can show the underlying provider/session cause alongside the bead wrapper failure.

When a pending continuation exists for the preserved session, the next owned prompt body is replaced with exactly:

```text
continue please
```

Continue does not archive the active phase attempt or create a fresh attempt. Retry still keeps the fresh-attempt behavior.

### 6.1 OpenCode Step Caps And Root Configuration

When `OpenCode Max Steps` is greater than zero, LoopTroop merges the cap into
the root `opencode.json` and writes `.ticket/opencode-steps-restore.json` before
the change. It uses `agent` for v1 and `agents` for v2, preserving the other
configuration fields. The sidecar holds the exact pre-run bytes, including the
`absent` case when LoopTroop created the file. A valid marker keeps the
temporary root config out of bead and final candidate staging without adding a
common Git exclude rule.

Ordinary capped runs reset and retry normally. If the current config conflicts
with the marker, LoopTroop preserves the edited bytes and sidecar and refuses a
destructive reset or recovery that would overwrite them. A later bead can run
without applying a fresh cap when no reset is needed. If the sidecar is missing
after a restart, there is no durable ownership evidence, so LoopTroop leaves the
file alone rather than guessing. Filesystem-equivalent casing follows actual
worktree paths; native Windows/macOS equivalent-case behavior is not claimed.

### 6.2 Session Reuse Controls

| Control | Effect |
| --- | --- |
| `keepActive` | Leaves the owned session active after a successful prompt so a later prompt in the same workflow slot can reuse it |
| `forceFresh` | Requests a remote abort and abandons the currently owned active session only after that stop is confirmed; an unconfirmed stop keeps ownership visible and retryable |

These controls are what let multi-turn phases reuse a durable session when appropriate, while still allowing hard resets for flows that must discard the old transcript.

New OpenCode v2 sessions use the fixed title `LoopTroop`, so OpenCode does not make a separate model call to generate a session title. LoopTroop ticket names stay independent of that title, and the ticket/model/session mapping identifies each run. OpenCode v1 sessions use its normal title behavior.

Session creation records ownership in the project database before it relies on
the remote session. If that write is unavailable, LoopTroop records a
ticket-contained marker at `.ticket/runtime/opencode-pending-sessions.json`
before compensating the remote session. Startup consumes the marker even when
the database row is absent. If both SQLite and marker storage are unavailable,
only the current process guard remains, so a restart cannot prove recovery.

## 7. Reconnect Behavior

Reconnect is intentionally conservative.

`SessionManager.validateAndReconnect()` only succeeds when:

- the ticket still exists
- the ticket is still in the same phase, or is in `BLOCKED_ERROR` with an unresolved centrally classified continuation whose `previousStatus`, blocked-from phase, and diagnostic session id exactly match the owned session
- the owned active session record still exists in the project DB
- the same session still exists remotely in OpenCode

Startup resolves ticket ownership from the project database and any
ticket-contained marker in the project currently being reconciled, because
local numeric ticket ids may repeat across projects. It then classifies exact
verification as reconnected, confirmed missing, stale ownership, or temporarily
unverified. Confirmed missing and stale records are abandoned; timeouts,
transport failures, and OpenCode 5xx responses preserve the active record for a
later check.

When the database record or ticket marker is available and the exact ownership
checks still match, LoopTroop can recover an eligible session after restart. It
does not promise restart recovery when both ownership stores are unavailable,
and it does not try to magically continue any random broken stream from the
past.

If OpenCode cannot verify an exact session because the server is down or restarting, validation fails closed without abandoning the database record. This applies both to active phases and to every resumable `BLOCKED_ERROR` condition accepted by the central continuation classifier, including eligible limits, payment blocks, overloads, timeouts, and transport failures. The prompt runner then either creates a new owned session when OpenCode is reachable or lets the phase fail into the normal retry/block path. Owned same-session reuse is also revalidated immediately before prompting, so a stale session cannot be prompted after the ticket has moved phases.

For Continue, the route verifies the preserved session by exact ID and confirms that its interrupted turn stopped before sending another prompt. A missing session or an unconfirmed stop returns `409`; a failed live lookup reports its error. In each case, the ticket stays in `BLOCKED_ERROR`. Keeping the conversation does not leave its failed turn running.

### 7.1 Session Continuation

`server/opencode/sessionContinuation.ts` manages the eligibility logic for Continue actions. It determines whether a blocked ticket can resume its preserved OpenCode session instead of starting a fresh attempt.

**Eligibility criteria:**

- The ticket must be in `BLOCKED_ERROR` with a known `previousStatus`.
- An active error occurrence with a diagnostic `sessionId` must exist.
- A matching active `opencode_sessions` row must exist for that ticket, previous phase, and session ID.
- The OpenCode server must still have the session addressable by that exact ID.
- The error diagnostics must be of a continuable type (retryable provider errors, HTTP 402/408/429/500/502/503/504/529, rate/usage limits, transport failures, timeout-style interruptions, or a known OpenCode-server login or permission rejection with an existing session).

Backend, OpenCode, WSL, OS, and machine restarts preserve the same eligibility
when those exact ownership checks and a durable database record or ticket marker
still match. A temporary inability to verify OpenCode leaves the session active
rather than removing Continue permanently; a later read or restart may verify
it again. Only confirmed remote absence or provably stale ownership abandons the
local session record.

**Non-continuable errors:** Model-provider auth failures, invalid requests, provider permission errors, missing API keys, model-not-found, non-402 insufficient-quota signals, and v2 prompt POSTs without a verifiable inbox receipt are not eligible for Continue. Server billing, quota, invalid-request, and policy denials do not qualify for the server-login exception. A server login or permission failure without an existing session, including failed session creation, also stays Retry-only.

When all checks pass, the Continue action records a pending continuation keyed by `sessionId`. The next owned session prompt consumes this and sends exactly `continue please`. It does not rebuild context or create a new attempt version. Setup and council errors retain the exact session diagnostics used by these checks; automatic retry iteration numbers remain separate from workflow attempt versions.

When a managed session is waiting on a background shell command, Continue can recognize its matching completion notice and answer attributable permission requests, including requests already pending when LoopTroop reconnects. It checks outstanding requests before waiting for idle and recovers them after stream loss. It preserves that active session; permanent task cleanup is separate. See [Session Ownership](#_5-session-ownership).

PRD Part 2 continuation reuses the saved, validated Full Answers checkpoint only when the original inputs and phase attempt match. A missing, damaged, or mismatched checkpoint requires a fresh Retry.

Continuing pull-request drafting also requires its saved candidate-file audit to match the same base and candidate. Continue reuses that audit instead of rerunning it or replacing its contents. If the audit is missing or the candidate changed, use Retry to start fresh.

**Retry with extra note...** uses the same fresh-session restart as ordinary Retry for supported failed AI steps, including workspace setup. LoopTroop first confirms that the old session stopped, then adds the user's note unchanged to the saved inputs for the new attempt. The note stays with only the work being recovered until it succeeds. Later work in the same phase, such as another interview batch or coverage pass, starts without it. Continue alone preserves the session and sends `continue please`; a note-bearing Retry does not resume the old conversation.

## 8. Streaming

OpenCode stream events are consumed server-side and then translated into LoopTroop's own ticket event model.

The v1 SDK and v2 HTTP transports consume OpenCode's event stream and filter events to the owned session before emitting LoopTroop events. This keeps unrelated project/session events out of the ticket log.

OpenCode v2 does not persist bus history by default. Its ordered public event feed omits internal durable events, including title and compaction usage accounting, so a healthy stream can skip sequence numbers. Fork or transfer history can also contain reserved sequence gaps. LoopTroop uses the initial bootstrap cursor only as a starting boundary. If the initial log scan finds an uncovered range after that boundary, the first durable live event must have the next sequence number before later forward numbering gaps can be accepted on the uninterrupted public stream, including while waiting for idle. Live observation may reach or pass the log watermark; LoopTroop resumes from the last event consumed. Each fresh log read must include a valid watermark at or beyond the already observed cursor. After a disconnection, durable replay must still account for every sequence in the missing range.

LoopTroop counts first-token timing (`session.step.first-token`) and session archive changes (`session.archived` and `session.unarchived`) when checking the sequence of live events and replaying the session log.

OpenCode v2 retries transient stream reconnect failures within a bounded budget, including failures while opening the stream or reading permissions and history. The consecutive failure budget resets after valid live progress or complete, valid replay that advances the observed cursor. Connection handshakes and unchanged or empty replay leave the budget unchanged. Recovery verifies complete durable history, which can replace a malformed live frame, before resuming and never resends an accepted prompt.

During reconnects, LoopTroop closes and releases replaced or failed streams so retained connections do not grow with prompt length. It retains ownership while opening, replaying, or closing a stream so cancellation can finish cleanup.

At the first idle watermark LoopTroop starts a fresh inbox-competition check, waits for idle again, and requires the inbox to be empty before dispatch. Previously delivered and drained inbox entries at or before that watermark do not block a later prompt; competing inbox activity after it does. An unmapped or malformed durable history event, an unseen backward sequence, an unrecoverable replay gap, or an incomplete inbox/execution lifecycle prevents LoopTroop from attributing the response safely. It does not guess which prompt owns an event or resend it. A prompt POST without a verifiable inbox receipt is non-continuable because acceptance cannot be proven.

The idle wait uses the caller's deadline when one is supplied. Without one, the
wait is bounded to 60 seconds.

Events without an explicit session ID are not assigned to a per-session stream,
and events naming a different session are omitted before validating the active
session's durable envelope. Malformed events clearly owned by another session
therefore cannot invalidate the active prompt's history. A directory-only or
global event cannot appear to belong to the active ticket by inference.

The prompt runner tracks:

- text events
- reasoning events
- tool events
- step start and finish events
- session status events, including retry budget/grace-window detection
- session error events
- question events that contribute to ticket-side recovery or UI prompts
- permission requests that are deduplicated and answered automatically for unattended execution, with an immediate session abort if the reply fails

The runner also backfills finalized assistant message parts from the current prompt segment of `session.messages()` after completion so thinking, intermediate assistant narration, tool activity, and terminal output are durable even if no browser was watching in real time. It never treats older messages from a reused session as new activity. Intermediate text is logged as an `ASSISTANT` Other event and the final response remains `OUTPUT`, both keyed by stable session/message identities.

Each newly completed assistant message also produces one idempotent AI-turn metrics row. OpenCode step-finish data supplies cost and input/output/reasoning/cache tokens; assistant timestamps supply duration; message provenance supplies the actual model and variant. Persistence and SSE invalidation are best-effort diagnostics and cannot fail the workflow. Collection is forward-only and does not scan historical OpenCode sessions.

Tool normalization retains reported elapsed time, compaction time, and attachment filename/MIME metadata while discarding attachment payloads. `session.status.action` recovery metadata is sanitized into an error event; unsafe non-HTTP(S) links are discarded before persistence.

The adapter keeps a short step-finish safety window near prompt deadlines so terminal finish metadata still has a chance to arrive before the stream is treated as done.

Step-finish metadata is also used for blocked-error diagnostics. If OpenCode reports a finish reason such as `length`, LoopTroop records the failure as model output truncation, carries through token counts when available, and explains that subsequent structured-output validation errors may be secondary symptoms of an incomplete response.

The frontend never talks directly to OpenCode. It receives normalized ticket events over `/api/stream`.

Terminal completion, abandonment, or confirmed abort releases the session's
directory mapping. A successful abort is not cached by session ID; each later
abort request must obtain fresh remote confirmation.

## 9. Questions And Human Input

OpenCode's `question` tool may stop a run and ask the operator something. LoopTroop exposes that queue through:

- `GET /api/opencode/questions`
- `GET /api/tickets/:id/opencode/questions`
- `POST /api/tickets/:id/opencode/questions/:requestId/reply`
- `POST /api/tickets/:id/opencode/questions/:requestId/reject`
- `POST /api/tickets/:id/opencode/question-timer/stop`

The per-ticket route filters the global OpenCode question queue down to active sessions that LoopTroop currently owns for that ticket. Reply/reject actions emit deduplicated question lifecycle log entries and `needs_input` SSE updates, so the browser can remove resolved prompts without polling OpenCode directly.

Question forms show OpenCode's labels and submit each selected choice's wire
value. When a choice has no separate value, LoopTroop submits its label.
For v2 forms, each field's description supplies the prompt text and its title
supplies the header. A missing description falls back to the field title or
key; a missing title falls back to the form title. A string field without
`options` accepts text even when `custom` is omitted or false. When `options`
is present, free-text answers require `custom: true`. Multiselect answers
remain arrays.

### 9.1 Who May Ask

Whether a prompt may raise `question` is a setting, not a property of the prompt. `runOpenCodePrompt()` resolves it once at its own boundary, so every retry and same-session continuation is covered by the same answer, and passes it into `resolveOpenCodePermissions()` as a single `question` permission rule. That rule replaces whatever the tool policy said, rather than being appended to it: precedence between a wildcard `{ permission: '*' }` rule and a specific `{ permission: 'question' }` one is not documented, so relying on last-wins would be a guess. The default is deny, so a call site that forgets to opt in fails closed.

Three denials are structural and beat the setting:

- a prompt with no ticket has nobody to ask, which covers the preflight capability probe and ad-hoc calls;
- the interview generates its own questions, and is excluded by workflow group rather than by a hand-written list of statuses;
- the `disabled` tool policy means the step only reformats text it was handed, so it has nothing to investigate.

`default`, `read_only`, and `execution_setup_online` all follow the setting. The resolved rules are cached by policy, question setting, and whether the workflow guard applies. Tests check guarded workflow requests as well as the exported `SILENT_*_PERMISSIONS` baselines.

See [Configuration → AI Questions](configuration.md#ai-questions) for the profile/project/ticket cascade and the ticket-start lock.

### 9.2 The Wait

A question that nobody answers is an unbounded stop, so `server/workflow/questionWindows.ts` gives every one an end. The countdown is per `(ticket, phase, attempt)` and shared by every model asking inside that step. It is deliberately coarser than a question and coarser than a request: OpenCode's reply carries every answer in one payload, so expiring a single question would discard answers already given to its siblings, and a council seats several models in one step. A new model asking resets a running clock to full; a stopped clock never restarts.

Any human interaction stops the clock permanently through `POST /api/tickets/:id/opencode/question-timer/stop`. Switching model tabs, moving between questions, focusing an answer field, and pressing **Stop timer** all funnel to that one call, which is idempotent and returns the current state rather than an error on a repeat.

Question listing, reply, and rejection resolve the session directory from the
trusted stored ownership record. A caller-supplied project path cannot redirect
those operations to another workspace, and a missing stored directory fails
closed rather than guessing.

Waiting does not consume the step's working time. Attaching a request suspends every work budget on the ticket through `server/workflow/workBudget.ts`, and resolving it credits the elapsed wall time back. The ledger is ticket-scoped rather than session-scoped because there is no single clock to key: PRD drafting runs two prompts in two sessions under one deadline, the council drafter and voter own `Promise.race` timers that never see the prompt timer, and execution had its own copy of the remaining-time helper. Suspension is reference-counted, so a step with two questions outstanding stays held until the second is dealt with.

> [!NOTE]
> **Current behavior.** Question expiry, successful remote rejection,
> fallback abort, persisted timer restoration, and retryable ownership in this
> subsection describe the current implementation.

Live timer state lives in memory; the durable copy is written to phase artifacts under the `opencode_question:` and `opencode_question_timer:` prefixes. On expiry, LoopTroop tries remote rejection with up to three attempts. A successful remote rejection clears the question and does not abort the surrounding session. If rejection fails, LoopTroop uses the fallback abort; only when both rejection and fallback abort fail does the pending record and ownership stay visible for retry. A local abort or transport failure that returns false, throws, or cannot be verified is not proof that the remote session stopped. Each rejection writes a skip receipt naming the actor (`timeout` for the wait running out, `user` for a manual skip, `system` for a confirmed lost session), the configured window, the elapsed time, and the sibling requests the same expiry covered.

On startup, LoopTroop asks OpenCode once which sessions it still has. `reconcilePendingQuestionsAfterRestart()` then asks about every session that reconnected, and about a session that did not only while OpenCode still lists it, up to eight sessions at a time. The list counts only when it is complete for every project: OpenCode v2 pages through all of them, and a page that repeats a cursor, is not a list, or reaches the size limit makes it incomplete. OpenCode v1 lists only its own project, so with v1, or when the list fails, every recorded session is checked. It runs once per project against a session-to-ticket ownership map covering the whole project, because `listPendingQuestions()` answers per project: reconciling ticket by ticket would show each pass its siblings' questions as ownerless, and a ticket whose sessions had all been abandoned would never be visited at all. A question whose session reconnected is rebuilt from its `opencode_question_timer:` artifact, which is authoritative: `stoppedAt` survives, a live deadline keeps its remaining time, and a deadline already past fires as soon as it is armed. Opening a ticket's question panel also refreshes its pending-question list immediately, including after the tab was closed. If the session cannot be reattached and neither remote rejection nor fallback abort can be confirmed, the question stays visible for retry rather than being treated as stopped.

## 10. Health And Model Discovery

LoopTroop uses related but distinct OpenCode probes:

| Surface | Backing code | Purpose |
| --- | --- | --- |
| `adapter.checkHealth()` and `GET /api/health/opencode` | `server/opencode/adapter.ts`, `server/routes/health.ts` | Authenticated reachability and detected protocol/version, without catalog discovery; the live API retains `models: []` |
| `GET /api/models` | `server/opencode/providerCatalog.ts`, `server/routes/models.ts` | Fetch currently available providers and enabled models; `?scope=all` asks for a broader list when the protocol supports one |
| `POST /api/models/refresh` | `server/opencode/providerCatalog.ts`, `server/routes/models.ts` | Reload OpenCode's model data and return its current available-model view; returns `409 OPENCODE_BUSY` while protected work or prompts are active or queued |

For v1, configured-provider discovery reads `/config/providers` directly. Only an explicit `scope=all` request reads the broader `/provider` catalog, falling back to `/config/providers` only when `/provider` returns HTTP 404. Timeouts and other errors do not trigger that fallback. For v2, LoopTroop reads OpenCode's available-provider and model endpoints. It shows only the providers the server reports as available and their enabled models. The v2 API does not expose disconnected providers, so `scope=all` returns the same list and the response sets `catalogScope` to `available`.

OpenCode v2's `GET /api/integration` waits for plugin activation. LoopTroop awaits
it before reading providers, models, and the default model, both initially and
after reload. The activation request shares the catalog operation's deadline and
caller cancellation. Activation failures remain discovery errors, and a settled
empty catalog returns without polling. This check does not repeat the reload POST.

Model metadata is kept as OpenCode reports it. Unknown price, reasoning, tool-use, or image-support fields stay `null`; LoopTroop does not infer those values. The canonical `id` is used in selections, while `modelID` retains the provider-facing identifier when available. v2 variants are normalized for the existing picker. Cost bands include input, output, cache-read, and cache-write prices across reported tiers. A model is labeled free only when all reported prices are zero.

Catalog reads share a 25-second backend deadline across protocol detection, activation, catalog requests, and any fallback. Reload shares a 55-second deadline across safety checks, protocol detection, reload, activation, and catalog refetch. Caller cancellation can stop either operation sooner. Health probes and the default SDK operation timeout remain five seconds; neither health transport fetches a catalog. A discovery deadline returns empty model arrays, a message, and `OPENCODE_DISCOVERY_TIMEOUT`. Other discovery failures return `OPENCODE_DISCOVERY_FAILED` when health still passes, or `OPENCODE_UNREACHABLE` when the server cannot be reached.

Reload discovery failures also report `reloadState`: `not_started` before a reload request is dispatched, `unknown` after dispatch without confirmed completion, and `completed` after OpenCode acknowledges the reload but the catalog refetch fails. Non-success reload responses remain `unknown`. Busy conflicts keep their existing response without this field, and caller cancellation still propagates.

The browser allows 30 seconds per model read and 60 seconds per manual reload. The first backend or browser timeout gets one automatic retry after three seconds, even after startup retries; a second timeout is not retried. The two other discovery codes keep their budget of up to eight retries three seconds apart for model reads and reloads whose unfinished step is known. Query cancellation, busy refreshes, and unrelated HTTP failures do not trigger these retries. The picker reports discovery timeouts separately and keeps other errors' actual messages visible.

Manual reload retries use `reloadState` to retry the unfinished step: `not_started` retries the reload POST, while `completed` retries only the catalog GET. An `unknown` non-timeout failure stops immediately. The first `unknown` timeout permits one bounded GET recovery attempt; missing progress metadata is also treated as `unknown`. Even if that read succeeds and its models stay cached, the unconfirmed reload still fails and shows an error toast.

The Configuration model pickers show currently available models by default. Protocols that provide a broader catalog expose **Show all providers**. The v2 server does not, because it only returns currently available providers and enabled models. A v1 full-catalog failure does not replace the connected-model result already loaded.

[Configuration](configuration.md#configuration-dialog-behavior) describes model
counts and the reload control.

The Configuration reload button cancels in-flight configured-provider and full-catalog queries, then uses `POST /api/models/refresh` after provider credentials change. It calls the protocol-specific OpenCode catalog-refresh endpoint and then fetches updated data with the same Basic authentication. Reload is rejected while a prompt is active or waiting for another reload. For v2, LoopTroop also checks the server-wide active-session list and pending forms and permissions for active LoopTroop sessions. A failed safety check stops before reload. A busy request returns `409 OPENCODE_BUSY`; the browser keeps its cached catalogs and does not retry automatically. Wait until prompts and unanswered requests finish, then retry. A successful refresh replaces the connected catalog and invalidates any broader catalog query; a refresh or subsequent catalog-fetch failure does not present stale data as current. Rejected refreshes show a toast with the error message.

A prompt that arrives while a catalog reload is running waits for it to finish under the prompt's existing abort signal and workflow deadline. The reload guard rejects new refreshes and OpenRouter config changes that need a write while prompts are active or queued. Profile or ticket-start changes that need a new OpenRouter route still check the config delta before writing; routes already present and unchanged selections remain usable.

OpenRouter routing registration uses the same guard. LoopTroop checks whether a
selection would add a missing route before it considers an OpenCode config write,
then checks again while holding the guard. A profile change or ticket start that
needs a new registration returns `409` before saving or initializing the ticket
when OpenCode is busy. Unchanged selections and routes already present in the
config continue to work without a write or reload.

When `LOOPTROOP_OPENCODE_MODE=mock`, health and model discovery come from in-process mock data rather than network calls. The refresh route returns that mock catalog without a network request.

## 11. Question Log Fingerprinting

LoopTroop uses deterministic fingerprinting to track OpenCode question lifecycle events across log entries. The system is implemented in `shared/logIdentity.ts`.

### 11.1 Why Fingerprinting

OpenCode questions produce multiple log entries: when a question is asked, replied to, rejected, or when a reply or rejection fails. Without a stable identity, the same question could appear multiple times in log views and deduplication would be unreliable.

### 11.2 How It Works

`buildOpenCodeQuestionLogIdentity()` builds a stable identity from the session ID, the request ID, and the action (`asked`, `replied`, `rejected`, `reply_failed`, `reject_failed`). Both values are plain composed strings, not hashes:

- **`entryId`:** `<sessionId>:question:<requestId>:<action>`, falling back to `opencode-question:<requestId>:<action>` when no session is known. The same question and action always produce the same `entryId`.
- **`fingerprint`:** `opencode-question:<sessionId>:<requestId>:<action>`, with `no-session` standing in for a missing session.

Both carry the action, so the fingerprint identifies one stage of one question rather than the question as a whole. That is what the dedupe needs: the same pending question observed twice produces the same identity and is written once, while the later reply or rejection is a different identity and is written as its own entry.

### 11.3 Usage

`extractLogFingerprint()` reads the fingerprint from a log record's metadata. `hasMatchingLogFingerprint()` compares fingerprints across records to detect duplicate or related entries.

The fingerprinting system is used by the OpenCode question polling loop and the execution-log pipeline to prevent duplicate question entries when the same pending question state is observed multiple times.

Fingerprinting says nothing about *why* a question ended. The reject route appends the reason a person typed to its `[QUESTION] AI question skipped.` entry, but a question the wait ran out on has no such entry to carry one. The durable record of who refused a question and why is the skip receipt, which names the actor (`user`, `timeout`, or `system`) along with the window and the elapsed time. Read it through `GET /api/tickets/:id/skips`, not the log.

## 12. Why LoopTroop Wraps OpenCode This Heavily

OpenCode is the model execution engine. LoopTroop adds:

- phase-aware context assembly
- ticket-aware session ownership
- prompt-level tool policy
- durable restart behavior
- workflow-aware retries and blocked-error recovery
- frontend-ready event and question projection

Without that wrapper, the rest of the system would have no safe way to restart, audit, or recover a long-running ticket lifecycle.

## Related Docs

- [Configuration](configuration.md)
- [Operations Guide](operations.md)
- [Prompt Inventory](prompts.md)
- [API Reference](api-reference.md)
- [Beads & Execution](beads.md)
- [Context Engineering](context-engineering.md)
- [System Architecture](system-architecture.md)
