# Project Brief

## User Story

As a Niko operator or automated caller (such as `/nk-operator`), I want `/niko` to honor its single-entrypoint contract when a task is already in `memory-bank/active/` so that invoking `/niko` (bare or with in-task guidance/disposition) always advances the current task across boundaries instead of bouncing off or requiring internal phase skills (`/niko-plan`, `/niko-build`, `/niko-archive`) to be invoked directly.

## Use-Case(s)

### Use-Case 1: Providing in-task guidance at an operator boundary

When an active task is paused at a boundary that needs operator input (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, `Creative (Low Confidence)`, or after `COMPLEXITY-ANALYSIS - COMPLETE`), the caller runs `/niko <guidance for the current task>`. Step 3c recognizes that the input is guidance/confirmation for the active task rather than an unrelated new task, folds the guidance into `projectbrief.md` / `activeContext.md`, and proceeds to Step 6 to cross the boundary and run the target phase.

### Use-Case 2: Resuming across a `🧑‍💻` boundary with `/niko`

When a turn arrives at a dashed `🧑‍💻` transition during phase execution, it stops and waits as before. On the next turn, when the caller runs `/niko` (bare or with guidance) while `activeContext.md` is parked at a completed phase or `🧑‍💻` boundary (`PREFLIGHT - COMPLETE`, `QA - COMPLETE (FAIL)`, `CREATIVE - COMPLETE`, `COMPLEXITY-ANALYSIS - COMPLETE`, L4 `review plan`, etc.), Step 6 and the level workflows treat the `/niko` invocation as the operator input that crosses that outbound transition and executes the target phase (`Plan`, `Build`, next milestone, etc.).

### Use-Case 3: Inline disposition and direct archive at Step 3a

When `activeContext.md` shows `REFLECT COMPLETE` (or Level 1 QA `PASS`, or Level 4 `All done`), if the caller already passed `rework <findings>` or `archive` alongside `/niko`, Step 3a takes that branch directly without an extra stop-and-ask turn. When the disposition is `Archive`, it executes the archive phase directly rather than telling the caller to invoke `/niko-archive` manually.

## Requirements

1. **Step 3c (`Check for Conflicting Input`):** Distinguish conflicting new-task input (an unrelated task request while a task is in progress → warn and STOP) from no input or guidance/confirmation for the current in-progress task (record any guidance in `projectbrief.md` / `activeContext.md` and proceed to Step 6).
2. **Step 6 (`Resume Workflow`) and `🧑‍💻` boundaries in level workflows:** Keep dashed `🧑‍💻` transitions stopping the turn that arrives at the boundary, while treating a `/niko` invocation in a new turn when `activeContext.md` is already parked at a completed phase or `🧑‍💻` boundary (`PREFLIGHT - COMPLETE`, `QA - COMPLETE (FAIL)`, `CREATIVE - COMPLETE`, `COMPLEXITY-ANALYSIS - COMPLETE`, L4 `review plan`, etc.) as the operator input that crosses that outbound transition and executes the target phase (`Plan`, `Build`, next milestone, etc.).
3. **Step 3a (`Determine Disposition`):** If the caller already specified `rework` (with rework context) or `archive` alongside `/niko`, take that branch directly without an extra stop-and-ask turn; when the disposition is `Archive`, execute the archive phase rather than telling the caller to run `/niko-archive` manually.

## Constraints

1. Edit only canonical sources under `rulesets/` and `rules/` — never edit generated copies under `.cursor/` or `.claude/`.
2. Maintain the prose style and authoring standards of the repository (`/prompt-authoring`, `/style-iso-24495`, `/style-asd-ste100`, `/style-orwell-6`, `/illustrate-complexity`).
3. Preserve all Chesterton's fences and structural invariants of the Niko system (such as the inline operator-consent paragraph, the nine-site Spawn phase-mapping line, and the stopping behavior on the turn that arrives at a dashed transition).

## Acceptance Criteria

1. Invoking `/niko <guidance>` when an incomplete task is in `memory-bank/active/` (for example at `Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, `Creative (Low Confidence)`, or after `COMPLEXITY-ANALYSIS - COMPLETE`) folds the guidance into the active task and advances to the target phase (`Plan`, `Build`, etc.) instead of stopping at Step 3c.
2. Invoking `/niko` with an unrelated new task while an incomplete task is in `memory-bank/active/` still warns and stops at Step 3c.
3. Invoking bare `/niko` when parked at a `🧑‍💻` boundary (such as Level 3 `PREFLIGHT - COMPLETE (PASS)`) advances into the next phase (`Build`) instead of bouncing off and asking the caller to run `/niko-build` or `/niko-plan`.
4. Turns that arrive at a dashed `🧑‍💻` boundary during phase execution still stop and wait for the next operator turn.
5. Invoking `/niko` with `rework <findings>` or `archive` when `activeContext.md` shows `REFLECT COMPLETE` executes rework initiation (Step 3b → Step 7) or the archive phase directly without an extra prompt turn.
