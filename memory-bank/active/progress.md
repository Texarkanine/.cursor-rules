# Progress

Design and build a pluggable system for parallel operation of individual Niko workflows (issue #119), anchored on Brave's L4 coordinator + flat depth-1 context window architecture, strict anti-overprompting subagent invocation, and pluggable quality gates and Definitions of Done with at least two options at every juncture.

**Complexity:** Level 3

## 2026-12-18 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Ingested GitHub issue #119 and all six comments (Tachi, Niko, Operator, Ox Alpha, reflection, Brave).
    - Confirmed intent restatement with Director, explicitly capturing the anti-overprompting principle ("never compete with the skill's own instructions when launching a subagent"), post-QA quality gate slot, and pluggable Definition of Done.
    - Classified task as Level 3 and initialized ephemeral memory bank files.
* Decisions made
    - Classified as Level 3 rather than Level 4 because the deliverable is a cohesive ruleset/skill architecture within `rulesets/niko/` and `rules/` that requires deep `/niko-creative` design exploration and visualization before authoring.
* Insights
    - Level 3's Plan -> Creative loop is the exact mechanism needed to explore and visualize the plug-in junctures, L4/operator unification, and DoD options before locking the implementation plan.

## 2026-12-18 - CREATIVE - COMPLETE

* Work completed
    - Researched git history, archives, and Stockroom transcripts (`a16n` oxlint wave `267db437`, `SumMem` waves `12d98f81` and `a1ca43db`, earlier `/nk-operator` exploration `afff9337`, and `/slobac-audit` build runs).
    - Authored and finalized `memory-bank/active/creative/creative-pluggable-parallel-operator.md` and `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`.
* Decisions made
    - **Entrypoint & Hierarchy:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), with the three-tier hierarchy **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
    - **Natural Breakpoints (Path M1):** Leave `level{1,2,3,4}-workflow.md` untouched. Workers run to their natural terminal stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1), starting a fresh context window at each stop. Rework loops invoke `/niko rework ...` from `REFLECT COMPLETE` (or L1 `QA PASS`), which `/niko` Step 3a/3b natively supports.
    - **Two-Dimensional `Playbill` Architecture:** A **Playbill** pairs one of four curated **DoD Workflows** (`draft` [default], `bare-bones`, `review-loop`, `software-factory` under `rulesets/niko/skills/nk-operator/references/dod/`) with non-strict **Slot Overrides** (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, `Landing`).
    - **Landing & Conflict Discipline:** `Landing` is a plug-in slot at the end of the non-draft DoD workflows (defaulting to `none` / leave open, with pluggable `auto-merge`, `serial-merge`, and `wave-branch` options), and workers/operators bake in base-branch rebasing and TDD conflict resolution.
    - **Skill Bundling:** Symlink `rules/github-open-a-pull-request-gh` (untouched) and `rules/pr-feedback-judge` into `rulesets/niko/skills/`. Keep `rulesets/niko/README.md` concise and human-oriented.
* Insights
    - Modeling DoD as a curated workflow with named skill slots (and user customizations as a `Playbill` that selects a workflow slug and overrides a subset of slots) gives users battle-tested state machines plus arbitrary third-party skill pluggability without ugly `/nkdod` prefixes.

## 2026-12-18 - PLAN - COMPLETE

* Work completed
    - Completed Level 3 Implementation Plan in `memory-bank/active/tasks.md` with 5 ordered prose/policy implementation units, pinned Mermaid architecture diagrams, component & boundary analysis, challenges & mitigations, and pre-mortem.
* Decisions made
    - Structured `Landing` slot definitions in `rulesets/niko/skills/nk-operator/references/landing-modes.md` so `bare-bones`, `review-loop`, and `software-factory` share one canonical specification of `none`, `auto-merge`, `serial-merge`, and `wave-branch` without duplicating prose.
* Insights
    - Keeping `rules/github-open-a-pull-request-gh/SKILL.md` untouched and symlinking it alongside `rules/pr-feedback-judge/SKILL.md` into `rulesets/niko/skills/` provides out-of-the-box defaults for `OpenPR` and `PRReviewTriage` with zero breaking changes.

## 2026-12-18 - PREFLIGHT (RUNS 1–5) - COMPLETE

* Work completed
    - Iterated through five preflight runs, resolving all fixable findings and reaching `PASS WITH ADVISORY` on Run 5 (`50d6d0d7-c71d-4d08-9cd9-e4a9529b2735`).
* Decisions made
    - Presented the plan and preflight result to the Director for review before `/niko-build`.
* Insights
    - Several workarounds in Runs 1–5 (`gh pr ready` after `github-open-a-pull-request-gh`, forbidding L4 workers, and adding a `**Playbill:**` discriminator to `projectbrief.md`) were artifacts of treating `niko/SKILL.md` and the PR skill as untouchable rather than fixing the foundation.

## 2026-12-21 - PLAN (REVISION 6 — FOUNDATIONAL ALIGNMENT) - COMPLETE

* Work completed
    - Updated `creative-pluggable-parallel-operator.md`, `creative-naming-and-plugin-packaging.md`, `projectbrief.md`, and `tasks.md` per Director review:
      1. Renamed `bare-bones` to `basic` and made DoD workflow resolution open-ended (`.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`).
      2. Removed the artificial `**Playbill:**` discriminator and L4-worker ban; added Unit 1 to update `niko/SKILL.md` Step 2/2a (L4 rework disposition) and `niko-archive/SKILL.md` Step 2 (`milestones.md` = Level 4) so workers of any complexity (L1–L4) work seamlessly and waves emerge naturally from unblocked chunks of the L4 `Execution Order` DAG.
      3. Added Unit 2 to author `rules/gh-open-pr/SKILL.md` (and symlink `rulesets/niko/skills/gh-open-pr`) as a clean default `OpenPR` skill that natively supports both `draft` (default) and `non-draft` specs and rebases onto `origin/<base>` before pushing, leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
* Decisions made
    - Fix the foundational L4 rework/archive and PR-opening contracts directly rather than working around them in `/nk-operator`.
* Insights
    - Giving `niko/SKILL.md` Step 2a a Rework branch and `niko-archive/SKILL.md` Step 2 a `milestones.md` check fixes solo L4 rework/archive and unlocks L4 workers inside `/nk-operator` at the same time.
