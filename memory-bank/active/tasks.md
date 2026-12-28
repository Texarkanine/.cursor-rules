# Current Task: nk-operator-feedback-1 (Rework)

**Complexity:** Level 1

## Rework Summary

### What Broke & Why
1. **Leaky `/niko-plan` dispatches (`nk-operator/SKILL.md`, `references/wave-loop.md`):** Prior to [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) ([#149](https://github.com/Texarkanine/.cursor-rules/issues/149)), `/niko` bounced off in-progress boundaries when given guidance, forcing `nk-operator` to dispatch `/niko-plan` on `BLOCKED (mid-niko)` while leaving `DEFERRED` vulnerable to `/niko` Step 3c if `memory-bank/active/` existed.
2. **Post-archive rework stop handling (`basic-workflow.md`, `draft-workflow.md`, `ci-check.md`, `wave-loop.md`):** Rework dispatches after `Archive` enter `/niko` Fresh (no `memory-bank/active/`) and can stop at `/niko` Step 5 (`Clarify Intent`), while rework instructions only said `"drive the worker back to /niko completion"` without referencing `wave-loop.md` Step 5.2 or passing `<ticket-or-task-id>` on `OpenPR` rework.
3. **Unrouted background `ci-check` completion (`wave-loop.md` Step 5.2):** Step 5.2 exempted background `ci-check` waits from the quiet-ack rule but had no bullet routing their completion back to `ci-check.md` Step 2.
4. **`LocalReview` counter not reset on Director-guided rework (`basic-workflow.md`, `draft-workflow.md`):** Re-entering Step 1 after `BLOCKED (LocalReview)` kept `LocalReview round 2/2`, causing immediate re-escalation after one audit.
5. **Invented `.github/workflows/` filter/recent-PR heuristics (`ci-check.md` Step 1):** Hand-rolled trigger/filter and recent-PR heuristics re-implemented GitHub's own trigger evaluation and caused false `BLOCKED (ci-check)` timeouts on path/branch-filtered PRs.
6. **Redundant reflection harvesting on Level 1 reworks (`basic-workflow.md`, `draft-workflow.md`):** Keying branch 1 on `reflection-*.md` existence rather than whether the completed cycle wrote/updated it re-appended old reflections or synthesized unnecessary reflections for Level 1 reworks after Level 2+ cycles.
7. **Skipped test suite on `/gh-open-pr` post-rebase retry (`rules/gh-open-pr/SKILL.md`):** Because a completed rebase leaves `HEAD..origin/<base>` at `0`, retrying `/gh-open-pr` after a post-rebase test failure skipped the test suite.
8. **Deferred README legend (`rulesets/niko/README.md`):** [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) deferred updating the `🧑‍💻` and `Dashed edge` legend lines in `rulesets/niko/README.md` to avoid conflicting with PR #148.

### What Changed & Files Affected
- `rulesets/niko/skills/nk-operator/SKILL.md`: Removed `Run the /niko-plan skill` from Dispatch Contract item 1 (`Next phase: Run the /niko skill or Run the /niko-archive skill`) and added `or` before the final example on `DoD slot skill`.
- `rulesets/niko/skills/nk-operator/references/wave-loop.md`: Routed both `DEFERRED` and `BLOCKED (mid-niko)` guidance dispatches (including `<ticket-or-task-id>` and `"Treat the task definition and Director guidance as approved intent"`) and Step 5.2 `Blocking breakpoint` resolutions through `Run the /niko skill`; handled Operator-awaited background `ci-check` wait completion in the Step 5.2 lead-in before the Worker-window `memory-bank/active/` inspection; routed Director-guided DoD rework through Step 5.2 with `<ticket-or-task-id>`, a reset `LocalReview` counter, and explicit retry context when re-running `OpenPR` without code changes; broadened Step 5 `Intent clarification` `resume` to cover rework intent.
- `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md` & `draft-workflow.md`: Reset `LocalReview round N/2` on Director-guided rework; routed rework completion through `wave-loop.md` Step 5.2 and included `<ticket-or-task-id>` in `OpenPR` rework dispatches; updated `Harvest Reflections` to copy/append only when the completed cycle wrote/updated `reflection-*.md` and synthesize `reflection-<milestone-id>.md` only when no reflection file for the milestone exists in the coordinator's `memory-bank/active/reflection/` yet (leaving existing reflections as-is).
- `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`: Simplified Step 1 to inspect `<pr>`'s checks via GitHub (`gh pr checks <pr>` / `statusCheckRollup`, allowing a brief moment for post-push registration if initially empty) and required status checks on `<base>`; placed all three check outcomes (passing, failing, stuck/unregistered) in Step 2; routed Step 3 rework completion through `wave-loop.md` Step 5.2 and cleaned up step bolding.
- `rules/gh-open-pr/SKILL.md`: Required Pre-flight Step 3.3 to run and pass the project's test suite whenever a rebase was performed or when retrying `/gh-open-pr` after a post-rebase check failure.
- `rulesets/niko/README.md`: Updated the `🧑‍💻` and `Dashed edge` legend lines to match [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150).

## Status
- [x] Build complete (`make test` 139 tests OK, `git diff --check` clean)
- [x] QA — `PASS` (all 8 rework items met; previous QA advisories 1–3 fixed; 3 non-blocking advisories in `.qa-validation-status`)
