# Task: Apply `/nk-operator` & `/gh-open-pr` Post-Run Feedback and Opt-In CI Check ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))

* Task ID: nk-operator-feedback-1
* Complexity: Level 2
* Type: simple enhancement

Apply the operational feedback from the first two `/nk-operator` waves (`draft` on `a16n` and `basic` on `jekyll-llm-sidecars`) and implement [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) by adding an opt-in `ci-check` Landing mode (`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`) that waits for CI checks, reworks fixable in-scope failures in the worker's worktree, escalates out-of-scope failures with diagnosis, treats no-CI repositories as passing, and leaves the non-draft pull request open for the Director.

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior. All modified and created files (`rules/gh-open-pr/SKILL.md`, `rulesets/niko/skills/nk-operator/**`, and `rulesets/niko/README.md`) are prose/policy prompt and documentation artifacts out of scope of `.cursor/rules/shared/always-tdd.mdc`.

### Test Infrastructure

- Framework: `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and Python `unittest` suite in `tests/`) plus `mmdc` for Mermaid diagram compilation checks.
- Test location: `scripts/`, `tests/`
- Conventions: No change-detector tests on prompt/skill Markdown prose; verify symlink integrity, README relative links, and existing unit tests via `make test`, and compile all modified Mermaid flowcharts with `mmdc`.
- New test files: none

## Implementation Plan

### 1. Harden `/gh-open-pr` rebase gate, commit command, and title convention — prose/policy

- Files: `rules/gh-open-pr/SKILL.md`
- No tests: prose/policy artifact

1. In `## Pre-flight and Branch Hygiene` item 2, remove `--no-gpg-sign` from `git --no-pager commit --no-gpg-sign ...` so the shared skill stays machine-agnostic (`git --no-pager commit ...`).
2. In `## Pre-flight and Branch Hygiene` item 3.3, add an explicit halt (`🛑`) when any check fails after rebasing onto `origin/<base>`: stop before pushing or creating/updating the pull request and report the failure to the caller.
3. In `## Preparation and Pull Request Creation` item 4, state that pull request titles use Conventional Commits (`type(scope): summary`) preferring `feat`, `fix`, or `chore` unless the repository establishes an alternate type, and reuse a single commit's subject when it already matches.

### 2. Update `/nk-operator` dispatch contract, flowchart, coordinator branch check, and worker loop — prose/policy

- Files: `rulesets/niko/skills/nk-operator/SKILL.md`, `rulesets/niko/skills/nk-operator/references/wave-loop.md`
- No tests: prose/policy artifact

1. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Subagent Dispatch Contract`):
   - Item 1 ("Next phase"): replace `Run the /niko-build skill` with `Run the /niko skill` (`Run the /niko skill`, `Run the /niko-plan skill`, `Run the /niko-archive skill`).
   - Item 2 ("Initial kickoff intent") and the example fence, plus `rulesets/niko/skills/nk-operator/references/wave-loop.md` (`## Step 5: Drive Worker Windows` item 1): replace `"instead of opening a pull request"` with `"Do not open a pull request during /niko"` so workers do not open pull requests before Step 6.
   - Item 2 ("Rework disposition"): add `"Treat the rework findings as approved intent"` to the rework disposition instructions.
2. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Playbill Resolution and Slot Catalog`, `## Workflow Phases` flowchart, and `## Step 2: Clarify Wave and Playbill` item 2):
   - Add `ci-check` to the `Landing` slot options table.
   - In the `## Workflow Phases` Mermaid flowchart, update the `Stopped --> S4` edge label to `"CLOSE_CANDIDATE /<br>BLOCKED / DEFERRED"` and the `S4 -.-> Wait` edge label to `"Blocked on merge /<br>BLOCKED / DEFERRED"`, and verify compilation with `mmdc`.
   - In Step 2.2 compatibility examples, note that `basic` / `ci-check` requires an `OpenPR` skill that supports `non-draft` pull requests and updating an existing pull request.
3. In `rulesets/niko/skills/nk-operator/SKILL.md` (`## Step 3: Plan Milestones` item 1), replace the branch instruction with: `"1. **Ensure Coordinator Branch:** If the coordinator checkout is on <base>, create and switch to chore/wave-<task-id>; otherwise stay on the current branch."`
4. In `rulesets/niko/skills/nk-operator/references/wave-loop.md`:
   - In `## Step 4: Provision Worktrees` item 1:
     - Exclude unchecked `- [ ]` milestones whose latest disposition in `progress.md` is an unresolved `BLOCKED` or `DEFERRED` (and report unresolved `BLOCKED` or `DEFERRED` milestones to the Director when no unblocked milestones remain).
     - Extend the Director resolution bullet to cover both `BLOCKED` and `DEFERRED` milestones: if dropped/closed, log the resolution in `progress.md`, write or append `reflection-<milestone-id>.md`, mark `- [x]` in `milestones.md`, and handle dependents per the Director's instruction; if resumed with guidance, log the resolution in `progress.md` so it is no longer `BLOCKED` or `DEFERRED` and pass the Director's guidance in a fresh Worker window (`Run the /niko skill` — with `rework` and `"Treat the rework findings as approved intent"` when a prior cycle already ran) in **Step 5** (which then re-enters **Step 6** from Step 1 of the DoD workflow upon completion).
   - In `## Step 5: Drive Worker Windows` item 2:
     - Instruct the Operator that when a notification arrives for an intermediate background shell command started inside a still-running Worker subagent (not a background wait the Operator itself is awaiting, such as `ci-check`), acknowledge it and end the turn without narrating to the Director.
     - Add an **Intent clarification (Worker stopped at `/niko` Step 5)** bullet instructing the Operator to resume the same Worker subagent (falling back to a fresh Worker window if it cannot be resumed) to confirm or refine the restatement against the approved ticket intent.
     - Under **Routine in-flight breakpoint**, remove `L2/L3 PREFLIGHT - COMPLETE (PASS or PASS WITH ADVISORY) → Run the /niko-build skill` and route any incomplete mid-workflow stop to `Run the /nk-save skill` (if uncommitted work exists) followed by `Run the /niko skill` in a fresh Worker window.
     - Under **Blocking breakpoint**, when escalating to the Director, log `BLOCKED` in the coordinator's `progress.md`, leave the milestone `- [ ]` in `milestones.md`, and return to **Step 4**.
   - In `## Step 7: Capstone Archive`:
     - Item 1: ensure any pending `auto-merge` or `ci-check` pull requests in the wave have finished before removing worker worktrees.
     - Item 3: if `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch, escalate `BLOCKED` to the Director.

### 3. Add opt-in `ci-check` Landing mode ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) and wire `basic-workflow.md`, `draft-workflow.md`, `wave-branch.md`, and `README.md` — prose/policy

- Files: `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`, `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`, `rulesets/niko/README.md`
- No tests: prose/policy artifact

1. Create `rulesets/niko/skills/nk-operator/references/landing/ci-check.md` with the operator consent header, permanent-branch rule, and 4-step procedure implementing [#146](https://github.com/Texarkanine/.cursor-rules/issues/146):
   - **Step 1 (Wait for CI Checks):**
     - Check whether the repository configures pull-request CI workflows (e.g. `.github/workflows/`) or reports status checks / check-runs on `<base>` or recent pull requests. If neither exists, treat the repository as having no CI configured and proceed immediately to Step 4.
     - Otherwise, wait for checks to register and complete on `<pr>`'s current head SHA. When other milestones are in flight, run the wait in the background, keep this milestone `- [ ]` (do not run `basic-workflow.md` Step 4.2–4.3 or `wave-loop.md` Step 6.2–6.3 yet), and return to `wave-loop.md` **Step 5** to drive other milestones until the wait completes and resumes **Step 2** below; when no other milestone is in flight, you may wait in the foreground. Do not report `<pr>` as ready for Director review while checks are pending or failing.
     - If expected checks fail to register within ~60 seconds (for example due to merge conflicts or workflow approval gates) or remain stuck beyond a reasonable timeout, proceed to Step 3's escalation path with the observed PR/check state.
   - **Step 2 (Evaluate Check Outcomes):** When all checks pass, proceed to Step 4. When any check fails, inspect the failure logs and judge whether fixing it is (a) in scope for the milestone worker or (b) out of scope.
   - **Step 3 (Rework or Escalate Failing Checks):**
     - If in scope and `CI rework round <= 2`: log `CI rework round N/2` in the coordinator's `memory-bank/active/progress.md`, spawn a fresh Worker window in the milestone's worktree (`Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent` with the failing check details), drive `/niko` to completion, re-run `basic-workflow.md` Steps 1–3 (`LocalReview` with a fresh `LocalReview` round counter for this rework, `Archive`, and `OpenPR` with spec `non-draft`) to archive/clean `memory-bank/active/` and push the updated branch, and return to Step 1 to wait for CI on the new head.
     - If out of scope, stuck/unregistered, or still failing after 2 CI rework rounds: 🛑 log `BLOCKED` in the coordinator's `memory-bank/active/progress.md`, leave the milestone `- [ ]` in `milestones.md` (do not run `basic-workflow.md` Step 4.2–4.3 or mark `- [x]`), report to the Director that CI failed on `<pr>`, the diagnosis of why it failed, and why the fix is on the Director's plate, and return to `wave-loop.md` **Step 4**.
   - **Step 4 (Hand Off Ready Pull Request to Director):** Leave `<pr>` open and non-draft for the Director to review and merge, report `<pr>` ready for review, pause any dependent DAG branch in `milestones.md` until the Director merges `<pr>` into `<base>`, and continue at `basic-workflow.md` **Step 4.2**.
2. Update `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, and `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`:
   - Update the Mermaid flowcharts in both `basic-workflow.md` and `draft-workflow.md` to show the `OpenPR` post-rebase rework edge (`round <= 2`) back to Worker rework (`B_RW` / `D_RW`), and in `basic-workflow.md` also show the `Landing (ci-check)` rework edge (`round <= 2`) back to `B_RW`. Compile-check both charts with `mmdc`.
   - In Step 1.3 (`Act on Findings`) of both `basic-workflow.md` and `draft-workflow.md`, include `"Treat the rework findings as approved intent"` in the `LocalReview` rework dispatch, and on escalation after 2 rework rounds log `BLOCKED` in the coordinator's `progress.md`, leave the milestone `- [ ]`, and return to `wave-loop.md` **Step 4**.
   - In `basic-workflow.md` Step 2.1 and `draft-workflow.md` Step 2 (`Harvest Reflections`), apply the append rule to **both** branches: whether copying `reflection-*.md` from the worker's worktree or writing `reflection-<milestone-id>.md` from the worker's `memory-bank/active/` files, if a file with that target name already exists in the coordinator's `memory-bank/active/reflection/`, append the new cycle's reflection content to the existing file rather than overwriting it.
   - In `basic-workflow.md` Step 2.2 (`Archive Worker Worktree`), key the archive branch on whether `memory-bank/active/reflection/` in the worker worktree contains a reflection file (or `memory-bank/active/milestones.md` exists) vs. a Level 1 cycle with no active reflection file, and remove `--no-gpg-sign` from the standalone L1 cleanup commit command (also remove `--no-gpg-sign` from `references/landing/wave-branch.md` Step 2, and in `wave-branch.md` Step 3 add that if `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch, escalate `BLOCKED` to the Director).
   - In Step 3 (`Open Pull Request`) of both `basic-workflow.md` and `draft-workflow.md`, specify up to 2 post-rebase rework rounds: if `/<OpenPR-skill>` stops because post-rebase checks failed on `origin/<base>` and `round <= 2`, log `OpenPR rework round N/2` in the coordinator's `progress.md`, dispatch a fresh Worker window (`Run the /niko skill` with `rework`, `"Treat the rework findings as approved intent"`, and the post-rebase failure), drive `/niko` to completion, and re-run from Step 1 (with a fresh `LocalReview` round counter); after 2 rounds, log `BLOCKED` in `progress.md`, leave the milestone `- [ ]`, escalate to the Director, and return to `wave-loop.md` **Step 4**.
   - In `basic-workflow.md` `## Default Slot Mappings` and `### Step 4: Landing`, add `ci-check` alongside `auto-merge`, `serial-merge`, and `wave-branch`, and note in Step 4.2 that Steps 4.2–4.3 run only after the configured `Landing` mode completes without escalating `BLOCKED` (or after a background `ci-check` wait reaches `ci-check.md` Step 4).
3. Update `rulesets/niko/README.md` (`#### Multi-Task Operator`) to link [`ci-check`](./skills/nk-operator/references/landing/ci-check.md) alongside `auto-merge`, `serial-merge`, and `wave-branch`.

## Technology Validation

No new technology - validation not required.

## Dependencies

- Existing `make test` scripts (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and `tests/`) and `mmdc` for Mermaid compilation checks.

## Challenges & Mitigations

- **Background CI wait vs. premature milestone completion (`9c60a5c8` Finding 1):** Addressed in Unit 2 and Unit 3 by keeping the milestone `- [ ]` and returning to `wave-loop.md` Step 5 while a background `ci-check` wait is pending, entering `basic` Step 4.2–4.3 only from `ci-check.md` Step 4 (ready handoff), stopping without Step 4.2–4.3 on escalation, and draining pending `ci-check` waits in `wave-loop.md` Step 7.1.
- **`BLOCKED` milestone resolution (`9c60a5c8` Finding 2):** Addressed in `wave-loop.md` Step 4.1 by extending the Director resolution procedure to cover both `BLOCKED` and `DEFERRED` milestones.
- **Overwriting harvested reflections across rework cycles (`9c60a5c8` Finding 3):** Addressed in `basic-workflow.md` Step 2.1 and `draft-workflow.md` Step 2 by appending whenever a copied `reflection-*.md` or synthesized `reflection-<milestone-id>.md` filename already exists in the coordinator's `memory-bank/active/reflection/`.

## Pre-Mortem

- **Escalated milestone gets re-selected or has no resolution path:** Addressed in Unit 2 and Unit 3 by recording `BLOCKED` in `progress.md`, returning to `wave-loop.md` Step 4 without marking `- [x]`, excluding unresolved `BLOCKED` or `DEFERRED` in Step 4.1, and handling Director resolution of `BLOCKED` alongside `DEFERRED`.
- **Broken relative links in `rulesets/niko/README.md` or invalid Mermaid flowcharts:** Addressed in Unit 2 and Unit 3 and verified via `make test` and `mmdc` during Build.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
