# Project Brief

## User Story

As a Director running `/nk-operator` waves across repositories, I want `/nk-operator` and `/gh-open-pr` to incorporate the operational fixes from our first two `draft` and `basic` runs—including an opt-in Playbill option that waits for CI and reworks failing checks before handing me a ready-for-review pull request ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))—so that worker subagents run cleanly without mid-workflow stalls, premature worktree teardowns, or red-CI pull request handoffs.

## Use-Case(s)

### Use-Case 1: Opt-In CI Check & Rework Before Director Review ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))

When the Director selects the CI-checking Playbill option on `basic`, `/nk-operator` waits for CI after opening/updating the pull request, does not report the milestone ready for Director review while CI is failing, dispatches the worker to rework in-scope CI failures in its worktree and re-checks until CI is no longer failing, escalates out-of-scope CI failures with diagnosis, and treats repositories with no CI checks as passing.

### Use-Case 2: Default `draft` and `basic` Wave Execution Without Polling Overhead

When the Director runs `draft` or `basic` (`Landing: none` default) without selecting the CI wait/rework option, `/nk-operator` does not poll remote CI checks, preserves `basic`'s `Archive -> OpenPR -> Landing` sequence, and avoids tearing down worker worktrees when further branch actions may be needed or leaving workers stuck at avoidable breakpoints.

### Use-Case 3: Clean Subagent Dispatch, Intent Clarification Reuse, and PR Hygiene

Workers run `/niko` through `Reflect` (or Level 1 completion) in a single window without stopping at `PREFLIGHT - COMPLETE`, reuse (`resume`) the same worker window if `/niko` stops at Step 5 (`Clarify Intent`) before `memory-bank/active/` exists, never open pull requests during `/niko` Step 5, and stop in `/gh-open-pr` if post-rebase tests fail rather than pushing a broken branch.

## Requirements

1. **Opt-in CI check & rework Playbill option ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)):**
   - Keep `Landing: none` as the default on `basic` (and keep `draft` unchanged) so repositories without CI or Directors who want immediate PR handoff do not pay CI polling overhead.
   - Add an easily selected Playbill option (`Landing: ci-check` / `references/landing/ci-check.md`, or equivalent) that:
     1. After the pull request exists, waits for CI checks to complete (and when selected on `basic`, keeps the PR in draft or withholds the Director-facing "ready for review" handoff until CI is no longer failing).
     2. Does not report the pull request as ready for Director review while CI is failing.
     3. If CI fails and the failure is fixable within the worker's scope, dispatches `/niko` rework in the worker's worktree, archives/cleans `memory-bank/active/`, refreshes/pushes the PR, and waits for CI again (up to the rework round cap) until CI is no longer failing, leaving the PR non-draft (ready) and open for the Director.
     4. If CI fails and fixing it is out of the worker's scope (or still failing after rework), stops and tells the Director that CI failed, why, and why the fix is out of scope.
     5. Completes cleanly when a repository has no CI checks configured (absence of checks is not a failure).
   - Keep `serial-merge` and `auto-merge` as merge modes; do not repurpose them for this open-PR gate.
2. **Remove bogus Preflight breakpoint (`references/wave-loop.md` Step 5.2):**
   - Remove `L2/L3 PREFLIGHT - COMPLETE (PASS or PASS WITH ADVISORY) → Run the /niko-build skill` from routine in-flight breakpoints so workers run Plan → Preflight → Build → QA → Reflect in one `/niko` window.
   - If a worker stops mid-workflow with an incomplete phase after `memory-bank/active/` exists, checkpoint uncommitted work with `/nk-save` if needed and resume with `Run the /niko skill` in a fresh Worker window.
3. **Reuse Worker (`resume`) for Intent Clarification (`references/wave-loop.md` Step 5.2):**
   - When a Worker stops at `/niko` Step 5 (`Clarify Intent`, before `memory-bank/active/` exists), `resume` that same Worker subagent (`resume: "<agent_id>"`) to confirm or refine intent rather than spawning a fresh context window.
   - Once `memory-bank/active/` exists, spawn a fresh Worker context window at breakpoints.
4. **Keep `basic` Archive-before-`OpenPR` ordering (`references/dod/basic-workflow.md`):**
   - Preserve `Step 2: Archive` → `Step 3: Open Pull Request` → `Step 4: Landing` in `basic-workflow.md`.
5. **Respect already-prepared coordinator branches (`nk-operator/SKILL.md` Step 3.1):**
   - Replace Step 3.1 with: *"If the coordinator checkout is on `<base>`, create and switch to `chore/wave-<task-id>`; otherwise stay on the current branch."*
6. **Subagent Dispatch Contract & PR hygiene paper cuts (`nk-operator/SKILL.md`, `references/wave-loop.md`, `rules/gh-open-pr/SKILL.md`):**
   - In `nk-operator/SKILL.md` and `references/wave-loop.md`: replace *"instead of opening a pull request"* in the initial kickoff prompt so workers are explicitly told not to open a pull request during `/niko` (PR creation belongs to Step 6 DoD), and include `"Treat the rework findings as approved intent"` on rework dispatches.
   - In `references/wave-loop.md`: instruct the Operator to acknowledge and end the turn without narrating when an intermediate background-shell notification arrives from a still-running Worker subagent.
   - In `rules/gh-open-pr/SKILL.md`: remove the machine-specific `--no-gpg-sign` flag from line 15, require stopping before push/PR creation if the post-rebase test suite fails in Pre-flight 3.3, and state in Step 4 that PR titles follow `feat`, `fix`, or `chore` by default unless the repository establishes an alternate Conventional Commit type.

## Constraints

1. Edit only canonical files under `rules/` and `rulesets/`; never edit `.cursor/` or `.claude/`.
2. Keep prompts concise and outcome-oriented per `/prompt-authoring` and `/style-asd-ste100`.
3. All ruleset symlink and README link checks (`make test`) and Mermaid diagram compilation checks must pass.

## Acceptance Criteria

1. Default `draft` and `basic` (`Landing: none`) behavior remains polling-free: the Operator may hand the Director a pull request without waiting for CI.
2. With the new CI-check option selected on `basic`, the Operator waits for CI, reworks fixable in-scope CI failures in the worker's worktree and re-checks until green, escalates out-of-scope CI failures with diagnosis, treats no-CI repos as passing, and leaves the ready PR open for the Director ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)).
3. `serial-merge` and `auto-merge` remain merge modes.
4. `wave-loop.md` no longer lists `L2/L3 PREFLIGHT - COMPLETE → Run the /niko-build skill` as a breakpoint, specifies resuming the Worker for Intent Clarification when stopped at `/niko` Step 5, and specifies ending intermediate Worker background-shell notification turns without narrating to the Director.
5. `nk-operator/SKILL.md` Step 3.1 keeps the current branch when the coordinator checkout is already off `<base>`, and the dispatch prompts forbid opening a PR during `/niko` and pass approved-intent wording on rework.
6. `rules/gh-open-pr/SKILL.md` omits `--no-gpg-sign`, stops before push/PR creation when post-rebase tests fail, and defaults PR titles to `feat`/`fix`/`chore`.
7. `make test` passes with zero errors.

## Rework

Address [PR #148](https://github.com/Texarkanine/.cursor-rules/pull/148) review findings, operator feedback, and the `rulesets/niko/README.md` legend update deferred from [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) ([#149](https://github.com/Texarkanine/.cursor-rules/issues/149)):

1. **Universal `/niko` worker entrypoint (`nk-operator/SKILL.md`, `references/wave-loop.md`):**
   - Remove `Run the /niko-plan skill` from `nk-operator/SKILL.md` Dispatch Contract item 1 (`Next phase`).
   - In `wave-loop.md` Step 4.1 (`Resumed with guidance` for `DEFERRED` and `BLOCKED (mid-niko)`) and Step 5.2 (`Blocking breakpoint`), always dispatch `Run the /niko skill` with the guidance rather than branching on `/niko-plan` or whether `memory-bank/active/` exists yet.
2. **Rework Worker stop handling (`references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`, `references/landing/ci-check.md`, `references/wave-loop.md`):**
   - Specify that driving a rework Worker back to `/niko` completion follows `wave-loop.md` Step 5.2 (including resuming the same Worker if a post-archive rework enters `/niko` Fresh and stops at Step 5 `Clarify Intent`), and include `<ticket-or-task-id>` in `OpenPR` post-rebase rework dispatches.
3. **Background `ci-check` completion routing (`references/wave-loop.md` Step 5.2):**
   - Add a Step 5.2 bullet routing a completed background `ci-check` wait to re-read `ci-check.md` and continue at **Step 2** for that milestone.
4. **Reset `LocalReview round N/2` on Director-guided rework (`references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`):**
   - Add Director-guided rework to the `LocalReview round N/2` reset list (`post-rebase, CI, or Director-guided rework pass`).
5. **Simplify `ci-check.md` Step 1 to use GitHub's check rollup (`references/landing/ci-check.md`):**
   - Remove the `.github/workflows/` trigger/filter-matching and `recent pull requests` heuristic from `ci-check.md` Step 1.
   - Instead, query `<pr>`'s checks via GitHub (`gh pr checks <pr>` / `statusCheckRollup`, allowing a brief moment for post-push check registration if initially empty) and any required status checks on `<base>`: if checks register on `<pr>` or are required on `<base>`, wait for them to complete on `<pr>`'s head SHA; if none register and none are required, treat `<pr>` as having no CI checks configured and proceed to **Step 4**.
6. **Do not re-append unchanged reflections or synthesize reflections for Level 1 reworks (`references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`):**
   - In `Harvest Reflections`, copy/append `memory-bank/active/reflection/reflection-*.md` only when the completed cycle wrote or updated it, and synthesize `reflection-<milestone-id>.md` from `memory-bank/active/` only when no reflection file for that milestone exists in the coordinator's `memory-bank/active/reflection/` yet.
7. **Re-run post-rebase test suite on `/gh-open-pr` retry (`rules/gh-open-pr/SKILL.md`):**
   - In `rules/gh-open-pr/SKILL.md` Pre-flight Step 3.3, require the project's test suite to run and pass before pushing when retrying after a post-rebase check failure even if `HEAD..origin/<base>` is `0`.
8. **Sync `rulesets/niko/README.md` legend with [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150):**
   - Update the `🧑‍💻` and `Dashed edge` legend lines in `rulesets/niko/README.md` to match `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md`.
