# Beads & Execution

> [!IMPORTANT]
> **TL;DR** - LoopTroop does not hand an entire feature to one long coding chat. It first turns the approved PRD into small, dependency-ordered beads, then runs those beads one at a time in an isolated worktree with bounded retries, safe reset/recovery, structured completion markers, and explicit runtime-setup handoff.

Beads are LoopTroop's execution units. They are the bridge between the approved PRD and the live coding loop: small enough to keep context narrow, but structured enough to encode dependency order, file scope, verification intent, retry history, and durable recovery metadata.

The canonical bead model lives in `server/phases/beads/types.ts`. Runtime scheduling lives in `server/phases/execution/scheduler.ts`. The coding loop is split between `server/phases/execution/executor.ts` and `server/workflow/phases/executionPhase.ts`. The setup handoff immediately before coding lives in `server/workflow/phases/executionSetupPhase.ts`, `server/phases/executionSetupPlan/types.ts`, and `server/phases/executionSetup/types.ts`.

LoopTroop implements only part of the broader "beads" idea popularized by Steve Yegge. Its implementation is intentionally pragmatic: deterministic scheduling, small coding slices, strong retry/reset semantics, and durable workflow artifacts.

> [!NOTE]
> **Current behavior.** The start-checkpoint ordering and restart/retry
> recovery described on this page are current. LoopTroop records the bead's
> reset anchor before publishing `in_progress`; if that checkpoint cannot be
> persisted, the bead stays pending and execution does not begin.
> Retry can reattempt that pending bead without a reset because no execution
> started. An already-started bead still needs its recorded reset anchor.
> If the start timestamp and anchor were saved but the status write failed,
> Retry can reset that checkpointed pending bead before trying again. Ordinary
> recovery resets only when safe, while a step-cap conflict can refuse a
> destructive reset and leave the bead blocked with its edited config and
> sidecar intact. A later bead can continue without a fresh cap when no
> destructive reset is needed and valid marker evidence keeps the root config
> out of delivery.

---

## 1. Where This Page Fits

This page starts at the point where beads are already expanded into execution-ready records and reviewed by a human. The earlier beads planning loop (`DRAFTING_BEADS` -> `COUNCIL_VOTING_BEADS` -> `REFINING_BEADS` -> `VERIFYING_BEADS_COVERAGE` -> `EXPANDING_BEADS`) is covered mainly in [Ticket Flow](ticket-flow.md) and [LLM Council](llm-council.md).

Beads coverage logs name the candidate version and coverage check, report the
gap count, and distinguish audit prompts from gap-resolution revisions.
Response attempts have a separate counter. Reconnecting to an existing
session keeps the same check number; see
[Coverage Control](ticket-flow.md#_3-7-coverage-control) for the limits.

An AI gap fix requested from blueprint approval is labeled
`manual coverage fix N` in the log, with revision and audit response attempts. Its number stays
separate from the automatic coverage check limit, including on reconnection.
Its coverage check number has no `of Y` denominator.

What this page focuses on:

- the final approved bead shape
- how beads are stored, edited, and approved
- how approved beads hand off into execution setup
- how the coding scheduler, retry loop, and recovery paths work
- which artifacts and APIs expose execution state

---

On a [Fast Track](configuration.md#fast-track) ticket the plan comes from one call to the main implementer (`PROM_FAST_TRACK_PLAN`). It has no PRD behind it, so `prdRefs` is empty, and it skips the council vote, refinement, coverage check and expansion, so target files are empty too. You review and approve it on the same screen.

## 2. What An Approved Bead Contains

A bead is the smallest unit LoopTroop will schedule for coding. It carries enough structure to drive execution without forcing the coding model to infer its own work order.

### Current Bead Shape

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Stable bead identifier |
| `title` | `string` | Short execution title |
| `prdRefs` | `string[]` | PRD epic/story references that justify the bead |
| `description` | `string` | Full coding task description |
| `contextGuidance` | `{ patterns: string[]; anti_patterns: string[] }` | Local implementation guardrails |
| `acceptanceCriteria` | `string[]` | Completion requirements |
| `tests` | `string[]` | Verification intent in prose |
| `testCommands` | `CommandSpec[]` | Explicit process or shell command records the coding agent may adapt to repository evidence; may be empty |
| `testCommandReason` | `string?` | Required visible explanation when `testCommands` is empty; omitted otherwise |
| `priority` | `number` | Deterministic execution order among runnable beads |
| `status` | `'pending' \| 'in_progress' \| 'done' \| 'error'` | Runtime state |
| `issueType` | `string` | Task, bug, chore, or similar |
| `externalRef` | `string` | Parent ticket reference |
| `labels` | `string[]` | Planning labels |
| `dependencies` | `{ blocked_by: string[]; blocks: string[] }` | Dependency graph edges |
| `targetFiles` | `string[]` | Expected repository or external file targets; explicitly empty when no files are targeted |
| `failedIterationNotes` | `BeadNoteEntry[]` | Append-only notes produced when an implementation iteration fails |
| `userRetryNotes` | `BeadNoteEntry[]` | Append-only user guidance supplied through Retry with extra note... |
| `finalizationFailureNotes` | `BeadNoteEntry[]` | Append-only local commit/finalization diagnostics |
| `iteration` | `number` | Current execution attempt number |
| `createdAt` | `string` | ISO timestamp set when beads are approved |
| `updatedAt` | `string` | ISO timestamp |
| `completedAt` | `string` | Completion timestamp |
| `qaOrigin` | `ManualQaBeadOrigin \| null` | Typed Manual QA provenance for QA-fix beads; absent or `null` for ordinary planned beads |
| `startedAt` | `string` | First-start timestamp, preserved across retries |
| `beadStartCommit` | `string \| null` | Git snapshot used for reset/retry |

### External and empty file targets

A bead can target files in any folder the operating system permits, including files outside the repository. During approval and execution, a bead with absolute paths or paths that escape the repository shows an **External files** warning and those paths. The warning combines written-path checks with server checks of existing files or their nearest existing parent. This catches repository-relative symbolic links that lead outside the worktree, including targets not created yet. Absolute paths inside the repository, home-like names beginning with `~`, and paths that cannot be resolved safely may also trigger a conservative warning. If the worktree has been removed, the warning uses the written path alone. The filesystem can change after the check, so the marker is a disclosure rather than an access boundary. Approving the bead includes those targets; there is no folder allowlist, separate permission step, or read-only external mode. The agent may read, create, modify, or delete ordinary external files. Existing protections for the original checkout, managed LoopTroop state, and Git delivery still apply.

External changes are not included in repository Git recovery. Retry, cancellation, or failure may leave them in place; LoopTroop does not create automatic external backups. An explicit `targetFiles: []` is valid for work that targets no files. Missing or malformed target lists are rejected rather than silently treated as an intentional empty list. A target must be one non-blank path without control characters or line separators; a multiline scalar is rejected rather than split into guessed paths. A ticket that finishes with no repository changes proceeds through normal verification and cleanup without an empty commit or PR.

### Why These Fields Matter At Runtime

- **Planning fields** (`prdRefs`, `description`, `acceptanceCriteria`, `tests`, `testCommands`, `testCommandReason`, `targetFiles`) keep each coding session narrow without inventing an automated command where none is appropriate.
- **Graph fields** (`priority`, `dependencies`) let the scheduler choose work deterministically instead of letting the model decide its own sequence.
- **Recovery fields** (`status`, `iteration`, the three typed note histories, `startedAt`, attempt-level `updatedAt`, `completedAt`, `qaOrigin`, and `beadStartCommit`) make retries durable across resets, backend restarts, blocked-error recovery, and Manual QA follow-up work without mixing distinct failure sources.

`testCommands` uses structured `CommandSpec` records. A process command names
its `program` and `args`; a shell command names its `shell` and `script`. The
record can also carry a repository-relative `cwd`, environment values, and a
timeout. Bead producers emit these fields explicitly: a bare command string is
never guessed into a shell invocation. When no command is appropriate, keep the
list empty and provide the visible `testCommandReason`.

### Example Bead

```json
{
  "id": "auth-refresh-token-rotation",
  "title": "Implement refresh-token rotation",
  "prdRefs": ["EPIC-AUTH", "STORY-SESSION-2"],
  "description": "Add refresh-token rotation and invalidation on reuse.",
  "contextGuidance": {
    "patterns": ["Reuse the existing session repository abstraction"],
    "anti_patterns": ["Do not introduce a second token storage format"]
  },
  "acceptanceCriteria": [
    "Refresh tokens rotate on successful refresh",
    "Reused refresh tokens invalidate the session family"
  ],
  "tests": [
    "Cover normal refresh flow",
    "Cover reused refresh token invalidation"
  ],
  "testCommands": [
    {
      "mode": "process",
      "program": "npm",
      "args": ["run", "test:server"],
      "cwd": ".",
      "env": {}
    }
  ],
  "priority": 3,
  "status": "pending",
  "issueType": "task",
  "externalRef": "AUTH-12",
  "labels": ["epic:auth", "story:sessions"],
  "dependencies": {
    "blocked_by": ["session-store-foundation"],
    "blocks": ["api-refresh-endpoint"]
  },
  "targetFiles": [
    "server/auth/sessionStore.ts",
    "server/routes/auth.ts"
  ],
  "failedIterationNotes": [],
  "userRetryNotes": [],
  "finalizationFailureNotes": [],
  "iteration": 1,
  "createdAt": "",
  "updatedAt": "2026-04-23T09:00:00.000Z",
  "completedAt": "",
  "startedAt": "",
  "beadStartCommit": null
}
```

---

## 3. Storage, Editing, And Approval Semantics

The editable bead plan for a ticket is stored as JSONL under:

```text
.ticket/beads/<flow>/.beads/issues.jsonl
```

- **`flow`** defaults to the ticket base branch when not provided.
- The format is line-oriented JSONL, but the runtime reads it as a bead array.
- `GET /api/tickets/:id/beads` returns every row that parsed successfully, exposes the exact on-disk hash in `X-Content-Sha256`, and still succeeds when other lines are damaged.
- `GET /api/tickets/:id/beads/raw` returns the exact stored JSONL text plus parsed rows and line diagnostics for repair-oriented editors.
- `PUT /api/tickets/:id/beads` rewrites the entire file atomically, but only while the ticket is in `WAITING_BEADS_APPROVAL`.

### Partial Reads, Raw Reads, And Guarded Saves

Bead reads are intentionally repair-friendly rather than all-or-nothing.

- A malformed line is a JSONL line that did not parse as JSON.
- An unrepresentable line is valid JSON that the structured bead editor cannot round-trip as a bead row.
- `GET /api/tickets/:id/beads` returns the rows that parsed and reports the bad line numbers through `X-Malformed-Line-Count`, `X-Malformed-Lines`, `X-Unrepresentable-Line-Count`, and `X-Unrepresentable-Lines`.
- The `...-Count` headers are exact. The `...-Lines` headers contain file line numbers, count blank lines, and are capped to the first 50 entries so a badly damaged tracker does not overflow response headers.

The raw read exposes the full repair payload:

```json
{
  "content": "{\"id\":\"B-1\"}\n{\"id\": \"B-2\", \n",
  "items": [{ "id": "B-1" }],
  "malformedLines": [2],
  "unrepresentableLines": []
}
```

`content` is the exact JSONL as stored. `items` contains only the rows that parsed. This matters because rebuilding the file from `items` alone would silently delete damaged or unrepresentable lines instead of letting a person repair them in place.

> [!NOTE]
> **Current behavior.** The JSONL editor sends `{ beads, sourceLines }` in
> the request body instead of putting source positions in `X-Source-Lines`.
> This keeps large plans within HTTP header limits. `sourceLines` contains one
> strictly increasing positive safe integer per row. The server uses these
> positions only for diagnostics, never to invent or rewrite source text.
> Structured clients may still send a bead array without source positions.
> Canonical fields take precedence over their aliases, including an explicit
> empty value. Submitted edits reject unknown statuses and invalid dependency
> edges rather than silently turning them into runnable work.
> Unknown statuses already stored in the tracker also block approval and
> structured saves. Their original values remain available in the JSONL tab
> for repair; recognised aliases still normalize normally.
> Approval also rejects records missing `status` or `priority`; it does not
> invent defaults for incomplete executable work.

> [!NOTE]
> **Current behavior.** The structured editor gives each process argument
> its own text field. Spaces, newlines and empty arguments stay literal; the
> editor does not split them into shell words. List fields have numbered
> accessible names within their groups.
> Command labels distinguish the bead number from the command item number.

Unknown top-level and dependency keys are retained during canonicalization and
save.

The canonical dependency edge is `dependencies.blocked_by`. The server derives
`blocks` from those authoritative edges and validates missing references and
cycles before writing. The input alias `dependencies.blockedBy` is normalized
into the canonical shape without creating a second stored contract.

> [!NOTE]
> **Current behavior.** Cycle errors name the dependency path. Readers
> fill missing nested collection fields before checking a stored row, while
> submitted edits must still supply their authoritative dependency list.

Read-only runtime projections keep valid rows when a tracker is damaged and
expose the affected lines in `runtime.beadsDiagnostics`. The board and
workspace show a repair warning and suppress completion percentages while that
diagnostic is present, so damaged data cannot look complete.

> [!NOTE]
> **Current behavior.** An unreadable or unsafe tracker adds a `readError`
> to `runtime.beadsDiagnostics` instead of hiding the whole ticket board. The
> warning also suppresses completion percentages. Execution and checklist
> generation still require a valid authoritative tracker.

Saving is hash-guarded once a tracker already exists. `PUT /api/tickets/:id/beads` requires `X-Content-Sha256` on edits to an existing plan, returns `428` when the header is missing, and returns `409` when the hash is stale. A first write to a missing tracker needs no hash because there is nothing to overwrite. The optional `X-Edit-Surface` request header records whether the save came from the JSONL tab (`jsonl`) or the structured editor (`structured`, including the default when the header is missing or unrecognized). The approval draft keeps its immutable base hash through autosave, refetch, edit, reload, save, and approve; a stale write never retags the open draft.

Now, `X-Edit-Surface` is optional only for clean plans. Repairing
a stored plan with malformed or unrepresentable rows requires
`X-Edit-Surface: jsonl` and the current content hash. Other surfaces receive
`422` with `error: "Damaged bead plan must be repaired in JSONL mode"`,
`details: "The structured editor cannot preserve every stored row."`, and
the `malformedLines` and `unrepresentableLines` arrays. No file is written.
Use the JSONL editor to repair every reported row before saving again.

> [!NOTE]
> **Current behavior.** Saves retain the draft's original hash, while
> approval uses the hash of the current fetched plan. A failed request for
> optional UI-state data does not prevent approval of a loaded, valid plan.
> Editing stays disabled until the artifact hash has loaded, and a draft
> without that baseline cannot be saved. Successful saves return the canonical
> records and JSONL with their matching hash, so the editor shows what was
> actually written rather than retaining the pre-normalized draft. Approval
> checks the acceptance-criteria, test and target-file arrays used during coding.
> Authoritative reads reject duplicate bead IDs and malformed nested Manual QA
> evidence; unknown command metadata is retained.

> [!NOTE]
> **Current behavior.** YAML formatting repairs preserve valid canonical
> answers beside aliases and leave literal text inside list-item block scalars
> unchanged, including nested sequences and standalone scalar markers. A valid
> folded answer keeps its text when a sibling needs repair. Repairs do not choose
> one answer over another or invent text.

Input aliases are normalized to the canonical `dependencies.blocked_by` form,
which is the only dependency spelling written to JSONL.

### What Saving A Beads Edit Really Does

Saving the beads plan is not a cosmetic UI action. It is a workflow mutation with downstream consequences:

1. the canonical JSONL file is replaced atomically
2. the beads approval snapshot is refreshed
3. a `user_edit_receipt:beads` artifact is appended with before/after hashes
4. execution-setup state is cleared so stale setup assumptions cannot survive a changed bead plan

That invalidation is important. If the execution blueprint changes, any previously drafted setup-plan assumptions may no longer be valid, so LoopTroop forces setup to be regenerated/reapproved from the updated bead plan.

### Approval Gate Behavior

`WAITING_BEADS_APPROVAL` is the last human gate before execution-band work begins.

- Approval is hash-guarded against the exact reviewed content.
- `POST /api/tickets/:id/approve-beads` returns `422` when the saved tracker is damaged or when the plan cannot be approved as written, such as a bead that leaves `testCommands` empty without the required visible `testCommandReason`.
- If unresolved coverage gaps remain, `Fix gaps with AI` runs one fresh semantic-blueprint revision and coverage check; when the blueprint changes, expansion reruns so the approval plan and content hash are refreshed.
- The approved bead set becomes the authoritative execution plan consumed by pre-flight and coding.
- After approval, the coding agent does **not** receive the full plan every time. It receives the active bead plus narrow runtime context for that bead iteration.

---

## 4. The Handoff Between Beads And Coding

Approved beads do not go straight into `CODING`. They first pass through a deterministic execution-band handoff:

| Phase | Purpose |
| --- | --- |
| `WAITING_BEADS_APPROVAL` | Human approval of the expanded execution plan |
| `PRE_FLIGHT_CHECK` | Deterministic readiness checks against the worktree, dependency graph, Git/GitHub integration, and coding-agent capability |
| `GENERATING_EXECUTION_SETUP_PLAN` | Read-only drafting or regeneration of the runtime setup contract, with live logs and versioned artifacts |
| `WAITING_EXECUTION_SETUP_APPROVAL` | Human review of the runtime setup contract |
| `PREPARING_EXECUTION_ENV` | Temporary-only runtime preparation and reusable profile generation |
| `CODING` | Bead-by-bead coding with retries, resets, and checkpoint recovery |
| `RUNNING_FINAL_TEST` | Whole-change validation after all beads are done |
| `INTEGRATING_CHANGES` | Prepare the final integrated change set |
| `CREATING_PULL_REQUEST` | Draft and publish the delivery PR |
| `WAITING_PR_REVIEW` | Wait for a merge or finish-without-merge outcome |
| `CLEANING_ENV` | Remove temporary execution artifacts |

`BLOCKED_ERROR` can interrupt any of the execution-band phases above.

---

## 5. Execution Setup Is Part Of The Execution Story

The current runtime no longer treats setup as a loose list of `commands`, `environment_variables`, and `tool_cache` entries. The setup contract is now split into two distinct artifacts:

| Artifact | Produced in | Purpose |
| --- | --- | --- |
| `execution_setup_plan` | `GENERATING_EXECUTION_SETUP_PLAN`, then `WAITING_EXECUTION_SETUP_APPROVAL` | Versioned generated candidate followed by a separate human-reviewed approval copy describing whether setup is needed and, if so, which temporary steps are allowed |
| `execution_setup_profile` | `PREPARING_EXECUTION_ENV` | Machine-validated runtime profile describing the environment that coding and final test should reuse |

### 5.1 Approved Setup Plan Shape

The setup plan is an approval artifact, not the final runtime state. Its key fields are:

- **`readiness`**: `status`, `actionsRequired`, evidence, and remaining gaps
- **`tempRoots`**: approved temporary directories the setup phase may use
- **`workspaceInputs`**: approved ignored or untracked files and directories materialized from the original checkout into the ticket worktree before setup commands run
- **`steps`**: ordered setup steps with `commands`, `required`, rationale, and cautions
- **`projectCommands`**: discovered full-project command families (`prepare`, `testFull`, `lintFull`, `typecheckFull`)
- **`qualityGatePolicy`**: default policy later coding beads should follow
- **`cautions`**: user-facing warnings or assumptions

This matters because the setup gate is explicitly allowed to conclude that the environment is already ready. In that case, the plan can be approved with zero setup steps and the next phase mostly becomes verification plus profile emission.

### 5.2 Runtime Setup Profile Shape

For a `Ready` result, the setup profile is the durable runtime contract that later phases reuse. It records:

- **`bootstrapCommands`** actually used during setup
- **`toolingProbeCommands`** used to verify the prepared runtime
- optional **`toolRequirements`** evidence showing provisioning attempts or safe failure reasons
- **`reusableArtifacts`** such as `.ticket/runtime/execution-setup/run`
- **`projectCommands`** and **`qualityGatePolicy`** for later commands
- **`cautions`** copied forward for visibility

When setup provisions tooling, LoopTroop expects reusable runtime artifacts under `.ticket/runtime/execution-setup/**`, commonly including:

- `.ticket/runtime/execution-setup/env.sh`
- `.ticket/runtime/execution-setup/run`
- `.ticket/runtime/execution-setup-profile.json`

Final testing reuses this validated runtime wrapper instead of rediscovering the environment from scratch.

The setup agent may instead return `Blocked` when at least one required check genuinely fails. That profile remains diagnostic evidence in the setup report and is not activated for coding or final testing. Its top-level status and profile status must agree, `Ready` requires every declared check to pass, and `Blocked` requires at least one declared failure.

### 5.3 What Setup Is Allowed To Do

`PREPARING_EXECUTION_ENV` is deliberately narrow:

- it must respect the approved setup plan first
- it may use only the ignored or untracked files and directories listed in the approved workspace inputs
- it should verify readiness before running bootstrap commands
- it may prepare temporary-only tooling under LoopTroop-owned runtime paths
- it must not quietly leave committable project changes behind
- it may use setup-scoped online lookup (`websearch` / `webfetch`) when local metadata is insufficient to resolve a required launcher or version

Beads coverage checks whether the semantic blueprint covers the approved PRD. Test commands remain project-agnostic structured `CommandSpec` values and may use repository-native tools, standard platform utilities, or verify files and behavior that an earlier bead creates. Producers make the program and arguments, or the shell and script, explicit; a bare command string is not guessed. Runtime setup separately checks that launchers required by the approved plan are available or provisions them under the temporary setup paths.

When temporary tooling needs a prepared environment, the setup agent creates `.ticket/runtime/execution-setup/env.sh` and `.ticket/runtime/execution-setup/run`. LoopTroop validates or safely recovers that canonical wrapper, records it in the accepted profile, and routes independent tooling probes, workspace probes, Git-hook checks, coding verification, and later project commands through it without reloading a login profile.

This is why the setup phase belongs in the Beads & Execution story: it is the controlled runtime bridge between an approved plan and a safe coding loop.

LoopTroop validates approved workspace inputs before copying them. Paths must stay inside the original checkout, must exist there with the declared ignored or untracked status, and cannot target Git or LoopTroop internals. Directory inputs are recursive and have no size limit. Existing tracked ticket files are never replaced. Materialized inputs remain setup-only and are excluded from ticket commits.

---

## 6. Scheduler Rules And Bead Lifecycle

LoopTroop keeps scheduling intentionally simple and deterministic.

### Bead Status Meanings

| Status | Meaning |
| --- | --- |
| `pending` | Planned and eligible for future scheduling |
| `in_progress` | Selected by the coding loop |
| `done` | OpenCode succeeded **and** local finalization succeeded |
| `error` | The last attempt failed or finalization failed; manual recovery/retry is required |

### Scheduler Rules

`server/phases/execution/scheduler.ts` enforces three core rules:

- `getRunnable(beads)` returns only beads whose status is `pending` and whose `blocked_by` dependencies are already `done`
- `getNextBead(beads)` picks the runnable bead with the lowest `priority`
- `isAllComplete(beads)` advances the workflow only when every bead is `done`

Important consequences:

- beads in `error` are never auto-selected again
- interrupted `in_progress` beads are handled by recovery logic first, not by the scheduler; a current execution checkpoint may finalize without rerunning, a preserved continuation may reuse its exact session, and an otherwise unresumable attempt is recorded and safely reset when possible before advancing to the next iteration
- the model never chooses its own work order

---

## 7. The Single-Bead Execution Cycle

`executeBead()` is the core loop for one bead attempt.

1. **Select** - record the current worktree `HEAD` as `beadStartCommit` before publishing the next runnable bead as `in_progress`; if that checkpoint cannot be persisted, the bead stays `pending` and no execution call is made. Then persist `startedAt` with the tracker update.
2. **Assemble narrow context** - load the active bead plus focused runtime context for that bead.
3. **Create or reattach session** - own the OpenCode session for that bead iteration.
4. **Prompt** - send the coding prompt and watch OpenCode stream/status events.
5. **Run adaptable bead checks** - the coding agent starts from the planned `testCommands`, corrects or replaces them when repository evidence requires it, and runs the smallest appropriate bead-scoped checks. A bead may intentionally have no planned automated command when its recorded reason explains why none is appropriate.
6. **Enforce structured completion** - require a valid `<BEAD_STATUS>` marker with passing test, lint, typecheck, and qualitative declarations instead of trusting free-form prose.
7. **Retry inside the session when safe** - send malformed markers or reported incomplete gates back to the same session while time remains.
8. **Persist checkpoint** - write `bead_execution:{beadId}` with the execution result and checkpoint metadata.
9. **Finalize locally** - create the bead commit when Git-visible project changes exist, or record a true no-op completion.
10. **Capture diff and advance** - persist `bead_diff:{beadId}`, mark the bead `done`, and either choose the next runnable bead or advance to the hard-gated final test.

### What "done" Really Means

`done` is not "the model said it finished." It means:

- the completion marker passed validation
- lint, typecheck, and qualitative checks were reported as passing
- the coding agent reported every applicable bead-scoped gate as passing after running appropriate checks
- local finalization succeeded
- a bead commit exists when committable project changes were present, regardless of language or extension

If local finalization fails after model success, the bead does **not** become `done`; the ticket routes into `BLOCKED_ERROR` with `BEAD_FINALIZATION_FAILED`.

---

## 8. Structured Completion And Corrective Prompts

> [!NOTE]
> **Current behavior.** The exact completion-marker retry and automatic
> bead-response continuation boundaries in this section describe the current
> implementation.

LoopTroop does not trust plain language like "done" or "tests pass now."

Each bead attempt must end with exactly one `<BEAD_STATUS>...</BEAD_STATUS>` block containing:

- `bead_id`
- `status`
- `checks.tests`
- `checks.lint`
- `checks.typecheck`
- `checks.qualitative`

Checks needed for the final completion marker run in the foreground, and the agent must wait for their real results. Independent ongoing work can run in the background while the task remains active.

If the output is malformed or missing the marker, LoopTroop does **not** guess. It sends a structured retry reminder that asks for the exact `<BEAD_STATUS>...</BEAD_STATUS>` block and required fields again. If the workflow deadline expires before a valid marker is returned, the failure is recorded explicitly as an iteration timeout rather than being reduced to a generic missing-marker message.

If the marker shape is valid but the bead is still incomplete, LoopTroop sends a continuation reminder instructing the agent to keep editing, rerun the failing checks, and only return once the bead is actually complete. Planned commands are guidance rather than a frozen second gate: the agent may adapt them to facts discovered in the repository, while Final Testing remains the mandatory backend-executed ticket-level gate. A session that cannot repair and verify the repository before the deadline follows the normal Ralph reset and fresh-session path when recovery is safe; a conflicting step-cap marker can refuse that reset and block recovery.

The response enforcement distinguishes:

- **schema repair path** for malformed completion output
- **keep-working path** for valid-but-incomplete output

That prevents the executor from confusing formatting errors with genuine implementation failure.

This keeps command execution language-agnostic while making project-specific failures, such as unsupported flags, missing tools, or service startup errors, actionable without requiring LoopTroop to infer how the project should be run.

---

## 9. Retry, Reset, And Context-Wipe Notes

When a bead attempt fails, LoopTroop does not keep piling more context into the same degraded session.

### Retry Philosophy

For ordinary implementation failure or a workflow-owned per-iteration timeout:

1. capture a compact retry note from the failing session when possible
2. append that note to the bead's durable `failedIterationNotes`
3. attempt a safe reset of the worktree to `beadStartCommit`; a conflicting step-cap marker can refuse the destructive reset and leave the bead blocked with its edited config and sidecar intact
4. abandon the old session
5. retry in a fresh session with the accumulated notes as compact guidance when the reset succeeds

An application, OpenCode, OS, or machine restart uses the same bounded failure semantics when the active coding attempt has neither an explicitly preserved continuation nor a current execution checkpoint. LoopTroop appends a deterministic Failed Iteration Note for the interrupted attempt and attempts a safe reset to `beadStartCommit`. If a step-cap conflict or another recovery guard refuses that destructive reset, the bead remains blocked with the edited config and sidecar available for recovery. A later bead can continue without a fresh cap when no destructive reset is needed and valid marker evidence keeps the root config out of delivery. When the reset succeeds, LoopTroop increments the bead iteration and starts the replacement attempt with a fresh configured per-iteration deadline. This prevents the restored attempt from inheriting an expired clock or running outside the normal iteration accounting.

```mermaid
flowchart TD
    A[Run bead attempt] --> B{Structured success?}
    B -- yes --> C{Local finalization OK?}
    C -- yes --> S[Mark bead done and capture diff]
    C -- no --> H[Enter BLOCKED_ERROR]
    B -- no --> N[Generate context wipe note]
    N --> E{Safe reset available?}
    E -- no, cap conflict --> K[Block and preserve config plus sidecar]
    E -- yes --> R[Reset worktree to bead start commit]
    R --> F{Retry budget left?}
    F -- yes --> G[Fresh session next iteration]
    G --> A
    F -- no --> H[Enter BLOCKED_ERROR]
```

### What The Retry Note Tries To Preserve

The context-wipe note is intentionally short. It tries to preserve only:

1. what the bead was trying to do
2. what failed
3. what was already tried
4. what the next fresh attempt should remember

If the model cannot produce a good note, LoopTroop falls back to a deterministic system-generated note based on the recorded errors, recent failing tool excerpts, and truncated last output.

### Retry Budget Exhaustion

If the bead reaches the configured retry cap, LoopTroop marks it `error`, attaches `BEAD_RETRY_BUDGET_EXHAUSTED`, and routes the ticket to `BLOCKED_ERROR`. The error message starts with the final stopping reason, followed by earlier attempt failures from newest to oldest.

The separate automatic bead-response continuation loop inside each bead
iteration is bounded by finite `maxIterations`; `maxIterations: 0` means
unlimited automatic continuation attempts. User-facing Continue across workflow
phases is a separate path and does not consume this cap. This is separate from
the OpenCode provider retry limit and grace window, and a workflow-owned
iteration timeout still follows the fresh-session reset path.

From the live blocked view, the normal **Retry** action resets and schedules the same failed or paused bead with its accumulated note histories. It rechecks the same failure and recovery ownership before reset, cleanup, and saving bead changes, stopping later steps if another action has changed them. **Retry with extra note...** opens a multiline dialog for 1 to 20,000 characters of user guidance, then performs the same safe recovery and appends a structured entry to `userRetryNotes`.

```text
{
  "timestamp": "2026-07-15T12:34:56.789Z",
  "iteration": 2,
  "content": "<user text preserved unchanged>"
}
```

Failed iterations, user retry guidance, and local finalization failures are kept in independently append-only `failedIterationNotes`, `userRetryNotes`, and `finalizationFailureNotes` histories. New entries never replace, merge, or deduplicate earlier entries. Machine-generated content is stripped of ANSI terminal control sequences before persistence, while user text remains unchanged and raw command output stays available in execution logs. A user note is appended only after LoopTroop identifies the same recoverable bead and successfully resets it to `beadStartCommit`; if either check fails, the ticket remains blocked and every history is unchanged. Whitespace-only or oversized notes are rejected. This bead-scoped note history applies to coding recovery. Other supported failed AI steps also offer Retry with extra note with phase-scoped history. Historical error views do not offer recovery actions.

---

## 10. Session Ownership, Preservation, And Continue

Execution uses owned OpenCode sessions, but not every failure is handled the same way.

### Fresh Session Versus Preserved Session

- **Ordinary bead failure or workflow-owned iteration timeout** -> no Continue; LoopTroop captures notes, resets when safe, and retries in a fresh session
- **Continuable provider/session interruption** -> the active session may be preserved and the ticket may enter `BLOCKED_ERROR` with **Continue**

### When Continue Is Available

During `CODING`, LoopTroop can preserve the active session for interruptions such as:

- retry-budget exhaustion on matching OpenCode retry states
- selected provider/session timeouts
- transport or session failures that remain safely resumable
- a known OpenCode-server login or permission rejection (HTTP `401` or `403`), after repairing server login or permissions and passing the same exact-session safety checks

Failed session creation without an existing session stays Retry-only.
Model-provider authentication failures remain ineligible for Continue.
Billing, quota, invalid-request, and policy denials do not qualify for the
server-login exception.

When Continue is available, returning from `BLOCKED_ERROR` sends this prompt into the preserved session:

```text
continue please
```

If the coding turn is waiting on a background shell command, Continue recognizes a matching completion notice only for a verified model-tool job in the ticket's dedicated managed session. Continue preserves the session for more work. Before a completed or abandoned session hands off the worktree, LoopTroop disables its native tools and stops its verified running commands while keeping conversation history. See [Session Ownership](opencode-integration.md#_5-session-ownership).

This distinction is important:

- **workflow-owned timeouts** consume bead attempts and trigger reset/retry
- **provider/session interruptions** can preserve the session and avoid consuming the bead's retry budget in the same way

---

## 11. Recovery After Backend Restart

`CODING` is restart-aware.

If the backend restarts while a bead is `in_progress`, LoopTroop checks the latest `bead_execution:{beadId}` artifact before deciding what to do.

It will finalize from that checkpoint only when the checkpoint still matches the current:

- bead id
- iteration
- `startedAt`
- `updatedAt`
- `beadStartCommit`

If the checkpoint is missing, stale, malformed, or mismatched, LoopTroop does **not** trust it as proof of success. It attempts a safe reset to the bead's start snapshot. A conflicting step-cap marker or another recovery guard can refuse that destructive reset, leaving the bead blocked with the edited config and sidecar intact. When the reset succeeds, the bead returns to `pending` and the scheduler chooses the next valid attempt.

---

## 12. Worktree Hygiene And Finalization

Execution is isolated inside the ticket worktree, and the local Git rules are strict.

### Important Behaviors

- **Bead start snapshot**: every new bead records `beadStartCommit` before coding
- **Reset on retry**: ordinary retries reset and clean back to that snapshot when recovery is safe; a conflicting step-cap marker can refuse the destructive reset
- **Metadata preservation**: LoopTroop-owned planning/runtime paths are preserved appropriately during resets
- **Commit capture**: Git-visible project changes produce a local bead commit regardless of language or extension
- **No-op completion**: a true no-op bead can still finish successfully when no committable project changes were needed
- **Noise handling**: generated/untracked noise is surfaced as warnings rather than silently swept into bead commits
- **Bounded Git recovery**: local commits, resets, and worktree cleanup use bounded process-tree handling, and every caller waits for the mutation outcome before it continues
- **Opaque paths and safe refs**: status and diff readers use NUL-delimited records so whitespace, control bytes, and non-ASCII names remain unchanged; branch and ref inputs are validated before Git receives them
- **Shared delivery exclusions**: final-test and bead-commit classification use the same generated/cache/setup allowlist, so local-only outputs remain available without entering the candidate commit

### Diff Capture

After successful local finalization, LoopTroop captures a code-oriented bead diff and exposes it as `bead_diff:{beadId}`. This lets the UI and API show what that bead actually changed without mixing in `.ticket/**` metadata.

---

## 13. Artifacts, APIs, And What You Can Inspect

Beads and execution are highly artifact-driven. The most important pieces are:

| Artifact / API | Meaning |
| --- | --- |
| `.ticket/beads/<flow>/.beads/issues.jsonl` | Canonical persisted bead plan |
| `GET /api/tickets/:id/beads` | Returns parsed rows plus `X-Content-Sha256` and malformed/unrepresentable line headers when needed |
| `GET /api/tickets/:id/beads/raw` | Returns `{ content, items, malformedLines, unrepresentableLines }` for raw repair views |
| `PUT /api/tickets/:id/beads` | Rewrites the plan during `WAITING_BEADS_APPROVAL`; existing plans require `X-Content-Sha256` |
| `POST /api/tickets/:id/approve-beads` | Approves the reviewed plan or returns `422` when the tracker needs repair |
| `POST /api/tickets/:id/coverage/fix-gaps` | Runs one approval-screen extra fix for unresolved beads coverage gaps when called with `{ "domain": "beads" }` |
| `GET /api/tickets/:id/beads/:beadId/diff` | Returns the captured diff for a completed bead when available |
| `approval_receipt` for beads | Hash-guarded proof that the reviewed bead plan was approved |
| `user_edit_receipt:beads` | Append-only audit trail for manual bead edits |
| `execution_setup_plan` | Approved runtime-setup contract between beads and coding |
| `execution_setup_report` / `execution_setup_retry_notes` | Setup execution diagnostics and retry history |
| `execution_setup_profile` | Reusable runtime profile for coding and final test |
| `bead_execution:{beadId}` | Latest raw execution/checkpoint artifact for that bead |
| `bead_diff:{beadId}` | Captured diff after successful finalization |

In the UI, `CODING` also exposes bead progress directly:

- the workspace title shows current bead and iteration progress while coding is active
- the left timeline keeps the last known bead count for later review
- per-bead raw input/output and iteration history are inspectable from the coding view

---

## 14. Configuration Controls That Shape The Loop

Three runtime controls matter most here:

### Execution Setup Timeout

The maximum total active-work budget for one `PREPARING_EXECUTION_ENV` attempt. A single deadline covers session acquisition, the initial/fallback prompts, OpenCode provider recovery, progress continuations, structured-output corrections, setup commands and validation, worktree inspection, and retry-note generation while the agent works toward an honest `Ready` or `Blocked` result. Each step receives only the remaining time; progress and correction prompts do not restart the clock. OpenCode's retry limit and grace window still apply within prompts but cannot extend the attempt.

Every genuine setup retry starts with a fresh full budget. Setting this timeout to `0` disables the aggregate deadline while leaving command-level safety limits intact. On expiry, process/session cleanup and safe workspace restoration may finish after the deadline so the next attempt can start cleanly. If the agent reports that a required tool cannot be provisioned safely, setup stops immediately with that reason instead of repeating equivalent attempts.

### Per-Iteration Timeout

The maximum runtime for one bead attempt in `CODING`. When this workflow-owned deadline fires, LoopTroop captures retry notes if possible, attempts a safe reset to `beadStartCommit`, and retries in a fresh session when the reset succeeds. A conflicting step-cap marker can refuse the destructive reset and leave the bead blocked.

### Max Bead Retries

The maximum number of fresh-session attempts LoopTroop allows for a bead before routing to `BLOCKED_ERROR` with `BEAD_RETRY_BUDGET_EXHAUSTED`.

### OpenCode Retry Budget

Separate from bead retries, the execution profile also defines how long and how often matching OpenCode retry states may persist before the workflow blocks on a provider/session problem instead of burning bead time.

---

## 15. Why This Architecture Matters

Without beads, the coding phase collapses into a single long-running AI transcript with weak recovery and poor auditability.

LoopTroop's bead-and-execution model gives it:

- narrow context slices instead of giant conversations
- deterministic dependency order outside the model
- durable restart/recovery checkpoints
- safe, bounded resets instead of degraded-chat spirals
- explicit runtime setup contracts before coding starts
- bead-level audit artifacts instead of one opaque final diff

That combination is what makes the system durable at repository scale rather than just "a coding chat that ran for a long time."

### Manual QA fix beads

When an enabled Manual QA round is submitted with any explicit Fail, one locked-main-implementer prompt plans every user-selected failure merge group. It receives focused ticket, approved PRD, existing-bead, final-test, checklist/result, evidence-reference, and diff metadata and must successfully complete at least one focused read-only inspection tool call. It may inspect relevant files from any accessible folder, including outside the worktree, without a path allowlist. This lets it discover newly relevant target files rather than copying only the original bead paths. The strict `<MANUAL_QA_FIX_BEADS>` response must provide one candidate per application-owned stable group key with a title, description, PRD refs, implementation context, acceptance criteria, tests, appropriate planned command guidance, labels, dependency inputs, and explicit repository or external target lists. A candidate may instead use an empty command list with a visible `testCommandReason`.

LoopTroop validates exact group coverage and the full candidate set, then persists canonical `fix-beads.yaml` before creating any child record. The application assigns deterministic IDs, priority/order, pending status, `qa-fix` issue type, external reference, reverse `blocks` links, timestamps, and QA provenance through the normal bead writer. If model generation, required tool activity, or parsing fails, no Improvement ticket or bead is created; the workflow enters recoverable `BLOCKED_ERROR` and Retry resumes the stored submission action. If no checks failed, this model call is skipped.

Each QA bead has typed `qaOrigin` containing the Manual QA version, all source item IDs/lineages, observations, expected behavior, evidence references, deterministic origin/action identity, locked model ID/image-capability result, and Manual-QA creation timestamp. This is displayed as a **Manual QA Fix** badge in Coding, bead Details, selected-bead, artifact, and log views. It is intentionally separate from the three execution note histories: a provider/test retry must not overwrite or masquerade as the user's QA observation.

Scheduling, execution, commits, metrics, retry/reset behavior, and final tests remain the standard bead pipeline. Before the first QA bead, Manual QA generation has already checkpointed accepted final-test effects and classified generated/cache/setup-local residue as local-only. Those files remain available to tools and tests, while exact candidate staging prevents a fix bead from sweeping them into its commit. When all QA-fix beads finish, the ticket receives a fresh final-test attempt and, on success, a new checklist version.

Image evidence is handled through OpenCode file parts. If the locked model advertises image input, all detected image files for the bead are attached with no additional prompt-size cap; non-images remain referenced. A false/unavailable capability records `references_only`. Provider/context overflow follows normal bead error recovery; LoopTroop does not silently omit selected images.

---

## Related Docs

- [Ticket Flow](ticket-flow.md)
- [Pre-Implementation](pre-implementation.md)
- [Post-Implementation](post-implementation.md)
- [Context Engineering](context-engineering.md)
- [OpenCode Integration](opencode-integration.md)
- [System Architecture](system-architecture.md)
