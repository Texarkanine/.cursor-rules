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
     - Exclude unchecked `- [ ]` milestones whose latest disposition in `progress.md` is an unresolved `BLOCKED (<site>)` or `DEFERRED`, and treat milestones with a pending background `ci-check` wait as already in flight (if only pending `ci-check` waits remain, wait for them to finish rather than reporting the wave blocked; otherwise report unresolved `BLOCKED` or `DEFERRED` milestones or unmerged prerequisite PRs to the Director when no unblocked milestones remain).
     - Extend the Director resolution bullet to cover both `BLOCKED (<site>)` and `DEFERRED` milestones:
       - If dropped/closed: log the resolution in `progress.md`, write or append `reflection-<milestone-id>.md`, mark `- [x]` in `milestones.md`, and handle dependents per the Director's instruction.
       - If resumed with guidance: log the resolution in `progress.md` so it is no longer `BLOCKED` or `DEFERRED`, and resume from `<site>`:
         - `DEFERRED` (stopped before building) → dispatch a fresh Worker window (`Run the /niko skill` with the Director's guidance) in **Step 5**.
         - `BLOCKED (mid-niko)` (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`) → dispatch a fresh Worker window (`Run the /niko-plan skill — <guidance>`) in **Step 5**.
         - `BLOCKED (LocalReview)`, `BLOCKED (OpenPR)`, or `BLOCKED (ci-check)` → if the Director's guidance requires code changes in the worktree, dispatch a fresh Worker window (`Run the /niko skill` with `rework`, `"Treat the rework findings as approved intent"`, and the guidance), drive `/niko` to completion, and re-enter **Step 6** from Step 1 of the DoD workflow; if the Director's resolution requires no code changes (for example accepting remaining findings or re-checking after an external fix), resume directly at that DoD step (or advance past it per the Director's instruction).
   - In `## Step 5: Drive Worker Windows` item 2:
     - Instruct the Operator that when a notification arrives for an intermediate background shell command started inside a still-running Worker subagent (not a background wait the Operator itself is awaiting, such as `ci-check`), acknowledge it and end the turn without narrating to the Director.
     - Add an **Intent clarification (Worker stopped at `/niko` Step 5)** bullet instructing the Operator to resume the same Worker subagent (falling back to a fresh Worker window if it cannot be resumed) to confirm or refine the restatement against the approved ticket intent.
     - Under **Routine in-flight breakpoint**, remove `L2/L3 PREFLIGHT - COMPLETE (PASS or PASS WITH ADVISORY) → Run the /niko-build skill` and route any incomplete mid-workflow stop to `Run the /nk-save skill` (if uncommitted work exists) followed by `Run the /niko skill` in a fresh Worker window.
     - Under **Blocking breakpoint**, when escalating to the Director, log `BLOCKED (mid-niko)` in the coordinator's `progress.md`, leave the milestone `- [ ]` in `milestones.md`, and return to **Step 4**.
   - In `## Step 7: Capstone Archive`:
     - Item 1: ensure any pending `auto-merge` or `ci-check` pull requests in the wave have finished before removing worker worktrees.
     - Item 3: if `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch (after all milestones are `- [x]`), stop at Step 7.3 and escalate `BLOCKED (wave-branch OpenPR)` to the Director.

### 3. Add opt-in `ci-check` Landing mode ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) and wire `basic-workflow.md`, `draft-workflow.md`, `wave-branch.md`, and `README.md` — prose/policy

- Files: `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`, `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`, `rulesets/niko/README.md`
- No tests: prose/policy artifact

1. Create `rulesets/niko/skills/nk-operator/references/landing/ci-check.md` with the operator consent header, permanent-branch rule, and 4-step procedure implementing [#146](https://github.com/Texarkanine/.cursor-rules/issues/146):
   - **Step 1 (Wait for CI Checks):**
     - Check whether the repository configures pull-request CI using **pull-request signals only**: `pull_request` or `pull_request_target` workflow triggers in `.github/workflows/`, status checks / check-runs reported on `<pr>` or recent pull requests, or required status checks configured on `<base>`. (Do not use push-only check-runs on `<base>`.) If none of those pull-request CI signals exist, treat the repository as having no pull-request CI configured and proceed immediately to Step 4.
     - Otherwise, wait for checks to register and complete on `<pr>`'s current head SHA. When other milestones are in flight, run the wait in the background, keep this milestone `- [ ]` (do not run `basic-workflow.md` Step 4.2–4.3 or `wave-loop.md` Step 6.2–6.3 yet), and return to `wave-loop.md` **Step 5** to drive other milestones until the wait completes and resumes **Step 2** below; when no other milestone is in flight, wait in the foreground. Do not report `<pr>` as ready for Director review while checks are pending or failing.
     - If expected pull-request checks fail to register within ~60 seconds (for example due to merge conflicts or workflow approval gates) or remain stuck beyond a reasonable timeout, proceed to Step 3's escalation path with the observed PR/check state.
   - **Step 2 (Evaluate Check Outcomes):** When all checks pass, proceed to Step 4. When any check fails, inspect the failure logs and judge whether fixing it is (a) in scope for the milestone worker or (b) out of scope.
   - **Step 3 (Rework or Escalate Failing Checks):**
     - Track `CI rework round N/2` as a **per-milestone cumulative total** (never reset across re-entries).
     - If in scope and `CI rework round <= 2`: log `CI rework round N/2` in the coordinator's `memory-bank/active/progress.md`, spawn a fresh Worker window in the milestone's worktree (`Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent` with the failing check details), drive `/niko` to completion, re-run `basic-workflow.md` Steps 1–3 (`LocalReview` with a reset `LocalReview` round counter for this rework pass, `Archive`, and `OpenPR` with spec `non-draft`) to archive/clean `memory-bank/active/` and push the updated branch, and return to Step 1 to wait for CI on the new head.
     - If out of scope, stuck/unregistered, or still failing after 2 cumulative CI rework rounds: 🛑 log `BLOCKED (ci-check)` in the coordinator's `memory-bank/active/progress.md`, leave the milestone `- [ ]` in `milestones.md` (do not run `basic-workflow.md` Step 4.2–4.3 or mark `- [x]`), report to the Director that CI failed on `<pr>`, the diagnosis of why it failed, and why the fix is on the Director's plate, and return to `wave-loop.md` **Step 4**.
   - **Step 4 (Hand Off Ready Pull Request to Director):** Leave `<pr>` open and non-draft for the Director to review and merge, report `<pr>` ready for review, pause any dependent DAG branch in `milestones.md` until the Director merges `<pr>` into `<base>`, and continue at `basic-workflow.md` **Step 4.2**.
2. Update `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`, and `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`:
   - Update the Mermaid flowcharts in both `basic-workflow.md` and `draft-workflow.md` to show the `OpenPR` post-rebase rework edge (`round <= 2`) back to Worker rework (`B_RW` / `D_RW`), and in `basic-workflow.md` also show the `Landing (ci-check)` rework edge (`round <= 2`) back to `B_RW`. Compile-check both charts with `mmdc`.
   - In Step 1.3 (`Act on Findings`) of both `basic-workflow.md` and `draft-workflow.md`, include `"Treat the rework findings as approved intent"` in the `LocalReview` rework dispatch, and on escalation after 2 rework rounds log `BLOCKED (LocalReview)` in the coordinator's `progress.md`, leave the milestone `- [ ]`, and return to `wave-loop.md` **Step 4**.
   - In `basic-workflow.md` Step 2.1 and `draft-workflow.md` Step 2 (`Harvest Reflections`), apply the append rule to **both** branches: whether copying `reflection-*.md` from the worker's worktree or writing `reflection-<milestone-id>.md` from the worker's `memory-bank/active/` files, if a file with that target name already exists in the coordinator's `memory-bank/active/reflection/`, append the new cycle's reflection content to the existing file rather than overwriting it.
   - In `basic-workflow.md` Step 2.2 (`Archive Worker Worktree`), key the archive branch on whether `memory-bank/active/reflection/` in the worker worktree contains a reflection file (or `memory-bank/active/milestones.md` exists) vs. a Level 1 cycle with no active reflection file, and remove `--no-gpg-sign` from the standalone L1 cleanup commit command (also remove `--no-gpg-sign` from `references/landing/wave-branch.md` Step 2, and in `wave-branch.md` Step 3 add that if `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch after all milestones are `- [x]`, stop at `wave-loop.md` Step 7.3 and escalate `BLOCKED (wave-branch OpenPR)` to the Director).
   - In Step 3 (`Open Pull Request`) of both `basic-workflow.md` and `draft-workflow.md`, specify up to 2 **per-milestone cumulative** post-rebase rework rounds (`OpenPR rework round N/2`, never reset): if `/<OpenPR-skill>` stops because post-rebase checks failed on `origin/<base>` and cumulative `OpenPR rework round <= 2`, log `OpenPR rework round N/2` in the coordinator's `progress.md`, dispatch a fresh Worker window (`Run the /niko skill` with `rework`, `"Treat the rework findings as approved intent"`, and the post-rebase failure), drive `/niko` to completion, and re-run from Step 1 (resetting only the `LocalReview` round counter for the new pass); after 2 cumulative `OpenPR` rework rounds, log `BLOCKED (OpenPR)` in `progress.md`, leave the milestone `- [ ]`, escalate to the Director, and return to `wave-loop.md` **Step 4**.
   - In `basic-workflow.md` `## Default Slot Mappings` and `### Step 4: Landing`, add `ci-check` alongside `auto-merge`, `serial-merge`, and `wave-branch`, and note in Step 4.2 that Steps 4.2–4.3 run only after the configured `Landing` mode completes without escalating `BLOCKED` (or after a background `ci-check` wait reaches `ci-check.md` Step 4).
3. Update `rulesets/niko/README.md` (`#### Multi-Task Operator`) to link [`ci-check`](./skills/nk-operator/references/landing/ci-check.md) alongside `auto-merge`, `serial-merge`, and `wave-branch`.

## Technology Validation

No new technology - validation not required.

## Dependencies

- Existing `make test` scripts (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and `tests/`) and `mmdc` for Mermaid compilation checks.

## Challenges & Mitigations

- **Site-aware `BLOCKED (<site>)` resolution (`5e73ea6a` Finding 1):** Mid-`/niko` blocking breakpoints leave an incomplete task in `memory-bank/active/` (where `/niko` with new input would hit Step 3c and stop), while DoD-step escalations (`LocalReview`, `OpenPR`, `ci-check`) often resolve via "accept as-is" or "re-check after external fix" with no code changes. Mitigation: record `BLOCKED (<site>)` and route Director resolution according to `<site>` (`/niko-plan — <guidance>` for `mid-niko`; direct DoD step resume for no-code DoD resolutions; `/niko` rework only when code changes are required).
- **Push-only CI vs. pull-request CI (`5e73ea6a` Finding 2):** Check-runs on `<base>` can come from push-only workflows that never run on pull requests. Mitigation: `ci-check.md` Step 1 checks only pull-request CI signals (`pull_request` / `pull_request_target` triggers, checks on `<pr>` or recent PRs, or required status checks on `<base>`).
- **Cumulative rework round caps (`5e73ea6a` Advisory 4):** `OpenPR rework round N/2` and `CI rework round N/2` are per-milestone cumulative totals (never reset), while only `LocalReview round N/2` resets on each rework pass.

## Pre-Mortem

- **Escalated milestone gets re-selected or resumed at the wrong phase:** Addressed in Unit 2 and Unit 3 by recording `BLOCKED (<site>)` in `progress.md` and routing resolution in `wave-loop.md` Step 4.1 by `<site>`.
- **Broken relative links in `rulesets/niko/README.md` or invalid Mermaid flowcharts:** Addressed in Unit 2 and Unit 3 and verified via `make test` and `mmdc` during Build.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [x] Preflight
- [x] Build
- [x] QA

## QA Results

**Result:** `PASS` (5 non-blocking advisories; details in `memory-bank/active/.qa-validation-status`)

- All 3 units match the plan, and all 7 acceptance criteria are met. `make test` passes (139 unit tests), and all 3 modified Mermaid charts compile with `mmdc`.
- Advisories: Director-guided rework does not reset `LocalReview` round counters; `wave-loop.md` Step 5.2 does not route a completed background `ci-check` wait; the "recent pull requests" signal can still cause a false `BLOCKED (ci-check)`; escalations in `auto-merge`/`serial-merge` are still not site-tagged (this predates the task); ticket-ID wording differs between rework dispatches.
