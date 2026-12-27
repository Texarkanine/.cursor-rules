# Progress

Make `/niko` honor its single-entrypoint contract across in-progress boundaries, `🧑‍💻` transitions, and disposition handling (#149).

**Complexity:** Level 1

## 2026-12-26 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Validated operator intent against GitHub issue #149.
    - Classified task as Level 2 (Simple Enhancement) and initialized `memory-bank/active/` ephemeral files.
* Decisions made
    - Classified as Level 2 because the change spans multiple workflow/skill files in the `rulesets/niko/` subsystem with concrete, settled requirements.
* Insights
    - Preserving the distinction between the turn that arrives at a dashed `🧑‍💻` transition (which must stop) and the subsequent `/niko` turn that resumes from a parked phase (which must cross the boundary) is the central control-flow invariant.

## 2026-12-26 - PLAN - COMPLETE

* Work completed
    - Surveyed all workflow, skill, and reference files under `rulesets/niko/` and checked open PR #148 for file overlap.
    - Authored the 3-unit implementation plan in `memory-bank/active/tasks.md`.
* Decisions made
    - Scoped edits to `rulesets/niko/skills/niko/**`, `rulesets/niko/skills/niko-creative/SKILL.md`, and `rulesets/niko/niko/memory-bank/active/preflight-status.mdc` to avoid touching `nk-operator` files modified in PR #148.
    - Added `progress.md` and `.preflight-status` (if present) to Step 1 of `level2-plan.md`, `level3-plan.md`, and `level4-plan.md`, and updated `level4-plan.md` Step 2 so re-planning after `Preflight FAIL` can revise `milestones.md` in place.
* Insights
    - `niko-preflight` writes findings only to `.preflight-status`, so re-entering `Plan` from a fresh window via `/niko <guidance>` requires the plan phase to read `.preflight-status` in Step 1.

## 2026-12-26 - PREFLIGHT - COMPLETE

* Work completed
    - Checked all three plan units against the entrypoint, level workflows, phase references, and verification status formats. Recorded `FAIL (fixable)` in `memory-bank/active/.preflight-status`.
* Decisions made
    - Return to Plan to separate disposition from resume, select the QA retry from findings, and route L4 plan revisions through fresh Preflight. No TDD edits were needed.
* Insights
    - A stored result alone does not identify the next phase: QA writes only `PASS` or `FAIL`, and an earlier Preflight result can outlive a plan revision.

## 2026-12-26 - PLAN (REVISION 1) - COMPLETE

* Work completed
    - Revised `memory-bank/active/tasks.md` to address all three `FAIL (fixable)` findings and the single-gate-per-invocation advisory from Preflight.
* Decisions made
    - Kept `Reflect -> Archive` out of Step 6's generic boundary-crossing rule so post-Reflect disposition stays explicit at Step 3a (or Step 2a for L4 sub-runs).
    - Specified in Step 6 that `QA - COMPLETE (FAIL)` reads the latest QA findings in `tasks.md` and `progress.md` to select `Build` (fixable) vs `Plan` (rearchitect).
    - Keyed L4 `Not started` on `activeContext.md` showing `PREFLIGHT - COMPLETE (PASS / PASS WITH ADVISORY)` with no revision request (or absent `progress.md` between milestones), and routed `PLAN - COMPLETE` in Step 6 to `Preflight` regardless of any stale `.preflight-status`.
    - Added an entry-snapshot rule to Step 6 so each `/niko` invocation authorizes crossing at most one parked gate at entry.
* Insights
    - Keying Step 6 on an entry snapshot of `activeContext.md` prevents a single `/niko` invocation from crossing a second operator gate if the same phase/result recurs later in the turn.

## 2026-12-26 - PREFLIGHT - COMPLETE (RUN 2)

* Work completed
    - Checked the revised three-unit plan against all target files and active memory-bank rules. Recorded `FAIL (fixable)` in `memory-bank/active/.preflight-status`.
* Decisions made
    - Return to Plan to update `milestones.mdc` for L4 plan revisions, give Step 2 a route for conflicting new-task input, and complete the Step 6 phase map. No TDD edits were needed.
* Insights
    - Glob-attached rules in `niko/memory-bank/active/*.mdc` act as runtime gates when an agent edits the matching file; a plan that adds a new write path to an active file must also update that file's lifecycle rule.

## 2026-12-26 - PLAN (REVISION 2) - COMPLETE

* Work completed
    - Updated `memory-bank/active/tasks.md` to include `rulesets/niko/niko/memory-bank/active/milestones.mdc` in Unit 3, add `S2 -->|"Conflicting<br>new task"| Warn` in Unit 1, complete the Step 6 phase map (`QA - COMPLETE (PASS)` → `Reflect` and Level 1 `QA - COMPLETE (FAIL)` → `Build`), and incorporate the prose advisories.
* Decisions made
    - Routed conflicting new-task input from Step 2 directly to `Warn` in the `/niko` flowchart so both `Not started` and `In-progress` L4 states share the same guard as Step 3c.
    - Added the inline operator-consent paragraph to `rulesets/niko/skills/niko/SKILL.md` since Step 3a and Step 3b prescribe git commits.
* Insights
    - Defining "conflicting new task" as input that introduces a user story outside `projectbrief.md` gives both Step 2 and Step 3c a single deterministic classifier.

## 2026-12-26 - PREFLIGHT - COMPLETE (RUN 3)

* Work completed
    - Verified that revision 2 addresses the previous three findings. Recorded `FAIL (fixable)` in `memory-bank/active/.preflight-status`.
* Decisions made
    - Return to Plan for two routing fixes: include the current cycle in Step 3a's archive decision and handle input before advancing a completed nonfinal L4 milestone. No TDD edits were needed.
* Insights
    - Level 1 Wrap-Up can assume the current cycle is Level 1; Step 3a cannot. A complete sub-run can still belong to an unfinished project, and Step 2a deletes the outgoing sub-run's context.

## 2026-12-26 - PLAN (REVISION 3) - COMPLETE

* Work completed
    - Updated Unit 1.4 (`Step 3a`) in `memory-bank/active/tasks.md` to check whether **any** cycle in `progress.md` (including the current cycle) was classified above Level 1 before loading `niko-archive/SKILL.md`.
    - Updated Unit 1.3 (`Step 2`) in `memory-bank/active/tasks.md` to evaluate conflicting new-task input and record accepted guidance in `projectbrief.md` before `Complete` advances a nonfinal milestone via Step 2a.
* Decisions made
    - Matched `niko-archive/SKILL.md` Step 2's exact condition (`milestones.md` exists or any cycle in `progress.md` was classified above Level 1) in Step 3a.
    - Placed the Step 2 input check immediately after `All done` so nonfinal completed sub-runs also reject unrelated tasks and preserve next-milestone guidance in `projectbrief.md` across Step 2a cleanup.
* Insights
    - `projectbrief.md` is the durable bridge across Step 2a sub-run cleanup because Step 2a preserves `milestones.md`, `projectbrief.md`, and `reflection/` while deleting `activeContext.md`.

## 2026-12-26 - PREFLIGHT - COMPLETE (RUN 4)

* Work completed
    - Verified that revision 3 resolves both findings from run 3, and checked all three units against the target files. Recorded `PASS WITH ADVISORY` in `memory-bank/active/.preflight-status`.
* Decisions made
    - The plan is acceptable as written. No TDD edits were needed. Four wording and edge-case advisories and one follow-up design idea are recorded for the operator.
* Insights
    - `/nk-save` writes free-form phases such as `BUILD - implementing step 3`, so a phase map keyed on the literal `IN-PROGRESS` does not name every resumable state.

## 2026-12-26 - BUILD - COMPLETE

* Work completed
    - Implemented Units 1, 2, and 3 across 12 canonical files in `rulesets/niko/`.
    - Verified `make test` (symlink checks, README link checks, 139 unittest tests) and `git diff --check` pass cleanly.
* Decisions made
    - Applied the two Run 4 Preflight wording advisories in `rulesets/niko/skills/niko/SKILL.md` Step 6 (resuming any phase not marked `COMPLETE` in place, and using the creative document's `Recommendation` on bare `/niko` after `CREATIVE - COMPLETE`).
* Insights
    - Keeping all edits in `rulesets/niko/skills/niko/**`, `rulesets/niko/skills/niko-creative/SKILL.md`, `preflight-status.mdc`, and `milestones.mdc` leaves zero file overlap with open PR #148.

## 2026-12-26 - QA - COMPLETE

* Work completed
    - Reviewed the 12 changed files against the plan and brief, and traced the `/niko` routes by reading them. `make test` and `git diff --check` pass. Recorded `FAIL` in `memory-bank/active/.qa-validation-status`; findings are in `memory-bank/active/tasks.md`.
* Decisions made
    - `FAIL (fixable)`: Build must rerun. Let `level4-plan.md` Step 2 continue an interrupted L4 plan, and make Steps 2 and 3c stop on a request to archive, abandon, or rework unfinished work. Plan does not need to rerun.
* Insights
    - Step 2 is reached only when `milestones.md` exists, so any L4 state it sends to `Plan` must also be accepted by the `milestones.md` check in `level4-plan.md` Step 2.

## 2026-12-26 - BUILD (RUN 2) - COMPLETE

* Work completed
    - Updated `level4-plan.md` Step 2 to allow continuing in place when `progress.md` is Level 4 and `activeContext.md` does not yet show `PLAN - COMPLETE` or later.
    - Updated `niko/SKILL.md` Step 2 and Step 3c (and flowchart edge labels) so requests to archive, abandon, or rework unfinished work stop and confirm with the operator.
    - Updated `niko-creative/SKILL.md` Step 5 and `niko/SKILL.md` Step 6 to store and read the low-confidence recommendation under `**Low-Confidence Result**`, and removed duplicate parked-state lists from `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md`.
* Decisions made
    - Broadened the conflict edge label to `Conflicting input` so it accurately covers both unrelated new-task requests and premature archive/abandon/rework requests on unfinished work.
* Insights
    - Delegating parked-state enumeration solely to `niko/SKILL.md` Step 6 while keeping the arrive-versus-resume rule in the level workflows eliminates a multi-file drift surface.

## 2026-12-26 - QA - COMPLETE (RUN 2)

* Work completed
    - Rechecked the run 1 findings and reviewed the build run 2 changes against the plan and brief. `make test` and `git diff --check` pass. Recorded `FAIL` in `memory-bank/active/.qa-validation-status`; findings are in `memory-bank/active/tasks.md`.
* Decisions made
    - `FAIL (fixable)`: Build must rerun. `niko/SKILL.md` Step 2 state 2 must let `archive` and `rework` through when the final milestone's sub-run is complete. Plan does not need to rerun.
* Insights
    - A milestone stays `- [ ]` until Step 2a runs, so "unchecked milestones remain" is still true when the final sub-run completes. Any Step 2 test that uses it must account for the milestone that just finished.

## 2026-12-26 - BUILD (RUN 3) - COMPLETE

* Work completed
    - Updated `niko/SKILL.md` Step 2 state 2 so post-completion `archive` or `rework` dispositions are exempted when the single remaining unchecked milestone's sub-run is complete, allowing them to advance through Step 2a to Step 3a.
    - Clarified in `niko/SKILL.md` Step 2 and Step 3c that revisions or feedback for the current plan or phase are in-task guidance, not premature post-completion `rework` dispositions.
    - Restored the explicit `(except Reflect -> Archive, which is handled via /niko Step 2a or Step 3a, or /niko-archive)` clause in `level2-workflow.md` and `level3-workflow.md`.
* Decisions made
    - Framed the premature disposition check specifically around "post-completion `archive` or `rework` disposition" so in-task phrasing like "rework the plan to use X" is unambiguously treated as guidance.
* Insights
    - Distinguishing post-completion disposition (`archive` / `rework` of a finished task) from in-phase plan revision avoids false-positive stops on natural English guidance.

## 2026-12-26 - QA - COMPLETE (RUN 3)

* Work completed
    - Rechecked the run 2 blocking finding and advisories against the build run 3 changes, and traced the final-milestone and in-task revision routes through `niko/SKILL.md` and the level workflows. `make test` and `git diff --check` pass. Recorded `PASS` in `memory-bank/active/.qa-validation-status`; findings are in `memory-bank/active/tasks.md`.
* Decisions made
    - `PASS`: proceed to `/niko-reflect`. Three non-blocking advisories remain.
* Insights
    - Exempting the single remaining unchecked milestone when its sub-run is complete lets Step 2a flip the checkbox before Step 3a runs, so `/niko archive` and `/niko rework` work in one invocation at the end of a Level 4 task.

## 2026-12-26 - REFLECT - COMPLETE

* Work completed
    - Authored reflection document `memory-bank/active/reflection/reflection-niko-single-entrypoint-boundaries.md`.
    - Reconciled persistent memory bank files (`productContext.md`, `systemPatterns.md`, `techContext.md`) — all skipped with receipts.
* Decisions made
    - Recorded follow-up items (updating `rulesets/niko/README.md` after PR #148 merges and the `**Next Phase:**` activeContext field idea) in the reflection.
* Insights
    - Glob-attached rules in `rulesets/niko/niko/memory-bank/active/*.mdc` gate runtime edits to their active files and must be updated alongside workflow prompts that add new write/revision paths.

## 2026-12-26 - REWORK - INITIATED

* Work completed
    - Initiated rework on `niko-single-entrypoint-boundaries` (pre-rework cycle classified at Level 2).
* Decisions made
    - Restore `Archive[/"🧑‍💻 /niko-archive"/]` (and the `🧑‍💻 = Phase initiated by operator (/niko or explicit phase command)` legend entry) in `rulesets/niko/skills/niko/SKILL.md` so the flowchart displays the actual `/niko-archive` command while keeping both `/niko-archive` and `/niko` working.
    - Remove the `Step 6` and `Step 2a or Step 3a` step-number references from `rulesets/niko/skills/niko/references/level2/level2-workflow.md` and `rulesets/niko/skills/niko/references/level3/level3-workflow.md` to avoid cross-file step-number drift.
    - Keep full-file `progress.md` and `.preflight-status` (if present) in `level{2,3,4}-plan.md` Step 1, and keep the inline `**Operator consent by invocation:**` paragraph in `niko/SKILL.md`.

## 2026-12-26 - COMPLEXITY-ANALYSIS (REWORK) - COMPLETE

* Work completed
    - Classified rework cycle as Level 1 (Quick Bug Fix) and initialized `activeContext.md` and `tasks.md`.
* Decisions made
    - Level 1 is appropriate because the rework consists of two small, settled wording/diagram fixes within `rulesets/niko/skills/niko/`.
* Insights
    - The earlier Level 2 cycle remains recorded in `progress.md`, so Level 1 Wrap-Up will hand off to `/niko-archive` when complete.

## 2026-12-26 - BUILD (REWORK) - COMPLETE

* Work completed
    - Restored `Archive[/"🧑‍💻 /niko-archive"/]` and added the `🧑‍💻` legend entry in `rulesets/niko/skills/niko/SKILL.md`.
    - Removed `Step 6` and `Step 2a or Step 3a` step-number references from `rulesets/niko/skills/niko/references/level2/level2-workflow.md` and `rulesets/niko/skills/niko/references/level3/level3-workflow.md`.
    - Verified `make test` and `git diff --check` pass.
* Decisions made
    - Kept `🧑‍💻 /niko-archive` out of `How to Navigate` item 5's stop list so `/niko archive` executes the archive phase while the flowchart shows `/niko-archive`.
* Insights
    - Keeping the actual command name on `🧑‍💻` nodes across all flowcharts lets both direct `/niko-archive` and `/niko archive` stay discoverable without blocking inline execution.

## 2026-12-26 - QA (REWORK) - COMPLETE

* Work completed
    - Traced the archive and re-entry paths against the rework brief. Verified the preserved plan inputs, consent text, and Spawn instructions. `make test` passed both repository checks and all 139 tests.
* Decisions made
    - PASS. The only advisory was a trailing blank line in the Build progress entry. The canonical changes passed `git diff --check`.
* Insights
    - The operator symbol identifies who starts the phase. The disposition check determines whether this invocation can start it.

## 2026-12-26 - REWORK (RUN 2) - INITIATED

* Work completed
    - Initiated rework on `niko-single-entrypoint-boundaries` (current cycle classified at Level 1; initial cycle classified at Level 2).
* Decisions made
    - Fix PR #150 Items 1 & 4 (`discussion_r5063776737`, `discussion_r5063784604`) in `rulesets/niko/skills/niko/SKILL.md:L138`: move `"Then evaluate:"` outside the conditional guidance write so bare `/niko` also evaluates `Complete`, `Not started`, and `In-progress` in Step 2.
    - Fix PR #150 Item 3 (`discussion_r5063784600`) in `rulesets/niko/skills/niko/references/level4/level4-workflow.md:L35`: state that Preflight stops and waits on `PASS`, `PASS WITH ADVISORY`, or `FAIL (blocking)` while `FAIL (fixable)` returns directly to `Plan`.
    - Dismiss PR #150 Item 2 (`discussion_r5063784596` on `level4-plan.md:L20`) and Item 5 (`discussion_r5063784609` on `SKILL.md:L218`), and post short `/style-orwell-6` replies on PR #150 explaining why they will not be changed.

## 2026-12-26 - COMPLEXITY-ANALYSIS (REWORK RUN 2) - COMPLETE

* Work completed
    - Classified rework cycle 2 as Level 1 (Quick Bug Fix) and created `activeContext.md` and `tasks.md`.
* Decisions made
    - Level 1 applies because the changes are two isolated wording fixes in `rulesets/niko/skills/niko/` plus two PR comment replies.
* Insights
    - The initial Level 2 cycle remains in `progress.md`, so Level 1 Wrap-Up will hand off to `/niko-archive`.

## 2026-12-26 - BUILD (REWORK RUN 2) - COMPLETE

* Work completed
    - Updated `rulesets/niko/skills/niko/SKILL.md:L138` so `"Then evaluate:"` runs unconditionally after the optional guidance write in Step 2 item 3.
    - Updated `rulesets/niko/skills/niko/references/level4/level4-workflow.md:L35` so only `PASS`, `PASS WITH ADVISORY`, and `FAIL (blocking)` stop while `FAIL (fixable)` returns directly to `Plan`.
    - Posted `/style-orwell-6` replies on PR #150 for the two dismissed findings (`discussion_r5063902479`, `discussion_r5063902527`).
    - Verified `make test` and `git diff --check` pass.
* Decisions made
    - Named Step 2 item 3 `**No input or in-task guidance**` to match Step 3c item 2 and separated `Then evaluate:` into its own sentence.
* Insights
    - Moving qualifying conditions out of parentheticals and out of `if`-clauses eliminates control-flow ambiguity in prompt state machines.

## 2026-12-26 - QA (REWORK RUN 2) - COMPLETE

* Work completed
    - Verified both routing fixes (`SKILL.md:L138` and `level4-workflow.md:L35`), the two PR #150 dismissal replies (`discussion_r5063902479`, `discussion_r5063902527`), `make test` (139 unit tests + ruleset checks), and `git diff --check`.
* Decisions made
    - `PASS` (recorded in `memory-bank/active/.qa-validation-status`).
* Insights
    - Separating conditional guidance writes from unconditional state evaluation makes both bare and guided `/niko` deterministic at Step 2.

## 2026-12-26 - QA (REWORK RUN 2) - COMPLETE

* Work completed
    - Traced bare and guided entry through Step 2 and checked all four Preflight outcomes against the Level 4 diagram. Verified both dismissal replies on [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) and confirmed the two dismissed sites did not change. Both repository checks, all 139 tests, and `git diff --check` passed.
* Decisions made
    - PASS. One citation advisory in `tasks.md` does not require a Build rerun.
* Insights
    - `complexity-analysis.md` Step 1 selects the classification target. The `milestones.mdc` lifecycle table specifies the permitted sub-run levels.
