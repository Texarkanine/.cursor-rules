# Active Context

## Current Task: nk-operator-feedback-1
**Phase:** PLAN - COMPLETE

## What Was Done
- Created the Level 2 implementation plan in `memory-bank/active/tasks.md` covering three prose/policy units:
  1. `rules/gh-open-pr/SKILL.md`: remove `--no-gpg-sign`, halt before push/PR creation on post-rebase test failure, and prefer `feat`/`fix`/`chore` in PR titles.
  2. `rulesets/niko/skills/nk-operator/SKILL.md` and `references/wave-loop.md`: forbid opening PRs during `/niko`, pass approved-intent wording on rework, add `ci-check` to `Landing` options, preserve already-prepared coordinator branches off `<base>`, use `AckNotification` on intermediate background-shell notifications, `resume` the same Worker on Intent Clarification before `memory-bank/active/` exists, and remove the bogus `L2/L3 PREFLIGHT - COMPLETE -> Run the /niko-build skill` breakpoint.
  3. `rulesets/niko/skills/nk-operator/references/landing/ci-check.md`, `references/dod/basic-workflow.md`, `references/dod/draft-workflow.md`, and `rulesets/niko/README.md`: implement [#146](https://github.com/Texarkanine/.cursor-rules/issues/146) opt-in `ci-check` Landing mode, handle post-rebase test failures in `OpenPR`, and key `basic` Step 2.2 worker archiving on active reflection presence.

## Next Step
- Commit plan and spawn `/niko-preflight` subagent.
