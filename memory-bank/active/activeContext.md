# Active Context

## Current Task: niko-parallel-operator
**Phase:** CREATIVE - FOUR WORKFLOWS & LANDING SLOT ANALYZED (AWAITING FINAL GO-AHEAD FOR PLAN)

## What Was Done
- Updated `memory-bank/active/creative/creative-naming-and-plugin-packaging.md` with:
  1. Comparison of **`Playbill`** (Play = Workflow, Roles = Slots, Cast/Understudies = Skill Overrides) vs. **`Playbook`**.
  2. The four canonical DoD workflows:
     - **`draft`** *(Default)*: Keep `active/` in Reflect → `OpenPR` (draft) → Stop.
     - **`bare-bones`**: `/niko-archive` → `OpenPR` (non-draft) → `Landing` (default: `none`).
     - **`review-loop`**: `OpenPR` (non-draft, in Reflect) → Wait `RequiredChecks` → `PRReviewTriage` (default: `/pr-feedback-judge`) → `/niko rework` loop → `/niko-archive` & push → `Landing` (default: `none`).
     - **`software-factory`**: `LocalReview` + optional `LocalReviewJudge` → `/niko rework` loop → `/niko-archive` → `OpenPR` (non-draft) → `Landing` (default: `none`).
  3. Technical analysis of **Auto-Merge (`gh pr merge --auto`) vs. Serial Merge**: explained why GitHub Auto-Merge stalls when PR #1's merge makes PR #2 `DIRTY` (e.g. `techContext.md` or lockfile overlap) or `BEHIND`, and why making **`Landing`** a plug-in slot (defaulting to `none` / leave open) *still* lets us punt serial-merge complexity out of the DoD workflows.
  4. Locked leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched and symlinking it as-is into `rulesets/niko/skills/`.

## Next Step
- Director confirms whether we ship all 4 DoD workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`) now (or start with a subset), picks `Playbill` vs. `Playbook`, and confirms punting serial-merge via the `Landing` slot so we can write the full Level 3 Implementation Plan and run `/niko-preflight`.
