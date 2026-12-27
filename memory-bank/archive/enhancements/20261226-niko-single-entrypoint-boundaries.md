---
task_id: niko-single-entrypoint-boundaries
complexity_level: 2
date: 2026-12-26
status: completed
---

# TASK ARCHIVE: Make /niko Honor Its Single-Entrypoint Contract Across In-Progress Boundaries

## SUMMARY

Updated `/niko` (`rulesets/niko/skills/niko/SKILL.md`), the Level 2/3/4 workflow files, and supporting phase skills and active memory-bank rules so that invoking `/niko` (bare or with in-task guidance or disposition) advances an active task across `🧑‍💻` boundaries on resume, folds in-task guidance into the active memory bank instead of rejecting it at Step 3c, and accepts inline `rework` or `archive` dispositions directly at Step 3a ([#149](https://github.com/Texarkanine/.cursor-rules/issues/149), [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150)).

## REQUIREMENTS

1. **Step 3c (`Check for Conflicting Input`) & Step 2 (`Assess L4 Sub-run`):** Distinguish conflicting input (an unrelated new-task user story outside `projectbrief.md`, a request to abandon the task, or a premature post-completion `archive` / `rework` disposition on unfinished work → warn and STOP) from empty input or in-task guidance/revisions for the active task (record guidance in `projectbrief.md` / `activeContext.md` and continue).
2. **Step 6 (`Resume Workflow`) & `🧑‍💻` boundaries in level workflows:** Keep dashed `🧑‍💻` transitions stopping the turn that arrives at the boundary, while treating a `/niko` invocation in a subsequent turn when `activeContext.md` is already parked at a completed phase or `🧑‍💻` boundary (`PREFLIGHT - COMPLETE`, `QA - COMPLETE (FAIL)`, `CREATIVE - COMPLETE`, `COMPLEXITY-ANALYSIS - COMPLETE`, L4 `review plan`, etc.) as the operator input that crosses at most one parked outbound transition and executes the target phase (`Plan`, `Build`, `Preflight`, `QA`, `Reflect`, or next milestone).
3. **Step 3a (`Determine Disposition`):** When `activeContext.md` shows `REFLECT COMPLETE` (or Level 1 QA `PASS`, or Level 4 `All done`), accept an inline `rework` or `archive` disposition directly without an extra stop-and-ask turn, and execute the archive phase directly when the disposition is `Archive`.

## IMPLEMENTATION

- **`rulesets/niko/skills/niko/SKILL.md`:**
  - Added the standard inline `**Operator consent by invocation:**` paragraph.
  - Updated the state-machine flowchart and legend to route `Conflicting input` from both `S2` and `S3c` to `Warn`, keep `Archive[/"🧑‍💻 /niko-archive"/]` in `End States` while removing it from `How to Navigate` item 5's stop list, and document `🧑‍💻 = Phase initiated by operator (/niko or explicit phase command)`.
  - Updated Step 2 to evaluate `All done`, `Conflicting input` (exempting a post-completion `archive` or `rework` disposition when the single remaining unchecked milestone's sub-run is already complete), and `No input or in-task guidance` (recording any guidance before unconditionally evaluating `Complete`, `Not started`, and `In-progress`).
  - Updated Step 3a to accept inline `rework` or `archive` dispositions and execute `niko-archive/SKILL.md` (or direct `memory-bank/active/` cleanup for pure Level 1 tasks) when archiving.
  - Updated Step 3c to classify input against `projectbrief.md` and record in-task guidance before proceeding to Step 6.
  - Updated Step 6 to snapshot `activeContext.md` `**Phase:**` at turn entry, cross at most one parked outbound transition per `/niko` invocation, and map every resumable state (`IN-PROGRESS` / mid-phase checkpoint, `COMPLEXITY-ANALYSIS - COMPLETE`, `CREATIVE - COMPLETE`, `PLAN - COMPLETE`, `PREFLIGHT - COMPLETE`, `BUILD - COMPLETE`, `QA - COMPLETE (PASS)`, `QA - COMPLETE (FAIL)`) to its target phase.
- **`rulesets/niko/skills/niko/references/level2/level2-workflow.md`, `level3/level3-workflow.md`, `level4/level4-workflow.md`:**
  - Updated the legend and dashed-transition prose to distinguish arriving at a boundary during the current turn (STOP and wait) from resuming a task already parked at a boundary via `/niko` (crosses the transition and executes the target phase, except `Reflect -> Archive`). In `level4-workflow.md`, specified that Preflight stops on `PASS`, `PASS WITH ADVISORY`, or `FAIL (blocking)` while `FAIL (fixable)` returns directly to `Plan`.
- **`rulesets/niko/skills/niko-creative/SKILL.md` & `rulesets/niko/skills/niko/references/level{2,3,4}/level*-{plan,build}.md`:**
  - Recorded `**Low-Confidence Result**` and `**Phase:** CREATIVE - COMPLETE (Low Confidence)` in `niko-creative/SKILL.md`.
  - Added `progress.md` and `.preflight-status` (if present) to Step 1 of `level2-plan.md`, `level3-plan.md`, and `level4-plan.md`.
  - Updated `level4-plan.md` Step 2 and `rulesets/niko/niko/memory-bank/active/milestones.mdc` (`## Lifecycle`) so an unapproved initial Level 4 plan can be continued or revised in place and Step 3b rework can append a `Rework:` milestone.
  - Updated `rulesets/niko/niko/memory-bank/active/preflight-status.mdc`, `level2-build.md`, and `level3-build.md` to name `/niko` (or `/niko-plan`) for `FAIL (blocking)` recovery.

## TESTING

- Ran `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and 139 unit tests in `tests/choose-verification-model`) and `git diff --check` across every build and rework pass.
- Validated the initial Level 2 plan across 4 `/niko-preflight` runs and 3 `/niko-qa` runs, followed by two Level 1 rework cycles (for operator diagram/coupling feedback and PR #150 automated review feedback), each verified with a `/niko-qa` subagent run (`PASS`).

## LESSONS LEARNED

- Glob-attached rules in `rulesets/niko/niko/memory-bank/active/*.mdc` (such as `milestones.mdc`) act as runtime gates when an agent edits the matching active file; adding a revision or rework write path in a workflow prompt requires updating the matching `.mdc` lifecycle table.
- In Level 4 re-entry (`Step 2`), a completed sub-run's milestone remains `- [ ]` in `milestones.md` until `Step 2a` checks it off, so any condition in `Step 2` that tests whether the project is finished must account for the single remaining `- [ ]` milestone whose sub-run is already `Complete`.
- Niko flowcharts should keep the actual slash command on `🧑‍💻` nodes (`[/"🧑‍💻 /niko-archive"/]`, `[/"🧑‍💻 /niko-plan"/]`, `[/"🧑‍💻 /niko-build"/]`) rather than generic action labels, since both the explicit phase command and `/niko` are valid operator entrypoints.

## PROCESS IMPROVEMENTS

- Keeping the enumerated parked-state routing table in one place (`niko/SKILL.md` Step 6) while stating only the arrive-versus-resume rule in `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md` without cross-file step numbers prevents drift across the level workflows.

## TECHNICAL IMPROVEMENTS

- **Explicit `**Next Phase:**` field in `activeContext.md`:** Each phase that finishes or pauses at a boundary (`Complexity Analysis`, `Plan`, `Creative`, `Preflight`, `Build`, `QA`, `Reflect`) could write an explicit `**Next Phase:** <target> (auto | operator-gated)` field into `memory-bank/active/activeContext.md` alongside `**Phase:**`, allowing `/niko` Step 6 to read and consume a single field at turn entry instead of reconstructing the outbound transition across multiple status files.

## NEXT STEPS

- Update the legend in `rulesets/niko/README.md` (deferred during this task to avoid file overlap with open PR #148) once PR #148 merges.
- Run `ai-rizz sync` in consumer repositories after [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) merges.
