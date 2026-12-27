---
task_id: niko-single-entrypoint-boundaries
date: 2026-12-26
complexity_level: 2
---

# Reflection: Make /niko honor its single-entrypoint contract across in-progress boundaries

## Summary

Updated `/niko` (`rulesets/niko/skills/niko/SKILL.md`), the Level 2/3/4 workflow files, and supporting phase skills/rules so that `/niko` advances active tasks across `🧑‍💻` boundaries on resume, folds in-task guidance into the active memory bank instead of rejecting it as a conflicting task at Step 3c, and executes `rework` or `archive` dispositions directly at Step 3a (#149).

## Requirements vs Outcome

All requirements and acceptance criteria from [#149](https://github.com/Texarkanine/.cursor-rules/issues/149) were satisfied:
- Step 3c (and Step 2 for Level 4) distinguishes conflicting input (a user story outside `projectbrief.md`, a request to abandon, or a premature post-completion `archive` / `rework` disposition) from empty input or in-task guidance/revisions for the active task.
- Step 6 snapshots the parked phase at turn entry and crosses at most one parked outbound transition (`Plan`, `Build`, `Preflight`, `QA`, `Reflect`) without bouncing off `🧑‍💻` nodes, while level workflows still stop and wait when a phase completes during the current turn and reaches a dashed transition.
- Step 3a accepts inline `rework <findings>` or `archive` dispositions without an extra stop-and-ask turn and executes the archive phase directly when the disposition is `Archive`.

## Plan Accuracy

The 3-unit structure held throughout, while Preflight (4 runs) and QA (3 runs) sharpened several multi-file interactions before completion:
- Added `rulesets/niko/niko/memory-bank/active/milestones.mdc` to Unit 3 because its glob-attached lifecycle table previously forbade `level4-plan.md` from revising an existing `milestones.md`.
- Completed the Step 6 phase map (`QA - COMPLETE (PASS)` → `Reflect` and Level 1 `QA - COMPLETE (FAIL)` → `Build`) and added `S2 -->|"Conflicting<br>input"| Warn` to the `/niko` state-machine flowchart.
- Scoped premature-disposition stops in Steps 2 and 3c so final-milestone completion in Level 4 lets `archive` / `rework` pass through Step 2a → Step 3a, and in-task phrasing like "rework the plan to use X" is treated as guidance.

## Build & QA Observations

- Mechanical verification (`make test` covering ruleset symlinks, README links, and 139 unit tests, plus `git diff --check`) passed on every pass.
- QA Run 1 caught that an interrupted Level 4 plan (`milestones.md` already written before `PLAN - COMPLETE`) needed permission in `level4-plan.md` Step 2 to continue in place, and that `/niko abandon` or `/niko archive` on unfinished work needed to stop at Steps 2/3c.
- QA Run 2 caught that checking for `archive`/`rework` while "unchecked milestones remain" in Step 2 blocked `/niko archive` when the final milestone had just finished (since its checkbox stays `- [ ]` until Step 2a runs). Build Run 3 exempted the single remaining completed milestone and passed QA Run 3 cleanly.
- A follow-up Level 1 rework cycle restored `Archive[/"🧑‍💻 /niko-archive"/]` (and the `🧑‍💻` legend line) in `niko/SKILL.md` so the flowchart displays the actual `/niko-archive` command, and removed the `Step 6` / `Step 2a or Step 3a` step numbers from `level2-workflow.md` and `level3-workflow.md` to avoid cross-file step-number coupling. Passed QA cleanly.
- A second Level 1 rework cycle addressed PR #150 review comments by separating the conditional guidance write from the unconditional state evaluation in `niko/SKILL.md` Step 2 item 3 (`**No input or in-task guidance** ... Then evaluate:`) and moving `PASS`, `PASS WITH ADVISORY`, and `FAIL (blocking)` out of the parenthetical in `level4-workflow.md` so `FAIL (fixable)` unambiguously returns directly to `Plan`. Passed QA cleanly.

## Insights

### Technical
- Glob-attached rules in `rulesets/niko/niko/memory-bank/active/*.mdc` (such as `milestones.mdc`) act as runtime gates when an agent opens the matching active file to edit it; adding a revision or rework write path in a workflow prompt requires updating the matching `.mdc` lifecycle table.
- In Level 4 re-entry (`Step 2`), a completed sub-run's milestone remains `- [ ]` in `milestones.md` until `Step 2a` checks it off, so any condition in `Step 2` that tests whether the project is finished must account for the single remaining `- [ ]` milestone whose sub-run is already `Complete`.
- Niko flowcharts should keep the actual slash command on `🧑‍💻` nodes (`[/"🧑‍💻 /niko-archive"/]`, `[/"🧑‍💻 /niko-plan"/]`, `[/"🧑‍💻 /niko-build"/]`) rather than generic action labels, since both the explicit phase command and `/niko` are valid operator entrypoints.

### Process
- Keeping the enumerated parked-state routing table in one place (`niko/SKILL.md` Step 6) while stating only the arrive-versus-resume rule in `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md` prevented cross-file drift across the level workflows.

### Million-Dollar Question

Each phase that finishes or pauses at a boundary (`Complexity Analysis`, `Plan`, `Creative`, `Preflight`, `Build`, `QA`, `Reflect`) would write an explicit `**Next Phase:** <target> (auto | operator-gated)` field into `memory-bank/active/activeContext.md` alongside `**Phase:**`. Step 6 would then read and consume that single field at turn entry instead of reconstructing the outbound transition from `activeContext.md`, `.preflight-status`, `.qa-validation-status`, and QA prose in `tasks.md` / `progress.md`.
