# Active Context

## Current Task: niko-parallel-operator
**Phase:** CREATIVE - REFINED (AWAITING DIRECTOR CONFIRMATION ON WORKFLOW & SLOT NAMES)

## What Was Done
- Analyzed `Director` vs. `Manager` as a decompression key: `Director` wins because in multi-agent training corpora (CrewAI, AutoGen), `"Manager"` is the standard name for the orchestrator agent itself (risking role confusion inside `/nk-operator`), whereas `"Director"` sits unambiguously above the `Operator` and matches Niko's existing phrase *"provides direction"*.
- Refined the DoD architecture in `memory-bank/active/creative/creative-naming-and-plugin-packaging.md` around the insight that **Definitions of Done are curated Niko workflows (`nk-operator/references/dod-*.md`) that contain Skill Plug-In Slots**:
  - **Pre-PR Polish Slot (Skill):** `none` (default), `/txrk9-basic-pr-review`, `/code-review`, `/slobac-audit` → Operator LLM judgment → `/niko rework`.
  - **Curated DoD Workflow 1 (Default — Draft-in-Reflect / Handoff):** Keep `memory-bank/active/` in `REFLECT COMPLETE`, open Draft PR via **PR-Opening Skill Slot** (`/github-open-a-pull-request-gh`), stop.
  - **Curated DoD Workflow 2 (Archive-and-Open / Bare-Bones):** Run `/niko-archive`, open Ready PR via **PR-Opening Skill Slot**, stop (or proceed to Landing Mode).
  - **Curated DoD Workflow 3 (Software-Factory):** Open Ready PR in `REFLECT COMPLETE`, wait for **Required PR Checks**, run **PR Review Triage Skill Slot** (default `/pr-feedback-judge`), apply Operator LLM judgment (dismissing `memory-bank/active/` bot complaints by policy; looping `/niko rework` up to 2 times on actionable defects), then run `/niko-archive` and push.
  - **Landing Mode:** `Leave Open` (default) vs. `Serial Merge to Base` (squash-merge 1-by-1 + rebase sibling worktrees) vs. `Merge to Coordinator Branch`.

## Next Step
- Director confirms (or adjusts) the workflow names, slot names, and symlink bundling into `rulesets/niko/skills/`, after which we lock the Creative phase, complete the Level 3 Implementation Plan, and spawn `/niko-preflight`.
