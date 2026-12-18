# Active Context

## Current Task: niko-parallel-operator
**Phase:** PLAN - COMPLETE (REVISED FOR PREFLIGHT FIXABLE FINDINGS)

## What Was Done
- Updated `memory-bank/active/projectbrief.md` and `memory-bank/active/tasks.md` to resolve all four `FAIL (fixable)` findings and incorporate the advisories from Preflight Run 1 (`118d4fed-b7b0-4bc0-b34f-5efa08086ed9`):
  1. **Non-draft PR promotion (`gh pr ready`):** Non-draft DoD workflows (`bare-bones`, `review-loop`, `software-factory`) now invoke `/github-open-a-pull-request-gh` as-is (honoring its `--draft` instruction without competing prompt text) and then run `gh pr ready <pr>` to mark the PR ready for review.
  2. **Rework payload in Subagent Dispatch Contract:** Explicitly added item (3) (`rework` disposition + findings/report-path/PR-URL) to the permitted dispatch context so `/niko` Step 3a transitions directly to Step 3b without stalling.
  3. **Worker reflection harvest before Archive/Teardown:** Added an explicit harvest step copying each worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before the worker runs `/niko-archive` and before `git worktree remove`, so `level4-archive.md` has all milestone reflections ready to inline.
  4. **`milestones.mdc` Lifecycle table update:** Added `rulesets/niko/niko/memory-bank/active/milestones.mdc` to Unit 1 to document `/nk-operator` wave initialization and milestone check-off.
  5. **Advisories integrated:** Added `**Playbill:**` discriminator in `projectbrief.md` for Step 0 wave detection; standardized on `.cursor/skills/shared/nk-operator/references/...` paths; recorded the depth-2 ceiling in `projectbrief.md` and `tasks.md`; enumerated ≥2 concrete options for `RequiredChecks` and `LocalReviewJudge`; and included updating the `nk-*` namespace bullet in `rulesets/niko/README.md`.

## Next Step
- Commit changes (`chore: saving work before preflight phase`) and spawn a verification subagent to re-run `/niko-preflight`.
