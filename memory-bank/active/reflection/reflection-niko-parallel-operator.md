---
task_id: niko-parallel-operator
date: 2026-12-24
complexity_level: 3
---

# Reflection: Pluggable Parallel Niko Operator

## Summary

Designed, built, and refined `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), its phase-split wave execution loop (`references/wave-loop.md`), its open-ended Playbill Definition of Done architecture (`references/dod/{draft,basic}-workflow.md`, `references/landing/{auto-merge,serial-merge,wave-branch}.md`, `assets/playbill-skill-template.md`), the bundled `/gh-open-pr` skill (`rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/gh-open-pr` symlink), and foundational Level 4 rework and archive routing in `niko/SKILL.md` and `niko-archive/SKILL.md`. Across the initial Level 3 build, the 15-point design review rework, and the PR #144 review rework, all `make test` checks and semantic QA passes succeeded.

## Requirements vs Outcome

Every requirement in `projectbrief.md` (including both `## Rework` sections) was delivered:

- **Field learnings from #119 synthesized:** Standard L4 `milestones.md` DAG wave tracking, fresh Worker context windows across natural Niko breakpoints, skill-first subagent dispatch (`"Never compete with a skill's own instructions when launching a subagent"`), worktree isolation, permanent branches (`never pass --delete-branch`), setup-agnostic memory, base-branch rebase reconciliation, and `CLOSE_CANDIDATE` / `DEFERRED` pre-build dispositions are all encoded in `/nk-operator` and its references.
- **Minimal core Niko touch surface & L1–L4 worker support (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`):**
  - `rulesets/niko/niko/memory-bank/active/milestones.mdc` is untouched against `main` (keeping vanilla L4's single-checkout `L1/L2/L3 scoped — not itself L4` rule intact as the recursive base-case, while `/nk-operator` explicitly allows worker tasks in isolated worktrees to classify and run as L1–L4).
  - `rulesets/niko/skills/niko-archive/SKILL.md` identifies `milestones.md` presence as Level 4 in two lines.
  - `rulesets/niko/skills/niko/SKILL.md` routes an all-`[x]` L4 task to `Step 3a` (`Determine Disposition`) and folds the `milestones.md` rework procedure into `Step 3b: Clear Stale State` with **zero new nodes** in the state-machine flowchart.
- **Outcome-oriented Playbill, DoD, and Landing contracts (PR #144 rework):**
  - `/nk-operator` requires established external task definitions (GitHub issues, PRs, Jira tickets, etc.) and resolves the Playbill's `Workflow` to a concrete `<workflow-path>` once in Step 2.2 (stored in `projectbrief.md` and loaded directly by `wave-loop.md` Step 6.1).
  - Worker worktrees always branch from `origin/<base>` (never from unmerged predecessor branches), clearing any inherited `memory-bank/active/` on creation and gating initial `/niko` dispatch on the coordinator's launch record; dependent DAG branches pause until their prerequisite PR merges into `<base>`, and `DEFERRED` milestones stay unchecked until the Director resolves them.
  - `draft-workflow.md` and `basic-workflow.md` drop duplicate `## Prerequisites` blocks, harvest reflections by checking for `reflection-*.md` on disk, dispatch `/<OpenPR-skill>`, and return from Step 4 to `Step 6.2` in `wave-loop.md`.
  - `gh-open-pr/SKILL.md`, `auto-merge.md`, and `serial-merge.md` state idempotent, outcome-oriented contracts rather than text polling loops or exhaustive CLI error trees.

## Plan Accuracy

The initial Revision 7 plan and the 15-point rework plan executed cleanly; during the PR #144 rework cycle, four preflight passes tightened the state-transition invariants in `wave-loop.md` (`DEFERRED` resolution and dependent handling, initial Worker launch tracking via `progress.md` / `activeContext.md` rather than `memory-bank/active/` absence, and `wave-branch` independence validation) before Build and QA passed on the first attempt.

## Creative Phase Review

The creative phase decisions (`creative-pluggable-parallel-operator.md` and `creative-naming-and-plugin-packaging.md`) held up cleanly and were sharpened during post-build reviews:

- **Recursive base-case vs. worktree isolation:** Vanilla `/niko` L4 forbids L4 sub-milestones because everything shares a single checkout (`memory-bank/active/milestones.md`), whereas `/nk-operator` provisions an isolated git worktree per milestone (`<worktree-path>/memory-bank/active/`), allowing worker tasks to run at any level L1–L4.
- **Base-only branching across waves:** Not every Playbill advances dependent waves without human intervention — when a Playbill stops at open or draft PRs (`draft` or `Landing: none`), pausing dependent DAG branches until the Director merges prerequisite PRs into `<base>` is far cleaner and safer than stacking worktrees onto unmerged predecessor branches with dirty ephemeral state.

## Build & QA Observations

All three Build passes and all three semantic QA passes succeeded on the first attempt with zero blocking findings and all 132 unit tests + symlink and README link checks green.

## Insights

### Technical
- **Prompts enter context on every turn — prescribe outcomes, not text while-loops:** Unlike code, every branch in a prompt pays a recurring context-window tax. Stating the target invariant (`ensure an open pull request for the current branch against <base> exists in the requested state`, `ensure all auto-merge pull requests in the wave finish landing before Step 7 removes their worktrees`) is both shorter and more reliable than spelling out shell polling loops or corner-case recovery trees.
- **Resolve paths and slot overrides at the Playbill boundary:** Resolving `Workflow` to `<workflow-path>` once in `nk-operator/SKILL.md` Step 2.2 (and storing `<workflow-path>` and effective `Slot Mappings` in `projectbrief.md`) frees `wave-loop.md` and the DoD workflows from hardcoding path templates or default skill names.
- **Never use `memory-bank/active/` absence in a worktree as a proxy for "worker never launched":** Because `draft` workflows intentionally leave `memory-bank/active/` on feature branches (which can occasionally merge into `<base>`) and `basic` workflows delete `memory-bank/active/` before Step 6 marks the milestone `- [x]`, the coordinator's own `progress.md` / `activeContext.md` launch record — paired with clearing inherited `<worktree-path>/memory-bank/active/` at worktree creation — is the reliable source of truth.

### Process
- **Pre-build preflight catches state-machine re-entry races in orchestrator prompts:** Running `/niko-preflight` on the PR #144 rework caught subtle multi-worker re-entry races (append-only `DEFERRED` logs, double-launching in-flight siblings on return to Step 4, and `wave-branch` dependency deadlocks) before a single workflow file was edited.

### Million-Dollar Question

Treating `/nk-operator` from the start as a two-layer prompt matching `/niko`'s own split — an entrypoint/planner (`nk-operator/SKILL.md`, Steps 0–3) that validates external tickets and resolves the Playbill into `projectbrief.md`, paired with a compact, reloadable phase loop (`references/wave-loop.md`, Steps 4–7) and outcome-oriented DoD/landing references — is the exact architecture we arrived at.
