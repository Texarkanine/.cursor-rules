# Progress

Apply post-run feedback fixes and the opt-in CI check/rework Playbill option ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) to `/nk-operator` and `/gh-open-pr`.

**Complexity:** Level 1

## 2026-12-26 - COMPLEXITY ANALYSIS - COMPLETE

* Work completed
    - Analyzed Stockroom transcripts for the first two `/nk-operator` waves (`c46c3f30` on `a16n` and `e8e02150` on `jekyll-llm-sidecars`) and [#146](https://github.com/Texarkanine/.cursor-rules/issues/146).
    - Confirmed scope with operator and populated `projectbrief.md`, `activeContext.md`, `tasks.md`, and `progress.md`.
* Decisions made
    - Classified as Level 2 (Simple Enhancement): scoped to `rulesets/niko/skills/nk-operator/`, `rules/gh-open-pr/SKILL.md`, and `rulesets/niko/README.md`.
    - Keep `basic`'s `Archive -> OpenPR -> Landing` order unchanged.
    - Include [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) as an opt-in Playbill option (`Landing: ci-check`) so default `draft` and `basic` remain polling-free.
* Insights
    - Workers `#24` and `#23` stopped after Preflight in Run 2 because they read `wave-loop.md` line 41 (`L2/L3 PREFLIGHT - COMPLETE -> Run the /niko-build skill`), which then caused `/niko-build` subagents to stop at the end of Build.
    - At `/niko` Step 5 (`Clarify Intent`), `memory-bank/active/` does not exist yet, so resuming the existing Worker (`resume`) avoids a redundant cold start.

## 2026-12-26 - PLAN - COMPLETE

* Work completed
    - Authored Level 2 implementation plan in `memory-bank/active/tasks.md` across 3 prose/policy units (`rules/gh-open-pr/SKILL.md`, `nk-operator/SKILL.md` + `wave-loop.md`, and `landing/ci-check.md` + `basic-workflow.md` + `draft-workflow.md` + `README.md`).
    - Completed Pre-Mortem and Challenges & Mitigations covering post-push CI registration delay and post-archive Level 1 rework cleanup.
* Decisions made
    - Implement [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) as `Landing: ci-check` (`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`) on `basic`, keeping `Landing: none` as the polling-free default and keeping `serial-merge` / `auto-merge` as merge modes.
    - Key `basic-workflow.md` Step 2.2 worker archive routing on active `memory-bank/active/reflection/` presence so post-archive Level 1 reworks do not fail `/niko-archive`.
* Insights
    - Handling post-rebase test failures at `OpenPR` and CI failures in `ci-check.md` with explicit rework loops closes both the local rebase gap (`#19`) and the remote CI gap (`#28` / [#146](https://github.com/Texarkanine/.cursor-rules/issues/146)).


## 2026-12-26 - PREFLIGHT - COMPLETE

* Work completed
    - Validated the Level 2 plan against the canonical `rules/` and `rulesets/` files, [#146](https://github.com/Texarkanine/.cursor-rules/issues/146), and the two wave transcripts. Baseline `make test` passes.
* Decisions made
    - Result: `FAIL (fixable)`. Six findings need plan edits before build; details are in `memory-bank/active/.preflight-status`. No in-phase plan edits were made.
* Insights
    - The `AckNotification` rule in Unit 2 would dismiss the CI-finished notification that `ci-check` in Unit 3 depends on when sibling Workers are still running.
    - `nk-operator/SKILL.md` Dispatch Contract item 1 still offers `Run the /niko-build skill` as a next-phase dispatch, which is the stall Requirement 2 removes.

## 2026-12-26 - PLAN (REVISION 1) - COMPLETE

* Work completed
    - Revised `memory-bank/active/tasks.md` to resolve all 6 must-fix findings and advisories from `memory-bank/active/.preflight-status`.
* Decisions made
    - Run `ci-check` waits in the background and exempt Operator-awaited background tasks from the harness-agnostic quiet notification rule (describe actions, never harness-specific tool names like `AckNotification`).
    - Cap `OpenPR` post-rebase rework at 2 rounds, reset `LocalReview` round counters on post-rebase / CI rework re-entry, and log `BLOCKED` in `progress.md` (excluded by `wave-loop.md` Step 4.1) on escalation.
    - Append to existing coordinator `reflection-<milestone-id>.md` on rework harvest rather than overwriting.
* Insights
    - Keying Intent Clarification `resume` on the Worker stopping at `/niko` Step 5 avoids colliding with post-archive worktrees where `memory-bank/active/` is also absent.

## 2026-12-26 - PREFLIGHT (REVISION 1) - COMPLETE

* Work completed
    - Checked Plan Revision 1 against the canonical `rules/` and `rulesets/` files, [#146](https://github.com/Texarkanine/.cursor-rules/issues/146), and the `/niko` Level 2 workflow. All six earlier must-fix findings are fixed. Baseline `make test` passes.
* Decisions made
    - Result: `FAIL (fixable)`. Three findings need plan edits before build; details are in `memory-bank/active/.preflight-status`. This run did not edit the plan.
* Insights
    - The `ci-check` background wait has no "while pending" rule. `basic` Step 4.3 then sends the Operator on to `wave-loop.md` Step 6.2-6.3, which marks the milestone `- [x]`. On the last milestone, Step 7 then removes the worktree before CI finishes.
    - The new `BLOCKED` disposition is excluded in Step 4.1, but only `DEFERRED` has a resolution procedure.
    - The append-on-rework rule covers the reflection file the Operator writes, but not the worker reflection file it copies. A reused task ID still overwrites the first cycle's copy.

## 2026-12-26 - PLAN (REVISION 2) - COMPLETE

* Work completed
    - Revised `memory-bank/active/tasks.md` to resolve all 3 must-fix findings and advisories 4–6 from Preflight pass 2 (`memory-bank/active/.preflight-status`).
* Decisions made
    - Keep `ci-check` milestones `- [ ]` and return to `wave-loop.md` Step 5 while a background CI wait is pending; enter `basic-workflow.md` Step 4.2–4.3 only from `ci-check.md` Step 4 (ready handoff); drain pending `ci-check` waits in `wave-loop.md` Step 7.1.
    - Extend `wave-loop.md` Step 4.1 Director resolution to cover both `BLOCKED` and `DEFERRED` milestones and include `BLOCKED` on the `nk-operator/SKILL.md` flowchart edges.
    - Append whenever any copied `reflection-*.md` or synthesized `reflection-<milestone-id>.md` target filename already exists in the coordinator's `memory-bank/active/reflection/`.
* Insights
    - Explicitly routing background `ci-check` waits back to `wave-loop.md` Step 5 prevents the last milestone from entering Step 7 and removing its worktree before CI finishes.

## 2026-12-26 - PREFLIGHT (REVISION 2) - COMPLETE

* Work completed
    - Checked Plan Revision 2 against the canonical `rules/` and `rulesets/` files, [#146](https://github.com/Texarkanine/.cursor-rules/issues/146), and the `/niko` state machine. All three must-fix findings from pass 2 are fixed. Baseline `make test` passes, and `mmdc` is installed.
* Decisions made
    - Result: `FAIL (fixable)`. Two findings need plan edits before build; details are in `memory-bank/active/.preflight-status`. This run did not edit the plan.
* Insights
    - Sending a resumed `BLOCKED` milestone to `/niko` with the Director's guidance hits `/niko` Step 3c (in-progress task plus new input, so warn and STOP) for blocking breakpoints in the middle of `/niko`. For DoD-step escalations such as `ci-check` out-of-scope, it forces a no-op rework. Resume at the recorded escalation site instead.
    - Check-runs on `<base>` come from push-triggered workflows, so they do not show that a repository has pull-request CI. Use `pull_request` triggers, checks on recent pull requests, or required status checks.

## 2026-12-26 - PLAN (REVISION 3) - COMPLETE

* Work completed
    - Revised `memory-bank/active/tasks.md` to resolve both must-fix findings and advisories 3–4 from Preflight pass 3 (`memory-bank/active/.preflight-status`).
* Decisions made
    - Record the escalation site (`BLOCKED (<site>)`) and route Director resolution in `wave-loop.md` Step 4.1 by `<site>` (`/niko-plan — <guidance>` for `mid-niko`; direct DoD step resume for no-code DoD resolutions; `/niko` rework when code changes are required; stop at Step 7.3 for `BLOCKED (wave-branch OpenPR)`).
    - Use pull-request CI signals only (`pull_request` / `pull_request_target` triggers, checks on `<pr>` or recent PRs, or required status checks on `<base>`) in `ci-check.md` Step 1.
    - Keep `OpenPR rework round N/2` and `CI rework round N/2` as per-milestone cumulative totals while resetting only `LocalReview round N/2` on each rework pass.
* Insights
    - Routing `BLOCKED (<site>)` resolution by site prevents both the `/niko` Step 3c conflict on mid-`/niko` stops and pointless `CLOSE_CANDIDATE` reworks on no-code DoD resolutions.

## 2026-12-26 - PREFLIGHT (REVISION 3) - COMPLETE

* Work completed
    - Checked Plan Revision 3 against the canonical `rules/` and `rulesets/` files, [#146](https://github.com/Texarkanine/.cursor-rules/issues/146), the `/niko` state machine, and the Level 2 reflect and archive references. Both must-fix findings and both advisories from pass 3 are fixed. Baseline `make test` passes (139 unit tests), and `mmdc` is installed.
* Decisions made
    - Result: `PASS WITH ADVISORY`. Nothing has to change before build. Three optional advisories and one radical-innovation sketch are in `memory-bank/active/.preflight-status`. This run did not edit the plan.
* Insights
    - A `pull_request` trigger can still skip a pull request through `branches` or `paths` filters. This repository's own CI runs only on pull requests to `main`. `ci-check` Step 1 then escalates a false `BLOCKED (ci-check)`, which the Director can clear with "accept".
    - Level 1 writes no reflection file, so keying `basic` Step 2.2 on whether a reflection file exists routes a fresh Level 1 cycle in an archived worktree to the standalone cleanup.

## 2026-12-26 - BUILD - COMPLETE

* Work completed
    - Unit 1: Updated `rules/gh-open-pr/SKILL.md` to remove `--no-gpg-sign`, halt before push/PR creation if post-rebase checks fail, and prefer `feat`/`fix`/`chore` in PR titles.
    - Unit 2: Updated `rulesets/niko/skills/nk-operator/SKILL.md` and `references/wave-loop.md` (dispatch contract, `ci-check` Landing table entry, flowchart `BLOCKED` edge labels, coordinator branch check, site-aware `BLOCKED (<site>)` / `DEFERRED` resolution, harness-agnostic background notification rule, Intent Clarification `resume` at `/niko` Step 5, removal of `PREFLIGHT - COMPLETE -> /niko-build` breakpoint, and Step 7.3 `wave-branch` escalation).
    - Unit 3: Created `rulesets/niko/skills/nk-operator/references/landing/ci-check.md` ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)) and updated `references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`, `references/landing/wave-branch.md`, and `rulesets/niko/README.md`.
    - Verified `make test` (all symlink, README link, and 139 unit tests pass) and compiled all 3 modified Mermaid flowcharts with `mmdc`.
* Decisions made
    - Applied all three Preflight pass 4 advisories (`branches`/`paths` filter matching on `pull_request` triggers in `ci-check.md`, excluding blocking breakpoints from the routine catch-all in `wave-loop.md` Step 5.2, and omitting the unreachable `ci-check` drain from `wave-loop.md` Step 7.1).
* Insights
    - All modified and newly created prompt and documentation files pass symlink, README link, and Mermaid compilation gates.

## 2026-12-26 - QA - COMPLETE

* Work completed
    - Checked the Build diff (`rules/` and `rulesets/`) against `tasks.md` and `projectbrief.md`. Re-ran `make test` (139 unit tests pass) and compiled all 3 modified Mermaid charts with `mmdc`.
* Decisions made
    - Result: `PASS`. All 3 units and all 7 acceptance criteria are met. The 5 non-blocking advisories are in `memory-bank/active/.qa-validation-status`.
* Insights
    - Round-counter reset rules list only post-rebase and CI rework passes. Director-guided rework after `BLOCKED (LocalReview)` is not on the list, so a literal Operator would re-escalate after one audit.
    - Only `ci-check.md` says that a completed background `ci-check` wait resumes its Step 2. `wave-loop.md` Step 5.2 does not route that event.

## 2026-12-26 - REFLECT - COMPLETE

* Work completed
    - Wrote `memory-bank/active/reflection/reflection-nk-operator-feedback-1.md`.
    - Completed persistent-file reconciliation (`productContext`: skip, `systemPatterns`: skip, `techContext`: skip).
* Decisions made
    - Recorded the "CI Watcher" Worker subagent and shared `references/rework.md` procedure as Million-Dollar Question architectural candidates for future DoD workflows.
* Insights
    - Site-aware `BLOCKED (<site>)` routing and pull-request-only CI signal detection are the two load-bearing invariants for `Landing: ci-check`.

## 2026-12-26 - REWORK INITIATED

* Work completed
    - Initiated rework on `nk-operator-feedback-1` (pre-rework task complexity: Level 2) after rebasing onto `origin/main` ([PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) / [#149](https://github.com/Texarkanine/.cursor-rules/issues/149)) and evaluating PR #148 review feedback.
* Decisions made
    - Address the valid PR #148 review findings and operator feedback: use `/niko` as the universal worker entrypoint across `/nk-operator`, drive rework workers through `wave-loop.md` Step 5.2 (including post-archive `/niko` Step 5 `resume`), route completed background `ci-check` waits in `wave-loop.md` Step 5.2, reset `LocalReview round N/2` on Director-guided rework, simplify `ci-check.md` Step 1 to use GitHub's check rollup instead of `.github/workflows/` filter/recent-PR heuristics, avoid re-appending unchanged reflections or synthesizing reflections for Level 1 reworks after Level 2+ cycles, re-run post-rebase tests on `/gh-open-pr` retry, and apply the `rulesets/niko/README.md` legend update deferred from [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150).
* Insights
    - With [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) merged, `/niko` advances across in-progress boundaries and accepts in-task guidance and inline dispositions, allowing `/nk-operator` to drop `/niko-plan` special cases.

## 2026-12-26 - COMPLEXITY ANALYSIS (REWORK) - COMPLETE

* Work completed
    - Classified rework cycle as Level 1 (Quick Bug Fix) and populated `activeContext.md` and `tasks.md` stub.
* Decisions made
    - Run Level 1 Build and QA for the surgical rework pass (pre-rework Level 2 recorded above for whole-task archive routing).
* Insights
    - All changes in this rework pass are prose/policy edits out of scope of `.cursor/rules/shared/always-tdd.mdc`.

## 2026-12-26 - BUILD (REWORK) - COMPLETE

* Work completed
    - Updated `nk-operator/SKILL.md`, `references/wave-loop.md`, `references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`, `references/landing/ci-check.md`, `rules/gh-open-pr/SKILL.md`, and `rulesets/niko/README.md` per the rework brief.
    - Verified `make test` (139 unit tests pass) and `git diff --check`.
* Decisions made
    - Replaced `ci-check.md` Step 1's `.github/workflows/` filter/recent-PR heuristics with GitHub's own check rollup (`gh pr checks <pr>` / `statusCheckRollup`) and required status checks on `<base>`.
    - Left existing coordinator reflections untouched when a Level 1 rework follows an earlier Level 2+ cycle.
* Insights
    - With [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) on `main`, `/niko` is now the single worker entrypoint across all mid-workflow and pre-build guidance dispatches in `/nk-operator`.

## 2026-12-26 - QA (REWORK) - COMPLETE

* Work completed
    - Checked the rework diff (`rules/` and `rulesets/`) against the `## Rework` section of `projectbrief.md`, the `/niko` state machine, and the PR #148 review comments. Re-ran `make test` (139 unit tests pass).
* Decisions made
    - Result: `PASS`. All 8 rework items are implemented. Four non-blocking advisories are in `memory-bank/active/.qa-validation-status`.
* Insights
    - A condition such as "when retrying" is not visible to a fresh Worker window. The dispatch prompt has to carry it.

## 2026-12-28 - BUILD (REWORK PASS 2) - COMPLETE

* Work completed
    - Added `or` to the `Next phase` and `DoD slot skill` example lists in `nk-operator/SKILL.md` lines 24–25.
    - Audited the full diff and applied the three QA prose advisories (`wave-loop.md` Step 4.1 `<ticket-or-task-id>` and `OpenPR` retry context, Step 5.2 background `ci-check` lead-in before Worker `memory-bank/active/` inspection, tightened `Harvest Reflections` wording in `basic-workflow.md` / `draft-workflow.md`, and `ci-check.md` Step 2 stuck-check outcome + Step 3 bolding).
* Decisions made
    - Separate the Operator-awaited background `ci-check` completion from the Worker-window `memory-bank/active/` inspection in `wave-loop.md` Step 5.2 since `basic` archives `memory-bank/active/` before `ci-check` runs.
* Insights
    - Trimming a 3-item comma-separated list to 2 items without adding `or` makes an alternatives list read like a sequence; always re-read modified sentences as a fresh reader.

## 2026-12-28 - QA (REWORK PASS 2) - COMPLETE

* Work completed
    - Checked the pass-2 build (2ee91de) and the full rework diff (`rules/` and `rulesets/`) against the `## Rework` section of `projectbrief.md` and the `/niko` Step 3c in-task-guidance rule. Re-ran `make test` (139 unit tests pass) and `git diff --check` (clean).
* Decisions made
    - Result: `PASS`. All 8 rework items are met, and the previous QA's advisories 1–3 are fixed. Three non-blocking advisories are in `memory-bank/active/.qa-validation-status`. The main one: PR #148 comments outside the brief still need a disposition on the PR.
* Insights
    - `draft` leaves `memory-bank/active/` in the Worker worktree, so an older reflection file is still there during a Level 1 rework. Keying Harvest Reflections on "wrote or updated this cycle" rather than "exists" is what stops the old reflection from being appended again.
