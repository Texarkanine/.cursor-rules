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

1. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Subagent Dispatch Contract` items 2 and 3 and the example fence) and `rulesets/niko/skills/nk-operator/references/wave-loop.md` (`## Step 5: Drive Worker Windows` item 1), replace `"instead of opening a pull request"` with `"Do not open a pull request during /niko"` so workers do not open pull requests before Step 6, and add `"Treat the rework findings as approved intent"` to the rework disposition instructions.
2. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Playbill Resolution and Slot Catalog`), add `ci-check` to the `Landing` slot options table.
3. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Step 3: Plan Milestones` item 1), replace the branch instruction with: `"1. **Ensure Coordinator Branch:** If the coordinator checkout is on <base>, create and switch to chore/wave-<task-id>; otherwise stay on the current branch."`
4. In `rulesets/niko/skills/nk-operator/references/wave-loop.md` (`## Step 5: Drive Worker Windows` item 2):
   - Instruct the Operator to call `AckNotification` on intermediate background-shell `<system_notification>` turns while a Worker subagent is still running instead of narrating intermediate shell output to the Director.
   - Add an **Intent clarification (`memory-bank/active/` absent)** bullet instructing the Operator to `resume` the same Worker subagent (`resume: "<agent-id>"`) to confirm or refine intent rather than spawning a fresh context window.
   - Under **Routine in-flight breakpoint** (once `memory-bank/active/` exists), remove `L2/L3 PREFLIGHT - COMPLETE (PASS or PASS WITH ADVISORY) → Run the /niko-build skill` and route any incomplete mid-workflow stop to `Run the /nk-save skill` (if uncommitted work exists) followed by `Run the /niko skill` in a fresh Worker window.

### 3. Add opt-in `ci-check` Landing mode ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) and wire `basic-workflow.md`, `draft-workflow.md`, and `README.md` — prose/policy

- Files: `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`, `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, `rulesets/niko/README.md`
- No tests: prose/policy artifact

1. Create `rulesets/niko/skills/nk-operator/references/landing/ci-check.md` with the operator consent header, permanent-branch rule, and 4-step procedure implementing [#146](https://github.com/Texarkanine/.cursor-rules/issues/146):
   - **Step 1 (Wait for CI Checks):** After the pull request is opened or updated, wait for checks on the current PR head SHA (allowing newly triggered workflow runs a brief moment to register if the repo defines pull request workflows; if the repository has no CI checks configured, treat as passing immediately). Do not report the pull request as ready for Director review while checks are pending or failing.
   - **Step 2 (Evaluate Check Outcomes):** When all checks pass, proceed to Step 4. When any check fails, inspect the failure logs and judge whether fixing it is (a) in scope for the milestone worker or (b) out of scope.
   - **Step 3 (Rework or Escalate Failing Checks):**
     - If in scope and `round <= 2`: log `CI rework round N/2` in the coordinator's `memory-bank/active/progress.md`, spawn a fresh Worker window in the milestone's worktree (`Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent` with the failing check details), drive `/niko` to completion, re-run `basic-workflow.md` Steps 1–3 (`LocalReview`, `Archive`, and `OpenPR` with spec `non-draft`) to archive/clean `memory-bank/active/` and push the updated branch, and return to Step 1 to wait for CI on the new head.
     - If out of scope, or still failing after 2 rework rounds: 🛑 stop this milestone without marking it complete and report to the Director that CI failed on `<pr>`, the diagnosis of why it failed, and why the fix is on the Director's plate.
   - **Step 4 (Hand Off Ready Pull Request to Director):** Leave `<pr>` open and non-draft for the Director to review and merge, report it ready for review, and pause any dependent DAG branch in `milestones.md` until the Director merges `<pr>` into `<base>`.
2. Update `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`:
   - Add `ci-check` to the `Landing` row in `## Default Slot Mappings` and to `### Step 4: Landing` (`ci-check`, `auto-merge`, `serial-merge`, or `wave-branch`).
   - In `### Step 2: Archive` item 2, key the worker archive branch on whether `memory-bank/active/reflection/` contains a reflection file (or `memory-bank/active/milestones.md` exists) vs. a Level 1 cycle with no active reflection file in `memory-bank/active/reflection/`, so post-archive Level 1 reworks clean `memory-bank/active/` without failing `/niko-archive`'s reflection check.
   - In `### Step 3: Open Pull Request` (and in `references/dod/draft-workflow.md` `### Step 3: Open Pull Request`), specify that if `/<OpenPR-skill>` stops because post-rebase checks failed on `origin/<base>`, the Operator dispatches a fresh Worker window for `/niko` rework (`Treat the rework findings as approved intent`), drives the worker back to completion, and re-runs from Step 1.
3. Update `rulesets/niko/README.md` (`#### Multi-Task Operator`) to link [`ci-check`](./skills/nk-operator/references/landing/ci-check.md) alongside `auto-merge`, `serial-merge`, and `wave-branch`.

## Technology Validation

No new technology - validation not required.

## Dependencies

- Existing `make test` scripts (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and `tests/`).

## Challenges & Mitigations

- **Brief registration delay after `git push` vs. repos with no CI (`e8e02150#208`):** Immediately after a push, `gh pr checks --watch` can exit with "no checks reported" before GitHub Actions registers the workflow run. Mitigation: `ci-check.md` Step 1 explicitly distinguishes repositories with no pull-request CI configured from newly pushed commits whose workflow run is still registering on the head SHA.
- **Post-archive Level 1 rework missing a reflection file (`e8e02150#234`):** When a milestone is archived in `basic` Step 2 and then undergoes a Level 1 rework (for a post-rebase test failure or a `ci-check` failure), `memory-bank/active/reflection/` has no reflection file. Mitigation: `basic-workflow.md` Step 2.2 checks whether `memory-bank/active/reflection/` has a reflection file (or `milestones.md` exists) before invoking `/niko-archive`, falling back to `rm -rf memory-bank/active` when no active reflection exists.

## Pre-Mortem

- **Worker subagents still stop mid-`/niko` or open PRs early:** Addressed in Unit 2 by removing `PREFLIGHT - COMPLETE` from `wave-loop.md`, forbidding custom prompt suffixes that compete with `/niko`, and replacing `"instead of opening a pull request"` with `"Do not open a pull request during /niko"`.
- **Broken relative links in `rulesets/niko/README.md` or missing `Landing` table entry:** Addressed in Unit 3 and verified by `./scripts/check-ruleset-readme-links.sh` via `make test`.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
