# Task: Make /niko honor its single-entrypoint contract across in-progress boundaries

* Task ID: niko-single-entrypoint-boundaries
* Complexity: Level 2
* Type: bug fix / simple enhancement

Update `/niko` and its level workflow and phase references so that invoking `/niko` (bare or with in-task guidance or disposition) advances an active task across `🧑‍💻` boundaries, folds in-task guidance into the active memory bank instead of rejecting it at Step 3c, and executes `rework` or `archive` dispositions directly at Step 3a (#149).

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior. All modified files are prose/policy prompt artifacts under `rulesets/niko/`, which are outside TDD scope per `.cursor/rules/shared/always-tdd.mdc`. Existing mechanical checks (`make test`) will be run during verification.

### Test Infrastructure

- Framework: `make test` (shell link/symlink scripts in `scripts/` + Python `unittest` in `tests/`)
- Test location: `scripts/`, `tests/`
- Conventions: No change-detector tests on prompt prose per `.cursor/rules/shared/always-tdd.mdc`
- New test files: none

## Implementation Plan

### 1. [x] Update `/niko` entrypoint routing, Step 2, Step 3a, Step 3c, and Step 6 — prose/policy

- Files: `rulesets/niko/skills/niko/SKILL.md`
- No tests: prose/policy artifact

1. Add the standard inline `**Operator consent by invocation:**` paragraph at the top of `rulesets/niko/skills/niko/SKILL.md` (since Step 3a and Step 3b prescribe git commits, matching `memory-bank/systemPatterns.md`).
2. Update the State Machine Mermaid flowchart and legend:
   - Relabel `S3c` outbound edges from `"No input"` / `"Has input"` to `"No input or<br>in-task guidance"` → `Resume` and `"Conflicting<br>new task"` → `Warn`.
   - Add `S2 -->|"Conflicting<br>new task"| Warn` so unrelated new-task input during an active L4 project has an explicit route to `Warn`.
   - Change `Archive` in `End States` from `[/"🧑‍💻 /niko-archive"/]` to `("Archive Task")` and remove `🧑‍💻 /niko-archive` from the `Terminal nodes` stop list in `How to Navigate`.
   - Clarify the dashed-edge legend entry to note that operator input may be supplied alongside `/niko` or asked of the operator.
3. Update `Step 2: Assess L4 Sub-run` to route L4 by completion state, current phase, and operator input:
   - **All done** (→ Step 3a): every milestone in `milestones.md` is already `- [x]` and no sub-run is in progress (`tasks.md`, `activeContext.md`, and `progress.md` are absent).
   - Otherwise, before mutating any files or taking **Complete**, **Not started**, or **In-progress**, evaluate any user input provided alongside `/niko` against `memory-bank/active/projectbrief.md`:
     - **Conflicting new task** (→ `⚠️ STOP: Work in-progress`): input introduces a user story outside `memory-bank/active/projectbrief.md`. Warn the operator that an L4 project is in-progress and must be archived or explicitly abandoned before starting new work. STOP and wait before modifying any files.
     - If in-task guidance or milestone-plan revisions were provided alongside `/niko` (other than a final-milestone `rework` / `archive` disposition that Step 3a will consume after Step 2a checks off the last milestone), record the guidance in `memory-bank/active/projectbrief.md` (which Step 2a preserves so Step 7 carries it into the next sub-run's `activeContext.md`) and, when not entering Step 2a, in `memory-bank/active/activeContext.md` (plus `memory-bank/active/creative/` and `tasks.md` if resolving an open question).
   - Then select which state applies:
     - **Complete** (→ Step 2a): `activeContext.md` shows `REFLECT COMPLETE`, or the sub-run's complexity (from `progress.md`) is Level 1 and `.qa-validation-status` shows `PASS`.
     - **Not started** (→ Step 7): unchecked `- [ ]` milestones remain in `milestones.md`, and either `progress.md` does not exist (between milestones after Step 2a) or `progress.md` has `**Complexity:** Level 4` with `activeContext.md` at `PREFLIGHT - COMPLETE (PASS)` or `PREFLIGHT - COMPLETE (PASS WITH ADVISORY)` and no milestone-plan revision requested alongside `/niko`.
     - **In-progress** (→ Step 6): a sub-run is active, or `progress.md` has `**Complexity:** Level 4` and the L4 plan is not yet approved (`COMPLEXITY-ANALYSIS - COMPLETE`, `PLAN - IN-PROGRESS`, `PLAN - COMPLETE` awaiting fresh Preflight, `PREFLIGHT - COMPLETE (FAIL ...)`, or the operator provided milestone-plan revisions at `review plan`).
4. Update `Step 3a: Determine Disposition` so that only an explicit `rework` or `archive` disposition passed alongside `/niko` selects a branch directly without stopping; bare `/niko` still asks the operator (**rework** or **archive?**) and stops. When the disposition is `Archive`, execute the archive phase directly: if `milestones.md` exists or **any** cycle in `progress.md` (including the current one) was classified above Level 1, load `.cursor/skills/shared/niko-archive/SKILL.md` and follow its instructions; otherwise (standalone task where every cycle was Level 1), delete `memory-bank/active/` and commit `chore: clean up memory-bank/active after [task-id]`.
5. Update `Step 3c: Check for Conflicting Input` to distinguish a conflicting new-task request from in-task guidance using a concrete test ("input is a conflicting new task if it introduces a user story outside `memory-bank/active/projectbrief.md`; otherwise it is in-task guidance"):
   - **Conflicting new task** → ⚠️ Warn the operator that work is in-progress and must be archived or explicitly abandoned before starting new work. STOP and wait.
   - **No input or in-task guidance** → If guidance was provided, record it in `memory-bank/active/projectbrief.md` and `memory-bank/active/activeContext.md` (and in the relevant `memory-bank/active/creative/` document and `memory-bank/active/tasks.md` if resolving an open question), then proceed to Step 6.
6. Update `Step 6: Resume Workflow`:
   - Read `progress.md` (`**Complexity:**`), `activeContext.md` (`**Phase:**`), `tasks.md`, and `.preflight-status` / `.qa-validation-status` (if present).
   - Snapshot the parked phase at entry. A `/niko` invocation authorizes crossing **at most one** parked outbound transition at entry; once the selected target phase starts executing in this turn, ordinary workflow stops apply (including if the same phase or result recurs later in the turn).
   - Map the entry snapshot to the target phase to execute via the level workflow's Phase Mappings:
     - `IN-PROGRESS` phase → resume that phase in place.
     - `COMPLEXITY-ANALYSIS - COMPLETE` → `Build` (Level 1) or `Plan` (Level 2, 3, 4).
     - `CREATIVE - COMPLETE` (or `Plan` paused on a Low Confidence open question) → `Plan`.
     - `PLAN - COMPLETE` → `Preflight` (even if an older `.preflight-status` exists from a prior pass).
     - `PREFLIGHT - COMPLETE`: read the first line of `.preflight-status` — `FAIL (fixable)` or `FAIL (blocking)` → `Plan` (when `FAIL (blocking)` is resumed via bare `/niko` with no new operator guidance, treat the recommendation in `.preflight-status` as the operator's direction); `PASS` or `PASS WITH ADVISORY` → `Build` (Level 2 or Level 3) or `Plan` (Level 4 when entered via Step 2 with operator milestone-plan revisions).
     - `BUILD - COMPLETE` → `QA`.
     - `QA - COMPLETE (PASS)` (Level 2 or Level 3 paused before Reflect) → `Reflect`.
     - `QA - COMPLETE (FAIL)`: for Level 1, always `Build`; for Level 2 or Level 3, read the latest QA findings in `tasks.md` and `progress.md` to determine whether QA recorded a build rerun (`FAIL (fixable)` → `Build`) or a plan revision (`FAIL (rearchitect)` → `Plan`).
     - Note that completed tasks (`REFLECT COMPLETE` or Level 1 QA `PASS`) are routed by Step 2a or Step 3a, never Step 6.

### 2. [x] Distinguish arriving at vs. resuming across in-progress `🧑‍💻` boundaries in level workflows — prose/policy

- Files: `rulesets/niko/skills/niko/references/level2/level2-workflow.md`, `rulesets/niko/skills/niko/references/level3/level3-workflow.md`, `rulesets/niko/skills/niko/references/level4/level4-workflow.md`
- No tests: prose/policy artifact

1. In `level2-workflow.md` and `level3-workflow.md`, update the Legend (`🧑‍💻` and `Dashed edge`) and the operator-gated transitions rule so that:
   - Completing a source phase during the current turn and arriving at any dashed transition (`Reflect -> Archive`, `Preflight FAIL (blocking) -> Plan`, `QA FAIL (rearchitect) -> Plan`, and in Level 3 `Creative (Low Confidence) -> Plan` and `Preflight PASS / PASS WITH ADVISORY -> Build`) requires the agent to **STOP and wait**.
   - When `/niko` Step 6 resumes a task that was already parked at an in-progress boundary at turn entry (`Preflight FAIL (blocking) -> Plan`, `QA FAIL (rearchitect) -> Plan`, and in Level 3 `Creative (Low Confidence) -> Plan` and `Preflight PASS / PASS WITH ADVISORY -> Build`), that entry invocation crosses the single parked transition and executes the target phase (`Plan` or `Build`). Exclude `Reflect -> Archive` from generic Step 6 resume, as post-Reflect completion is routed through `/niko` Step 2a (L4 sub-run) or Step 3a (explicit `rework` vs `archive` disposition) or direct `/niko-archive`.
2. In `level4-workflow.md`, update the Legend and post-diagram prose so that completing Level 4 Preflight during the current turn stops and waits (`review plan` on `PASS / PASS WITH ADVISORY`, or operator guidance on `FAIL (blocking)`), while a subsequent `/niko` turn advances into the next milestone (when Preflight passed and no plan revision was requested) or crosses into Level 4 `Plan` (followed by a fresh `Preflight`) when Preflight failed or the operator requested milestone-plan revisions.

### 3. [x] Align boundary status and re-entry prerequisites in phase skills, references, and rules — prose/policy

- Files: `rulesets/niko/skills/niko-creative/SKILL.md`, `rulesets/niko/skills/niko/references/level2/level2-plan.md`, `rulesets/niko/skills/niko/references/level3/level3-plan.md`, `rulesets/niko/skills/niko/references/level4/level4-plan.md`, `rulesets/niko/skills/niko/references/level2/level2-build.md`, `rulesets/niko/skills/niko/references/level3/level3-build.md`, `rulesets/niko/niko/memory-bank/active/preflight-status.mdc`, `rulesets/niko/niko/memory-bank/active/milestones.mdc`
- No tests: prose/policy artifact

1. In `rulesets/niko/skills/niko-creative/SKILL.md` Step 7, update `memory-bank/active/activeContext.md` to record `**Phase:** CREATIVE - COMPLETE (Low Confidence)` before committing when an open question is unresolved within a Niko workflow.
2. In `level2-plan.md`, `level3-plan.md`, and `level4-plan.md` Step 1, include `memory-bank/active/progress.md` and `memory-bank/active/.preflight-status` (if present) so re-planning after `Preflight FAIL` or `QA FAIL (rearchitect)` always loads the latest verification findings alongside `tasks.md`, `projectbrief.md`, and `activeContext.md`.
3. In `level3-plan.md` Step 5, note that low-confidence creative re-entry happens via `/niko` (or `/niko-plan`) and picks up the operator's decision from `activeContext.md`, `projectbrief.md`, or the creative document.
4. In `level4-plan.md` Step 2, allow revising an existing `memory-bank/active/milestones.md` when re-planning before sub-runs start (after a failed Preflight or operator milestone-plan revision request, which then writes `PLAN - COMPLETE` in Step 5 and spawns a fresh Preflight in Step 7), while still stopping for re-entry routing otherwise.
5. In `rulesets/niko/niko/memory-bank/active/milestones.mdc` under `## Lifecycle`, update the `L4 Plan phase` row to `Creates or revises memory-bank/active/milestones.md (before the first sub-run is classified)` and add a row for `/niko` Step 3b (`Appends a Rework milestone when rework is initiated on a completed L4 task`) so the glob-attached rule permits both lifecycle edits.
6. In `preflight-status.mdc`, `level2-build.md`, and `level3-build.md`, update the `FAIL (blocking)` guidance note to name `/niko` (or `/niko-plan`).

## Technology Validation

No new technology - validation not required.

## Dependencies

- None (self-contained within `rulesets/niko/`).

## Challenges & Mitigations

- **Preserving turn-ending stops and preventing multi-gate skipping in one turn**: Weakening the dashed-transition stop rule could cause a turn to run across two operator gates in one invocation. Mitigation: Snapshot the parked phase at Step 6 entry; authorize crossing only that single entry transition, and require any dashed transition reached after a phase completes in the current turn to STOP and wait.
- **Selecting the right retry phase on `QA - COMPLETE (FAIL)` and covering all non-terminal states**: `.qa-validation-status` stores only `PASS` or `FAIL`, whereas `niko-qa` writes whether `Build` (fixable) or `Plan` (rearchitect) must rerun into `tasks.md` and `progress.md`, and Level 1 always reruns `Build`. Mitigation: Explicitly include `QA - COMPLETE (PASS)` → `Reflect` (L2/L3), Level 1 `QA - COMPLETE (FAIL)` → `Build`, and Level 2/3 `QA - COMPLETE (FAIL)` reading `tasks.md` / `progress.md` in Step 6.
- **Conflicting new-task input or next-milestone guidance during an L4 project (including at nonfinal milestone handoff)**: Without checking input before `Complete` / `Step 2a`, an unrelated task passed when Milestone A completes would delete Milestone A's files and start Milestone B, and guidance for Milestone B would be lost if written only to `activeContext.md`. Mitigation: Evaluate input in Step 2 before `Complete`, `Not started`, or `In-progress` (after `All done`), route conflicting new-task requests to `Warn` before any mutation, and record accepted guidance in `projectbrief.md` (which Step 2a preserves so Step 7 carries it into the new sub-run's `activeContext.md`).
- **`milestones.mdc` lifecycle guard blocking L4 plan revisions**: `milestones.mdc` previously listed only `Creates` for the L4 Plan phase. Mitigation: Update the `L4 Plan phase` row in `milestones.mdc` to `Creates or revises (before the first sub-run is classified)` and add the Step 3b rework row.
- **Keeping post-Reflect disposition explicit**: Bare `/niko` at `REFLECT COMPLETE` must ask `rework` vs `archive` (or advance the L4 milestone at Step 2a), not auto-archive. Mitigation: Keep `Reflect -> Archive` out of Step 6's generic boundary-crossing rule and require an explicit disposition in Step 3a.
- **Routing L4 revisions through fresh Preflight**: Revising `milestones.md` writes `PLAN - COMPLETE` while an old `PASS` in `.preflight-status` may still exist on disk. Mitigation: Key Step 2's `Not started` branch on `activeContext.md` being at `PREFLIGHT - COMPLETE (PASS / PASS WITH ADVISORY)` with no revision request, and route `PLAN - COMPLETE` in Step 6 to `Preflight` regardless of any prior `.preflight-status`.
- **Archive routing across all levels at Step 3a**: Pure Level 1 tasks have no `level1-archive.md`, whereas first-cycle L2/L3 tasks and Level 1 reworks of earlier L2+ cycles do use `/niko-archive`. Mitigation: Match `niko-archive/SKILL.md` Step 2 in Step 3a (`milestones.md` exists or **any** cycle in `progress.md`, including the current one, was classified above Level 1 → load `niko-archive/SKILL.md`; otherwise clean up `memory-bank/active/` directly).
- **Avoiding merge conflicts with open PR #148 (`nk-operator`)**: PR #148 modifies `rulesets/niko/skills/nk-operator/**` and `rulesets/niko/README.md`. Mitigation: Keep all edits scoped to `rulesets/niko/skills/niko/**`, `rulesets/niko/skills/niko-creative/SKILL.md`, `rulesets/niko/niko/memory-bank/active/preflight-status.mdc`, and `rulesets/niko/niko/memory-bank/active/milestones.mdc` (none of which are touched by PR #148).

## Pre-Mortem

- **Planner re-enters after `Preflight FAIL (blocking)` via `/niko <guidance>` in a fresh context window but misses the preflight findings**: Because `niko-preflight` writes its findings only to `memory-bank/active/.preflight-status` (not `tasks.md`), a fresh window running `level2-plan.md` / `level3-plan.md` / `level4-plan.md` would miss the findings unless Step 1 of those plan files reads `.preflight-status` when present. Addressed in Implementation Plan Unit 3.2.
- **Level 4 `Preflight FAIL (blocking)` or operator milestone revision bounces off `level4-plan.md` Step 2, violates `milestones.mdc`, or skips fresh Preflight**: Addressed in Implementation Plan Unit 1.3, Unit 1.6, Unit 3.4, and Unit 3.5.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [x] Preflight
- [x] Build
- [x] QA - Run 3 PASS (advisories only)

## QA Findings

### Run 3

Run 3 result: `PASS`. Build run 3 fixes the run 2 blocking finding and the first two run 2 advisories. No new blocking issues.

#### Run 2 Findings Rechecked

- **Blocking finding 1 is fixed.** In `niko/SKILL.md` Step 2, state 2 now stops on a post-completion `archive` or `rework` only when more than one milestone is unchecked or the one remaining milestone's sub-run is not complete. When the final sub-run completes, `/niko archive` and `/niko rework <findings>` pass state 2. State 3 does not record them as guidance. The task is **Complete**, so the route goes to Step 2a, which checks off the milestone, and then to Step 3a, which uses the disposition. For a nonfinal milestone, the same request still stops. A completed `Rework:` milestone (all others `- [x]`) also passes, which is correct.
- **The "rework unfinished work" advisory is fixed.** Steps 2 and 3c now stop only on a *post-completion* `archive` or `rework` disposition, and both say that revisions to the current plan or phase are in-task guidance. `/niko rework the plan to use approach B` at `PREFLIGHT - COMPLETE (FAIL (blocking))` now goes to Step 6.
- **The `Reflect -> Archive` exclusion is back** in `level2-workflow.md` and `level3-workflow.md`, with the same wording in both.

#### Advisory

- **State 2 in Step 2 is a dense sentence.** It has three triggers, a nested two-way condition, and a guidance carve-out. It routes correctly, but a later edit could break it. A future simplification could name the **Complete** test below it instead of saying "sub-run is not yet complete". This does not block.
- **Carried, still open:** `/niko abandon` has no way forward after confirmation, and this existed before the task. The first L4 sub-run can inherit the L4 plan's phase from `activeContext.md`. Some closing messages name only `/niko-archive`.
- **Carried, still deferred:** `rulesets/niko/README.md` (lines 140 and 142) still has the old legend text: "initiated by operator with explicit command" and "Dashed edge ... (STOP and wait)". PR #148 is still open and edits this file. Update the README after that PR lands.

#### Verified

- `make test` passed: symlink check, README link check, and 139 unit tests. `git diff --check` is clean for `rulesets/` and `rules/`.
- No files under `.cursor/` or `.claude/` changed. Build run 3 changed only `niko/SKILL.md`, `level2-workflow.md`, and `level3-workflow.md`, and none of them are in PR #148. The Spawn phase-mapping lines and the inline operator-consent paragraph were not changed.
- Routes were checked by reading them. No live `/niko` run was performed.

### Run 2

Run 2 result: `FAIL (fixable)`. Build must rerun to fix finding 1. Plan does not need to rerun: the plan already describes the correct behavior.

#### Blocking

1. **`/niko archive` or `/niko rework` is refused when the final Level 4 milestone completes (Regression).** In `niko/SKILL.md` Step 2, state 2 (Conflicting input) now stops on a request to archive, abandon, or rework "while unchecked milestones or an active sub-run remain". When the final milestone finishes, its checkbox is still `- [ ]`, because Step 2a checks it off later. State 2 is evaluated first, so the request goes to `Warn` and never reaches Step 2a or Step 3a. It also contradicts state 3, which exempts "a final-milestone `rework` or `archive` disposition that Step 3a will consume after Step 2a". This breaks acceptance criterion 5 and Use-Case 3 for Level 4. The files do not change on a stop, so repeating the command stops again. Build run 2 introduced this while fixing run 1 finding 2. Fix: in state 2, exempt `archive` and `rework` when the sub-run is complete and its milestone is the only unchecked one.

#### Advisory

- **"Rework unfinished work" can catch valid guidance.** Steps 2 and 3c stop when input asks to rework unfinished work. `/niko rework the plan to use approach B` at `PREFLIGHT - COMPLETE (FAIL (blocking))` is in-task guidance under acceptance criterion 1, but it matches that wording. The same applies to "rework the milestones" at L4 `review plan`. Fix it with finding 1: limit the stop to the post-completion `rework` disposition, and say that changes to the current plan or phase are guidance.
- **The Level 2 and 3 workflows lost the `Reflect -> Archive` exclusion.** Plan Unit 2.1 requires it. The shortened sentence now introduces a list that includes `Reflect -> Archive`, so it reads as if Step 6 crosses that transition too. Step 2 and Step 3 route `REFLECT COMPLETE` before Step 6, so behavior is still correct. A short "except `Reflect -> Archive`" restores it without repeating the parked-state list.
- **`/niko abandon` has no way forward.** Step 3c tells the operator that work must be "explicitly abandoned", but no step says what to do once the operator confirms. The gap existed before this task.
- **`rulesets/niko/README.md` does not describe the new behavior.** Its legend says dashed edges stop and wait, and it does not mention `/niko <guidance>`, `/niko archive`, or `/niko rework`. The existing text is not wrong. The plan left this file out because open PR #148 edits it, so update it after that PR lands.
- **Carried from run 1, still open:** the first L4 sub-run can inherit the L4 plan's phase from `activeContext.md`, and some closing messages name only `/niko-archive`. Neither blocks.

#### Run 1 Findings Rechecked

- Finding 1 (interrupted Level 4 plan) is fixed. `level4-plan.md` Step 2 now continues when `activeContext.md` does not yet show `PLAN - COMPLETE`.
- Finding 2 (archive or abandon treated as guidance) is fixed for standalone tasks and for nonfinal milestones. The fix caused run 2 finding 1.
- The low-confidence recommendation is fixed. `niko-creative` Step 5 writes it under `**Low-Confidence Result**`, and Step 6 reads it there.

#### Verified

- `make test` passed: symlink check, README link check, and 139 unit tests. `git diff --check` is clean for `rulesets/` and `rules/`.
- No files under `.cursor/` or `.claude/` changed. None of the changed `rulesets/` files are in PR #148.
- Routes were checked by reading them. No live `/niko` run was performed.
