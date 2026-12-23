---
task_id: niko-parallel-operator
date: 2026-12-23
complexity_level: 3
---

# Reflection: Pluggable Parallel Niko Operator

## Summary

Designed and built `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), its open-ended Playbill Definition of Done architecture (`draft-workflow.md`, `basic-workflow.md`, `landing-modes.md`), the bundled `/gh-open-pr` skill (`rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/gh-open-pr` symlink), and foundational Level 4 rework and archive routing in `niko/SKILL.md` and `niko-archive/SKILL.md`. All five implementation units passed `make test` and semantic QA on the first build pass.

## Requirements vs Outcome

Every requirement in `projectbrief.md` was delivered:

- **Field learnings from #119 synthesized:** Standard L4 `milestones.md` DAG wave tracking, fresh Worker context windows across natural Niko breakpoints, skill-first subagent dispatch (`"Never compete with a skill's own instructions when launching a subagent"`), worktree isolation, permanent branches, setup-agnostic memory, base-branch rebase reconciliation, and `CLOSE_CANDIDATE` / `DEFERRED` pre-build dispositions are all encoded in `/nk-operator` and its references.
- **Foundational L1–L4 worker support:** `rulesets/niko/skills/niko/SKILL.md` now routes an all-`[x]` L4 task to `Step 3a` (`Determine Disposition`) and `Step 2b` (`Initiate L4 Rework`), and `rulesets/niko/skills/niko-archive/SKILL.md` identifies `milestones.md` presence as Level 4 before inspecting `progress.md`.
- **Open-ended Playbill and ≥2 options per slot:** Playbills pair `Workflow: <slug>` (`.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`) with non-strict `Slot Overrides`. During planning (Revision 7), we refined the initial curated workflow set with the Director to ship `draft` (default) and `basic` first — recognizing that `basic` with a `LocalReview` override already covers local adversarial QA ("software-factory") — while deferring `review-loop` (remote bot polling) to a follow-up workflow on top of the open-ended Playbill system.

## Plan Accuracy

The Revision 7 implementation plan in `tasks.md` was exact: all five units, file paths, symlink targets (`../../../rules/gh-open-pr`), and README canonical link targets (`../../rules/gh-open-pr/SKILL.md`) executed in order without needing any mid-build reordering or scope adjustment. The challenges identified in `tasks.md` (`check-ruleset-readme-links.sh` rejecting links to symlink stubs, `level4-preflight.md` milestone format constraints, and L4 worker completion/rework/archive routing) were the exact constraints that mattered during authoring.

## Creative Phase Review

Both creative decisions held up cleanly during implementation:

- **`creative-pluggable-parallel-operator.md` (D1–D4):** Using standard Level 4 `milestones.md` bookkeeping in the coordinator checkout — where waves emerge naturally from unblocked `- [ ]` nodes in the `Execution Order` DAG — avoided inventing a parallel coordinator state file. Solving L4 rework (`Step 2b`) and L4 archive routing (`milestones.md` presence) at the foundation in `niko/SKILL.md` and `niko-archive/SKILL.md` meant neither `/nk-operator` nor the DoD workflows needed special-case L4 workarounds.
- **`creative-naming-and-plugin-packaging.md` (`Director` → `Operator` → `Worker`, `Playbill`, `/gh-open-pr`):** Separating the `Playbill` (`Workflow` + `Slot Overrides`) from the curated DoD state machines kept each workflow file self-contained, and authoring `/gh-open-pr` to natively accept `draft` (default) and `non-draft` specs let DoD workflows invoke `OpenPR` with a two-word spec instead of competing with the PR skill's instructions.

## Build & QA Observations

Build proceeded cleanly through Units 1–5 with atomic progress commits after each unit. Running `make test` verified both `check-ruleset-symlinks.sh` and `check-ruleset-readme-links.sh` alongside the 132 `choose-verification-model` unit tests. Semantic QA (`muse-spark-1.3-high`) passed on the first run with zero blocking issues and two non-blocking advisories:

1. The Local Review Loop is intentionally duplicated across `draft-workflow.md` and `basic-workflow.md` so only the selected workflow file enters the Operator's context window at runtime.
2. In `niko/SKILL.md` Step 2, condition 1 (`Complete`) must remain ordered before condition 2 (`All done`) so a completed final sub-run whose ephemeral files have not yet been cleaned by Step 2a routes to Step 2a first.

## Cross-Phase Analysis

Iterating on the plan through Preflight before touching any canonical files paid off directly in Build:

1. **Foundation-first ordering:** Early preflight passes exposed that restricting workers to L1–L3 or working around draft-only PR skills in the caller prompt violated our own architectural principles. Moving L4 rework/archive support into Unit 1 and `/gh-open-pr` into Unit 2 simplified Units 3 and 4 dramatically.
2. **YAGNI check before Build:** Pausing after Run 6 to ask whether shipping four DoD workflows at once was overreach cut the DoD workflow surface in half (`draft` and `basic`) while preserving 100% of the Playbill slot architecture.

## Insights

### Technical
- When an orchestrator skill needs a downstream skill to behave differently across contexts (such as opening a `draft` vs. `non-draft` PR, or reworking a completed L4 task), adding first-class support to the downstream skill is far cleaner and more durable than instructing the orchestrator to override the skill's behavior in its subagent prompt.
- Workflow and reference files are programs in English (`/style-asd-ste100` + `/prompt-authoring`), not technical documentation: opening summary paragraphs, `Mode Catalog` overview tables above mode procedures, and inline descriptions of what downstream skills do inside slot tables all duplicate the actual steps and inevitably drift. Stripping every file down to its prescription, execution handoffs, and compact option tables eliminated that drift surface.
- A uniform machine-checkable worker completion artifact (noted in the Run 7 Preflight advisory) could in a future iteration collapse the three level-dependent completion checks (`REFLECT COMPLETE` for L2/L3, `Level 1` + `.qa-validation-status` `PASS` for L1, all-`[x]` `milestones.md` for L4) into a single check across `/niko`, `/nk-operator`, and DoD workflows.

### Process
- Challenging scope growth at the end of planning — even after a passing Preflight — prevented shipping two redundant/premature DoD workflows (`software-factory` and `review-loop`) before the core `/nk-operator` + Playbill loop was battle-tested.
