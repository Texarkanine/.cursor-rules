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
- [ ] QA complete
