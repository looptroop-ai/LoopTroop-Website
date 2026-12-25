# Operations Guide

> [!IMPORTANT]
> **This page has two halves, and most people only need the first.**
> [Part 1](#part-1-operating-an-installed-looptroop) is operating an **installed**
> LoopTroop: the service, its state, backups, worktree cleanup.
> [Part 2](#part-2-the-development-stack) is the **development stack**, running
> from a checkout with `npm run dev` to work on LoopTroop itself. The preflight,
> maintenance, dependency and script material in Part 2 does not apply to an
> installed copy, and several of its commands are not even present in one.

---

# Part 1: Operating An Installed LoopTroop

An installed LoopTroop runs as a background service:

```bash
looptroop open       # starts it if it is not running, then opens a browser
looptroop status     # --json for a script
looptroop logs -f
looptroop restart
looptroop stop
```

Every command and option is in the [CLI Reference](cli.md); installing, upgrading
and uninstalling are in [Installation](installation.md).

## Where an installed LoopTroop keeps its state

Everything lives in one [configuration directory](configuration.md#where-looptroop-keeps-its-state),
outside the installation, so upgrading or switching channels never loses it.
The directory is `0700` and the files in it `0600`.

| File | What it is |
| --- | --- |
| `config.json` | Settings you have changed from the defaults |
| `app.sqlite` | App settings, profiles, and the attached-project registry |
| `daemon.json` | The running daemon's record: pid, port, instance id, and the API token it minted at startup. Also records *why* the last start was refused |
| `daemon.lock` | Held by the running daemon, so a second one cannot start against the same directory |
| `logs/daemon.log` | What `looptroop logs` reads. Rotated when oversized, at startup or while the daemon runs |
| `logs/daemon.log.rotation` (current behavior) | Private pending/completed rotation marker used by log followers |

**Backing up** is copying that directory with the daemon stopped. Your projects
are not in it: LoopTroop works in git worktrees under `<project>/.looptroop/`,
described in [Part 2's storage table](#_2-runtime-storage), which applies to both
stacks.

## Routine tasks

| Task | Command |
| --- | --- |
| Check the machine can run it | `looptroop doctor`; see [Runtime Diagnostics](diagnostics.md) |
| Find out whether an update exists and how to apply it | `looptroop doctor` shows current/latest versions, names the channel, and prints its ordered upgrade and restart steps |
| Remove worktrees left by cancelled tickets | `looptroop clean`, then `looptroop clean --apply` |

`looptroop clean` is worktree housekeeping: it removes git worktrees left behind
by cancelled or interrupted tickets, inside your project, and never touches
configuration, tickets or the database. It refuses to run while the daemon is up,
because those worktrees may be in use.

> [!NOTE]
> **Current behavior.** The cleanup and process-control guarantees below
> describe the current implementation. These guarantees are live.
> The child-process credential filtering and request-boundary changes described
> below are also current.

With `--apply`, it repeats containment, ownership, activity, registration, and
Git checks immediately before each removal and keeps a candidate that changed
after the plan. A failed Git registration listing or ignored files outside
LoopTroop's `.ticket` and `.looptroop` roots keep the worktree in place. This
includes `.env`, dependency directories, and build output; move or remove them
yourself before retrying.

One daemon runs per configuration directory, held by a lock that records which
process took it rather than only when it last checked in. To run two, give each
its own `LOOPTROOP_CONFIG_DIR` and port. Stale-state cleanup re-reads the
instance under that same lock, and a concurrent start cannot claim another
invocation's ready daemon.

Log following recognizes a completed live rotation even
when the same file has already grown beyond the previous read offset. It waits
while copying and truncation are in progress, then reads the new generation
from its beginning. Replacing the file also restarts the reader at the beginning,
using its exact file identity. A read window interrupted by rotation is not treated as
verified output; earlier lines remain in the rotated log files. Copying and
truncating still has its existing writer race: bytes written between the copy
and truncation can be lost.

A start command can also recognize its own still-live
child through the process handle it holds when Windows' start-time lookup is
temporarily unavailable. This readiness fallback does not apply to exited
children or tokenless records found by a later command, and does not authorize
signalling a process by PID alone.

Signals require a captured process start identity. LoopTroop refuses to signal a
missing, recycled, or unverifiable process. Windows termination uses forceful
`taskkill /T /F`; platforms without retained descendant enumeration do not
promise that unknown descendants have exited.

A daemon that cannot confirm its owned OpenCode process
stopped stays alive, keeps its ownership records, and accepts another stop
request. A new daemon cannot take its place while that ownership remains
unresolved.
On Windows, the OpenCode leader exiting is not enough: `taskkill /T` must
complete successfully before LoopTroop releases the owned process tree and
its records.
If HTTP has already closed, the daemon retries runtime cleanup internally.
Stale-state cleanup leaves its pending ownership record intact. Once a daemon
has recorded that shutdown is pending, `looptroop stop` waits longer, within a
fixed limit, for that retry to finish. This keeps a slow Windows `taskkill`
retry from being reported as incomplete cleanup just before the daemon clears
its records. A daemon still alive when that limit runs out is stuck rather
than slow. On Windows, `stop` then checks that the process is still that
daemon, ends its whole process tree with `taskkill /T /F`, and clears
`daemon.json` and `daemon.lock`. Elsewhere it reports incomplete cleanup and
keeps the records, because Git and `gh` children run in their own process
groups, which stopping the daemon cannot reach.
Shutdown closes live browser event streams first, then gives HTTP requests
still in flight three seconds to finish before it closes their connections.
Neither an open LoopTroop tab nor a client that stopped reading a response
can hold the daemon open.
Setup, final-test, and hook commands are stopped with everything they started.
A ticket that was working keeps its status and continues at the next start. A
request that is still waiting for a model gets three and a half seconds, then
the daemon exits without it.

If startup itself fails after launching OpenCode, its retained cleanup record
blocks a later start until `looptroop stop` confirms the owned process tree is
gone. Missing, recycled, or unverifiable identity keeps that failure record in
place and does not authorize a signal by PID alone.

If the daemon crashes while a managed OpenCode child is still running, the next
start checks the retained owned-server record before probing or adopting a
server. A verified live child is recorded as incomplete startup cleanup; run
`looptroop stop` and retry `looptroop start`. Run before that start, `looptroop
stop` ends the verified child itself and then clears the record, so the next
start does not find its own old server holding the port. It does the same when
it has to kill a daemon that would not shut down. If the child or a process it
started does not stop, or its identity cannot be confirmed, `stop` keeps the
record and exits with an error. A child that exited while processes it started
still run in its process group is kept too, and `start` refuses it: end those
processes (`pgrep -g <pid>` lists them), then run `looptroop stop` again. An unverifiable live identity
blocks startup with the record preserved. A confirmed dead process or a
PID/start-token mismatch is treated as stale state and does not block startup;
it never grants authority to signal that PID.

## OpenCode is managed for you

An installed daemon does not need you to run `opencode serve`. At startup it
either **adopts** an OpenCode already listening at the configured base URL, or
**starts and supervises one itself**, restarting it if it crashes and stopping it
when the daemon stops. With no OpenCode to reach and no CLI to launch, the daemon
refuses to start rather than serving an interface that cannot run a single coding
operation. `LOOPTROOP_OPENCODE_MODE=mock` lets you look around without one.

Managed and development startup, CLI maintenance, and Doctor follow the
[tool lookup order](configuration.md#where-looptroop-looks-for-its-tools).
Project `PATH` additions do not displace canonical OpenCode; override with
`LOOPTROOP_TRUSTED_EXECUTABLE_DIRS` in LoopTroop's environment.

If you have not set an OpenCode address and the default `127.0.0.1:4096` is held
by a server LoopTroop cannot use, for example an `opencode serve` you started by
hand, which in OpenCode v2 makes up its own password, LoopTroop leaves it alone
and starts its own OpenCode on the next free port. `looptroop start` and
`looptroop open` print where it went. An address you set is never moved.

`looptroop doctor` reports which of those happened, and `looptroop status`
shows the address OpenCode is on.

> [!NOTE]
> **Current behavior.** The following notes describe confirmed
> remote-stop cancellation, retryable ownership, the two-storage restart
> limit, guarded approval-save/flush behavior, and actual-value form snapshots.

Cancellation and cleanup use confirmed remote-stop results. A local abort call
that returns false, throws, or cannot be verified does not prove that OpenCode
stopped. LoopTroop keeps the session ownership visible and the ticket
retryable. Startup can replay the ticket marker when the project database has no
row, but it cannot claim restart recovery when both the database and marker
storage are unavailable.

A pending cancellation also writes `.ticket/runtime/cancellation-pending.json`.
After a restart, that marker blocks automatic phase startup until cleanup
confirms the stop. An unreadable or malformed marker keeps the block in place.
If writing the marker fails, the current process still blocks startup, but the
marker cannot provide that protection after a restart. Council cleanup waits
only a bounded time for a session still being created; a late session is stopped
when its identity becomes available, and an unconfirmed stop retains ownership.
Startup recovery recognizes interrupted atomic writes of both the cancellation
marker and `opencode-pending-sessions.json`, which stores session ownership.
Pending cancellation blocks every workflow phase. Cleanup retries use bounded
backoff, including when a failed Cancel left the ticket in its previous phase.
The ticket becomes Canceled only after cleanup confirms the stop. Coding Retry
clears a pending cancellation only after the previous session stop and bead
recovery succeed. A partial failure while
polling OpenCode questions preserves the existing local question windows.
If Retry supersedes an older cancellation attempt, that cleanup leaves the new
run and its question windows alone.

Approval editing has the same conservative handoff. Interview and PRD panes
keep the loaded content hash with a dirty draft; missing baselines fail with
HTTP `428`, stale baselines with typed HTTP `409`, and failed saves stay
retryable. Leaving a ticket can flush UI state with keepalive or beacon, but
browser unload delivery is best-effort and an optimistic retained draft is not
proof of a durable save.

Configuration, project, ticket, and prompt dialogs use the same actual-value
rule for their close warning, including custom model/profile controls. A
successful write advances the submitted snapshot; failed writes, background
refetches, and edits made while a request is completing leave the newer draft
visible. Model loading/errors are announced, a failed folder Git check can be
retried without being mistaken for a non-Git directory, and prompt preview
responses are ignored when they belong to an older prompt or draft. Unsaved
modal state is not promised across a reload.

## Child-process credentials

Project commands, Git and hook commands, doctor tool probes, and tool
subprocesses receive a copied environment after their explicit overrides are
merged. LoopTroop removes `LOOPTROOP_API_TOKEN`, `LOOPTROOP_DEV_EVENT_TOKEN`,
`OPENCODE_PASSWORD`, and `OPENCODE_SERVER_PASSWORD` from those child
environments. On Windows these names are matched case-insensitively; other
names are not removed by a secret-shaped wildcard. The backend keeps the
OpenCode password aliases for authenticated requests. A managed OpenCode server
gets the configured aliases it needs, while the development web process does
not receive them.

Other provider credentials and intentional Git controls such as `GH_TOKEN`,
`GITHUB_TOKEN`, `GIT_SSH_COMMAND`, `GIT_SSH`, `GIT_TERMINAL_PROMPT`, and
`GIT_ASKPASS` remain available to the tools that need them. The trusted CLI
daemon startup handoff retains its configured daemon environment. Filtering
credential propagation is not a process sandbox; commands still run with the
same user's filesystem access.

Managed OpenCode workflow sessions also have a permission guard for direct
GitHub writes, remote Git writes, and destructive changes to managed worktree,
Git, and ticket state. A refusal reports why and leaves the session available
for local work. Ordinary wrappers and inline shells are checked too; uninspectable shell structures are refused so the model can use separate literal commands. Git pager commands, trace destinations, and configured fetch refspecs are checked for protected changes while safe pagers and fetches remain available. A refusal that clears other pending requests does not abort the prompt. Uninspected scripts and helper sessions with independent permissions can
still use credentials available to their process. See [OpenCode Integration](opencode-integration.md#_4-1-tool-policy-layer)
for the guard's scope.

When launching Windows PowerShell, LoopTroop removes inherited `PSModulePath`
case-insensitively so that shell rebuilds its standard module search. This
keeps hash verification, archive extraction and CIM process checks available
when PowerShell 7 launched LoopTroop through Node. PowerShell 7 and other
programs retain their module environment. The same launch rule applies to
installers and diagnostic tools.

LoopTroop also preserves a repository's `core.sshCommand`. This supports custom
SSH setups, but Git can execute the configured wrapper with your account's
permissions during remote operations and connection checks. Only select
repositories whose code and Git configuration you trust; worktrees do not
sandbox these commands.

Asynchronous Git operations read that setting without
blocking the server's event loop. The value is checked for each operation, so
editing the repository's SSH configuration does not require a daemon restart.

The request boundary keeps local-mode Host validation loopback-only. Now, remote
browser access requires one explicit HTTPS
`LOOPTROOP_PUBLIC_ORIGIN` alongside remote API opt-in. The proxy may forward over
HTTP but must preserve the public Host for cookie-bearing requests without an
Origin, including SSE. Forwarded host and scheme headers do not grant trust.
Plain-HTTP remote access remains bearer-token only; a bearer header cannot
bypass checks on an accompanying cookie. Origin parsing uses strict hostname
spelling and rejects explicit port `0`. The setting does not change the bind
address or provide TLS itself.

---

# Part 2: The development stack

Everything from here on is about running LoopTroop from a checkout, to work on
LoopTroop itself. See
[Working on LoopTroop itself](installation.md#working-on-looptroop-itself) to set
it up.

## 1. Quick Reference

| Task | Start here |
| --- | --- |
| Start the full local stack | `npm run dev` |
| Start once with dependency/audit maintenance | `LOOPTROOP_DEV_MAINTENANCE=1 npm run dev` |
| Skip only the local OpenCode CLI upgrade | `LOOPTROOP_DEV_SKIP_OPENCODE_UPGRADE=1 npm run dev` |
| Inherit your external OpenCode permission mode | `LOOPTROOP_OPENCODE_PERMISSION_MODE=inherit npm run dev` |
| Share the dashboard on a trusted local network | `npm run dev --lan` |
| Print full managed OpenCode DEBUG logs in the terminal | `npm run dev --opencode-logs=all` |
| Force all startup maintenance now | `LOOPTROOP_DEV_FORCE_MAINTENANCE=1 npm run dev` |
| Diagnose slow UI or ticket refresh stalls | `npm run diagnose:stall` |
| Clean tracked LoopTroop runtime paths from a project | `git rm --cached -r .looptroop` inside the attached project |

## 2. Runtime Storage

> [!NOTE]
> **Current behavior.** The ownership marker and unresolved fallback-sidecar
> behavior in the runtime-storage table describe the current implementation. The
> cancellation-pending marker, OpenCode step-cap restore sidecar, and protected Git-hook recovery marker below
> are part of the same current behavior.

LoopTroop deliberately separates app-level state from project-level runtime state.

| Location | Contents | Notes |
| --- | --- | --- |
| `~/.config/looptroop/app.sqlite` | App settings, profiles, and attached-project registry | Override with `LOOPTROOP_CONFIG_DIR` or `LOOPTROOP_APP_DB_PATH` |
| `<app-config>/hook-validation/<worktree-hash>.json` | Interrupted Git-hook validation snapshot | Stored outside the project so a hook cannot remove it by cleaning project files; bound to the canonical worktree and Git directory |
| `<app-config>/opencode-steps/<ticket-directory-hash>.json` | OpenCode step-cap recovery record | Owner-only original config bytes and applied-content hash, stored outside the worktree |
| `<project>/.looptroop/db.sqlite` | Project tickets, phase artifacts, attempts, sessions, status history, and error occurrences | Project-local operational database |
| `<project>/.looptroop/worktrees/<ticket>/` | Ticket-owned Git worktree and `.ticket/**` runtime artifacts | One worktree per ticket |
| `<ticket-worktree>/.ticket/runtime/` | Execution logs, stream state, session records, pending OpenCode ownership marker, temporary files, and state projection | Logs and selected runtime data are preserved or cleaned according to ticket outcome and cleanup scope; startup may leave an unresolved in-progress fallback sidecar at a blocking point, while explicit worktree deletion removes the containing worktree; `opencode-pending-sessions.json` can recover ownership when the project database is unavailable; if both storage layers fail, only the current process guard remains and restart recovery is not promised |
| `<ticket-worktree>/.ticket/manual-qa/vN/evidence/index.json.lock` | Persistent SQLite transaction database for evidence-index locking | The database is not unlinked; SQLite may create adjacent `-journal`, `-wal`, or `-shm` files |
| `<repo>/tmp/dev-preflight-report.json` | Last `npm run dev` preflight result: dependency sync, audit remediation, OpenCode upgrade, and install checks | Rebuilt on successful dev preflight; safe to delete |
| `<repo>/tmp/dev-maintenance-state.json` | Daily maintenance timestamps and invalidation bookkeeping for dependency sync, audit remediation, and OpenCode upgrade | Lets normal startup defer already-run daily maintenance until relevant inputs change |
| `~/.local/share/opencode/log/` | Default local OpenCode log directory | Used for managed OpenCode DEBUG logs and generic provider-error enrichment unless `LOOPTROOP_OPENCODE_LOG_DIR` points elsewhere |

When a coding run applies an OpenCode step cap, its application-owned record
under `<app-config>/opencode-steps/` stores the exact root `opencode.json` bytes
to restore. Removing files inside the worktree cannot erase this recovery
authority. A valid pending marker
keeps that temporary root config out of bead and final candidate commits without
adding an `opencode.json` rule to a common Git exclude. If the current bytes
conflict with the marker, `CODING` preserves the edited config and sidecar and
refuses a destructive reset that would overwrite them. A malformed LoopTroop-owned
sidecar also blocks reset and staging rather than treating the temporary config
as an ordinary project file. A later bead can continue
without a fresh cap when no reset is needed. If the current config is already
the exact original, or is absent when none existed before, recovery settles
the marker without rewriting user data. If the application-owned record is
missing after a restart, ownership cannot be proven and LoopTroop does not
guess from the config's shape or a worktree-local copy. Filesystem-
equivalent casing follows the actual worktree paths; native Windows/macOS
equivalent-case behavior is not claimed here.
If a live retry loses the authoritative marker or cannot reapply the cap after
resetting, it stops with the marker path and a manual remedy instead of running
uncapped.

Protected explicit Git-hook validation uses a separate marker under
`<app-config>/hook-validation/`, keyed by the canonical worktree path and bound
to the worktree and Git directory. The snapshot includes the complete Git index,
not just its staged file contents. An invalid, escaped or symbolic-link marker fails before
recovery writes. Recovery checks for changed tracked files, staged work, and
unknown untracked additions before restoring anything. Ambiguous work stays in
place and reentry waits for it to be resolved. A completed restore removes the
marker so a later retry cannot replay it over newer edits.

A refused recovery reports the retained marker's location
and the worktree changes that need attention. It blocks both Check and Require;
Check treats ordinary command failures as warnings, not unresolved recovery.

When a project is attached, LoopTroop applies its saved [folder-ignore policy](configuration.md#looptroop-folder-ignore-policy) to `/.looptroop/` and `/.ticket/`. **This clone** (`local`) is the default and appends the rules to the clone's Git exclude file, normally `.git/info/exclude`, without modifying tracked files. **Repository** (`repo`) appends them to the project's tracked `.gitignore`, while **Nowhere** (`skip`) deliberately writes neither destination and leaves a visible warning. Ticket initialization reapplies the saved project policy; for non-skip projects, it uses the shared Git exclude only when a new worktree does not yet see effective rules. Existing rules are never removed automatically.

The `tmp/*.json` maintenance files are repository-local helpers, not durable source-of-truth data. Removing them only causes LoopTroop to regenerate them on the next relevant run.

## 3. Startup Maintenance

`npm run dev` starts the frontend, backend, and OpenCode watcher stack. Documentation is hosted separately at `https://www.looptroop.ovh/docs/` and is not served from the application checkout.

### Preflight responsibilities

Before those services launch, LoopTroop runs a dev preflight that:

- prints immediate progress for bootstrap checks, daily maintenance, stale-process cleanup, and port availability so startup does not appear stalled during slower checks
- restores missing local tooling with `npm ci` when dependencies need to be restored, then verifies required local dev binaries
- checks direct dependencies against npm publish metadata (only when maintenance is opted in)
- previews stale direct dependencies with npm's normal peer resolver and updates only compatible stable releases that are newer than the current installed version and at least 7 days old
- holds newer releases that are still inside that 7-day delay or conflict with the current peer dependency graph; automatic maintenance never retries with `--force` or `--legacy-peer-deps`
- previews `npm audit fix` lockfile changes with the same peer resolver, recognizes npm's expected exit code when unresolved findings remain, and runs the fix only when the proposal is compatible and every proposed npm package version has passed the same 7-day delay
- retries temporary npm audit transport or malformed-response failures once, then defers that audit without stamping it complete so an external registry outage cannot prevent the application or a boot-enabled service from starting
- upgrades the installed OpenCode CLI only when maintenance is opted in, using a verified stable version within the same major
- checks and reclaims only stale LoopTroop-owned processes on configured ports
- refuses to kill unrelated port occupants and reports which process still owns the conflicting port
- writes the last successful preflight snapshot to `tmp/dev-preflight-report.json`
- prints one concise startup summary by default, including package gate notes, updated package names, previous and new versions, held package names, and next eligible times

### OpenCode, auth, and service bootstrap

`npm run dev` also resolves the local OpenCode server endpoint before the dev services launch:

- **Reuse:** if the configured address responds to an authenticated OpenCode v1 or v2 API, `npm run dev` reuses that running instance and detects its protocol.
- **Explicit base URL guard rail:** if an explicitly configured local `LOOPTROOP_OPENCODE_BASE_URL` is occupied by a non-OpenCode process, startup stops and asks you to choose another URL. If OpenCode rejects the configured credentials, startup stops with a credential-specific error. Automatic port fallback only applies to the default local address.
- **Port fallback:** if the default OpenCode port (`4096`) is occupied by another process, returns an unrecognized HTTP response (including a 5xx response), or rejects the configured credentials, `npm run dev` scans for the next free port and starts OpenCode there instead. An explicitly configured local URL stays strict and stops on an unrecognized response or rejected credentials.
- **Permission mode:** when `npm run dev` starts the managed OpenCode server, it sets `OPENCODE_PERMISSION='"allow"'` by default. LoopTroop also applies a complete ordered permission policy to every session before each prompt, explicitly allowing `external_directory` and `doom_loop` for trusted unattended work before applying any phase-specific restrictions. If OpenCode still emits an unexpected permission request, LoopTroop answers it automatically with `always`; a failed reply aborts the session immediately so normal retry or blocked-error handling can proceed instead of leaving the ticket idle. Set `LOOPTROOP_OPENCODE_PERMISSION_MODE=inherit` to leave any existing OpenCode permission environment untouched; session-level policies still apply.
- **LAN and trusted same-origin proxies:** start with `npm run dev --lan` only when exposing the frontend directly on a trusted local network. The startup summary prints LAN URLs and a QR code for mobile testing, while backend API and OpenCode remain loopback-only behind the Vite dev proxy. A trusted same-origin proxy such as Tailscale Serve can instead front the ordinary loopback Vite server. Vite answers only host names it trusts: `localhost`, IP addresses and `*.ts.net`. Behind any other proxy, export Vite's own `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` with the proxy's host name (comma-separated, no scheme or port) before `npm run dev`, or Vite replies `Blocked request. This host ("…") is not allowed.` The dev proxy adds the API token to every request it forwards, so anyone who can open the frontend URL has full control of LoopTroop. On a LAN that is everyone on the network; behind Tailscale Serve it is every peer your tailnet's access rules let reach that port, so narrow those rules to your own devices. Use Serve, not Funnel: Funnel publishes the same `*.ts.net` name on the internet. For either route, before forwarding an API request to the loopback backend, Vite normalizes `Origin` only when the browser marks the request as same-origin and its `Origin` authority matches the incoming frontend `Host`. An unrelated site's `Origin` stays unchanged and the backend rejects it. Documentation links continue to use the hosted site. Under WSL, LoopTroop does not start a relay process; it prints a Windows Administrator PowerShell `netsh interface portproxy` + firewall one-liner, matching cleanup commands, and a Windows-side self-test instead. If the matching Windows network profile is Public, LoopTroop also prints the exact `Set-NetConnectionProfile ... -NetworkCategory Private` fix command. Router/AP client isolation still has to be checked manually if Windows-side self-tests pass but other devices cannot connect.
- **Verbose OpenCode logs:** start with the existing `npm run dev --opencode-logs=all` option to print managed OpenCode logs in your terminal. The launcher adds `--print-logs` and adds `--log-level` only when the resolved CLI advertises a debug value, using that spelling. If help shows only a generic level parameter, it keeps the `DEBUG` spelling used by v1. A CLI without a supported debug value receives no `--log-level` flag. When daemon logging is not enabled, daemon-managed startup adds no logging flags and skips the help probe. Managed logs are also written to the normal OpenCode log directory. This option affects only servers started by the dev launcher; reused, remote, or mock OpenCode servers keep their own logging configuration. Treat DEBUG output as sensitive local troubleshooting data because it may include request or provider details.
- **Provider error enrichment:** if OpenCode reports only `Provider returned error`, LoopTroop scans the newest local OpenCode logs for the same session and records the exact sanitized provider cause when available. By default it looks in `~/.local/share/opencode/log/`, considers ten candidate files, and reads at most 5 MiB per file; set `LOOPTROOP_OPENCODE_LOG_DIR` when reusing an external OpenCode server whose logs live elsewhere. This bounded diagnostic read is separate from complete DEBUG/history loads.

Complete DEBUG/history reads use the full available native OpenCode file set
only when a user requests history, Go to top, bead navigation, or export.
Initial views stay paginated and do not eagerly download the archive. Native
history retains four recent snapshots for cursor stability; an expired cursor
returns `LOG_CURSOR_EXPIRED` rather than a partial page. Complete metadata,
read, and index failures surface, while diagnostic enrichment remains best
effort. Native page materialization is `LIMIT`-bounded, but lineage visibility
work grows with ancestry depth; a cold or unseen session still scans its needed
prefix and upstream-deleted files cannot be recovered.

> [!NOTE]
> **Current behavior.** Same-size native file rewrites with a changed
> modification time, and larger rewrites with a changed indexed prefix, produce
> a fresh history snapshot. Retained cursors keep their old rows, while fresh
> views include the updated native logs. Prefix verification reads the indexed
> bytes when a file grows; unchanged files reuse their index.
> A scan uses the file boundary captured when it starts. Ordinary appends beyond
> that boundary do not fail the request; a later refresh reads them. Verification
> checks the complete bytes actually indexed and any reused prefix. Rewriting
> those bytes during the scan still fails rather than publishing mixed history,
> and an unfinished final line is reread on the next scan.

- **Ephemeral auth:** if neither `OPENCODE_PASSWORD` nor `OPENCODE_SERVER_PASSWORD` contains a nonblank value and a managed OpenCode server is about to start, LoopTroop generates a random password and shares it with the server and backend. A nonblank password is preserved. When run directly, `npm run dev:opencode` prints a newly generated password for manual sharing and never prints configured passwords. v2 uses the fixed username `opencode` and prefers `OPENCODE_PASSWORD`; v1 uses `OPENCODE_SERVER_USERNAME` and `OPENCODE_SERVER_PASSWORD`.
- **Ephemeral API token:** if `LOOPTROOP_API_TOKEN` is not set, `npm run dev` generates one for the backend and Vite dev proxy so local same-origin `/api/*` calls are protected without embedding the token in the frontend bundle.

Normal `npm run dev` does not update dependencies or a globally installed OpenCode CLI. Dependency sync, npm audit remediation, and the OpenCode CLI upgrade are opt-in through `LOOPTROOP_DEV_MAINTENANCE=1`, or run explicitly with `npm run deps:sync`, `npm run audit:remediate`, and `npm run opencode:upgrade`. When opted in, maintenance is daily-gated through `tmp/dev-maintenance-state.json`: each task runs on the first local dev start of the day, then runs again only if its relevant inputs change later that day. OpenCode upgrades stay within the installed major and use a verified stable target. The supported methods are npm, bun, and curl; other methods or unavailable version metadata are deferred with a reason.

"Verify-only" is scoped to dependencies, and preflight still performs three actions on your machine:

- It runs `npm ci` when the installed tree has drifted from the lockfile. This is deterministic and lockfile-driven, so it installs exactly the pinned versions and introduces nothing new.
- It terminates stale LoopTroop-owned dev processes from a previous session in this repository, leaving unrelated processes alone.
- It reclaims the configured ports when they are held by those stale processes, and refuses to touch a port owned by anything else.

The last two exist so a crashed session does not block the next start. They apply only to processes this repository launched.

Audit failure handling distinguishes external availability from local integrity. Registry timeouts, connection errors, rate limits, service errors, and malformed audit responses are retried once and then reported as deferred without blocking normal startup. Because a deferred audit is not recorded as successful, the next eligible startup retries it. Local failures such as an unreadable lockfile, an invalid staged lockfile, or a failed dependency application remain startup-blocking. The standalone `npm run audit:remediate` command remains strict and exits unsuccessfully for either category so explicit maintenance and automation can detect incomplete work.

The 7-day release delay applies to direct npm package updates selected by dependency sync and to all npm package versions proposed by audit remediation. Before changing the live checkout, LoopTroop resolves proposed package and lock files in a temporary directory, then validates the result with `npm ci --dry-run` under npm's normal peer-dependency rules. Incompatible direct releases are held while compatible candidates can still proceed; related candidates are reconsidered together so a supporting package can unlock a previously incompatible update. If npm rejects a registry-hosted tarball as a remote URL during a direct-update preview, LoopTroop holds only the triggering direct update and retries it on the next daily check; it never loosens npm's remote-package policy. A rejected URL from any host other than the configured npm registry remains an error. Audit remediation is all-or-nothing: if npm rejects the proposed graph, or proposes any package version that is too fresh or whose publish time cannot be verified, LoopTroop holds the entire `npm audit fix` attempt. Every held-package detail states its specific cause: an incomplete 7-day release-safety period with the exact eligibility timestamp, unavailable npm metadata, a non-comparable version, an incompatible peer dependency with npm's exact constraint, or a registry-tarball policy hold. Accepted proposals are applied with `npm ci`; if that fails, the previous package files and dependency graph are restored. Automatic maintenance never bypasses npm conflicts with `--force` or `--legacy-peer-deps`. OpenCode CLI upgrades use the same-major policy above; the v1 SDK dependency follows normal package maintenance.

## 4. Maintenance Commands

Run the individual maintenance steps directly when you need tighter control:

```bash
npm run deps:sync
npm run audit:remediate
npm run opencode:upgrade
```

Use one-run startup flags when you want to change `npm run dev` behavior:

```bash
LOOPTROOP_DEV_MAINTENANCE=1 npm run dev
LOOPTROOP_DEV_MAINTENANCE=1 LOOPTROOP_DEV_SKIP_DEPS=1 npm run dev
LOOPTROOP_DEV_MAINTENANCE=1 LOOPTROOP_DEV_SKIP_OPENCODE_UPGRADE=1 npm run dev
LOOPTROOP_DEV_MAINTENANCE=1 LOOPTROOP_DEV_FORCE_MAINTENANCE=1 npm run dev
npm run dev --lan
npm run dev --opencode-logs=all
```

These commands update the same maintenance timestamps used by opted-in startup gating. `deps:sync` and `audit:remediate` still respect `LOOPTROOP_DEV_SKIP_DEPS=1`; `opencode:upgrade` still respects `LOOPTROOP_DEV_SKIP_OPENCODE_UPGRADE=1`. The `LOOPTROOP_DEV_SKIP_*` and `LOOPTROOP_DEV_FORCE_MAINTENANCE` flags only affect `npm run dev` when maintenance is opted in, since it is otherwise skipped entirely.

### Scheduled Dependency Updates

Routine dependency updates are handled by Renovate rather than by local tooling, so the same policy applies whether or not any contributor happens to start the app. The configuration lives in `.github/renovate.json` and is validated in CI, because an invalid rule is ignored silently at runtime rather than reported.

| Policy | Setting |
| --- | --- |
| Merging | Nothing merges itself. Every Renovate pull request waits for a person, or an agent acting for one, to review and merge it |
| Schedule | Nightly between 00:00 and 06:00 |
| Release maturity | 7 days before a version is proposed |
| Security advisories | 2 days, raised outside the nightly schedule and even when the open pull request limit is reached. OSV is consulted as a second source for direct dependencies |
| Open pull requests | At most 10, not counting security fixes |
| Ships to users | Runtime dependencies and the frontend packages Vite bundles into the client share one pull request, patch and minor only |
| Dev tooling | Every other dev dependency (build, lint, test and type packages, TypeScript, Tailwind) shares one pull request, patch and minor only |
| CI and container | GitHub Actions updates and Dockerfile base-image digest refreshes share one pull request. Actions are pinned to commit SHAs and the base image to its digest |
| CI tools | Bun, pnpm, Yarn and both OpenCode test lanes share one pull request for patch and minor updates. Major updates stay separate per package and retain the major label |
| Toolchain | The build Node in `.nvmrc`, npm in `packageManager` and the Dockerfile base move together in one pull request. Workflows read `.nvmrc` with `node-version-file`, so nothing else needs editing |
| Node floor | `engines.node` moves on its own, to the newest Node release that has been out for 90 days in the same major |
| Major updates | One pull request each, except packages that have to move together: React with react-dom and their types, Vite with its React plugin, the Drizzle pair, Tailwind with its Vite plugin, node with npm, and families Renovate groups itself such as CodeMirror, Radix, ESLint and the artifact actions |
| Lockfile refresh | One weekly pull request covers the root lockfile and all five CI-tool lockfiles, Monday to Wednesday. It resolves against the registry as it stood 7 days earlier |
| Dependency dashboard | One issue listing every update Renovate knows about and why it has not shipped |

Renovate rebases its pull requests only when they conflict with `main`, so merging one no longer sets off a CI run for every other open one. `main` requires a branch to be up to date, so before merging a Renovate pull request that has fallen behind, tick the rebase box in its description and wait for its checks. Don't use GitHub's **Update branch** button: that commit isn't Renovate's, and Renovate stops maintaining a branch someone else has committed to.

Dependencies with additional constraints:

- **`drizzle-orm` and `drizzle-kit`** move together on the `rc` tag and stay exact-pinned. A global install re-resolves ranges on the user's machine and ignores the lockfile, so a loose range would ship an untested release candidate.
- **`@opencode-ai/sdk`** remains the transport dependency for OpenCode v1. Local dependency sync age-exempts it and can update it immediately; Renovate still proposes it in its own reviewed pull request under the ordinary seven-day maturity window. The OpenCode CLI is separate and uses the same-major opt-in upgrade path above. If an SDK update changes its server compatibility requirement, update the documented minimum OpenCode version in that pull request.
- **`esbuild`** gets its own pull request and stays exact-pinned, because `package.json` approves its install script by version. Update that approval in the same pull request.
- CI tools stay exact-pinned. Yarn stays on Classic because the install checks use its global-install channel. The OpenCode v1 and v2 manifests remain on their respective majors, even when their patch and minor updates share a pull request.
- **`@types/node`** is held below the next major so it cannot drift ahead of the supported runtime and hide use of newer APIs.
- **`typescript`** is held below 6.1 until `typescript-eslint` accepts a newer TypeScript in its peer range.

`npm audit` runs in CI as a report only and never applies fixes automatically; remediation is a reviewed change.

### How CI runs

CI runs once for each commit of a pull request and once for each push to `main`. A branch with no pull request yet runs nothing on push; `gh workflow run ci.yml --ref <branch>` starts a run on it. A pull request with a merge conflict runs nothing until the conflict is resolved, because GitHub makes no merge commit to test. A newer commit cancels a pull request's older run; a run on `main` always finishes.

- A merge is not tested twice. `main` only takes a pull request that is up to date and whose **Packaging** check passed, so a merge usually holds exactly the code that pull request's last run tested. On a push to `main`, the **Merge check** job asks the GitHub API whether that is so: the merged code matches the pull request's last commit, nothing under `.github` changed, that commit's newest run passed every job, and its coverage report has not expired. If it is, the run hands that coverage report to Codecov for the merge commit and skips everything else. Any other push, or an API error, gets a full run. A full run on `main` every Monday at 03:37 UTC refreshes the npm cache and the Windows test timings, and runs every test again in a new random order.
- The required **Packaging** check waits on every job except the Codecov upload and the advisory lane that tests the next Node major. It also reads every job's own result, because GitHub reports a matrix as passed when one of its legs never got a machine.
- Every Mac and Windows job, and the test matrix, waits for the quick Linux check **Install check (ubuntu)**, so a commit that cannot install fails there before it holds those machines.
- Each Windows test lane is split over two machines by the per-file times `main` recorded on its last full run, at most a week old, setup and imports included. The install check takes one copy of those times per run, so both halves split the same way. The lane passes only if both halves passed and together ran every test file exactly once.
- One Ubuntu lane runs the tests in a shuffled order, to catch tests that depend on running after another one. The job summary shows the seed and the command that reproduces the order.
- A job that GitHub never gave a machine to is re-run automatically, at most twice, unless a newer commit already replaced the run. Nothing that failed on its own is re-run; a gate that failed only because of such a job is re-run with it.
- `npm run dev` (or `npm run hooks` on its own) sets up a pre-push hook that runs `npm run lint` and `npm run typecheck` before every push that updates a branch. `git push --no-verify` skips it once. It leaves an existing `core.hooksPath`, and hooks of your own in `.git/hooks`, alone.

### CI security checks

CI tooling for Bun, pnpm, Yarn and OpenCode uses committed integrity lockfiles and disables third-party lifecycle scripts. Native binaries come from the verified optional packages and must run successfully before setup finishes. Tools use the normal PATH without trusted-executable directory overrides; Windows Bun and pnpm use their native binary directories, while OpenCode keeps its npm shim for the launcher regression tests. Container builds use npm bundled in the digest-pinned Node image and install production dependencies from the release lockfile with lifecycle scripts disabled.

Published-install checks install LoopTroop from live feeds. Their driver and tooling come from the workflow's immutable commit: weekly checks and channel repairs use current CI, while release-time checks use the release's workflow. Manual runs select a workflow branch or tag to reproduce a release driver or test a repair. Every leg uses the same commit within that ref's cache security scope, and the run summary records the release, driver commit, tooling commit and installed tool versions. Windows checks run under PowerShell so Chocolatey's Git dependency can upgrade without Git Bash holding its DLLs open. Only Windows PowerShell children rebuild their standard module paths; the installed CLI keeps the user's original environment. CLI startup captures output in private files and preserves the launcher's real exit status, with a three-minute deadline separate from the health wait. A timed-out launcher receives identity-guarded process-tree cleanup before the driver reports failure. OpenCode probes close each HTTP connection so the final survival check cannot reuse a stale readiness socket. Failed installers and starts retain redacted output and logs, and failed OpenCode probes report their cause and server diagnostics before cleanup. Generated-input tests exercise network trust boundaries in the ordinary test suite.

Artifact downloads use the pinned official GitHub action and fail on a digest mismatch. Python's standard library extracts the verified ZIPs only into the workspace or runner temporary directory. It rejects checkout-controlled destination symlinks, Windows alternate data-stream names and archive paths that would leave the destination, including through an existing symlink. This avoids the action's deprecated unzip dependency while preserving named and merged downloads. Credentialed jobs keep extraction code inside the workflow; read-only jobs share a local action. Python runs in isolated mode so repository files cannot replace its standard-library imports.

Pull requests run dependency review for runtime, development, and unknown dependency scopes. This includes frontend packages bundled into the application. A failed dependency review fails the required Verify check, and with it Packaging, and blocks the merge. A push to `main` is reviewed against the commit it replaced, unless it merges code a pull request run already reviewed.

Verify also audits every workflow and local action with [zizmor](https://docs.zizmor.sh/), pinned and checksum-verified like actionlint. It looks for template injection, credentials left in a checkout, overbroad permissions and dangerous triggers. Any finding fails the check unless `.github/zizmor.yml`, or a `zizmor: ignore` comment beside the line, excuses it with a reason. The audits that read other repositories' current state, such as a moved version tag or a newly published advisory, are switched off: they would fail an unrelated pull request on the day an upstream project releases, and Renovate moves those pins.

DeepSource's checked-in configuration declares JavaScript ES modules, matching the repository's runtime and ESLint settings. It retains the existing analyzers, test patterns and rule thresholds. After configuration changes land on main, check the analysis run's effective settings to confirm activation. If the run still reports CommonJS, update the JavaScript module-system setting in DeepSource's dashboard.

Selected read-only build and test jobs use StepSecurity Harden-Runner to record outbound connections in audit mode. Audit mode does not block connections. Publishing jobs and jobs with write tokens keep their existing credential boundaries. Container jobs and entire job matrices that include Linux ARM64 are excluded: the action's initialization runs before a step condition can skip it on an unsupported runner.

OpenSSF Scorecard reports repository supply-chain findings on pushes to main and on a weekly schedule. Its results are available in GitHub code scanning and the public Scorecard service. GitHub's existing CodeQL setup handles source scanning, and Renovate handles dependency updates. Scorecard also assesses repository policies and recent review history. LoopTroop requires pull requests and CI checks but does not require independent human approvals; the maintainer accepts those review-policy findings. AI reviews do not count as human approvals for Scorecard. The project has not enrolled for an OpenSSF Best Practices badge; this is also an accepted limitation. Historical scanner scores can lag the current setup, and the reviewed Scorecard version can miss successful scans when a pull request has more than 30 check runs.

V8 coverage runs with `npm run test:coverage` across all four Vitest projects. It measures application sources under `src/`, `server/`, and `shared/`, including the CommonJS launcher, and fails below 90% global line or 80% branch coverage. It writes LCOV and JSON summary files and prints a text report. Child-process coverage stays disabled because stopped or detached processes can leave incomplete profiles. CI collects coverage in the Ubuntu toolchain test lane, the required `Test (ubuntu-latest, toolchain floor)` check, which runs the suite once, and retains the reports for seven days. A separate Codecov job uploads LCOV with OIDC on pushes, manual runs, and pull requests from this repository; public-fork pull requests use Codecov's tokenless upload path. Codecov project and patch statuses are reported separately and are not required CI gates.

The authenticated project picker can browse local directories before attachment, including directories outside the daemon's working directory. Git discovery can read metadata outside a working tree for linked worktrees. These operations use the local user's permissions. Ticket-artifact access has separate containment checks; the project picker is not a filesystem sandbox.

### Vulnerability disclosure

LoopTroop welcomes private reports about security problems in the application, website, and related services. Report them through [GitHub Security Advisories](https://github.com/looptroop-ai/LoopTroop/security/advisories/new). Please do not open a public issue or include credentials, API keys, or tokens in a report. Include the affected version and platform, the impact, minimal reproduction steps, and relevant logs with secrets removed.

#### Research scope

This policy authorizes source review and testing of LoopTroop software only on systems, accounts, and data you control or have explicit permission from their owner to use. You may review the public source code and run a local copy with test data on those systems.

This policy does not authorize active testing of `looptroop.ovh`, its hosting or provider infrastructure, any hosted service, another provider's systems, or another person's LoopTroop installation. Reports about those assets are welcome; this policy does not give permission to probe them.

#### Research expectations

- Keep proof of concept work to the minimum needed to explain the issue. Do not disrupt services, violate another person's privacy, or modify or destroy data.
- Use only accounts and data you own or have explicit permission to use. If you encounter real user data or affect a real user or service, stop testing and report it privately without inspecting or copying more data.
- Report findings promptly through the private channel above. Give the maintainer a reasonable time to investigate and remediate before public disclosure. Do not use extortion.

The maintainer aims to acknowledge reports within a few days and will investigate and remediate on a best-effort basis. Timelines are not contractual. Researchers will be credited unless they ask to remain anonymous. LoopTroop has no bug bounty.

#### Safe Harbor

For good-faith research that follows this policy, LoopTroop maintainers authorize the testing described in the scope above with respect to applicable anti-hacking laws. They waive relevant terms of service and acceptable-use restrictions they control when those terms would prevent that research. They also waive anti-circumvention claims they control for research covered by this policy.

LoopTroop maintainers will not initiate or support legal action against a researcher for policy-compliant, good-faith research, including an accidental, good-faith violation of this policy. If a third party brings legal action against a researcher who followed the policy, the maintainers will clarify the authorization they provided, to the extent they control the relevant claims. This Safe Harbor applies only to claims controlled by the LoopTroop maintainers and does not bind independent third parties. Researchers remain responsible for complying with laws that apply to them.

The maintainers consider research conducted under this policy lawful, helpful to security, and conducted in good faith.

## 5. Scripts Reference

Run any of these with `npm run <name>`. This is the subset worth knowing, not the
full list: `package.json` currently declares far more, mostly the `verify:*`,
`build:*` and `release:*` families that the release pipeline drives. `npm run`
with no arguments prints all of them.

### Development Stack

| Script | Purpose |
| --- | --- |
| `dev` | Full stack: frontend, backend, OpenCode watcher, and dev preflight. **Standard start command.** In-app documentation links point at the hosted docs site. |
| `dev:app` | Frontend and backend only: no OpenCode watcher. Use when OpenCode is already running externally. Note: this bypasses the `predev` preflight (the `predev` hook only runs for `dev`), so dependency sync, npm audit, OpenCode upgrade, port-conflict cleanup, and the auto-generated `OPENCODE_SERVER_PASSWORD` / `LOOPTROOP_API_TOKEN` are skipped. Set those yourself when needed. |
| `dev:frontend` | Vite dev server only. |
| `dev:backend` | Backend Hono API server only. |
| `dev:opencode` | OpenCode watcher only. |

### Build And Preview

| Script | Purpose |
| --- | --- |
| `build` | Type-check, then build the client bundle and the server (`tsc -b && npm run build:client && npm run build:server`). The server half is what makes the daemon and the standalone executable possible. |
| `preview` | Serve the last production build locally for inspection. |

The frontend dev server pre-optimizes its complete declared browser dependency set before serving the app and disables browser storage of dev resources. This makes a process restart safe even when the browser restores a previously open LoopTroop tab: the restored document cannot retain an old React dependency graph while a lazy ticket workspace loads from the new process. The dependency policy is checked against production imports in the localized Vite configuration test.

### Operational Tools

| Script | Purpose |
| --- | --- |
| `predev` | Automatic dev preflight hook that runs before `npm run dev`. Usually invoked through `npm run dev`, not by hand. |
| `verify:published` | Install a **published** release from its real feed using the documented command, start it, check the health endpoint, and remove it again. Needs network access and a version that is actually published; for example, `-- --channel npm --version X.Y.Z` runs a channel, while `-- --plan --tier weekly` lists the legs without running any. The Published install smoke workflow normally drives this rather than a person. |
| `deps:sync` | Preview direct dependency updates with npm peer resolution, apply compatible releases with `npm ci`, hold conflicts, then refresh the daily-maintenance stamp. |
| `audit:remediate` | Preview the gated npm audit remediation in isolation, hold incompatible proposals, and apply accepted lockfiles with `npm ci`. |
| `opencode:upgrade` | Run only the OpenCode CLI upgrade step within the installed major when a stable target and supported install method are verified, then refresh the daily-maintenance stamp. |
| `diagnose:stall` | Generate a runtime diagnostics report under `tmp/diagnostics/`. |

### Tests And Code Quality

| Script | Purpose |
| --- | --- |
| `test` | Run all test projects once and exit. |
| `test:client` | Client tests only (`client-dom` and `client-node` projects). |
| `test:server` | Server tests only (`server-pure` and `server-integration` projects). |
| `test:watch` | Run all tests in watch mode. Useful during active development. |
| `typecheck` | Type-check the full project with `tsc --noEmit`. |
| `lint` | Lint the full project with ESLint. |

The artifact-extraction regression requires Python 3.9 or newer, available as `python3` or `python` on Windows.

`vitest.config.ts` defines four test projects:

- **`client-dom`:** React component tests that require a JSDOM environment
- **`client-node`:** client-side logic tests that do not need a DOM
- **`server-pure`:** server unit tests with no I/O or database
- **`server-integration`:** integration and process tests, including SQLite, CLI scripts and CI artifact extraction

Run `test:client` and `test:server` separately when you only want to validate one layer. Run `test` to validate both together.

### Database Schema Tools

| Script | Purpose |
| --- | --- |
| `db:generate` | Generate app DB migration artifacts for external tooling review. Alias for `db:generate:app`; normal app schema changes still need `server/db/schema.ts` and runtime bootstrap updates in `server/db/init.ts`. |
| `db:generate:app` | Generate app DB migration artifacts from the configured app database target. Verify output against `server/db/schema.ts` before committing. |
| `db:generate:project` | Generate project DB migration artifacts from `LOOPTROOP_PROJECT_DB_PATH`. |
| `db:push` | App DB push command retained for ad-hoc local experiments only; do not use as the normal app schema-change workflow. |
| `db:push:app` | Same as `db:push`; avoid for normal app schema changes because runtime bootstrap owns app DB creation/evolution. |
| `db:push:project` | Push schema changes directly to the project database target from `LOOPTROOP_PROJECT_DB_PATH`. |

The app database is runtime-bootstrapped by `server/db/init.ts`. The committed migration directory is not the source of truth for live app startup. Project DB work should use the explicit project scripts.

## 6. Environment Variables

| Variable | Purpose |
| --- | --- |
| `LOOPTROOP_FRONTEND_PORT` | Override frontend port; also drives the default frontend origin when `LOOPTROOP_FRONTEND_ORIGIN` is unset |
| `LOOPTROOP_FRONTEND_ORIGIN` | Override full frontend origin URL, for example `http://my-server:5173`; a valid explicit origin takes precedence over `LOOPTROOP_FRONTEND_PORT`, while an invalid value falls back to the default origin |
| `LOOPTROOP_BACKEND_HOST` | Backend bind host; defaults to `127.0.0.1` |
| `LOOPTROOP_BACKEND_PORT` | Override backend port |
| `LOOPTROOP_ALLOW_REMOTE_API=1` | Required before binding the backend to a non-loopback host; remote binds still require `LOOPTROOP_API_TOKEN` |
| `LOOPTROOP_PUBLIC_ORIGIN` | Current behavior: one browser-visible HTTPS origin for a reverse proxy; no credentials, path, query, or fragment. Use remote API opt-in and preserve the public Host. Does not change the bind address or trust forwarded headers |
| `LOOPTROOP_ALLOW_UNAUTHENTICATED=1` | Permit unauthenticated `/api/*` access only when no `LOOPTROOP_API_TOKEN` is configured; intended for local-only troubleshooting, never for use together with `LOOPTROOP_ALLOW_REMOTE_API=1` |
| `LOOPTROOP_API_TOKEN` | Optional token required by `/api/*`; `npm run dev` generates an ephemeral value when unset and the Vite dev proxy forwards it server-side |
| `LOOPTROOP_TRUST_PROXY=1` | Trust `x-forwarded-for` / `x-real-ip` for rate-limit buckets; leave unset unless a trusted proxy owns those headers |
| `LOOPTROOP_ENABLE_DEV_EVENT=1` | Enable the development-only ticket event injection route when paired with `LOOPTROOP_DEV_EVENT_TOKEN` |
| `LOOPTROOP_DEV_EVENT_TOKEN` | Required secret for the dev-event route when it is enabled |
| `LOOPTROOP_DOCS_ORIGIN` | Override the external documentation origin, for example a hosted preview deployment; defaults to `https://www.looptroop.ovh` |
| `LOOPTROOP_DEV_HOST` | Direct watcher fallback for LAN sharing; set to `1`, `true`, `0.0.0.0`, or a specific host/IP when not launching through `npm run dev --lan` |
| `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` | Vite's own variable, read by `npm run dev` and `vite preview`: comma-separated host names a reverse proxy forwards, beyond `localhost`, IP addresses and `*.ts.net`. A leading dot also allows subdomains. List only names you control |
| `LOOPTROOP_OPENCODE_BASE_URL` | Point LoopTroop at a specific OpenCode server |
| `LOOPTROOP_TRUSTED_EXECUTABLE_DIRS` | Absolute tool directories searched before OpenCode's canonical directories and `PATH`; see [tool lookup order](configuration.md#where-looptroop-looks-for-its-tools) |
| `OPENCODE_INSTALL_DIR`, `OPENCODE_DIR` | LoopTroop's absolute OpenCode directory hints; the first valid hint wins before the home installation. See [tool lookup order](configuration.md#where-looptroop-looks-for-its-tools) |
| `LOOPTROOP_CONFIG_DIR` | Override the app config directory |
| `LOOPTROOP_APP_DB_PATH` | Override the app database path directly |
| `LOOPTROOP_PROJECT_DB_PATH` | Project database target for explicit Drizzle project DB commands |
| `LOOPTROOP_DEV_MAINTENANCE=1` | Opt in to the daily dependency sync, npm audit remediation and OpenCode CLI upgrade during `npm run dev`; these are skipped by default because they rewrite `package.json`, the lockfile, or a globally installed CLI |
| `LOOPTROOP_DEV_SKIP_DEPS=1` | Skip automatic dependency sync and audit remediation during `npm run dev` |
| `LOOPTROOP_DEV_SKIP_OPENCODE_UPGRADE=1` | Skip the automatic local OpenCode CLI upgrade during `npm run dev` |
| `LOOPTROOP_DEV_FORCE_MAINTENANCE=1` | Bypass the once-per-day maintenance gate and force all startup maintenance checks now |
| `LOOPTROOP_OPENCODE_MODE` | Set to `mock` to use the mock adapter instead of a live OpenCode transport |
| `LOOPTROOP_OPENCODE_PERMISSION_MODE` | Set to `inherit` to skip setting `OPENCODE_PERMISSION='"allow"'` when `npm run dev` starts a managed OpenCode server; by default LoopTroop sets permissive mode automatically for local trusted sessions |
| `LOOPTROOP_OPENCODE_LOGS=all` | Direct watcher fallback for `npm run dev:opencode`; selects supported logging flags from the resolved CLI's `serve --help` output when it launches managed OpenCode |
| `LOOPTROOP_OPENCODE_LOG_DIR` | Optional OpenCode log directory used to enrich generic provider errors from an external or nonstandard OpenCode server; default lookup is `~/.local/share/opencode/log/` |
| `CHOKIDAR_USEPOLLING` | Governs both the frontend (Vite) and backend file watchers. Leave unset for auto-detection (native watching everywhere except WSL on a Windows-mounted drive). Set to `1` to force polling or `0` to force native watching |
| `OPENCODE_PASSWORD` | v2 Basic auth password; used when nonblank and passed exactly as provided |
| `OPENCODE_SERVER_USERNAME` | v1 Basic auth username; defaults to `opencode`. v2 always uses `opencode` |
| `OPENCODE_SERVER_PASSWORD` | v1 Basic auth password and v2 fallback when `OPENCODE_PASSWORD` is blank or unset; managed children get an ephemeral password only when both variables are blank or unset |

Default local service addresses:

| Service | Address |
| --- | --- |
| Frontend | `http://localhost:5173` |
| Backend | `http://127.0.0.1:3000` |
| Docs | `https://www.looptroop.ovh/docs/` (hosted externally) |
| OpenCode | `http://127.0.0.1:4096` |

Default port resolution and origin building are implemented in `shared/appConfig.ts`, which validates environment variables and provides fallback defaults for the local application services plus the external documentation origin.

When `LOOPTROOP_FRONTEND_ORIGIN` is not explicitly set, LoopTroop derives the frontend origin from `LOOPTROOP_FRONTEND_PORT`, defaulting to `http://localhost:5173`. If `LOOPTROOP_FRONTEND_ORIGIN` is set but cannot be parsed as a URL origin, LoopTroop ignores it and falls back to that derived default.

LoopTroop accepts API tokens through either `x-looptroop-token` or `Authorization: Bearer <token>`.

> [!IMPORTANT]
> Query-string credentials are not accepted, including on `/api/stream`. In the
> development stack, the Vite proxy injects `LOOPTROOP_API_TOKEN` as a header
> server-side, so native browser `EventSource` connections do not need access to
> the token. An installed browser instead sends its same-origin session cookie.
> An installed daemon's bearer token is the one it minted into `daemon.json`,
> not `LOOPTROOP_API_TOKEN`; see the [API Reference](api-reference.md) for both
> models side by side.

### Useful Health Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Backend availability, timestamp, and uptime |
| `GET /api/health/opencode` | OpenCode availability, protocol/version, and authentication advice without catalog discovery; retains `models: []` in live mode |
| `GET /api/models` | Models available from configured providers, with separate discovery errors |
| `GET /api/health/startup` | Startup storage/runtime snapshot used by the UI restore popup and mounted-drive warning surfaces |
| `POST /api/health/startup/restore-notice/dismiss` | Persist dismissal of the one-time startup restore popup |

## 7. API Rate Limits

The backend applies a global per-client rate limit to API routes. Read requests, normal write actions, and UI-state autosaves use separate buckets so frequent draft saves do not exhaust the workflow-action budget. Defaults are 200 reads/minute, 120 normal writes/minute, and 300 autosaves/minute per client. The lightweight `GET /api/health` liveness probe is exempt from the read bucket so the UI can distinguish rate limiting from an unreachable backend; authentication still applies. If a client exceeds another limit, the API returns `429` with a `Retry-After` response header in seconds. Wait for that interval before retrying requests or refreshing aggressively.

Forwarded client IP headers are ignored unless `LOOPTROOP_TRUST_PROXY=1` is set. This keeps local clients from bypassing limits by spoofing `x-forwarded-for`.

## 8. Project Git Hygiene

If `.looptroop` was already tracked before the project was attached, ticket startup is blocked with `INIT_LOOPTROOP_TRACKED`. This prevents nested or stale LoopTroop worktree data from being checked out into every new ticket worktree.

Clean that repository from the attached project root:

```bash
git rm --cached -r .looptroop
git commit -m "Stop tracking LoopTroop runtime data"
```

This removes LoopTroop runtime paths from the Git index without deleting the local runtime files from disk.

After cleanup, `git status --short .looptroop` should not show tracked `.looptroop` entries. Runtime files may still exist locally, but they should be ignored according to the project's saved policy unless **Nowhere** was chosen. Ticket worktree artifacts under `.ticket/**` are likewise excluded from future bead commits; they remain available to LoopTroop but are not intended for target repository branches.

Other ticket initialization errors from the Git hygiene check:

- `INIT_LOOPTROOP_EXCLUDE_FAILED`: LoopTroop could not apply the project's saved `.looptroop/` and `.ticket/` ignore policy. Check that the selected `.gitignore` or Git exclude destination is writable.
- `INIT_LOOPTROOP_TRACKED_CHECK_FAILED`: The `git ls-files` check itself failed. Verify that the attached project path is a valid, accessible Git repository.

## 9. Worktree Disk Cleanup

Over time `.looptroop/worktrees/` can grow large as completed and canceled tickets leave behind code checkouts, execution logs, and generated file artifacts.

Use the UI cleanup flow:

1. Open **Settings -> Projects** and click **Edit** on the project you want to clean up.
2. Click **Free Disk Space...** at the bottom-left, next to **Delete Project**.
3. Click **Calculate Size** to see the total size of the worktrees considered for cleanup.
4. Click **Delete Worktrees** to remove worktrees for completed and canceled tickets.

**Deleted:** temporary directories at `.looptroop/worktrees/<ticket>/` for tickets in the Completed or Canceled column, including code checkouts, execution logs, and AI-generated file artifacts.

> [!NOTE]
> **Current behavior.** Both **Free Disk Space** and CLI cleanup refuse to
> remove a worktree containing ignored files outside `.ticket` and `.looptroop`.
> This protects `.env` files and also keeps ignored dependencies and build output.
> Move or remove those files manually before retrying. An inspection failure
> also blocks removal. Explicit ticket or project deletion remains destructive.

Free Disk Space continues with eligible worktrees when
another worktree is protected or cannot be removed. The dialog stays open with
the skipped ticket IDs and reasons. Its result counts only removed worktrees;
the size preview includes protected worktrees and is not a promise of freed space.

A pre-start directory containing only LoopTroop's `.ticket`
skeleton is checked directly, so unrelated ignored files in the parent repository
do not block it. The same check runs immediately before removal. Any other
entry in that directory keeps it in place. A timed-out Git removal is reported
as incomplete, without recursively deleting a directory that Git may still be
using.

LoopTroop restores owner removal permissions before deleting each eligible worktree. This handles project-agnostic read-only outputs such as dependency caches, downloaded toolchains, generated directories, and language package caches without requiring ecosystem-specific cleanup settings. Symlinks are removed without changing or traversing their external targets. Files owned by another operating-system user or protected by ACLs, immutable flags, or equivalent platform controls may still require the underlying ownership or protection to be corrected.

**Preserved:**

- project source code and normal repository files
- active, queued, and draft ticket worktrees
- ticket records in the dashboard, including title, description, and status

Startup recovery and cleanup have different boundaries. An orphan YAML temp
without a matching proof or a torn whole-file JSONL temp is warned about and
left unpromoted. Only an in-progress fallback whose `.recovery` ownership or
completeness cannot be verified raises `RECOVERY_BLOCKED` and stops startup;
the affected files and diagnostic remain available at that point. `CLEANING_ENV`
then removes its selected resources under `runtime/`, including `runtime/tmp/`
and `runtime/execution-setup/`, recursively without inspecting every sidecar
for recovery ownership, and **Delete Worktrees** removes the entire eligible
worktree. The persistent Manual QA SQLite lock database is outside those
transient roots and is not unlinked by cleanup or recovery code.

> [!NOTE]
> **Current behavior.** Whole-file JSONL recovery requires a matching
> byte-length and SHA-256 proof, including for an empty collection. Unproved
> temporary files remain available for inspection. Recovery checks every path
> component before filesystem operations and reports paths in the spelling
> supplied by the caller, including platform-specific path aliases.

> [!NOTE]
> **Current behavior.** Manual QA workspace decisions serialize their Git
> mutations. A repeated quarantine copy reuses an identical backup; different
> content gets an action-specific retry destination, recorded in the receipt
> and event. Comparison uses bounded buffers so large files do not need to fit
> in memory. Existing backup content is preserved.
> The opened file identity is checked before and after comparison; replacing a
> path during the check cannot make a different file count as an identical backup.

## 10. Diagnostics

> [!NOTE]
> **Current behavior.** The Node check in the doctor's JSON report includes
> `node.version`. Automation can read the embedded runtime version from that
> field without parsing the human-readable detail. Existing check names stay
> unchanged.

> [!NOTE]
> `diagnose:stall` is a **checkout-only** tool. It lives in `scripts/`, which the
> published package does not ship, so an installed LoopTroop has no such command.
> From an installed copy, use `looptroop doctor`, `looptroop status --json` and
> `looptroop logs -f`; see [Runtime Diagnostics](diagnostics.md).

If the UI feels slow, tickets disappear after refresh, or the app appears to stall, run the diagnostic command while `npm run dev` is still running:

```bash
npm run diagnose:stall
```

The report is saved as `tmp/diagnostics/runtime-stall-<timestamp>.log` and includes endpoint latency, backend/frontend/OpenCode activity, trend-wide whole-system CPU/RSS/I/O consumers, pressure-stall metrics, SQLite/WAL state, attached project health, active sessions, Git responsiveness, and optional focused ticket runtime artifact sizing.

Useful options:

```bash
npm run diagnose:stall -- --sample-ms 5000
npm run diagnose:stall -- --timeout-ms 8000
npm run diagnose:stall -- --trend-ms 0
npm run diagnose:stall -- --trend-ms 120000 --trend-interval-ms 1000
npm run diagnose:stall -- --ticket-path /path/to/worktree/.ticket
```

For the full diagnostics guide, including the runtime report plus blocked-error and structured-retry surfaces, see [Runtime Diagnostics](diagnostics.md).

> [!NOTE]
> **Current behavior.** The diagnostic command and provider-error
> enrichment remain bounded diagnostic surfaces. Complete DEBUG/history reads
> are separate, action-triggered operations and report native cursor expiry or
> complete-read failures instead of silently returning a partial or empty
> history.

## 11. OpenCode Reachability

Symptoms:

- the model list in the UI is empty
- ticket logs show connection errors
- phases that need a model block before drafting, setup, or execution

For an empty or still-loading model list, use Configuration's
[reload icon beside AI Models](configuration.md#configuration-dialog-behavior).
It can recover the initial read without a browser reload; rejected reloads show
the cause.

Checks:

When using `npm run dev`, port resolution and basic auth are handled automatically. The checks below apply when OpenCode is still unreachable after startup or when running the backend outside of `npm run dev`.

> [!NOTE]
> **An installed daemon does not need step 1.** It adopts a running OpenCode or
> starts and supervises one itself. See
> [OpenCode is managed for you](#opencode-is-managed-for-you). Step 2's
> `X-LoopTroop-Token` is also the wrong credential there: an installed daemon
> mints its own into `daemon.json`.

1. Ensure OpenCode is running: `opencode serve`. Start it with the same `OPENCODE_PASSWORD` the backend has: without one, OpenCode v2 makes up a new password at every start, and the backend cannot sign in (see step 4).
2. Ping the backend health endpoint: `curl http://127.0.0.1:3000/api/health/opencode`. If you configured `LOOPTROOP_API_TOKEN`, include `-H "X-LoopTroop-Token: $LOOPTROOP_API_TOKEN"`.
3. If OpenCode is on a non-default port, set `LOOPTROOP_OPENCODE_BASE_URL`, for example `export LOOPTROOP_OPENCODE_BASE_URL=http://127.0.0.1:4097`.
4. For an external server with Basic auth, configure matching credentials in LoopTroop's environment. v2 uses username `opencode` and `OPENCODE_PASSWORD` (falling back to `OPENCODE_SERVER_PASSWORD`); v1 uses `OPENCODE_SERVER_USERNAME` and `OPENCODE_SERVER_PASSWORD`.
5. If LoopTroop only records generic provider failures, inspect the newest files under `~/.local/share/opencode/log/` or point `LOOPTROOP_OPENCODE_LOG_DIR` at the external server's log directory so LoopTroop can enrich those errors.

## 12. Watcher and WSL Performance Notes

Both the frontend (Vite) and backend watchers prefer native file watching on normal local filesystems: Linux (including a remote VPS), macOS, and native Windows all use fast native OS file-system events by default. Polling is only enabled automatically when it is required: a WSL runtime whose workspace lives on a Windows-mounted drive such as `/mnt/c/...`, where native watching is unreliable.

> [!NOTE]
> Earlier versions forced polling for the frontend on every platform, which wasted CPU and added refresh latency on native Linux/macOS/Windows (most noticeable on remote hosts). Both watchers now share a single OS-agnostic decision (`resolveWatchPollingDecision()` in `shared/wslPerformance.ts`) so native watching is used everywhere unless polling is actually needed.

If your environment still misses file changes, force polling for the run (applies to both watchers):

```bash
CHOKIDAR_USEPOLLING=1 npm run dev
```

You can also force native watching off a mounted drive with `CHOKIDAR_USEPOLLING=0`; an explicit value always overrides the auto-detection in either direction.

### Windows-Mounted Drive Warning (WSL Users Only)

If you run LoopTroop inside Windows Subsystem for Linux (WSL), ensure that your attached target projects (and, if you are working from a checkout, the checkout itself) reside on the native Linux file system (e.g., under `/home/username/...` or another path in `\wsl$`). The project half of this applies to an installed LoopTroop too.

> [!WARNING]
> **Avoid Windows-mounted drives (like `/mnt/c/...` or `/mnt/d/...`) in WSL.**
>
> Keeping attached projects (or a LoopTroop checkout) on Windows-mounted drives severely degrades disk I/O performance. This slows down Git operations, codebase scanning, and test execution. It also disables native file-watching, forcing a fallback to chokidar polling (`CHOKIDAR_USEPOLLING=1`). For optimal performance, always store your workspaces and repositories inside the Linux home directory.

The path detection logic is implemented in `shared/wslPerformance.ts`, which exports `isWslWindowsMountPath()` to identify Windows-mounted paths, `resolveWatchPollingDecision()` to choose native watching vs. polling for both the frontend and backend watchers, and `buildWslAppMountedDriveWarning()` / `buildWslProjectMountedDriveWarning()` to generate targeted performance warnings.

When LoopTroop detects these mounted-drive paths, it surfaces the warning in two places: the startup UI warns when the LoopTroop app itself lives on a Windows-mounted drive, and project attachment warns when the target repository is mounted there.

## 13. Audit Warnings

`npm audit --omit=dev` should be clean. A full `npm audit` can still report dev-only findings through transitive development tooling:

- `drizzle-kit` stable still depends on deprecated `@esbuild-kit/*`, which brings an older `esbuild`. The upstream issue is tracked here: [drizzle-team/drizzle-orm#3067](https://github.com/drizzle-team/drizzle-orm/issues/3067).

Do not run `npm audit fix --force` as routine maintenance for these warnings. The current forced fix path proposes a breaking `drizzle-kit` downgrade and does not represent a safe application hardening change.

## Related Docs

- [Installation](installation.md): every channel, upgrading, uninstalling, and the development checkout
- [CLI Reference](cli.md): every command an installed LoopTroop has
- [Getting Started](getting-started.md)
- [System Architecture](system-architecture.md)
- [Runtime Diagnostics](diagnostics.md)
- [OpenCode Integration](opencode-integration.md)
