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

### 1. Update `/niko` entrypoint routing, Step 3a, Step 3c, and Step 6 — prose/policy

- Files: `rulesets/niko/skills/niko/SKILL.md`
- No tests: prose/policy artifact

1. Update the State Machine Mermaid flowchart and legend:
   - Relabel `S3c` outbound edges from `"No input"` / `"Has input"` to `"No input or<br>in-task guidance"` → `Resume` and `"Conflicting<br>new task"` → `Warn`.
   - Change `Archive` in `End States` from `[/"🧑‍💻 /niko-archive"/]` to `("Archive Task")` and remove `🧑‍💻 /niko-archive` from the `Terminal nodes` stop list in `How to Navigate`.
   - Clarify the dashed-edge legend entry to note that operator input may be supplied alongside `/niko` or asked of the operator.
2. Update `Step 2: Assess L4 Sub-run` to read `memory-bank/active/.preflight-status` (if present) and distinguish `Not started` (L4 plan has passing `.preflight-status` or no `progress.md` yet → Step 7) from `In-progress` (sub-run active or L4 plan requires revision after `Preflight FAIL` or operator plan feedback → Step 6).
3. Update `Step 3a: Determine Disposition` so that inline `rework` (with rework context) or `archive` input passed alongside `/niko` is taken directly without an extra prompt turn, and `Archive` executes the archive phase directly (loading `.cursor/skills/shared/niko-archive/SKILL.md` when `milestones.md` exists or `progress.md` records an earlier cycle above Level 1, or cleaning up `memory-bank/active/` for a pure Level 1 task).
4. Update `Step 3c: Check for Conflicting Input` to distinguish a conflicting new-task request (warn and STOP) from empty input or guidance/confirmation for the active task (record guidance in `projectbrief.md` and `activeContext.md`, plus `creative/` and `tasks.md` when resolving an open question, then proceed to Step 6).
5. Update `Step 6: Resume Workflow` so that any unrecorded in-task guidance is written to `projectbrief.md` / `activeContext.md`, an `IN-PROGRESS` phase resumes in place, and a completed phase or `🧑‍💻` boundary (`COMPLEXITY-ANALYSIS - COMPLETE`, `PREFLIGHT - COMPLETE`, `QA - COMPLETE (FAIL)`, `CREATIVE - COMPLETE`, `PLAN - COMPLETE`, `BUILD - COMPLETE`) treats the `/niko` invocation as the operator input that crosses the outbound transition and executes the target phase via the workflow's Phase Mappings.

### 2. Distinguish arriving at vs. resuming across `🧑‍💻` boundaries in level workflows — prose/policy

- Files: `rulesets/niko/skills/niko/references/level2/level2-workflow.md`, `rulesets/niko/skills/niko/references/level3/level3-workflow.md`, `rulesets/niko/skills/niko/references/level4/level4-workflow.md`
- No tests: prose/policy artifact

1. In `level2-workflow.md` and `level3-workflow.md`, update the Legend (`🧑‍💻` and `Dashed edge`) and the operator-gated transitions rule so that:
   - Completing a source phase in the current turn and reaching a dashed transition still requires the agent to **STOP and wait**.
   - Invoking `/niko` (or the target phase skill) in a subsequent turn while `activeContext.md` is already parked at that completed phase supplies the operator input, crosses the dashed transition, and executes the target phase (`Plan`, `Build`, or `Archive`).
2. In `level4-workflow.md`, update the Legend and post-diagram prose so that completing Level 4 Preflight in the current turn stops and waits (`review plan` on `PASS / PASS WITH ADVISORY`, or operator guidance on `FAIL (blocking)`), while a subsequent `/niko` turn either advances into the next milestone or crosses `Preflight FAIL (blocking) -> Plan` to revise `milestones.md`.

### 3. Align boundary status and re-entry prerequisites in phase skills and references — prose/policy

- Files: `rulesets/niko/skills/niko-creative/SKILL.md`, `rulesets/niko/skills/niko/references/level2/level2-plan.md`, `rulesets/niko/skills/niko/references/level3/level3-plan.md`, `rulesets/niko/skills/niko/references/level4/level4-plan.md`, `rulesets/niko/skills/niko/references/level2/level2-build.md`, `rulesets/niko/skills/niko/references/level3/level3-build.md`, `rulesets/niko/niko/memory-bank/active/preflight-status.mdc`
- No tests: prose/policy artifact

1. In `rulesets/niko/skills/niko-creative/SKILL.md` Step 7, update `memory-bank/active/activeContext.md` to record `**Phase:** CREATIVE - COMPLETE (Low Confidence)` before committing when an open question is unresolved within a Niko workflow.
2. In `level2-plan.md`, `level3-plan.md`, and `level4-plan.md` Step 1, include `memory-bank/active/progress.md` and (if present) `memory-bank/active/.preflight-status` and `memory-bank/active/.qa-validation-status` so re-planning after `Preflight FAIL` or `QA FAIL (rearchitect)` always loads the verification findings alongside the operator's guidance.
3. In `level3-plan.md` Step 5, note that low-confidence creative re-entry happens via `/niko` (or `/niko-plan`) and picks up the operator's decision from `activeContext.md`, `projectbrief.md`, or the creative document.
4. In `level4-plan.md` Step 2, allow revising an existing `memory-bank/active/milestones.md` when re-planning after a failed Preflight or operator milestone-plan feedback before sub-runs start, while still stopping for re-entry routing otherwise.
5. In `preflight-status.mdc`, `level2-build.md`, and `level3-build.md`, update the `FAIL (blocking)` guidance note to name `/niko` (or `/niko-plan`).

## Technology Validation

No new technology - validation not required.

## Dependencies

- None (self-contained within `rulesets/niko/`).

## Challenges & Mitigations

- **Preserving turn-ending stops at `🧑‍💻` boundaries**: Weakening the dashed-transition stop rule could cause a turn that finishes Preflight or QA to run straight into Build or Plan without waiting for the operator. Mitigation: Explicitly key the rule on *when* the boundary is encountered — completing the source phase in the current turn must STOP and wait, whereas starting a turn via `/niko` when `activeContext.md` is already parked at that completed phase crosses the transition.
- **Level 1 archive edge case at Step 3a**: Pure Level 1 tasks have no `level1-archive.md`, whereas Level 1 reworks of earlier L2+ cycles do use `/niko-archive`. Mitigation: Preserve the `progress.md` check (`milestones.md` exists or `progress.md` records an earlier cycle classified above Level 1) in Step 3a when routing `Archive`.
- **Avoiding merge conflicts with open PR #148 (`nk-operator`)**: PR #148 modifies `rulesets/niko/skills/nk-operator/**` and `rulesets/niko/README.md`. Mitigation: Keep all edits scoped to `rulesets/niko/skills/niko/**`, `rulesets/niko/skills/niko-creative/SKILL.md`, and `rulesets/niko/niko/memory-bank/active/preflight-status.mdc`.

## Pre-Mortem

- **Planner re-enters after `Preflight FAIL (blocking)` via `/niko <guidance>` in a fresh context window but misses the preflight findings**: Because `niko-preflight` writes its findings only to `memory-bank/active/.preflight-status` (not `tasks.md`), a fresh window running `level2-plan.md` / `level3-plan.md` / `level4-plan.md` would miss the findings unless Step 1 of those plan files reads `.preflight-status` (and `.qa-validation-status`) when present. Addressed in Implementation Plan Unit 3.2.
- **Level 4 `Preflight FAIL (blocking)` bounces off `level4-plan.md` Step 2**: Because the first L4 plan pass creates `milestones.md` before spawning Preflight, re-entering `level4-plan.md` after `Preflight FAIL` would hit the `Confirm milestones.md does not exist` check and stop. Addressed in Implementation Plan Unit 1.2 and Unit 3.4.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
