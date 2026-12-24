---
task_id: niko-parallel-operator
date: 2026-12-23
complexity_level: 3
---

# Reflection: Pluggable Parallel Niko Operator

## Summary

Designed, built, and refined `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), its phase-split wave execution loop (`references/wave-loop.md`), its open-ended Playbill Definition of Done architecture (`references/dod/{draft,basic}-workflow.md`, `references/landing/{auto-merge,serial-merge,wave-branch}.md`, `assets/playbill-skill-template.md`), the bundled `/gh-open-pr` skill (`rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/gh-open-pr` symlink), and foundational Level 4 rework and archive routing in `niko/SKILL.md` and `niko-archive/SKILL.md`. Both the initial Level 3 build and the 15-point Level 2 rework passed `make test` and semantic QA on the first pass.

## Requirements vs Outcome

Every requirement in `projectbrief.md` (including the 15-item `## Rework` specification) was delivered:

- **Field learnings from #119 synthesized:** Standard L4 `milestones.md` DAG wave tracking, fresh Worker context windows across natural Niko breakpoints, skill-first subagent dispatch (`"Never compete with a skill's own instructions when launching a subagent"`), worktree isolation, permanent branches (`never pass --delete-branch`), setup-agnostic memory, base-branch rebase reconciliation, and `CLOSE_CANDIDATE` / `DEFERRED` pre-build dispositions are all encoded in `/nk-operator` and its references.
- **Minimal core Niko touch surface & L1–L4 worker support (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`):**
  - `rulesets/niko/niko/memory-bank/active/milestones.mdc` is untouched against `main` (keeping vanilla L4's single-checkout `L1/L2/L3 scoped — not itself L4` rule intact as the recursive base-case, while `/nk-operator` explicitly allows worker tasks in isolated worktrees to classify and run as L1–L4).
  - `rulesets/niko/skills/niko-archive/SKILL.md` identifies `milestones.md` presence as Level 4 in two lines.
  - `rulesets/niko/skills/niko/SKILL.md` routes an all-`[x]` L4 task to `Step 3a` (`Determine Disposition`) and folds the `milestones.md` rework procedure into `Step 3b: Clear Stale State` with **zero new nodes** in the state-machine flowchart.
- **Open-ended Playbill, on-demand Landing references, and long-session context anchoring:**
  - Playbills pair `Workflow: <slug>` (`references/dod/<slug>-workflow.md`) with non-strict `Slot Overrides` (template in `assets/playbill-skill-template.md`).
  - Built-in wave landing modes (`auto-merge`, `serial-merge`, `wave-branch`) live in separate on-demand files under `references/landing/`, while `none` and `/<skill-name>` are handled inline in `basic-workflow.md` Step 4.
  - One-time startup/planning (Steps 0–3 in `nk-operator/SKILL.md`) is separated from the ongoing wave execution loop (`references/wave-loop.md`, Steps 4–7), and both DoD workflows re-read `references/wave-loop.md` and `memory-bank/active/milestones.md` at Step 4 so the Operator's hard boundaries and 2-line Subagent Dispatch template stay anchored at the bottom of context across 12–20 milestones.

## Plan Accuracy

Both the initial Revision 7 plan and the 4-unit rework plan in `tasks.md` executed in sequence without mid-build reordering or scope adjustments. All 15 design review items (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`, `step-heading-granularity`, `delete-branch-phrasing`, `on-demand-landing-modes`, `landing-modes-references-vs-skills`, `entry-skill-description`, `skill-invocation-phrasing`, `beyond-disk-discovery`, `omit-local-memory-mention`, `playbill-format-placement`, `diagram-type-and-legend`, `copy-proven-patterns`, and `long-session-context-anchor`) mapped 1:1 to concrete file edits verified by `make test`.

## Creative Phase Review

The creative phase decisions (`creative-pluggable-parallel-operator.md` and `creative-naming-and-plugin-packaging.md`) held up cleanly and were sharpened during the post-build `/nk-chat` review:

- **Recursive base-case vs. worktree isolation:** Vanilla `/niko` L4 forbids L4 sub-milestones because everything shares a single checkout (`memory-bank/active/milestones.md`), whereas `/nk-operator` provisions an isolated git worktree per milestone (`<worktree-path>/memory-bank/active/`), allowing worker tasks to run at any level L1–L4 while vanilla `/niko` inside that worktree enforces the L1–L3 base-case.
- **Operator-side wave policy (`references/landing/<mode>.md`) vs. Worker-side single-checkout skills (`/<skill-name>`):** Keeping multi-worktree landing strategies as on-demand references under `nk-operator` avoids polluting the global skill catalog while still allowing any `/<skill-name>` override.

## Build & QA Observations

Both Build passes and both semantic QA runs (`muse-spark-1.3-high`) passed on the first attempt with zero blocking findings and all 132 unit tests + symlink and README link checks green.

## Cross-Phase Analysis

Using `/nk-chat` after the initial build to walk through 15 concrete design questions with the Director before archiving caught subtle prompt-engineering issues that static checks cannot see: compound step headings that couple section titles to implementation details, `:::class` legend entries invisible in rendered SVGs, "from disk" wording that would cause Operators to paste Jira/GitHub tickets into subagent prompts, and context-window drift across 12–20 milestone sessions.

## Insights

### Technical
- **Phase-splitting long-running orchestrator skills prevents context drift (`long-session-context-anchor`):** In a 12–20 milestone `/nk-operator` session, startup/planning instructions (Steps 0–3 and slot catalog tables) run only once on Turn 1. Splitting the recurring wave loop (Steps 4–7) and the 2-line Subagent Dispatch template into a ~60-line `references/wave-loop.md` — and re-reading it at the end of each DoD workflow — gives `/nk-operator` the same structural context re-anchoring that `/niko` gets from `level{1,2,3,4}-workflow.md` phase transitions.
- **Step headings should name the functional stage, not the compound implementation (`step-heading-granularity`):** Headings like `### Step 2: Archive` and `### Step 3: Open Pull Request` remain stable when internal sub-steps evolve, whereas compound headings (`### Step 2: Harvest Worker Reflections and Archive`) break cross-references whenever internals change.
- **Copy proven `/niko` structures verbatim (`copy-proven-patterns`, `skill-invocation-phrasing`, `diagram-type-and-legend`):** Reusing `niko/SKILL.md`'s exact `Step 0: Ensure Memory Bank`, `How to Navigate`, and `Step 1: Detect Active State` blocks, standardizing every subagent spawn on `` Run the `/<skill-name>` skill ``, and keying `Workflow Phases` legends to visible role emojis (`🐱`, `🐈`, `🔌`, `🧑‍💻`) keeps the entire ruleset uniform for both agents and human readers.

### Process
- **Folding L4 rework into `Step 3b` instead of adding `Step 2b`:** Whenever a new branch in a state machine performs the same structural transition as an existing node (`projectbrief.md` update + stale-file cleanup + commit → `Step 7`), handling the file-presence delta inside the existing step (`Step 3b`) preserves full capability without adding nodes or crossing subgraph edges in the central router chart.

### Million-Dollar Question

Treating `/nk-operator` from the start as a two-layer prompt matching `/niko`'s own split — an entrypoint/planner (`nk-operator/SKILL.md`, Steps 0–3) that transitions into a compact, reloadable phase loop (`references/wave-loop.md`, Steps 4–7) with on-demand `references/dod/<slug>-workflow.md` and `references/landing/<mode>.md` — is the exact shape we arrived at after this rework.
