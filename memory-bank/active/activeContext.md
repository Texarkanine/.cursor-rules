# Active Context

## Current Task: niko-parallel-operator
**Phase:** CREATIVE - TWO-DIMENSIONAL DOD ARCHITECTURE MAPPED (AWAITING DIRECTOR CONFIRMATION)

## What Was Done
- Locked **`Director`** as the role above **`Operator` (`/nk-operator`)** → **`Worker` (`/niko`)**.
- Crystallized the two-dimensional Definition of Done architecture in `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`:
  1. **Curated DoD Workflows (`rulesets/niko/skills/nk-operator/references/dod/*-workflow.md`):** Fixed state-machine workflows (`draft` [default], `bare-bones`, `software-factory`, `autoland`), each declaring its Mermaid graph and **Default Slot Mappings** (`LocalCodeReview: none`, `OpenPR: /github-open-a-pull-request-gh`, `RequiredChecks: all PR checks + bot registration wait`, `PRReviewTriage: /pr-feedback-judge`).
  2. **User DoD Skills / Overrides (e.g., `/txrk9-shop-dod`):** A ~10-line `disable-model-invocation: true` skill that names the canonical `Workflow` slug (resolved deterministically by `nk-operator/SKILL.md` relative to its own skill directory across Cursor and Claude Code) and supplies non-strict `Slot Overrides` for any subset of slots.
- Verified via repo-wide `Grep` that `rules/github-open-a-pull-request-gh` has zero active ruleset symlinks today, so it can be cleanly renamed (or kept) and bundled into `rulesets/niko/skills/` alongside `rules/pr-feedback-judge`.

## Next Step
- Director confirms: (1) the 4 canonical DoD workflow slugs (`draft`, `bare-bones`, `software-factory`, `autoland`), (2) the term for the `Workflow + Slot Overrides` pairing (`DoD Profile` vs. `DoD Loadout` vs. `DoD Playbook` vs. plain `Definition of Done`), and (3) whether to rename `github-open-a-pull-request-gh` (e.g. to `gh-open-pr` or `open-pull-request`). Then we finalize the Level 3 Implementation Plan and run `/niko-preflight`.
