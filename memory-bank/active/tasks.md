# Task: Apply `/nk-operator` & `/gh-open-pr` Post-Run Feedback and Opt-In CI Check ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))

* Task ID: nk-operator-feedback-1
* Complexity: Level 2
* Type: simple enhancement

Apply the operational feedback from the first two `/nk-operator` waves (`draft` on `a16n` and `basic` on `jekyll-llm-sidecars`) and implement [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) by adding an opt-in `ci-check` Landing mode (`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`) that waits for CI checks, reworks fixable in-scope failures in the worker's worktree, escalates out-of-scope failures with diagnosis, treats no-CI repositories as passing, and leaves the non-draft pull request open for the Director.

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior. All modified and created files (`rules/gh-open-pr/SKILL.md`, `rulesets/niko/skills/nk-operator/**`, and `rulesets/niko/README.md`) are prose/policy prompt and documentation artifacts out of scope of `.cursor/rules/shared/always-tdd.mdc`.

### Test Infrastructure

- Framework: `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and Python `unittest` suite in `tests/`)
- Test location: `scripts/`, `tests/`
- Conventions: No change-detector tests on prompt/skill Markdown prose; verify symlink integrity, README relative links, and existing unit tests via `make test`.
- New test files: none

## Implementation Plan

### 1. Harden `/gh-open-pr` rebase gate, commit command, and title convention — prose/policy

- Files: `rules/gh-open-pr/SKILL.md`
- No tests: prose/policy artifact

1. In `## Pre-flight and Branch Hygiene` item 2, remove `--no-gpg-sign` from `git --no-pager commit --no-gpg-sign ...` so the shared skill stays machine-agnostic (`git --no-pager commit ...`).
2. In `## Pre-flight and Branch Hygiene` item 3.3, add an explicit halt (`🛑`) when any check fails after rebasing onto `origin/<base>`: stop before pushing or creating/updating the pull request and report the failure to the caller.
3. In `## Preparation and Pull Request Creation` item 4, state that pull request titles use Conventional Commits (`type(scope): summary`) preferring `feat`, `fix`, or `chore` unless the repository establishes an alternate type, and reuse a single commit's subject when it already matches.

### 2. Update `/nk-operator` dispatch contract, coordinator branch check, and worker loop — prose/policy

- Files: `rulesets/niko/skills/nk-operator/SKILL.md`, `rulesets/niko/skills/nk-operator/references/wave-loop.md`
- No tests: prose/policy artifact

1. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Subagent Dispatch Contract`):
   - Item 1 ("Next phase"): replace `Run the /niko-build skill` with `Run the /niko skill` (`Run the /niko skill`, `Run the /niko-plan skill`, `Run the /niko-archive skill`).
   - Item 2 ("Initial kickoff intent") and the example fence, plus `rulesets/niko/skills/nk-operator/references/wave-loop.md` (`## Step 5: Drive Worker Windows` item 1): replace `"instead of opening a pull request"` with `"Do not open a pull request during /niko"` so workers do not open pull requests before Step 6.
   - Item 2 ("Rework disposition"): add `"Treat the rework findings as approved intent"` to the rework disposition instructions.
2. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Playbill Resolution and Slot Catalog` and `## Step 2: Clarify Wave and Playbill` item 2):
   - Add `ci-check` to the `Landing` slot options table.
   - In Step 2.2 compatibility examples, note that `basic` / `ci-check` requires an `OpenPR` skill that supports `non-draft` pull requests and updating an existing pull request.
3. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Step 3: Plan Milestones` item 1), replace the branch instruction with: `"1. **Ensure Coordinator Branch:** If the coordinator checkout is on <base>, create and switch to chore/wave-<task-id>; otherwise stay on the current branch."`
4. In `rulesets/niko/skills/nk-operator/references/wave-loop.md`:
   - In `## Step 4: Provision Worktrees` item 1, exclude unchecked `- [ ]` milestones whose latest disposition in `progress.md` is an unresolved `BLOCKED` or `DEFERRED` (and report unresolved `BLOCKED` or `DEFERRED` milestones to the Director when no unblocked milestones remain).
   - In `## Step 5: Drive Worker Windows` item 2:
     - Instruct the Operator that when a notification arrives for an intermediate background shell command started inside a still-running Worker subagent (not a background wait the Operator itself is awaiting, such as `ci-check`), acknowledge it and end the turn without narrating to the Director.
     - Add an **Intent clarification (Worker stopped at `/niko` Step 5)** bullet instructing the Operator to resume the same Worker subagent (falling back to a fresh Worker window if it cannot be resumed) to confirm or refine the restatement against the approved ticket intent.
     - Under **Routine in-flight breakpoint**, remove `L2/L3 PREFLIGHT - COMPLETE (PASS or PASS WITH ADVISORY) → Run the /niko-build skill` and route any incomplete mid-workflow stop to `Run the /nk-save skill` (if uncommitted work exists) followed by `Run the /niko skill` in a fresh Worker window.
     - Under **Blocking breakpoint**, log `BLOCKED` in the coordinator's `progress.md` when escalating to the Director so Step 4.1 does not re-select the milestone until resolved.

### 3. Add opt-in `ci-check` Landing mode ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) and wire `basic-workflow.md`, `draft-workflow.md`, `wave-branch.md`, and `README.md` — prose/policy

- Files: `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`, `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`, `rulesets/niko/README.md`
- No tests: prose/policy artifact

1. Create `rulesets/niko/skills/nk-operator/references/landing/ci-check.md` with the operator consent header, permanent-branch rule, and 4-step procedure implementing [#146](https://github.com/Texarkanine/.cursor-rules/issues/146):
   - **Step 1 (Wait for CI Checks):**
     - Check whether the repository configures pull-request CI workflows (e.g. `.github/workflows/`) or reports status checks / check-runs on `<base>` or recent pull requests. If neither exists, treat the repository as having no CI configured and proceed immediately to Step 4.
     - Otherwise, wait in the background (so sibling Workers can continue in parallel) for checks to register and complete on `<pr>`'s current head SHA; when the background wait finishes, resume at Step 2. Do not report `<pr>` as ready for Director review while checks are pending or failing.
     - If expected checks fail to register within ~60 seconds (for example due to merge conflicts or workflow approval gates) or remain stuck beyond a reasonable timeout, proceed to Step 3's escalation path with the observed PR/check state.
   - **Step 2 (Evaluate Check Outcomes):** When all checks pass, proceed to Step 4. When any check fails, inspect the failure logs and judge whether fixing it is (a) in scope for the milestone worker or (b) out of scope.
   - **Step 3 (Rework or Escalate Failing Checks):**
     - If in scope and `CI rework round <= 2`: log `CI rework round N/2` in the coordinator's `memory-bank/active/progress.md`, spawn a fresh Worker window in the milestone's worktree (`Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent` with the failing check details), drive `/niko` to completion, re-run `basic-workflow.md` Steps 1–3 (`LocalReview` with a fresh `LocalReview` round counter for this rework, `Archive`, and `OpenPR` with spec `non-draft`) to archive/clean `memory-bank/active/` and push the updated branch, and return to Step 1 to wait for CI on the new head.
     - If out of scope, stuck/unregistered, or still failing after 2 CI rework rounds: 🛑 log `BLOCKED` in the coordinator's `memory-bank/active/progress.md`, leave the milestone `- [ ]` in `milestones.md`, do not claim `<pr>` is ready for review, and report to the Director that CI failed on `<pr>`, the diagnosis of why it failed, and why the fix is on the Director's plate.
   - **Step 4 (Hand Off Ready Pull Request to Director):** Leave `<pr>` open and non-draft for the Director to review and merge, report `<pr>` ready for review, and pause any dependent DAG branch in `milestones.md` until the Director merges `<pr>` into `<base>`.
2. Update `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md` and `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`:
   - Update the Mermaid flowcharts in both `basic-workflow.md` and `draft-workflow.md` to show the `OpenPR` post-rebase rework edge (`round <= 2`) back to Worker rework (`B_RW` / `D_RW`), and in `basic-workflow.md` also show the `Landing (ci-check)` rework edge (`round <= 2`) back to `B_RW`.
   - In Step 1.3 (`Act on Findings`) of both `basic-workflow.md` and `draft-workflow.md`, include `"Treat the rework findings as approved intent"` in the `LocalReview` rework dispatch, and record `BLOCKED` in the coordinator's `progress.md` when escalating after 2 rework rounds.
   - In `basic-workflow.md` Step 2.1 and `draft-workflow.md` Step 2.2 (`Harvest Reflections`), specify that if `memory-bank/active/reflection/reflection-<milestone-id>.md` already exists in the coordinator checkout from an earlier cycle, append the new rework cycle's reflection to it rather than overwriting it.
   - In `basic-workflow.md` Step 2.2 (`Archive Worker Worktree`), key the archive branch on whether `memory-bank/active/reflection/` in the worker worktree contains a reflection file (or `memory-bank/active/milestones.md` exists) vs. a Level 1 cycle with no active reflection file, and remove `--no-gpg-sign` from the standalone L1 cleanup commit command (also remove `--no-gpg-sign` from `references/landing/wave-branch.md` Step 2).
   - In Step 3 (`Open Pull Request`) of both `basic-workflow.md` and `draft-workflow.md`, specify up to 2 post-rebase rework rounds: if `/<OpenPR-skill>` stops because post-rebase checks failed on `origin/<base>` and `round <= 2`, log `OpenPR rework round N/2` in the coordinator's `progress.md`, dispatch a fresh Worker window (`Run the /niko skill` with `rework`, `"Treat the rework findings as approved intent"`, and the post-rebase failure), drive `/niko` to completion, and re-run from Step 1 (with a fresh `LocalReview` round counter); after 2 rounds, log `BLOCKED` in `progress.md` and escalate to the Director.
   - In `basic-workflow.md` `## Default Slot Mappings` and `### Step 4: Landing`, add `ci-check` alongside `auto-merge`, `serial-merge`, and `wave-branch`.
3. Update `rulesets/niko/README.md` (`#### Multi-Task Operator`) to link [`ci-check`](./skills/nk-operator/references/landing/ci-check.md) alongside `auto-merge`, `serial-merge`, and `wave-branch`.

## Technology Validation

No new technology - validation not required.

## Dependencies

- Existing `make test` scripts (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and `tests/`).

## Challenges & Mitigations

- **Background CI wait vs. Worker background shell notifications:** Addressed in Units 2 and 3 by scoping quiet notification dismissal strictly to intermediate shell commands inside still-running Worker subagents, while running `ci-check`'s wait in the background so its completion notification resumes `ci-check.md` Step 2.
- **Brief registration delay after `git push` vs. repos with no CI (`e8e02150#208`):** Addressed in `ci-check.md` Step 1 by checking `.github/workflows/` and checks on `<base>` / prior PRs, waiting up to ~60s for newly pushed runs to register, and escalating `BLOCKED` if expected checks never register or stall.
- **Post-archive Level 1 rework missing a reflection file (`e8e02150#234`) or overwriting harvested reflections:** Addressed in Unit 3 by appending to existing `reflection-<milestone-id>.md` in the coordinator and keying `basic` Step 2.2 worker archive on active `memory-bank/active/reflection/` presence.

## Pre-Mortem

- **Escalated milestone gets re-selected by `wave-loop.md` Step 4.1:** Addressed in Unit 2 and Unit 3 by recording `BLOCKED` in the coordinator's `progress.md` on escalation and excluding unresolved `BLOCKED` or `DEFERRED` milestones in `wave-loop.md` Step 4.1.
- **Broken relative links in `rulesets/niko/README.md` or invalid Mermaid flowcharts:** Addressed in Unit 3 and verified via `make test` and Mermaid syntax checks during Build.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
