# Architecture Decision: Pluggable Parallel Operator (`niko-parallel-operator`)

## Requirements & Constraints

### Ranked Quality Attributes
1. **Prompt Precision & Anti-Overprompting (Highest):** Subagent dispatch prompts must never compete with a skill's own instructions. They open with the skill invocation the way a person would (`Run /niko ...`, `Run /niko-build`, `Run /gh-open-pr`, `Run /code-review`, etc.) and pass only what the skill cannot discover from disk.
2. **Extensibility & Pluggability:** Every plug-in juncture ships with sensible default behavior and **at least two concrete options**, supporting both skills owned by this repository (`/gh-open-pr`, `/pr-feedback-judge`, `/github-open-a-pull-request-gh`) and external skills neither owned nor shipped here (e.g., Claude Code's `/code-review`, `/slobac-audit`). DoD workflow resolution is open-ended (`references/dod/<slug>-workflow.md`) rather than hardcoded to a fixed count.
3. **Standard L4 Bookkeeping & Re-Entrancy on Disk:** An `/nk-operator` run uses standard Level 4 bookkeeping (`projectbrief.md` + `milestones.md`), where each milestone is to operate a worker in an isolated git worktree against a task, and waves emerge naturally as the unblocked chunks of the `Execution Order` DAG in `milestones.md`.
4. **All Worker Complexity Levels Supported (L1–L4):** Because each worker runs in its own isolated git worktree with fresh context windows at natural breakpoints, a worker task may classify as L1, L2, L3, or L4. Strengthening `niko/SKILL.md` Step 2/2a (routing all-`[x]` L4 tasks to `Rework` or `Archive`) and `niko-archive/SKILL.md` Step 2 (recognizing `milestones.md` as Level 4) lets L4 workers complete, rework, harvest, and archive identically to L1–L3 workers.
5. **Maintainability:** Fix foundational friction in `niko/SKILL.md`, `niko-archive/SKILL.md`, and a clean new `/gh-open-pr` skill rather than layering workarounds on top.

### Technical Constraints
- Canonical source edits are restricted to `rules/` and `rulesets/`; `.cursor/` and `.claude/` are generated copies.
- `rules/github-open-a-pull-request-gh/SKILL.md` remains untouched for backward compatibility; the new `rules/gh-open-pr/SKILL.md` serves as the default `OpenPR` skill supporting both `draft` (default) and `non-draft` PR specs and baking in base-branch rebase/conflict hygiene.
- Canonical Niko prompts remain setup-agnostic regarding machine-local session memory (`~/.optmem/memo`, `.summem/summem`).
- All ruleset symlinks and README internal links must pass `make test`.

---

## Decision Summary

1. **D1 (Entrypoint, Hierarchy & L4 Bookkeeping):**
   - Entrypoint is `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`).
   - Role hierarchy is **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
   - Bookkeeping is standard L4 (`projectbrief.md` + `milestones.md`): each milestone is operated in an isolated worker worktree, and parallel waves emerge naturally from finding the currently unblocked `- [ ]` nodes in `milestones.md`'s `Execution Order` DAG.
2. **D2 (Natural Breakpoints & L1–L4 Worker Support):**
   - Trust natural Niko breakpoints: whenever a worker stops, start a fresh context window in that worktree for the next step.
   - Update `rulesets/niko/skills/niko/SKILL.md` Step 2/2a so an L4 task whose milestones are all `- [x]` supports both **Archive** and **Rework** (appending a `- [ ] Rework: ...` milestone to `milestones.md` and `## Rework` to `projectbrief.md` and routing to Step 7), and update `rulesets/niko/skills/niko-archive/SKILL.md` Step 2 so the presence of `milestones.md` routes directly to Level 4 archive. This allows worker tasks of any complexity (L1, L2, L3, or L4) to complete, rework, harvest reflections, and archive cleanly.
3. **D3 & D4 (Open-Ended Playbill Architecture & Curated DoD Workflows):**
   - A **Playbill** pairs a DoD workflow `<slug>` (resolved via `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`) with non-strict **Slot Overrides**.
   - Initial curated DoD workflows shipped today: **`draft`** (default), **`basic`**, **`review-loop`**, and **`software-factory`**.
   - Ship `rules/gh-open-pr/SKILL.md` (symlinked into `rulesets/niko/skills/gh-open-pr`) as the clean default `OpenPR` skill that natively accepts `draft` (default) or `non-draft` specs and rebases onto `origin/<base>` before pushing.
