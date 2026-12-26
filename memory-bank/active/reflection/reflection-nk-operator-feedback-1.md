---
task_id: nk-operator-feedback-1
date: 2026-12-26
complexity_level: 2
---

# Reflection: Apply `/nk-operator` & `/gh-open-pr` Post-Run Feedback and Opt-In CI Check ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146))

## Summary

Applied field feedback from the first two `/nk-operator` waves (`draft` on `a16n` and `basic` on `jekyll-llm-sidecars`) and implemented [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) by adding the opt-in `ci-check` Landing mode (`rulesets/niko/skills/nk-operator/references/landing/ci-check.md`), fixing worker breakpoint and dispatch rules in `nk-operator/SKILL.md` and `references/wave-loop.md`, and tightening rebase/title hygiene in `rules/gh-open-pr/SKILL.md`. Build and QA (`PASS` on `claude-opus-5-5-high`) succeeded cleanly with all 139 unit tests, ruleset link/symlink checks, and `mmdc` diagram compilations passing.

## Requirements vs Outcome

All six requirements and all seven acceptance criteria in `memory-bank/active/projectbrief.md` were delivered:
- Default `draft` and `basic` (`Landing: none`) remain polling-free, and `basic` preserves its `Archive -> OpenPR -> Landing` order.
- `Landing: ci-check` (`references/landing/ci-check.md`) waits for pull-request CI checks, reworks in-scope failures up to 2 cumulative rounds in the worker's worktree, escalates out-of-scope or stuck checks as `BLOCKED (ci-check)`, treats repositories with no pull-request CI as passing, and leaves the ready pull request open for the Director ([#146](https://github.com/Texarkanine/.cursor-rules/issues/146)).
- `wave-loop.md` removes the bogus `L2/L3 PREFLIGHT - COMPLETE -> Run the /niko-build skill` breakpoint, resumes the same Worker when stopped at `/niko` Step 5 (`Clarify Intent`), acknowledges intermediate Worker background-shell notifications without narrating (in harness-agnostic language), and routes `BLOCKED (<site>)` / `DEFERRED` resolutions by escalation site.
- `nk-operator/SKILL.md` keeps an already-prepared coordinator branch when off `<base>`, forbids opening a pull request during `/niko`, and passes approved-intent wording on rework dispatches.
- `rules/gh-open-pr/SKILL.md` removes `--no-gpg-sign` (along with `basic-workflow.md` and `wave-branch.md`), halts before pushing/opening a PR when post-rebase checks fail, and prefers `feat`/`fix`/`chore` in PR titles.

## Plan Accuracy

The three-unit file boundary held without change, while four Preflight passes (`claude-opus-5-6-high` and `claude-opus-5-5-high`) tightened state-machine interactions across the multi-file workflow before Build:
- Pass 1 caught that the quiet background-notification rule needed an exemption for Operator-awaited tasks (`ci-check`), that `nk-operator/SKILL.md` item 1 still listed `Run the /niko-build skill`, and that `OpenPR` post-rebase rework needed a 2-round cap.
- Pass 2 caught that a background `ci-check` wait must return to `wave-loop.md` Step 5 while keeping the milestone `- [ ]` (entering `basic` Step 4.2–4.3 only from `ci-check.md` Step 4) and that copied `reflection-*.md` files also needed the append rule.
- Pass 3 caught that resuming a `BLOCKED` milestone must route by escalation site (`BLOCKED (<site>)`) rather than always dispatching `/niko` rework (which would hit `/niko` Step 3c on mid-`/niko` stops or trigger a no-op rework on "accept"/"re-check" DoD resolutions), and that no-CI detection must inspect pull-request CI signals rather than push-only `<base>` check-runs.
- Pass 4 passed with three minor advisories (`branches`/`paths` filter matching, excluding blocking breakpoints from the routine catch-all, and omitting the unreachable Step 7.1 `ci-check` drain), all of which were folded into Build.

## Build & QA Observations

Build executed cleanly in a single pass with zero test or Mermaid compilation failures. Semantic QA (`claude-opus-5-5-high`) passed on the first run and noted five non-blocking advisories for future polish (resetting `LocalReview` round counts after Director-guided rework, adding an explicit Step 5.2 routing bullet when a background `ci-check` wait finishes, path-filtered PRs in repos where earlier PRs ran CI, tagging `auto-merge`/`serial-merge` escalations as `BLOCKED (<site>)`, and naming `<ticket-or-task-id>` in `OpenPR` post-rebase rework prompts).

## Insights

### Technical
- A Worker subagent reading `wave-loop.md` treats any phase listed under "Routine in-flight breakpoint" as an instruction to stop early; keeping `Preflight --PASS--> Build` out of `wave-loop.md` lets Workers complete Plan → Preflight → Build → QA → Reflect in one window.
- Resuming a `BLOCKED` milestone cannot use a single `/niko` command across all escalation sites: mid-`/niko` stops have an incomplete `memory-bank/active/` (where `/niko` with new input hits Step 3c and halts) and need `/niko-plan — <guidance>`, whereas DoD escalations (`LocalReview`, `OpenPR`, `ci-check`) may resolve with no code changes at all.
- Check-runs on `<base>` can come from push-only workflows; detecting whether a repository has pull-request CI must inspect pull-request triggers (matching `branches`/`paths`), checks on recent pull requests, or required status checks on `<base>`.

### Process
- Stockroom's cross-session SQL + raw `.jsonl` subagent tool-call trace turned a mysterious behavioral symptom ("why did `#23`'s build subagent claim a subagent can't spawn `/niko-qa`?") into an exact root cause (`bf6f8961` and `7ba27cb7` read `wave-loop.md` line 41 on turn 7 and stopped at Preflight).
- Shared prompts in `rules/` and `rulesets/` must describe actions rather than harness-specific tool or XML tag names (such as `AckNotification` or `<system_notification>`) so `a16n` conversions remain portable.

### Million-Dollar Question

Both `claude-opus-5-6-high` and `claude-opus-5-5-high` independently surfaced two complementary foundational simplifications during Preflight:
1. **A "CI Watcher" Worker subagent:** Instead of the Operator running a background shell wait for `ci-check` (which required exempting Operator-awaited notifications and holding `basic` Step 4 open while returning to `wave-loop.md` Step 5), `ci-check` could spawn a lightweight background Worker window that runs `gh pr checks <pr> --watch --fail-fast` and returns a structured verdict (`pass`, `no-ci`, `in-scope-fail`, `out-of-scope-fail`, or `stuck`) as a standard Worker stop in `wave-loop.md` Step 5.2.
2. **A shared `references/rework.md` procedure:** Factoring the rework loop (`LocalReview`, `OpenPR` post-rebase failure, and `ci-check` failure) into a single `rework.md` reference would centralize round counting, approved-intent dispatch wording, append-safe reflection harvesting, and `BLOCKED (<site>)` escalation in one place.
