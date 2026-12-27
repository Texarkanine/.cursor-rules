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

## Rework

1. **Restore `Archive[/"🧑‍💻 /niko-archive"/]` in `rulesets/niko/skills/niko/SKILL.md`:**
   - In the `End States` subgraph of `rulesets/niko/skills/niko/SKILL.md`, change `Archive("Archive Task")` back to `Archive[/"🧑‍💻 /niko-archive"/]` so the flowchart shows the actual `/niko-archive` command (matching `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md`), and include `- 🧑‍💻 = Phase initiated by operator (/niko or explicit phase command)` in the chart legend.
   - Keep `🧑‍💻 /niko-archive` out of `How to Navigate` item 5's `"mean stop — do not continue"` list and keep Step 3a executing the archive when the `Archive` branch is taken via `/niko archive` (while bare `/niko` still stops at `S3a` to ask **rework** or **archive?**, allowing the operator to run `/niko-archive` or `/niko archive` next).
2. **Drop `niko/SKILL.md` step numbers from `level2-workflow.md` and `level3-workflow.md`:**
   - In `rulesets/niko/skills/niko/references/level2/level2-workflow.md` and `rulesets/niko/skills/niko/references/level3/level3-workflow.md`, remove the `Step 6` and `Step 2a or Step 3a` step-number references so the prose states the boundary rule without coupling to `niko/SKILL.md`'s step numbering:
     `When /niko resumes a task already parked at an in-progress boundary at turn entry, that entry invocation supplies the operator input to cross the selected transition and execute its target phase (except Reflect -> Archive):`
3. **Keep as-is:**
   - Keep full-file `- memory-bank/active/progress.md` and `- memory-bank/active/.preflight-status` (if present) in Step 1 of `level2-plan.md`, `level3-plan.md`, and `level4-plan.md`.
   - Keep the inline `**Operator consent by invocation:**` paragraph in `rulesets/niko/skills/niko/SKILL.md` alongside the existing copies in `level{1..4}-workflow.md`.

## Rework (PR #150 Review Feedback)

1. **Fix `rulesets/niko/skills/niko/SKILL.md` Step 2 item 3 (Items 1 & 4 — `discussion_r5063776737`, `discussion_r5063784604`):**
   - Separate the conditional guidance write from the state evaluation so that bare `/niko` (with no guidance) also evaluates `Complete`, `Not started`, and `In-progress`.
2. **Fix `rulesets/niko/skills/niko/references/level4/level4-workflow.md` line 35 (Item 3 — `discussion_r5063784600`):**
   - Move `PASS`, `PASS WITH ADVISORY`, and `FAIL (blocking)` out of the parenthetical into the `When Preflight completes...` condition so `FAIL (fixable)` is clearly excluded from the stop rule and returns directly to `Plan`.
3. **Dismiss and reply on PR #150 in `/style-orwell-6` for Items 2 & 5 (`discussion_r5063784596`, `discussion_r5063784609`):**
   - Do not modify `level4-plan.md:L20` (Item 2) or `SKILL.md:L218` (Item 5); post a short `/style-orwell-6` reply on each of those two review threads explaining why.

