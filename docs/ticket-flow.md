# Ticket Flow

> [!IMPORTANT]
> **TL;DR:** A ticket flows through: scanning → interview → PRD → beads planning → execution setup → bead-by-bead coding → final test → optional Manual QA → integration → PR → cleanup. Manual QA failures create fix beads and loop through coding plus fresh final tests.

LoopTroop does not move a ticket through a tiny backlog -> coding -> done list. It runs a staged lifecycle with planning loops, approval gates, execution setup, bead-scoped coding, PR delivery, and explicit error recovery.

The canonical workflow metadata lives in `shared/workflowMeta.ts`, the executable transition rules live in `server/machines/ticketMachine.ts`, and the route handling lives under `server/routes/ticketHandlers/`. For a status-by-status visual walkthrough with screenshots and user action summaries, see [Ticket Lifecycle Screenshots](ticket-lifecycle-screenshots.md).

---

## 1. At A Glance

```text
DRAFT
  -> SCANNING_RELEVANT_FILES
  -> Interview loop
  -> PRD loop
  -> Beads loop
  -> PRE_FLIGHT_CHECK
  -> GENERATING_EXECUTION_SETUP_PLAN
  -> WAITING_EXECUTION_SETUP_APPROVAL
  -> PREPARING_EXECUTION_ENV
  -> CODING bead loop
  -> RUNNING_FINAL_TEST
  -> GENERATING_QA_CHECKLIST (when the start-time Manual QA lock is enabled)
  -> WAITING_MANUAL_QA
  -> INTEGRATING_CHANGES
  -> CREATING_PULL_REQUEST
  -> WAITING_PR_REVIEW
  -> CLEANING_ENV
  -> COMPLETED

Any active phase can fail into BLOCKED_ERROR.
BLOCKED_ERROR -> RETRY -> previousStatus
BLOCKED_ERROR -> CONTINUE -> previousStatus (eligible preserved OpenCode sessions only)
Any cancelable non-terminal phase -> CANCELED
WAITING_PR_REVIEW -> merge or finish-without-merge -> CLEANING_ENV
INTEGRATING_CHANGES -> no repository changes -> CLEANING_ENV
WAITING_MANUAL_QA -> failed submission -> CODING -> fresh RUNNING_FINAL_TEST -> next QA version
```

Before pushing a candidate, LoopTroop checks whether a matching ticket PR has already merged. If its verified tree matches the candidate, the existing PR completes the ticket. If the candidate contains additional changes, LoopTroop carries only that delta onto the verified base and runs final tests, the configured Manual QA step, integration, and a new PR review. If that corrective PR also merges before review, LoopTroop verifies it and repeats recovery for any remaining changes. Missing proof or a patch conflict preserves the candidate and any recovery worktree for manual resolution.

Useful mental model:

- **Before `PRE_FLIGHT_CHECK`** you are still in editable requirements territory: interview, PRD, and beads artifacts can create archived versions and restart downstream planning.
- **From `PRE_FLIGHT_CHECK` onward** the workflow is in execution territory: setup-plan drafting/regeneration has its own archived versions, repository mutations become isolated and tightly controlled, and recovery is driven by execution locks, retries, approval rewinds, or explicit blocked-error decisions.
- **`CODING` is the versioning exception**: retries use the active bead/checkpoint recovery path instead of creating phase-attempt versions; the reset happens only when safe.
- **Ticket Details timing**: **Actual implementation time** sums `CODING` periods for originally planned beads only, so a ticket paused in `BLOCKED_ERROR` while awaiting Retry or Continue does not inflate bead execution time and Manual QA fix-bead work remains separate. Its tooltip separately reports `PREPARING_EXECUTION_ENV`, `RUNNING_FINAL_TEST`, and Manual QA fix-bead time. The displayed final-bead timestamp belongs to the final originally planned bead, so later Manual QA fix beads do not replace it.

> [!NOTE]
> **Current behavior.** The actual-value form snapshot behavior described
> below is part of the current client behavior.

The DRAFT, project, configuration, and prompt forms compare actual current
values with their saved or initial snapshot. Custom controls count, and a modal
warns only while those values differ; restoring the snapshot clears the warning.
Hydration or refetch does not replace values already being edited. Successful
saves acknowledge the submitted snapshot, while failed saves and later edits
keep the newer draft visible. An unsaved modal draft is browser state, not a
reload-persistence guarantee.

---

## 2. Detailed Flow Diagram

The flowchart below visualizes how tickets progress through planning, execution, and delivery, and how recovery pathways branch back to active phases:

The diagrams in this document are embedded SVGs so they render consistently in VS Code Markdown Preview. Mermaid source for the two cross-phase diagrams is kept beside the generated SVGs so lifecycle changes can update the nodes and transitions without editing SVG layout coordinates.

![Detailed ticket flow diagram](./media/ticket-flow/01-2-detailed-flow-diagram.svg)

Loop semantics are omitted from the high-level chart to keep it readable:

- `WAITING_INTERVIEW_ANSWERS` can self-loop for more batches, and interview coverage can send the ticket back to answers when gaps remain.
- `VERIFYING_PRD_COVERAGE` can send the ticket back to `REFINING_PRD` until the spec is clean or the revision cap is reached.
- `VERIFYING_BEADS_COVERAGE` can send the ticket back to `REFINING_BEADS` until the blueprint is clean or the revision cap is reached.
- `CODING` repeats bead-by-bead until all executable beads are complete.
- Enabled tickets enter `GENERATING_QA_CHECKLIST` after each passing final test. `WAITING_MANUAL_QA` advances on pass/waive/skip or returns to `CODING` after strict AI-assisted QA-fix bead planning and application-owned creation.
- `BLOCKED_ERROR` stores `previousStatus`, so `retry` and eligible `continue` actions both return to the interrupted phase.

---

## 3. State Machine Transition Model

The underlying state machine enforces valid state transitions and recovery hooks deterministically. The diagrams below show the state transitions organized by workflow phase.

### 3.1 Entry & Discovery

![Entry and discovery state diagram](./media/ticket-flow/02-3-1-entry-discovery.svg)

### 3.2 Interview Loop

![Interview loop state diagram](./media/ticket-flow/03-3-2-interview-loop.svg)

`WAITING_INTERVIEW_ANSWERS` self-loops while batches are still being answered, and `VERIFYING_INTERVIEW_COVERAGE` returns to answers when gaps require follow-up questions.

### 3.3 PRD Loop

![PRD loop state diagram](./media/ticket-flow/04-3-3-prd-loop.svg)

`VERIFYING_PRD_COVERAGE` loops back to `REFINING_PRD` whenever the candidate spec still has gaps.

### 3.4 Beads Loop

![Beads loop state diagram](./media/ticket-flow/05-3-4-beads-loop.svg)

`VERIFYING_BEADS_COVERAGE` loops back to `REFINING_BEADS` whenever the execution blueprint still misses required coverage.

### 3.5 Execution & Delivery

![Execution and delivery state diagram](./media/ticket-flow/06-3-5-execution-delivery.svg)

### 3.6 Error Recovery & Cancellation

![Error recovery and cancellation state diagram](./media/ticket-flow/07-3-6-error-recovery-cancellation.svg)

**Recovery semantics:**

> [!NOTE]
> **Current behavior.** Confirmed remote-stop cancellation, retryable
> ownership, durable marker fallback, approval-save baselines and retained
> drafts with best-effort leaving flushes, bead start-checkpoint ordering,
> conditional OpenCode step-cap recovery, protected Git-hook recovery, and the
> continuation distinctions below describe the current implementation. Pull-request
> decisions, server-advertised recovery actions, click-time Manual QA snapshots,
> and action-triggered complete log drains are part of the same scope.

- `RETRY`: Re-enters `previousStatus`; non-implementation phases archive the failed attempt and create a fresh version first, while `CODING` uses the active bead/checkpoint path and resets only when recovery is safe.
- `CONTINUE`: Appears only when a preserved OpenCode session is still live and eligible; LoopTroop re-enters the interrupted phase and sends exactly `continue please`.
- `CANCEL`: Requests cancellation and moves a cancelable ticket to the terminal canceled state only after active remote work is confirmed stopped. A false, thrown, or unverified stop leaves ownership visible and the ticket retryable. Once `CLEANING_ENV` starts, or a verified merge checkpoint already exists in `WAITING_PR_REVIEW`, Cancel is no longer available.

Recovery controls are server-advertised. Setup approval does not imply setup
editing or note-bearing retry; those actions appear only for the live blocked
runtime setup when the server includes them. Unknown statuses advertise no
actions.

Manual QA adds a deliberate reverse transition rather than treating a reported product failure as a workflow error. Any explicit Fail (required or optional) first generates and persists a complete validated `fix-beads.yaml` candidate, then creates pending `qa-fix` beads, archives the current final-test/generation/waiting attempts, and returns to `CODING`. Improvements from the same submission are independent Draft tickets with their chosen priority and Manual QA setting. If bead generation, required focused read-only inspection, or validation fails, no child work is created and the ticket enters recoverable `BLOCKED_ERROR`; Retry resumes the exact submission action. The required inspection may use relevant files from any accessible folder. After successful fixes, LoopTroop creates a fresh final-test attempt and allocates the next checklist version.

### 3.7 Coverage Control

Interview, PRD, and beads coverage loops are managed by `server/workflow/coverageControl.ts`. Each phase uses a shared `resolveCoverageRunState()` mechanism that tracks:

- **Coverage pass number**: How many times coverage has been run for the current artifact version.
- **Pass limit**: The configured cap (`maxCoveragePasses`, `maxPrdCoveragePasses`, or `maxBeadsCoveragePasses`) per coverage phase.
- **Budget**: The follow-up budget percentage that limits interview coverage depth.

`resolveCoverageGapDisposition()` determines whether the pass loop should:
- **Continue**: Gaps were found and the pass limit has not been reached; return to refinement.
- **Terminate as clean**: No gaps remain; advance to approval.
- **Terminate as capped**: Gaps remain but the pass limit is exhausted; advance to approval with warnings.

Coverage budgets and limits apply independently per phase. Interview coverage budget is shared between compiled and follow-up questions; PRD and beads coverage use only pass counts.
For interview coverage, a clean result means **no gaps and no follow-up
questions**. Setting Coverage Follow-Up Budget to `0%` means the coverage pass
may still record gaps, but it generates **no** follow-up questions.

Coverage logs name the current **coverage check** and its limit separately from
the **response attempt** and its retry limit. Preparation messages mean the
phase is assembling its work. Session messages distinguish a newly created
session from reconnecting to an existing session. A session-ready message does
not confirm a prompt was sent or accepted; request preparation and waiting are
separate steps. Reconnecting keeps the current coverage check number. The check number advances only
after its result is accepted and saved, so several reconnection messages may
belong to the same check. PRD and beads logs identify the candidate version,
separate audits from gap-resolution revisions, and report the number of gaps
found. These messages leave coverage budgets and retry limits unchanged.

For example, `coverage check 1 of 5` identifies the current coverage cycle.
`response attempt 2 of 3` identifies a retry of its model response. A message
that reconnects to an existing session can still show check 1 because the
original work has not yet completed and been saved.

Approval-screen AI gap fixes are logged as `manual coverage fix N`, with their
own revision and audit response attempts. They remain separate from the
automatic coverage check limit, and a reconnection keeps the same fix number.
Manual fixes show the coverage check number without an `of Y` denominator.

### 3.8 Execution Band

The execution band (`server/workflow/executionBand.ts`) is the set of statuses between pre-flight readiness and environment cleanup:

```
PRE_FLIGHT_CHECK → GENERATING_EXECUTION_SETUP_PLAN
  → WAITING_EXECUTION_SETUP_APPROVAL → PREPARING_EXECUTION_ENV
  → CODING → RUNNING_FINAL_TEST → GENERATING_QA_CHECKLIST → WAITING_MANUAL_QA
  → INTEGRATING_CHANGES
  → CREATING_PULL_REQUEST → WAITING_PR_REVIEW → CLEANING_ENV
```

Only one real workflow ticket per project may occupy the execution band at a time. This is a configured limitation in LoopTroop alpha: **Each project may have only one active ticket in the execution band at a time.** `isExecutionBandStatus()` validates membership and the project execution lock prevents concurrent execution tickets from creating Git conflicts in the same repository. Display-only mock/demo tickets are ignored by this lock because they never hydrate actors or run workflow work.

The single-ticket lock is enforced when a ticket tries to enter or re-enter execution: blueprint approval, execution-setup approval, retry, continue, and pre-flight checks all use the same guard. If another real ticket for the same project is already in the execution band, the incoming ticket remains at its current gate. The response identifies both ticket IDs, translates the blocking status into its user-facing workflow step, repeats the configured alpha limitation, and tells the user to finish or cancel the running ticket before trying again.

### Key Observations

The transition model enforces these invariants:
- **Approval Gates** are explicit workflow states, not transient UI flags.
- **The Interview Loop** can self-loop dynamically during active batching or coverage verification.
- **Spec & Blueprint Coverage Loops** remain bounded inside their groups, revising automatically until clean or capped.
- **`BLOCKED_ERROR`** stores `previousStatus` in its context to allow precise, phase-scoped recovery.
- **Cancellation** is available across active work and human gates, but it stops being available once final cleanup starts or a verified merge is recorded.
- **Archived phase attempts** preserve non-implementation retries, regenerations, and planning restarts as read-only history instead of overwriting the last run.
- **Visited status history + monotonic workflow revisions** preserve Manual QA rounds and reconcile reverse transitions without relying on linear status indexes.
- **Execution-time human input** can happen without a status change when OpenCode asks a question during runtime setup or coding.

---

## 4. Workflow Groups & Board Locations

### Status Groups
The UI and API categorize all ticket states into distinct lifecycle groups:

| Group | Meaning |
| --- | --- |
| `todo` | Backlog item before AI planning activity begins. |
| `discovery` | Codebase indexing and file scanning before requirements. |
| `interview` | Questionnaire compilation, Q&A batching, coverage, and interview approval. |
| `prd` | Requirements spec drafting, voting, refinement, coverage, and PRD approval. |
| `beads` | Execution blueprint drafting, voting, refinement, coverage, expansion, and approval. |
| `pre_implementation` | Pre-flight readiness verification, runtime setup-plan drafting and approval, and tool environment setup. |
| `implementation` | Bead-by-bead isolated coding loop. |
| `post_implementation` | Holistic testing, branch squashing, PR publishing, review gates, and worktree cleanup. |
| `done` | Successful completion or cancellation. |
| `errors` | The dedicated recovery gateway for blocked errors. |

### Kanban Board Locations
Every ticket belongs to exactly one Kanban board location determined by its `kanbanPhase`. These locations simplify board layout by indicating who or what owns the next move:

| Board Location | `kanbanPhase` | Meaning | Included Statuses |
| --- | --- | --- | --- |
| **To Do** | `todo` | Inactive backlog item. | `DRAFT` |
| **Needs Input** | `needs_input` | Paused; waiting for user action, approval, or error recovery. | Interview Q&A, all approvals, PR review, `BLOCKED_ERROR`, and any in-progress status with a pending AI question. |
| **In Progress** | `in_progress` | Active; LoopTroop is running background calculations, councils, or coding sessions. | Scanning, deliberating, voting, refining, preparing, coding, testing, squashing. |
| **Done** | `done` | Terminal status. | `COMPLETED`, `CANCELED` |

*Note: `BLOCKED_ERROR` maps to `needs_input` rather than a unique board column, because recovery requires manual retry, session continuation, or cancellation.*

Board location derives from status **plus** pending-question state, not from status alone. A ticket whose model has stopped to ask an AI question shows in **Needs Input** with a blue pulse on its status badge, distinct from the red used for errors, because a question is not a failure. Its workflow status does not change; only the column does. Only `in_progress` is redirected this way: a ticket already in Needs Input for an approval stays there, and a `todo` or `done` ticket has no live model to ask. See [Configuration → AI Questions](configuration.md#ai-questions).

---

## 5. Phase Inventory

The canonical properties for every workflow phase are detailed in the inventory below:

| Phase | Label | Group | `uiView` | `kanbanPhase` | Review Artifact | Editable | Multi-Model Logs | Progress Indicator |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `DRAFT` | Backlog | `todo` | `draft` | `todo` | - | yes | no | - |
| `SCANNING_RELEVANT_FILES` | Scanning Files | `discovery` | `council` | `in_progress` | - | yes | no | - |
| `COUNCIL_DELIBERATING` | Drafting Questions | `interview` | `council` | `in_progress` | - | yes | yes | - |
| `COUNCIL_VOTING_INTERVIEW` | Voting on Questions | `interview` | `council` | `in_progress` | - | yes | yes | - |
| `COMPILING_INTERVIEW` | Refining Interview | `interview` | `council` | `in_progress` | - | yes | no | - |
| `WAITING_INTERVIEW_ANSWERS` | Interviewing | `interview` | `interview_qa` | `needs_input` | - | yes | no | `questions` |
| `VERIFYING_INTERVIEW_COVERAGE` | Interview Coverage | `interview` | `council` | `in_progress` | - | yes | no | - |
| `WAITING_INTERVIEW_APPROVAL` | Approving Interview | `interview` | `approval` | `needs_input` | `interview` | yes | no | - |
| `DRAFTING_PRD` | Drafting Specs | `prd` | `council` | `in_progress` | - | yes | yes | - |
| `COUNCIL_VOTING_PRD` | Voting on Specs | `prd` | `council` | `in_progress` | - | yes | yes | - |
| `REFINING_PRD` | Refining Specs | `prd` | `council` | `in_progress` | - | yes | no | - |
| `VERIFYING_PRD_COVERAGE` | PRD Coverage | `prd` | `council` | `in_progress` | - | yes | no | - |
| `WAITING_PRD_APPROVAL` | Approving Specs | `prd` | `approval` | `needs_input` | `prd` | yes | no | - |
| `DRAFTING_BEADS` | Drafting Blueprint | `beads` | `council` | `in_progress` | - | yes | yes | - |
| `COUNCIL_VOTING_BEADS` | Voting on Blueprint | `beads` | `council` | `in_progress` | - | yes | yes | - |
| `REFINING_BEADS` | Refining Blueprint | `beads` | `council` | `in_progress` | - | yes | no | - |
| `VERIFYING_BEADS_COVERAGE` | Beads Coverage | `beads` | `council` | `in_progress` | - | yes | no | - |
| `EXPANDING_BEADS` | Expanding Blueprint | `beads` | `council` | `in_progress` | - | yes | no | - |
| `WAITING_BEADS_APPROVAL` | Approving Blueprint | `beads` | `approval` | `needs_input` | `beads` | yes | no | - |
| `PRE_FLIGHT_CHECK` | Checking Readiness | `pre_implementation` | `coding` | `in_progress` | - | yes | no | - |
| `GENERATING_EXECUTION_SETUP_PLAN` | Drafting Workspace Setup Plan | `pre_implementation` | `phase_review` | `in_progress` | - | no | no | - |
| `WAITING_EXECUTION_SETUP_APPROVAL` | Approving Workspace Setup | `pre_implementation` | `approval` | `needs_input` | `execution_setup_plan` | yes | no | - |
| `PREPARING_EXECUTION_ENV` | Preparing Workspace Runtime | `pre_implementation` | `coding` | `in_progress` | - | no | no | - |
| `CODING` | Implementing | `implementation` | `coding` | `in_progress` | - | no | no | `beads` |
| `RUNNING_FINAL_TEST` | Testing | `post_implementation` | `coding` | `in_progress` | - | no | no | - |
| `GENERATING_QA_CHECKLIST` | Preparing Manual QA | `post_implementation` | `coding` | `in_progress` | `manual_qa_checklist` | no | no | - |
| `WAITING_MANUAL_QA` | Manual QA | `post_implementation` | `manual_qa` | `needs_input` | `manual_qa_checklist` | no | no | - |
| `INTEGRATING_CHANGES` | Squashing Commits | `post_implementation` | `coding` | `in_progress` | - | no | no | - |
| `CREATING_PULL_REQUEST` | Creating PR | `post_implementation` | `coding` | `in_progress` | - | no | no | - |
| `WAITING_PR_REVIEW` | Reviewing PR | `post_implementation` | `coding` | `needs_input` | - | no | no | - |
| `CLEANING_ENV` | Cleaning Up | `post_implementation` | `coding` | `in_progress` | - | no | no | - |
| `COMPLETED` | Done | `done` | `done` | `done` | - | no | no | - |
| `CANCELED` | Canceled | `done` | `canceled` | `done` | - | no | no | - |
| `BLOCKED_ERROR` | Error | `errors` | `error` | `needs_input` | - | no | no | - |

**Note:** `editable: yes` means the review artifact or planning document can be manually saved from that phase. Interview answers and active approval-editor drafts autosave, with visible save state and last-save time. In approval phases, autosave only preserves the draft; **Save** still applies it to the authoritative artifact and triggers any downstream workflow effects. Interview and PRD edits are accepted only before `PRE_FLIGHT_CHECK`; setup-plan edits are also accepted during `PREPARING_EXECUTION_ENV`, where they trigger a one-step rewind back to setup approval.

---

## 6. UI & Frontend Consequences

The state machine metadata directly drives the React user interface. Developers modifying the workflow must ensure backend descriptors align, as:
- **`uiView`** decides which top-level layout panel is mounted (e.g., `council`, `approval`, `interview_qa`).
- **`reviewArtifactType`** controls which approval schema editor and custom comparison components are loaded.
- **`progressKind`** controls specialized progress tracking visuals (e.g., question batch tallies vs. bead graph lists).
- **`editable`** toggles raw markdown edit boxes for planning and setup specs.
- **`multiModelLogs`** decides whether the UI should search for multi-agent council tabs and scoring matrices or render single-model log output.
- **`phaseAttempt`-scoped artifact/log loading** keeps archived retries and regenerations separated from the live SSE stream.

---

## 7. Status-By-Status Detail

### Entry & Discovery
- **`DRAFT`:** Backlog item. Ticket metadata (title, description, assignee) can be edited freely. No worktree isolation or AI routines have run. Exiting via `start` triggers indexing.
- **`SCANNING_RELEVANT_FILES`:** The Main Implementer scans the project folder under AI Response Timeout and registers target files, writing results to `.ticket/relevant-files.yaml`.

### Interview Loop
- **`COUNCIL_DELIBERATING`:** All configured council members draft interview strategies in parallel, producing candidate question lists; they may use focused read-only inspection when supplied context cannot confirm a repository fact. While drafting runs, you can stop or retry one model from its chip ([how it works](llm-council.md#stopping-or-retrying-one-model)).
- **`COUNCIL_VOTING_INTERVIEW`:** Council models rate the anonymized questionnaires using a structural rubric to select the best intake framework. While voting runs, you can stop or retry one voter from its badge in the Voting Details **Voter Status** row.
- **`COMPILING_INTERVIEW`:** LoopTroop normalizes the selected plan into the canonical `interview.yaml` session file and may use focused read-only inspection to confirm repository facts.
- **`WAITING_INTERVIEW_ANSWERS`:** The dashboard pauses for user answers. Questions are presented in adaptive, dynamic batches of 1 to 3 to optimize cognitive load. If all ordinary parsing candidates fail, recognized field tags in a complete, explicitly wrapped `INTERVIEW_BATCH` can be converted to YAML while preserving the emitted questions, choices, and commentary. Accepted correction notices name the rule and affected fields, with short excerpts retained in structured log-entry data; successful structured retries are also recorded. Rejected field-tag repairs identify the structural problem in validation errors. Skip and "skip all" choices are supported, each with an optional reason that the model filling that answer later gets to read. The active draft shows that autosave is on, reports pending/saving/saved/conflict/failure state, and displays the last acknowledged save as a relative time with the exact local timestamp on hover. When a checkable repository fact affects a next batch, the interview model may inspect only the relevant area read-only; user intent remains a user decision.
- **`VERIFYING_INTERVIEW_COVERAGE`:** The winner checks the answers for ambiguities or gaps, spawning targeted follow-up rounds if budget permits, and may use focused read-only inspection to confirm technical facts rather than guessing them. Clean means no remaining gaps and no follow-up questions; a `0%` budget means no follow-up questions are generated.
- **`WAITING_INTERVIEW_APPROVAL`:** Gatekeeper review. The user approves the structured YAML specs with content-hash protection (`expectedContentSha256` matching check). The editable draft visibly autosaves across reloads and retains its loaded baseline; a missing save baseline returns `428`, a stale one `409`, and a failed save remains unsaved for retry. The user must click **Save** to apply it to the authoritative interview artifact and trigger downstream effects.

### Specs Loop (PRD)
- **`DRAFTING_PRD`:** Models resolve skipped questions into a Full Answers artifact (`answered_by: ai_skip`), reading any reason the user gave for skipping, then draft comprehensive feature requirements. Skip reasons reach this prompt and no other; they are stripped from the interview artifact everywhere else and never appear in a Full Answers artifact. Full Answers and PRD drafting can use focused read-only inspection only when relevant files cannot substantiate a needed repository-specific technical fact. While drafting runs, you can stop or retry one model from its Part 1 or Part 2 chip: Retry from Part 1 redoes both parts, Retry from Part 2 keeps Part 1 answers that passed validation, and a stop throws away both parts.
- **`COUNCIL_VOTING_PRD`:** Anonymized votes are cast on rival PRD drafts based on completeness, risk, and feasibility metrics. While voting runs, you can stop or retry one voter from its badge in the Voting Details **Voter Status** row.
- **`REFINING_PRD`:** The winner incorporates the strongest elements from competing drafts into PRD Candidate v1, using focused read-only inspection only when concrete repository evidence is needed.
- **`VERIFYING_PRD_COVERAGE`:** The candidate PRD is audited against the approved Full Answers context, revising in-phase until clean or capped; audit and revision can inspect the repository read-only when needed to confirm repository-specific claims.
- **`WAITING_PRD_APPROVAL`:** Gatekeeper review of the PRD requirements spec with content-hash matching, supported by the winning Full Answers reference context. The editor visibly autosaves its draft and retains its loaded baseline; a missing save baseline returns `428`, a stale one `409`, and a failed save remains unsaved for retry. **Save** remains required to update the authoritative PRD and apply downstream effects. If unresolved coverage gaps remain, the user can run one manual extra fix at a time before approving or approving with gaps.

### Blueprint Loop (Beads)
- **`DRAFTING_BEADS`:** Council members draft blueprints decomposing the approved spec into semantic dependency graphs of beads, using focused read-only inspection only when relevant files lack needed evidence. While drafting runs, you can stop or retry one model from its chip.
- **`COUNCIL_VOTING_BEADS`:** Blueprints are rated on graph logic, file target isolation, and testing strategy. While voting runs, you can stop or retry one voter from its badge in the Voting Details **Voter Status** row.
- **`REFINING_BEADS`:** Winning blueprint merges strong verification steps from alternative drafts, using focused read-only inspection only when concrete repository evidence is needed.
- **`VERIFYING_BEADS_COVERAGE`:** Blueprint is verified against the PRD, revising in-phase when missing criteria are found; audit and revision can inspect the repository read-only when needed to confirm repository-specific claims.
- **`EXPANDING_BEADS`:** LoopTroop expands the blueprint into live execution bead lists, specifying exact file scopes and test suites with focused read-only inspection only when supplied context cannot confirm an execution detail.
- **`WAITING_BEADS_APPROVAL`:** Gatekeeper review of the dependency graph and executable plan before coding starts. The editor visibly autosaves its draft, while **Save** remains required to update the authoritative blueprint and apply downstream effects. If unresolved coverage gaps remain, the user can run one manual extra fix at a time; changed semantic blueprints are expanded again before approval.

### Pre-Implementation
- **`PRE_FLIGHT_CHECK`:** Verifies workspace sanitation, Git worktree hygiene, OpenCode reachability, and execution locks. Committable changes outside LoopTroop fail the checks.
- **`GENERATING_EXECUTION_SETUP_PLAN`:** The Main Implementer drafts the workspace setup contract without changing project files. The active view keeps its log expanded, shows a placeholder until the artifact is ready, and then exposes the complete generated plan and generation report. Structured retry diagnostics and rejected raw attempts remain inspectable when generation is malformed. Every regeneration returns here in a fresh phase attempt, preserving the current approval draft and commentary in a durable request so restarts cannot lose the requested version.
- **`WAITING_EXECUTION_SETUP_APPROVAL`:** The generated plan is published into a separate approval attempt for user review. It presents the readiness assessment, approved ignored or untracked workspace inputs, required temporary setup steps, ordered workspace probes, detected Git hooks, the read-only project policy frozen at Start, editable explicit hook commands, and version history. The user can review each proposed file or directory, edit the plan, or regenerate it with commentary; raw and structured policy edits are replaced with the backend-owned locked value. The editor visibly autosaves its draft, while **Save** remains required to update the authoritative approval copy and apply its downstream effects. A malformed draft remains reviewable here with Approve/Edit disabled and Regenerate available.
- **`PREPARING_EXECUTION_ENV`:** Materializes approved workspace inputs without replacing tracked ticket source, runs only the approved temporary setup, verifies wrappers/tooling probes and functional repository probes, executes approved explicit hook validations, and audits tracked effects without assuming a language or project type. The agent must finish with an honest `ready` or `blocked` result. Progress-only replies receive two same-session continuations without consuming a setup attempt; only a validated ready profile is installed under `.ticket/runtime/execution-setup/**` and allowed to advance into coding.

### Implementation (Coding)
- **`CODING`:** The executor processes one bead at a time in dependency order. LoopTroop records the bead's start `HEAD` before publishing it as `in_progress`; if that checkpoint cannot be read, the bead remains pending. The agent gets narrow context, uses planned test commands as adaptable guidance, runs appropriate bead-scoped checks, and must return a structured all-pass completion marker. LoopTroop validates the marker but does not independently rerun the frozen commands. Deadline exhaustion enters the existing Ralph reset/fresh-iteration path when recovery is safe, and local finalization must still succeed. An OpenCode step-cap conflict can refuse that destructive reset while preserving the edited root config and sidecar; a later bead may continue without a fresh cap when no reset is needed, with valid marker evidence excluding that root config from delivery. Failed iterations, user retry guidance, and finalization failures append to three separate structured histories. After every bead completes, backend-executed Final Testing remains the hard ticket-level gate.

### Post-Implementation & Delivery
- **`RUNNING_FINAL_TEST`:** The implementer constructs a whole-ticket test plan, executes it with the approved runtime profile, and records a final-test file-effects audit alongside the test outputs. This phase runs again when an early-merged PR needs a corrective candidate. Explicit candidate intent and tracked/staged changes are preserved. Known untracked generated/cache/setup-local outputs stay usable on disk but are excluded from totals and delivery; unknown untracked files receive one classification retry and then continue as local-only with a warning. These known exclusions also apply at merge; arbitrary untracked-file exemptions are not supported.
- **`GENERATING_QA_CHECKLIST`:** “LoopTroop is preparing a candidate-only checkpoint and human-facing Manual QA checklist while keeping local generated/cache outputs available to tests and outside delivery.” It is automation-only: LoopTroop resolves final-test effects, creates a candidate-only local checkpoint/baseline while retaining local-only outputs, reserves `vN`, generates one strict tagged YAML checklist with focused read-only repository access, validates stable PRD refs, and computes advisory coverage in code. Coverage distinguishes covered, partially covered, uncovered, and **Not applicable to Manual QA** criteria; the last requires a reason. Reservation-only rounds are not offered as artifacts. The status title remains version-free, and the normal selector appears only with multiple checklist-backed rounds. Generation, validation, or checkpoint failure enters recoverable `BLOCKED_ERROR`.
- **`WAITING_MANUAL_QA`:** “LoopTroop is waiting for user-run verification in an autosaved checklist with collapsed resizable logs, explicit Not applicable PRD coverage, configurable Improvement tickets, and AI-planned full QA-fix beads for failed checks.” The user runs and controls the app. Pending is the first/default choice and stays field-free until another result is selected; required items must be resolved for Submit, Pass/Waive need no evidence, Fail needs an observation, and Pass notes/waiver reasons are optional. PRD coverage and the phase log are collapsed by default, and the log height when expanded can be manually adjusted up or down. Improvements are edited inline with a P1 to P5 priority and collapsed Advanced Manual QA enabled/disabled setting. Failure groups are multi-select item number/title buttons; group drafts may include any item, but Submit identifies and blocks on every member not marked Fail. Results/evidence autosave with no Save button. Submit and Skip capture the draft, evidence, and round at click time; a later autosave remains the newer draft and does not replace submitted checks or cancel follow-up generation. This snapshot is separate from best-effort unload persistence. On Fail, one main-implementer prompt must inspect the repository with read-only tools and return complete normal-bead content for every merge group. LoopTroop validates and persists the entire candidate set before creating Improvement tickets or `qa-fix` beads; failure enters `BLOCKED_ERROR` with zero children and Retry resumes the stored action. Pass, required waiver, or skip integrates; successful Fail submission returns to Coding. **Skip Manual QA…** creates no work and archives every entered value read-only.
- **`INTEGRATING_CHANGES`:** A verified empty candidate records `noRepositoryChanges: true` and finishes through cleanup without an empty commit, candidate push, or PR. Normal final testing and configured Manual QA still run first. Otherwise, it reruns approved explicit Git-hook validation when selected, then exactly stages and squashes bead-level changes plus audited candidate files into a clean candidate commit on the main ticket branch. Protected validation reentry uses an identity-bound persisted marker. Invalid or escaped markers fail before recovery writes; unknown untracked additions remain intact and recovery refuses reentry until they can be attributed safely. Local-only outputs remain in the worktree and do not block or enter delivery; unresolved tracked changes default to candidate for the later PR audit. The one exception is a local-only file, ignored or untracked, sitting on a path the merge base carries and the candidate does not: rewriting the candidate resets to that commit, which would write over it, so integration names those files and blocks instead.
- **`CREATING_PULL_REQUEST`:** Performs a final candidate audit, then checks for a matching merged PR before pushing. A verified matching tree completes through the original PR. If the trees differ, LoopTroop applies only the candidate delta to a recovery worktree on the current remote base and starts `RUNNING_FINAL_TEST` again. The candidate-file audit and PR draft are rebuilt after tests and integration. A missing proof or conflict preserves the original candidate and moves the ticket to `BLOCKED_ERROR` with manual-recovery details.
- **`WAITING_PR_REVIEW`:** Review gate. `merge` verifies the current PR and candidate before finishing. If the PR is already merged and its head SHA differs from the candidate, LoopTroop verifies the landed commit and tree; matching trees complete, while additional candidate changes use the same corrective path through `RUNNING_FINAL_TEST`. A missing proof or patch conflict preserves work for manual recovery. Initial remote-refresh failures leave the ticket waiting with a recovery receipt. A verified merge checkpoint resumes through the matching **Merge** path or background recovery without repeating remote merge work. A finished-without-merge checkpoint resumes through background recovery; later Merge or Finish Without Merge requests are rejected until completion. Merge, Finish Without Merge, and Cancel are fenced to the same PR. Restarted daemons resume GitHub polling from saved ticket state. Finish Without Merge leaves the remote PR and branch untouched. A candidate delta already on the verified base completes without another PR. Verified merge history is sufficient after later edits or reverts. Resolve retained conflicts in the recovery checkout, stage the resolved files, and commit once on its recorded base before retrying Verify. LoopTroop adopts a clean committed resolution and reruns final validation; uncommitted edits remain untouched. Temporary remote failures can be retried. If the base advances before retrying a saved correction, LoopTroop refreshes it on the latest base and reruns validation while preserving the earlier work.
- **`CLEANING_ENV`:** Deletes transient lockfiles, wrapper hooks, and session directories, preserving planning files and audit trails. It cannot be canceled; restarting the daemon retries any interrupted cleanup.

### Error & Terminal States
- **`BLOCKED_ERROR`:** Recovery gate that preserves `previousStatus`, structured diagnostics, and any continuation candidate. The actual error stays visible, including the failed OpenCode operation and reported error when available. Readiness errors name the failed doctor check. **Technical details**, collapsed by default, includes ticket and occurrence identity, failed phase, exact timestamp, complete sanitized error, and the last five matching Debug-view records for every occurrence, with captured model, exact session, connection code, and request metrics when available. The UI renders only the server-advertised actions: depending on the failure, that may be retry, setup-plan editing or note retry for a live blocked runtime setup, implementation guidance, continuation of a preserved OpenCode session, or cancel. Setup approval itself does not imply those controls, and unknown statuses advertise none. Exhausted setup-plan parsing is reviewed at approval instead of becoming a blocked error; only unexpected drafting operations fail here. Final-test local-only file classification does not create a blocked-error action. Displayed errors remove terminal control sequences and repeated warning noise without rewriting saved logs. New debug events redact recognized credentials before storage across all workflow phases.
- **`COMPLETED`:** Terminal success state after cleanup finishes and execution locks are released. Ticket artifacts, logs, and archived attempts remain available for audit.
- **`CANCELED`:** Terminal stop state for user-driven cancellation or intentional planning rewinds. Existing artifacts/history remain, but no further automation continues.

---

## 8. User Actions & Guard Systems

`getAvailableWorkflowActions()` defines the static action floor, and the server adds dynamic actions for resumable OpenCode sessions. Final-test local-only files are resolved automatically rather than adding recovery actions. In practice, the main user actions are:

| Where | Main actions | Notes |
| --- | --- | --- |
| `DRAFT` | `start`, `cancel` | `start` locks the ticket's model/configuration choices and creates the isolated workspace. |
| `COUNCIL_DELIBERATING`, `COUNCIL_VOTING_INTERVIEW`, `DRAFTING_PRD`, `COUNCIL_VOTING_PRD`, `DRAFTING_BEADS`, `COUNCIL_VOTING_BEADS` | stop one model, retry one model | While drafting, both are small buttons in the top-right corner of the window a model's chip opens; while voting, they are icons on each voter's badge in the Voting Details **Voter Status** row. Both ask for confirmation. Stop closes that model's session, discards what it wrote, and lets the step continue with the others; a stopped model does not count toward Min Council Quorum, and the confirmation warns when quorum can no longer be reached. The stop lasts for that step only. Retry restarts that one model with a full AI response timeout of its own and is offered while at least one model is still working. Statuses where one model works alone have neither. See [LLM Council](llm-council.md#stopping-or-retrying-one-model). |
| `WAITING_INTERVIEW_ANSWERS` | batch answer, edit answer, skip question, skip all, `cancel` | Interview input is batch-oriented; `skip all` writes a synthetic clean coverage result and jumps straight to interview approval. Every skip takes an optional reason, recorded on the answer and in the ticket's append-only skip trail. |
| Approval gates | `approve`, `cancel` | Interview, PRD, beads, and setup-plan approvals require `expectedContentSha256`; stale approvals return `409` instead of advancing. |
| `WAITING_EXECUTION_SETUP_APPROVAL` / `PREPARING_EXECUTION_ENV` | edit, regenerate, approve/rewind | These are setup-plan routes, not implied `BLOCKED_ERROR` recovery controls. Approval-phase regeneration enters `GENERATING_EXECUTION_SETUP_PLAN` in a fresh version. During runtime setup, manual editing stops setup and rewinds directly to approval with the current plan; regeneration also archives the setup-plan/runtime attempts, preserves the tool cache, and enters the drafting status before approval is required again. |
| `WAITING_PR_REVIEW` | `merge`, `close_unmerged`, `cancel` | Review resolution decides whether the ticket exits with a merged PR or finishes with the existing unmerged PR preserved. Finish Without Merge never merges or closes the remote PR. Initial remote-refresh failures leave the ticket waiting with a recovery receipt. An observed merged PR with a different candidate head is reconciled against the verified remote base; a corrective delta returns to final tests, while missing proof or conflicts preserve work for manual recovery. Once a same-PR decision is recorded, conflicting Merge, Finish Without Merge, and Cancel actions are rejected. |
| `WAITING_MANUAL_QA` | autosave, evidence upload/remove, submit, skip, include/discard drift, `cancel` | There is no manual Save action. Every mutation uses an action id, expected checklist hash, and expected draft revision. Skip bypasses normal result/group validation, snapshots all entered data read-only, takes an optional reason for the round, and creates no drafted improvement/fix work. |
| `BLOCKED_ERROR` | `retry`, optional `retry_with_note`, optional edit setup plan, optional `continue`, `cancel` | The server-advertised action list is authoritative. Retry stops failed AI work and starts it in a fresh session using saved inputs. **Retry with extra note...** adds unchanged user guidance to that fresh attempt wherever the failed AI step supports it. **Continue** resumes an eligible preserved session. **Edit setup plan...** returns failed runtime setup to approval after confirmation. Non-AI failures retry their operation; successful coding is not repeated just because finalization failed. |
| `CLEANING_ENV` | none | The finish decision is already recorded. Cleanup cannot be canceled, and restarting the daemon retries interrupted cleanup. |
| Other cancelable non-terminal statuses | `cancel` | Cancellation is not limited to gates. |
| Any status but the interview | answer/skip AI questions, skip all pending questions, stop the countdown | A model can request human input mid-session without changing the main ticket status; answering or skipping unblocks that live session in place. Answering and **Skip** affect the selected request. When more than one question is waiting, **Skip all** covers every request pending across all model tabs when confirmed, including arrivals while entering a reason. Skipping takes an optional reason and is recorded in the skip trail; a bulk skip applies the same reason to each request. Requests can fail independently, and failed skips remain pending for retry. Which statuses can ask is a setting rather than a property of the phase, except for the interview, which generates its own questions and never uses the tool. Each question waits for a configured window and then refuses itself, attributed to `timeout` rather than to a person. Waiting does not consume the step's working time. See [Configuration → AI Questions](configuration.md#ai-questions). |

### Unattended Mode

A ticket that locked [Unattended mode](configuration.md#unattended-mode) takes the approval, Skip All, and Finish Without Merge actions above by itself. The daemon sweeps waiting tickets every two seconds and calls the same routes the interface calls, so content hashes, the execution band, and validation apply as usual. It never merges and it leaves `BLOCKED_ERROR` alone.

### Fast Track

A ticket that locked [Fast Track](configuration.md#fast-track) takes a shorter route through the same statuses. No status is added.

```text
SCANNING_RELEVANT_FILES
  → COMPILING_INTERVIEW → WAITING_INTERVIEW_ANSWERS   (skipped when the Fast Track interview is Off)
  → DRAFTING_BEADS → WAITING_BEADS_APPROVAL
  → PRE_FLIGHT_CHECK → … → WAITING_PR_REVIEW          (no Manual QA)
```

When the interview is On but the model has nothing to ask, the ticket goes from `COMPILING_INTERVIEW` straight to `DRAFTING_BEADS`.

The interview and PRD edit routes answer `409` for these tickets, because there is no approval to restart from.

### Planning Edit Restarts
Approved interview and PRD documents can still be edited manually while in planning (before `PRE_FLIGHT_CHECK`). Saving manual changes triggers session cancellation downstream to keep artifacts consistent:
- Editing **Interview** from PRD/Beads archives the approved interview, aborts downstream sessions, clears downstream drafts, saves/approves the edit, and jumps to `DRAFTING_PRD`.
- Editing **PRD** from Beads archives the approved PRD, aborts downstream sessions, clears downstream blueprint drafts, saves/approves the edit, and jumps to `DRAFTING_BEADS`.
- Editing the **Execution Setup Plan** while `PREPARING_EXECUTION_ENV` is active performs a runtime rewind: LoopTroop stops setup, archives the relevant setup attempts, preserves `.ticket/runtime/execution-setup/tool-cache`, clears stale runtime outputs, returns directly to `WAITING_EXECUTION_SETUP_APPROVAL`, and requires a fresh approval before setup resumes. Regenerating performs the same cleanup but enters `GENERATING_EXECUTION_SETUP_PLAN`, creates a new version from the durable commentary/baseline request, and returns to approval only after drafting finishes.

---

## 9. Retry, Continue, And Blocked-Error Semantics

When a phase encounters a fatal block, it routes to `BLOCKED_ERROR` while storing the failed status in `previousStatus`.

The error view leads with the failed phase and the complete sanitized error message. A distinct underlying cause stays visible, and live recovery guidance follows the server-advertised actions. **Technical details** is collapsed by default beneath recovery actions. Every occurrence includes ticket and occurrence identity, failed phase, exact timestamp, complete sanitized error, and the last five matching Debug-view records, even when no provider or model details were captured. Missing evidence is stated explicitly. Captured model, exact session, provider metadata, codes, request timing, and metrics add context when available. Recovery controls appear only for the live error. Historical errors retain their messages, details, and phase logs for review; past coding failures show the phase without the current bead's counters or notes.

Details stay open and keep keyboard focus while the same failure refreshes;
selecting another ticket or error occurrence closes them again. Available
diagnostics include finish and token/cache metrics and a bounded provider preview
with recognized credentials redacted. The preview preserves structured formatting
and can be scrolled with the keyboard. If stopping a failed interview session also
fails, the cleanup error keeps the original failure as its underlying cause.

The five debug records appear newest first, and each record starts collapsed.
Expand a record to inspect its complete multiline message and structured data
after credential redaction. Each original JSONL line counts as one record.
Repeated session errors stay separate even when their display identifiers match.
Cookie secrets are redacted without dropping unambiguous neighboring diagnostic
fields or breaking expanded JSON formatting.
Debug events from every workflow phase redact recognized credentials before formatting, shortening, broadcasting, or saving, while retaining model, session, process, timing, and numeric token-count metadata and existing persistence and mirroring choices. Existing source files are not rewritten.
Recorded occurrences use the failed phase's time window, so later retries do not
appear as evidence even when they reused the same OpenCode session. Reconstructed
errors label their phase/time match and apply those bounds on the server before
selecting the five records; missing metadata, absent records, and failed
reads are explicit. Technical details has no older-record control. The separate
phase log's **Debug** view still provides the complete history. Failed readiness
steps stay in the recorded error and debug evidence. Each failure line keeps its
step, error-type prefix, and HTTP status in regular text; only the actionable
cause is bold. Captured error types and bounded sanitized stacks appear when
available. Provider-login guidance requires provider evidence; an expired token
from a test or setup command keeps that phase's recovery explanation.

### The Retry Path (`RETRY`)
- Confirms cleanup of failed AI sessions before opening fresh sessions. This disables old tools and stops verified running commands while keeping conversation history; an unconfirmed stop keeps the ticket blocked. It then opens fresh sessions using the failed step's saved inputs. If stopping cannot be confirmed, the ticket stays blocked. Completed earlier planning and saved interview answers remain available.
- **Resumed workspace view:** Successful recovery actions (Retry, Continue, Retry with extra note, Edit setup plan, and non-deleting Cancel) clear the active error selection so the workspace automatically follows the ticket to its resumed status or Canceled view.
- **Planning Phases:** Manual retries create a new version of the draft spec or blueprint in the UI.
- **`CODING` Exception:** `CODING` does not create new phase attempts. It runs a bead-scoped recovery loop: when safe, it resets the active bead's worktree back to its recorded `beadStartCommit` snapshot and schedules it again; a recovery conflict can refuse the destructive reset and leave the ticket blocked.
- **Optional user guidance:** Wherever a failed AI step supports it, the server advertises `retry_with_note`. **Retry with extra note...** opens a dialog for a non-blank note of at most 20,000 characters. It performs the same fresh-session restart as Retry and adds the user's text unchanged. The note remains visible in the affected work's history without editing approved documents. It stays with only the work being recovered until that work succeeds. Later work in the same status, including another interview batch or coverage pass, starts without the note. Coding keeps its bead-scoped `userRetryNotes` history and checkpoint checks. Workspace setup restarts from the approved plan and saved inputs instead of resuming the failed session. If recovery fails, the ticket stays blocked.
- **Setup-plan edit confirmation:** **Edit setup plan...** opens a confirmation dialog. Only confirmation archives the failed runtime attempt and returns the ticket to setup-plan approval.
- **Finalization failures:** Commit or other local-finalization failures append only a concise ANSI-free `finalizationFailureNotes` entry and remain a manual Retry/Cancel block. They do not trigger an automatic Ralph iteration.

During live council drafting and voting, **Retry with extra note...** can restart only the selected member. Its note applies only to that member's retried work; other models keep working and retain their results.

Interview batch retries preserve submitted answers, including after a batch timeout, and restart the failed AI work. Manual QA fix-bead generation retries preserve immutable submitted results and replay the saved submission operation only after an explicit recovery action. Ordinary startup does not resubmit the round. Note-bearing retry is available for that AI failure, not for ordinary human review or local submission errors.

### The Continue Path (`CONTINUE`)
- Confirms that the interrupted turn stopped, then resumes the preserved conversation at its failed step without resetting or creating new attempts. An unconfirmed stop leaves the ticket blocked.
- Used for continuable errors (HTTP 402, rate/usage limits, overload capacity, provider timeouts, and known OpenCode-server login or permission rejections) where the same owned remote session is still active and addressable.
- After a known OpenCode-server HTTP `401` or `403` login or permission rejection, repair server login or permissions before continuing; the usual exact-session ownership and availability checks still apply. Billing, quota, invalid-request, and policy denials do not qualify for this exception. Failed session creation without an existing session stays Retry-only. Model-provider authentication failures remain ineligible for Continue.
- User-facing Continue across workflow phases is separate from the automatic bead-response continuation loop inside each bead iteration, so it does not consume `maxIterations`. That automatic path is bounded by finite `maxIterations`; `0` leaves its cap unlimited. A local cancellation request is not treated as a confirmed remote stop.
- LoopTroop locks onto the preserved session and sends exactly:
  ```text
  continue please
  ```

### Phase Attempts And Version History
- Manual retries of tracked non-implementation phases archive the failed phase attempt and create a fresh active attempt, including **Retry with extra note...** for workspace setup. Archived attempts remain available through `phaseAttempt`-scoped history.
- Setup-plan regenerations and post-approval planning edits follow the same versioned-history model instead of overwriting the last approved generation.
- `CODING` is the exception: recovery stays bead-scoped (`bead_execution:*` artifacts, checkpoint finalization, and a safe worktree reset when available) rather than creating phase-attempt versions.
- A failed Manual QA round also archives its current final-test, generation, and waiting attempts before returning to the normal Coding scheduler. The next pass gets a fresh test attempt and new `vN`; lineage links related checklist items across rounds.

---

## 10. Safe Resume & Interruption Recovery

LoopTroop is designed to survive crashes, restarts, and disconnects. The table below outlines how specific interruption events are safely handled:

| Interruption | Expected Resume Behavior |
| --- | --- |
| **Browser Closes / SSE Disconnects** | The next UI mount requests the Hono server REST state. SSE reconnects pass `Last-Event-ID` to replay stream indicators without reloading active panels. |
| **Frontend Crashes** | Active draft forms and interview inputs are written to local ticket UI-state files on page unload. |
| **Backend Process Restarts** | LoopTroop validates the serialized XState snapshot on startup: valid snapshots are rehydrated and immediately processed, resuming the active task; corrupt states trigger `BLOCKED_ERROR`. |
| **OpenCode Server, WSL, OS, or Machine Restarts** | LoopTroop verifies exact project-local `opencode_sessions` ownership or the ticket-contained pending-session marker. Active phases reconnect normally when those durable records and the exact remote session still match; eligible `BLOCKED_ERROR` continuations reconnect through their unresolved occurrence, previous phase, and diagnostic session id. Confirmed-missing or stale sessions are abandoned, while temporary verification failures remain active for a later check. If both SQLite and marker storage are unavailable, only the current process guard remains and restart recovery is not promised. |
| **Pull-request completion is interrupted** | The persisted merge or finish-without-merge decision resumes after revalidation for the same PR. A remote refresh failure leaves `WAITING_PR_REVIEW` with a durable recovery receipt and no decision. Early-merge reconciliation records the PR head, candidate, tree and landed-commit proof; a corrective result resumes through final tests, and missing proof or conflict keeps the candidate and recovery worktree available for manual resolution. An expired native log cursor is retried once by the client before remaining visible as an error. |
| **Model Fails / Returns Garbage** | Planning phases run automatic structured retries; rejected attempts are saved as Raw attempts for inspection. |

---

## 11. Artifact Checkpoints

Durable checkpoints are saved to the project directory at critical milestones:

| Point in Flow | Durable Artifact Location / State |
| --- | --- |
| **Discovery** | `.ticket/relevant-files.yaml` index + companion scanner results. |
| **Interview** | `.ticket/interview.yaml` + Q&A snapshots + progress markers. |
| **PRD Specs** | `.ticket/prd.yaml` + per-model Full Answers + candidate coverage histories. |
| **Blueprints** | `.ticket/beads/<flow>/.beads/issues.jsonl` + coverage reports. |
| **Pre-Implementation** | `execution_setup_plan` artifacts + generation reports + approved SHA hashes + `.ticket/runtime/execution-setup-profile.json`. |
| **Execution** | `.ticket/runtime/execution-log.jsonl` + setup profile/tool cache + separate bead note histories, deterministic command receipts, checkpoints, and diffs. |
| **Recovery & History** | Archived phase attempts, `final_test_file_effects_audit`, continuation candidates, same-PR merge/close decisions, typed pull-request refresh receipts, and read-only prior planning generations addressable by `phaseAttempt`. |
| **Edits** | Append-only `user_edit_receipt:*` documents recording change differentials and approval resets. |
| **Delivery** | Holistic test plans, file-effects audits, and Git PR creation reports. |

---

## 12. Advanced Workflow Mechanics

Several orchestrator modules drive the complex mechanics behind the scenes:

- **Coverage Control (`server/workflow/coverageControl.ts`)**: Manages the PRD and Beads coverage tracking loops, determining whether candidate specs have gaps and whether follow-up verification rounds are needed.
- **Execution Band (`server/workflow/executionBand.ts`)**: Demarcates the boundary between planning (editable, cancellable restarts) and runtime execution (strict isolated worktree changes).
- **Phase Attempts (`server/storage/ticketPhaseAttempts.ts`)**: Versions non-implementation retries, setup-plan regenerations, and archived planning generations so prior artifacts stay immutable.
- **Session Logging (`server/workflow/sessionStatusLogging.ts`)**: Handles the durable recording of session state transitions and OpenCode interactions.
- **Integration Phase (`server/workflow/phases/integrationPhase.ts`)**: Orchestrates the commit squashing and target branch integration logic after coding and final tests are complete.
- **Pre-Flight Check (`handlePreFlight` in `server/workflow/phases/verificationPhase.ts`, backed by `server/phases/preflight/doctor.ts`)**: Runs the pre-flight readiness checks before execution setup begins.
- **Execution Setup Plan (`server/workflow/phases/executionSetupPlanPhase.ts`)**: Handles the active versioned drafting/regeneration phase and publishes its result into the separate approval state, explicitly separating planning, human review, and environment prep from bead coding.
- **Ticket Handlers (`server/routes/ticketHandlers/**`)**: Implement the route-driven behaviors that sit around the state machine edges, including approval hashes, planning restarts, setup rewinds, blocked-error recovery actions, and OpenCode question replies.

---

## Related Docs

- [Beads & Execution](beads.md)
- [Context Engineering](context-engineering.md)
- [System Architecture](system-architecture.md)
