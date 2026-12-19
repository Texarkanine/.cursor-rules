# Progress

Design and build a pluggable system for parallel operation of individual Niko workflows (issue #119), anchored on Brave's L4 coordinator + flat depth-1 context window architecture, strict anti-overprompting subagent invocation, and pluggable quality gates and Definitions of Done with at least two options at every juncture.

**Complexity:** Level 3

## 2026-12-18 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Ingested GitHub issue #119 and all six comments (Tachi, Niko, Operator, Ox Alpha, reflection, Brave).
    - Confirmed intent restatement with Director, explicitly capturing the anti-overprompting principle ("never compete with the skill's own instructions when launching a subagent"), post-QA quality gate slot, and pluggable Definition of Done.
    - Classified task as Level 3 and initialized ephemeral memory bank files.
* Decisions made
    - Classified as Level 3 rather than Level 4 because the deliverable is a cohesive ruleset/skill architecture within `rulesets/niko/` and `rules/` that requires deep `/niko-creative` design exploration and visualization before authoring.
* Insights
    - Level 3's Plan -> Creative loop is the exact mechanism needed to explore and visualize the plug-in junctures, L4/operator unification, and DoD options before locking the implementation plan.

## 2026-12-18 - CREATIVE - COMPLETE

* Work completed
    - Researched git history, archives, and Stockroom transcripts (`a16n` oxlint wave `267db437`, `SumMem` waves `12d98f81` and `a1ca43db`, earlier `/nk-operator` exploration `afff9337`, and `/slobac-audit` build runs).
    - Authored and finalized `memory-bank/active/creative/creative-pluggable-parallel-operator.md` and `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`.
* Decisions made
    - **Entrypoint & Hierarchy:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), with the three-tier hierarchy **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
    - **Natural Breakpoints (Path M1):** Leave `level{1,2,3,4}-workflow.md` untouched. Workers run to their natural terminal stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1), starting a fresh context window at each stop. Rework loops invoke `/niko rework ...` from `REFLECT COMPLETE` (or L1 `QA PASS`), which `/niko` Step 3a/3b natively supports.
    - **Two-Dimensional `Playbill` Architecture:** A **Playbill** pairs one of four curated **DoD Workflows** (`draft` [default], `bare-bones`, `review-loop`, `software-factory` under `rulesets/niko/skills/nk-operator/references/dod/`) with non-strict **Slot Overrides** (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, `Landing`).
    - **Landing & Conflict Discipline:** `Landing` is a plug-in slot at the end of the non-draft DoD workflows (defaulting to `none` / leave open, with pluggable `auto-merge`, `serial-merge`, and `wave-branch` options), and workers/operators bake in base-branch rebasing and TDD conflict resolution.
    - **Skill Bundling:** Symlink `rules/github-open-a-pull-request-gh` (untouched) and `rules/pr-feedback-judge` into `rulesets/niko/skills/`. Keep `rulesets/niko/README.md` concise and human-oriented.
* Insights
    - Modeling DoD as a curated workflow with named skill slots (and user customizations as a `Playbill` that selects a workflow slug and overrides a subset of slots) gives users battle-tested state machines plus arbitrary third-party skill pluggability without ugly `/nkdod` prefixes.

## 2026-12-18 - PLAN - COMPLETE

* Work completed
    - Completed Level 3 Implementation Plan in `memory-bank/active/tasks.md` with 5 ordered prose/policy implementation units, pinned Mermaid architecture diagrams, component & boundary analysis, challenges & mitigations, and pre-mortem.
* Decisions made
    - Structured `Landing` slot definitions in `rulesets/niko/skills/nk-operator/references/landing-modes.md` so `bare-bones`, `review-loop`, and `software-factory` share one canonical specification of `none`, `auto-merge`, `serial-merge`, and `wave-branch` without duplicating prose.
* Insights
    - Keeping `rules/github-open-a-pull-request-gh/SKILL.md` untouched and symlinking it alongside `rules/pr-feedback-judge/SKILL.md` into `rulesets/niko/skills/` provides out-of-the-box defaults for `OpenPR` and `PRReviewTriage` with zero breaking changes.

## 2026-12-18 - PREFLIGHT - COMPLETE

* Work completed
    - Validated the Level 3 plan against codebase reality (TDD encoding, conventions, dependency impact, conflicts, completeness).
* Decisions made
    - `.preflight-status` first line: `FAIL (fixable)`. No plan edits (no TDD swap or strike needed; all units are prose/policy).
* Insights
    - Main blocker: `github-open-a-pull-request-gh` hard-codes `--draft`, so the planned "non-draft" OpenPR invocation contradicts the untouched skill. Also: dispatch contract omits rework payload, capstone archive lacks a worker-outcome harvest, and `milestones.mdc` lifecycle exception is unrecorded.

## 2026-12-18 - PLAN (REVISION 2) - COMPLETE

* Work completed
    - Revised `memory-bank/active/tasks.md` and `memory-bank/active/projectbrief.md` to resolve all four `FAIL (fixable)` findings and incorporate the preflight advisories.
* Decisions made
    - Model non-draft PR creation as invoking `/github-open-a-pull-request-gh` as-is (opening a draft PR without competing with the skill's instructions) followed by `gh pr ready <pr>`.
    - Harvest each worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before worker archive/teardown so `level4-archive.md` has all milestone reflections to inline.
    - Add `/nk-operator` to the Lifecycle table in `rulesets/niko/niko/memory-bank/active/milestones.mdc`.
* Insights
    - Separating `OpenPR` (draft creation via `/github-open-a-pull-request-gh`) from `gh pr ready <pr>` honors the "never compete with a skill's own instructions" invariant 100% literally while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.

## 2026-12-18 - PREFLIGHT (RUN 2) - COMPLETE

* Work completed
    - Re-validated the revised Level 3 plan against codebase reality. Confirmed all four run 1 findings are resolved.
* Decisions made
    - `.preflight-status` first line: `FAIL (fixable)`. No plan edits (all units are prose/policy).
* Insights
    - Three remaining fixable items: `/pr-feedback-judge` is URL-driven and cannot judge pre-PR `LocalReview` findings (`LocalReviewJudge`); `OpenPR` and `LocalReviewJudge` each need a second concrete option (not just "custom skill"); and coordinator `progress.md` needs `**Complexity:** Level 4` so the capstone `/niko-archive` can route.

## 2026-12-18 - PLAN (REVISION 3) - COMPLETE

* Work completed
    - Updated `memory-bank/active/tasks.md` to resolve all three Run 2 `FAIL (fixable)` findings and advisories.
* Decisions made
    - Scoped `/pr-feedback-judge` strictly to post-PR `PRReviewTriage` and defined two concrete pre-PR `LocalReviewJudge` options: `operator` (filtered LLM judgment) and `pass-through` (direct forwarding to `/niko` rework).
    - Added `gh-cli-direct` as the second concrete `OpenPR` option alongside `/github-open-a-pull-request-gh` and added the Complete Slot Catalog table to Pinned Info.
    - Specified `**Complexity:** Level 4` in the coordinator's `progress.md` at wave initialization so capstone `/niko-archive` routes to `level4-archive.md`.
* Insights
    - `operator` (filtered) vs. `pass-through` (unfiltered) in `LocalReviewJudge` directly encodes the two local-review feedback modes discussed with the Director during Creative exploration.

## 2026-12-18 - PREFLIGHT (RUN 3) - COMPLETE

* Work completed
    - Re-validated the revision 3 plan against codebase reality. Confirmed all three run 2 findings are resolved.
* Decisions made
    - `.preflight-status` first line: `FAIL (fixable)`. No plan edits (all units are prose/policy).
* Insights
    - Remaining fixable item: allowing a worker task to classify as Level 4 inside its worktree leaves it without `REFLECT COMPLETE`, a single reflection file to harvest, or a Step 3a `rework` route. Milestones must be L1–L3 scoped, escalating to the Director to split if a worker classifies as L4.

## 2026-12-18 - PLAN (REVISION 4) - COMPLETE

* Work completed
    - Updated `memory-bank/active/projectbrief.md` and `memory-bank/active/tasks.md` to enforce L1–L3 milestone scoping (escalating to the Director to split if a worker classifies a milestone as L4) and integrate the Run 3 advisories (`wave-branch` post-capstone aggregate PR ordering, `RequiredChecks` in `WF4` diagram, and durable round counters in `progress.md`).
* Decisions made
    - Align wave milestone scoping strictly with `milestones.mdc` (`L1/L2/L3 scoped — not itself L4`) so every worker reaches `REFLECT COMPLETE` or L1 `QA PASS`.
* Insights
    - Enforcing L1–L3 milestone scoping at the worker boundary closes the last state-machine gap between `/niko` Step 3 (`Assess Standalone Task`) and the DoD workflows.

## 2026-12-18 - PREFLIGHT (RUN 4) - COMPLETE

* Work completed
    - Re-validated the revision 4 plan against codebase reality. Confirmed all four run 3 items are resolved.
* Decisions made
    - `.preflight-status` first line: `FAIL (fixable)`. No plan edits (all units are prose/policy).
* Insights
    - Remaining fixable item: `niko-reflect` routes by the latest `**Complexity:**` in `progress.md` and `level1-workflow.md` has no Reflect phase mapping, so running `/niko-reflect` after an L1 rework of an L2+ task would fail to route (and is unnecessary because `/niko` Step 3 and `niko-archive` Step 2 already handle L1 reworks of L2+ tasks natively).

## 2026-12-18 - PLAN (REVISION 5) - COMPLETE

* Work completed
    - Removed the `/niko-reflect` step after L1 rework in `memory-bank/active/tasks.md` and integrated the Run 4 advisories (`* Task ID: <wave-id>` in the coordinator's `tasks.md` stub, and coordinator-only note in `milestones.mdc`).
* Decisions made
    - Rely on `/niko` Step 3 (`Level 1` + `.qa-validation-status` `PASS` = `Complete`) and `niko-archive` Step 2 (routes by highest complexity across `progress.md`) for L1 reworks of L2+ tasks.
* Insights
    - Commit `c59cdc1` (#134) already built whole-task archive routing after a lower-level rework into `niko-archive/SKILL.md` and `level1-workflow.md`, so `/nk-operator` needs zero extra `/niko-reflect` glue after an L1 rework.
