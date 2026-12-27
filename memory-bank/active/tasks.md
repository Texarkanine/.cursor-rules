# Current Task: niko-single-entrypoint-boundaries

**Complexity:** Level 1

## Fix Summary

- **What broke / why**:
  1. In `rulesets/niko/skills/niko/SKILL.md:L138` (Step 2 item 3), `"then evaluate:"` sat inside the `if the operator provided in-task guidance ...` sentence, leaving bare `/niko` with no explicit instruction to evaluate `Complete`, `Not started`, and `In-progress`.
  2. In `rulesets/niko/skills/niko/references/level4/level4-workflow.md:L35`, `"When Preflight completes in the current turn, STOP and wait for the operator (review plan on PASS / PASS WITH ADVISORY, or operator guidance on FAIL (blocking))"` placed the stopping outcomes inside a parenthetical, making the main clause read as if `FAIL (fixable)` also stops instead of returning directly to `Plan`.
- **What changed**:
  1. Updated `rulesets/niko/skills/niko/SKILL.md:L138` to `3. **No input or in-task guidance**: if the operator provided ..., record the guidance .... Then evaluate:` so state evaluation runs unconditionally on both bare `/niko` and `/niko <guidance>`.
  2. Updated `rulesets/niko/skills/niko/references/level4/level4-workflow.md:L35` to `When Preflight completes in the current turn with PASS, PASS WITH ADVISORY, or FAIL (blocking), STOP and wait for the operator; FAIL (fixable) returns directly to Plan.`
  3. Posted short `/style-orwell-6` dismissal replies on PR #150 for the two dismissed comments (`discussion_r5063784596` → `discussion_r5063902479`, `discussion_r5063784609` → `discussion_r5063902527`).
- **Files affected**:
  - `rulesets/niko/skills/niko/SKILL.md`
  - `rulesets/niko/skills/niko/references/level4/level4-workflow.md`

## Status

- [x] Build complete
- [x] QA complete

## QA Results

PASS. Bare and guided `/niko` both evaluate all three Level 4 sub-run states. The Preflight stop rule matches the diagram: only `FAIL (fixable)` returns directly to Plan. Both [Item 2](https://github.com/Texarkanine/.cursor-rules/pull/150#discussion_r5063902479) and [Item 5](https://github.com/Texarkanine/.cursor-rules/pull/150#discussion_r5063902527) received replies, and neither dismissed site changed. `make test` passed both repository checks and all 139 tests. `git diff --check` passed for the rework.

- Advisory: The Item 2 reply cites `complexity-analysis.md` Step 1 as a level guard. It selects the milestone but does not cap the level. The `milestones.mdc` lifecycle table explicitly limits sub-runs to L1–L3. This citation issue does not affect routing or require a Build rerun.
