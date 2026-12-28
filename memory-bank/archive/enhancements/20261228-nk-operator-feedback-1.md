---
task_id: nk-operator-feedback-1
complexity_level: 2
date: 2026-12-28
status: completed
---

# TASK ARCHIVE: Apply `/nk-operator` & `/gh-open-pr` Post-Run Feedback and Opt-In CI Check ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))

## SUMMARY

Applied operational feedback from the first two `/nk-operator` waves (`draft` on `a16n` and `basic` on `jekyll-llm-sidecars`), implemented [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) by adding the opt-in `Landing: ci-check` mode (`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`), simplified `/nk-operator` worker dispatches to use `/niko` as the universal entrypoint following [#149](https://github.com/Texarkanine/.cursor-rules/issues/149) ([PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150)), and tightened rebase/title hygiene in `rules/gh-open-pr/SKILL.md` ([PR #148](https://github.com/Texarkanine/.cursor-rules/pull/148)).

## REQUIREMENTS

1. **Opt-in CI check & rework Playbill option ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)):** Keep `Landing: none` as the polling-free default on `basic` and `draft`, and add `Landing: ci-check` (`references/landing/ci-check.md`) so the Operator waits for pull-request CI checks, reworks fixable in-scope failures up to 2 cumulative rounds in the worker's worktree, escalates out-of-scope or stuck failures as `BLOCKED (ci-check)` with diagnosis, treats repositories with no pull-request CI as passing, and leaves the ready pull request open for the Director while keeping `serial-merge` and `auto-merge` as merge modes.
2. **Worker breakpoint, resume, and universal `/niko` entrypoint (`nk-operator/SKILL.md`, `references/wave-loop.md`):** Remove the bogus `L2/L3 PREFLIGHT - COMPLETE -> Run the /niko-build skill` breakpoint so workers run through Reflect in one window, resume the same Worker when stopped at `/niko` Step 5 (`Clarify Intent`), acknowledge intermediate Worker background-shell notifications quietly while routing Operator-awaited background `ci-check` completions to `ci-check.md` Step 2, route `BLOCKED (<site>)` / `DEFERRED` resolutions by site, and use `Run the /niko skill` as the universal worker entrypoint ([PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150)).
3. **Coordinator branch, reflection harvest, and `/gh-open-pr` hygiene (`nk-operator/SKILL.md`, `dod/basic-workflow.md`, `dod/draft-workflow.md`, `landing/wave-branch.md`, `rules/gh-open-pr/SKILL.md`, `rulesets/niko/README.md`):** Preserve an already-prepared coordinator branch when off `<base>`, forbid opening PRs during `/niko`, copy/append worker reflections only when written/updated by the completed cycle (leaving existing coordinator reflections untouched after a Level 1 rework), remove `--no-gpg-sign`, halt before pushing/opening a PR when post-rebase checks fail (and re-run tests when retrying `/gh-open-pr` after a post-rebase failure), default PR titles to `feat`/`fix`/`chore`, and sync the `rulesets/niko/README.md` workflow legend with [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150).

## IMPLEMENTATION

- **`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`:**
  - Created the 4-step `ci-check` Landing procedure: inspects `<pr>`'s checks via GitHub (`gh pr checks <pr>` / `statusCheckRollup`, allowing a brief moment for post-push registration if initially empty) and required status checks on `<base>`, waits in the background when other milestones are in flight, evaluates passing / failing / stuck outcomes in Step 2, dispatches bounded in-scope CI rework (`CI rework round N/2 <= 2`) via `wave-loop.md` Step 5.2 and re-runs `basic-workflow.md` Steps 1–3, escalates `BLOCKED (ci-check)` on out-of-scope or exhausted failures, and hands off the ready PR in Step 4.
- **`rulesets/niko/skills/nk-operator/SKILL.md` & `references/wave-loop.md`:**
  - Added `ci-check` to the Playbill `Landing` slot table and `BLOCKED` to the workflow flowchart edges; updated Step 3.1 to keep the current branch when already off `<base>`; forbade opening a PR during `/niko` and passed approved-intent wording on rework.
  - Removed `/niko-plan` from Dispatch Contract item 1 (`Next phase: Run the /niko skill or Run the /niko-archive skill`) and routed `DEFERRED`, `BLOCKED (mid-niko)`, and Step 5.2 `Blocking breakpoint` guidance dispatches through `Run the /niko skill`.
  - Updated Step 5.2 to quietly acknowledge intermediate Worker background-shell notifications, route Operator-awaited background `ci-check` completions to `ci-check.md` Step 2 before Worker-window `memory-bank/active/` inspection, resume the same Worker at `/niko` Step 5 (`Clarify Intent`), and drop the `L2/L3 PREFLIGHT - COMPLETE -> /niko-build` breakpoint.
- **`rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`, `dod/draft-workflow.md`, `landing/wave-branch.md`, `rulesets/niko/README.md`, & `rules/gh-open-pr/SKILL.md`:**
  - Added `OpenPR` (`round <= 2`) and `ci-check` (`round <= 2`) rework edges to the DoD Mermaid flowcharts, routed rework completion through `wave-loop.md` Step 5.2, reset `LocalReview round N/2` on post-rebase, CI, or Director-guided rework passes, updated `Harvest Reflections` to copy/append only when the completed cycle wrote/updated `reflection-*.md` (and synthesize `reflection-<milestone-id>.md` only when no reflection file for that milestone exists yet), keyed `basic` Step 2.2 worker archiving on active reflection presence, removed `--no-gpg-sign`, required `/gh-open-pr` Pre-flight Step 3.3 to run and pass tests on rebase or post-rebase retry before pushing, and updated `rulesets/niko/README.md` with the `ci-check` link and [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) legend lines.

## TESTING

- Ran `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and 139 unit tests in `tests/choose-verification-model`), `git diff --check`, and `mmdc` Mermaid diagram compilation checks across the initial Level 2 build and two Level 1 rework passes.
- Verified semantic quality via `/niko-qa` subagents across the initial Level 2 build (`PASS` on Claude Opus 5.5) and both Level 1 rework passes (`PASS` on Claude Opus 5.6 and Claude Opus 5.5).

## LESSONS LEARNED

- A Worker subagent reading `wave-loop.md` treats any phase listed under `Routine in-flight breakpoint` as an instruction to stop early; keeping `Preflight --PASS--> Build` out of `wave-loop.md` lets Workers complete Plan → Preflight → Build → QA → Reflect in one window.
- Making `/niko` honor its single-entrypoint contract across in-progress boundaries ([#149](https://github.com/Texarkanine/.cursor-rules/issues/149) / [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150)) eliminates the need for `/nk-operator` to branch between `/niko` and `/niko-plan` when sending guidance.
- Rather than re-implementing GitHub's `.github/workflows/` trigger and `branches`/`paths` filter evaluation in prompt prose, `ci-check` should query GitHub's own check rollup (`gh pr checks <pr>` / `statusCheckRollup`) and required status checks on `<base>`.
- Level 1 cycles intentionally skip `/niko-reflect`; when a milestone already has a harvested reflection from an earlier Level 2+ cycle, a subsequent Level 1 rework should leave the existing reflection untouched rather than re-appending the old reflection or synthesizing a new one.

## PROCESS IMPROVEMENTS

- Stockroom's cross-session SQL + raw `.jsonl` subagent tool-call trace pinpointed why Run 2 workers stopped after Preflight (`wave-loop.md` line 41 read on turn 7).
- When trimming a 3-item comma-separated example list down to 2 items in prompt prose, always re-read the resulting sentence as a fresh reader and join alternatives with `or` so they cannot be misread as a sequence.

## TECHNICAL IMPROVEMENTS

- **A "CI Watcher" Worker subagent:** `ci-check` could spawn a lightweight background Worker window that runs `gh pr checks <pr> --watch --fail-fast` and returns a structured verdict (`pass`, `no-ci`, `in-scope-fail`, `out-of-scope-fail`, or `stuck`) as a standard Worker stop in `wave-loop.md` Step 5.2.
- **A shared `references/rework.md` procedure:** Factoring the rework loop (`LocalReview`, `OpenPR` post-rebase failure, and `ci-check` failure) into a single `rework.md` reference would centralize round counting, approved-intent dispatch wording, reflection harvesting, and `BLOCKED (<site>)` escalation in one place.

## NEXT STEPS

- Run `ai-rizz sync` in consumer repositories now that [PR #148](https://github.com/Texarkanine/.cursor-rules/pull/148) and [PR #150](https://github.com/Texarkanine/.cursor-rules/pull/150) are merged to `main`.
