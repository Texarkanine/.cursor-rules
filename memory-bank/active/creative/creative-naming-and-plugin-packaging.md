# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Lock down:
  1. The three-tier role hierarchy (`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)).
  2. **`Playbill`** as the pairing of an open-ended DoD workflow `<slug>` (`.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`) with non-strict **Slot Overrides**.
  3. Scoping the initial shipped DoD workflows to **`draft`** (default) and **`basic`**, their slots (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `Landing`), and the new **`/gh-open-pr`** skill (`rules/gh-open-pr/SKILL.md`) that natively supports both `draft` and `non-draft` PR specs and bakes in base-branch rebase/conflict hygiene.

---

## Decision

**Selected**:
1. **Role Hierarchy:** **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
2. **Playbill Resolution (Open-Ended, Shipping `draft` and `basic` First):**
   - A Playbill names a `Workflow: <slug>` (resolving to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`, defaulting to `draft`, or loading a custom path if provided) and optional `Slot Overrides`.
   - The workflow mechanism is open-ended — new `<slug>-workflow.md` files (such as a future `review-loop` workflow with remote bot polling) can be added without changing `/nk-operator`'s core state machine.
   - To prove the `/nk-operator` state machine and Playbill architecture without overreaching, we ship **`draft`** and **`basic`** in this initial release.
3. **New Default `OpenPR` Skill (`/gh-open-pr`):** Author `rules/gh-open-pr/SKILL.md` (with `rules/gh-open-pr/references/pull_request_template.md`, and symlink `rulesets/niko/skills/gh-open-pr`) as a lean, clean skill that:
   - Fetches `origin/<base>`, rebases the current branch onto `origin/<base>`, resolves any conflicts under TDD, and verifies the test suite before pushing.
   - Resolves the PR template (repo `.github/pull_request_template.md` → owner's `.github` community-health default → bundled `references/pull_request_template.md`).
   - Opens a **draft** PR by default (`gh pr create --draft`), or opens/promotes a **non-draft (ready)** PR when the caller or workflow specifies `non-draft` / `ready`.
   - Leaves `rules/github-open-a-pull-request-gh/SKILL.md` completely untouched for backward compatibility.
4. **Foundational L4 Rework & Archive Support (`niko/SKILL.md` & `niko-archive/SKILL.md`):**
   - Update `rulesets/niko/skills/niko/SKILL.md` Step 2/2a so an L4 task with all `- [x]` milestones routes to Disposition (**Archive** or **Rework**, where Rework appends `- [ ] Rework: <summary>` to `milestones.md` and `## Rework` to `projectbrief.md` and routes to Step 7).
   - Update `rulesets/niko/skills/niko-archive/SKILL.md` Step 2 so the presence of `memory-bank/active/milestones.md` identifies the task as Level 4 even after `Step 2a` cleared sub-run `progress.md`.
