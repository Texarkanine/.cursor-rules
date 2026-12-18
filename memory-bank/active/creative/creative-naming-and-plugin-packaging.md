# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Lock down:
  1. The three-tier role hierarchy (`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)).
  2. The term for the pairing of a curated DoD workflow with slot overrides (**`Playbill`**).
  3. The four canonical DoD workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`), their explicit prerequisites, their slot mappings (including `Landing`), and the worker/operator branch-hygiene & merge-conflict reconciliation rules.
  4. Symlinking `rules/github-open-a-pull-request-gh` (untouched) and `rules/pr-feedback-judge` into `rulesets/niko/skills/`, and keeping `rulesets/niko/README.md` concise and human-oriented.
- **Why it matters**:
  - Establishes a complete, self-contained operational contract for `/nk-operator` out of the gate without requiring ad-hoc tweaks or polluting `<available_skills>` with fake skill wrappers.

---

## Options Evaluated

- **Option A — `Playbill` (Selected):** Pairs a canonical **DoD Workflow** (`draft`, `bare-bones`, `review-loop`, `software-factory`) with **Slot Overrides** (`Role/Slot → Skill/Value`), resolved deterministically via `/nk-operator`'s internal routing table.
- **Option B — Monolithic Top-Level DoD Skills (`/nkdod-*`):** Rejected; creates ugly prefixes, conflates workflow state machines with atomic skills, and bloats `<available_skills>`.

## Analysis

Key insights:
- **`Director` → `Operator` → `Worker`** preserves every existing Niko worker prompt unchanged (workers answer to their `Operator`, who is now `/nk-operator`), while `Director` avoids the LLM pretraining collision where `"Manager"` refers to the orchestrator agent itself.
- **`Playbill`** is an exact structural metaphor: the **Workflow** is the play (`references/dod/*-workflow.md`), the **Slots** are the roles (`LocalReview`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, `Landing`), the **Skills** are the actors, and a user's custom DoD skill (e.g. `/txrk9-shop-dod`) is a **Playbill** naming the workflow and any role/slot overrides.
- **Baking in branch hygiene & conflict resolution:** Both before opening/updating a PR and whenever a sibling PR merges into the base branch, workers are responsible for keeping their worktree branch rebased onto `origin/<base>` and resolving shared-file conflicts (`techContext.md`, `systemPatterns.md`, lockfiles, etc.) under TDD.
- **Concise README:** Agents read `nk-operator/SKILL.md` and its `references/`; humans read `rulesets/niko/README.md` to understand *why* to use `/nk-operator` and how a Playbill works.

## Decision

### Choice Pre-Mortem

- **Premise risk 1 — Parallel PRs go `DIRTY` or `BEHIND` after a sibling merges:** *Checked.* Baked into both the worker PR-preparation instructions (fetch and rebase onto `origin/<base>` before opening/pushing) and the Operator's wave landing/reconciliation protocol (when a sibling PR becomes `DIRTY` or `BEHIND` after another PR merges, dispatch a worker window in that worktree to rebase, resolve conflicts under TDD, verify tests, and `--force-with-lease`).
- **Premise risk 2 — Users pick an advanced workflow (`review-loop`, `software-factory`, or `Landing: auto-merge`) on a repo lacking its prerequisites:** *Checked.* Every DoD workflow declares its explicit **Prerequisites** at the top of the workflow file.

**Selected**: **Option A — Two-Dimensional `Playbill` Architecture (`Curated DoD Workflows` × `Slot Overrides`) with `Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`) Hierarchy**
**Rationale**: Separates the curated state machines (`draft`, `bare-bones`, `review-loop`, `software-factory` under `rulesets/niko/skills/nk-operator/references/dod/`) from the pluggable skills in their slots (`LocalReview`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, `Landing`), shipping sensible defaults and ≥2 options at every juncture while keeping `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
**Tradeoff**: Adds 4 curated DoD workflow reference files under `rulesets/niko/skills/nk-operator/references/dod/` (loaded on demand only when that workflow is selected).

## Implementation Notes
- Create `rulesets/niko/skills/nk-operator/SKILL.md`.
- Create `rulesets/niko/skills/nk-operator/references/dod/{draft,bare-bones,review-loop,software-factory}-workflow.md`.
- Create `rulesets/niko/skills/nk-operator/references/landing-modes.md` (or inline the `Landing` slot options: `none` [default], `auto-merge`, `serial-merge`, and `wave-branch` with conflict-reconciliation rules).
- Symlink `../../../rules/github-open-a-pull-request-gh` and `../../../rules/pr-feedback-judge` into `rulesets/niko/skills/`.
- Add a concise, human-focused `/nk-operator` & Playbill section to `rulesets/niko/README.md` (linking canonical `rules/` paths per `check-ruleset-readme-links.sh`).
