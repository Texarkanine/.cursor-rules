# Project Brief

## User Story

As a Director operating Niko across repositories and issue queues, I want a pluggable, durable `/nk-operator` skill and Playbill Definition of Done (DoD) workflow system for running multiple Niko tasks in parallel or sequence across isolated git worktrees so that I can orchestrate waves of tasks without context rot, over-prompting, or hardcoded repository-specific quality and PR flows.

## Use-Case(s)

### Use-Case 1: Multi-Task DAG Wave Driven by a Playbill

A Director invokes `/nk-operator` with a set of tasks/tickets and an optional **Playbill** (pairing a curated DoD workflow `<slug>` with non-strict slot overrides). Using standard Level 4 `milestones.md` bookkeeping, the Operator identifies unblocked chunks of the `Execution Order` DAG as waves, provisions an isolated worker git worktree per milestone, dispatches fresh context windows across natural Niko breakpoints (supporting L1, L2, L3, and L4 workers) using minimal skill-first prompts, and executes the Playbill's DoD workflow for each completed worker.

### Use-Case 2: Slottable Quality Gates and PR Lifecycle Skills (Owned and External)

Within the curated DoD workflows (`draft`, `basic`, `review-loop`, `software-factory`, and any future `<slug>-workflow.md`), slots accept both bundled skills (`/gh-open-pr`, `/pr-feedback-judge`) and external/unowned skills (such as Claude Code's `/code-review` or `/slobac-audit`), feeding actionable findings into `/niko` rework so all Niko quality gates, reflections, and single-archive guarantees stay intact.

### Use-Case 3: Mid-Wave Context Exhaustion and Re-Entry

When an Operator window or any Worker window exhausts its context budget or terminates mid-wave, opening a fresh session and invoking `/nk-operator` resumes from standard on-disk state (`memory-bank/active/` in the coordinator checkout and each worker worktree) without losing progress or Playbill settings.

## Requirements

1. **Synthesize [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field learnings:** Combine standard L4 `milestones.md` DAG state tracking, fresh context windows at natural breakpoints, and skill-first prompting from Brave with the operational lessons from Tachi, Niko, Operator, and Ox Alpha (worktree isolation, branch preservation, setup-agnostic memory, base-branch rebase and conflict reconciliation, and close-without-PR dispositions for invalid issues).
2. **Three-tier hierarchy (`Director` → `Operator` → `Worker`) & anti-overprompting contract:**
   - The caller of `/nk-operator` is the **Director**; the `/nk-operator` session is the **Operator** (`🧑‍💻`); the subagent in a worktree is the **Worker**.
   - Never compete with a skill's own instructions when launching a subagent. Open subagent prompts with the skill invocation the way a person would, passing only worktree path, target scope (or rework disposition + findings, or PR spec such as `draft` / `non-draft`), and stop boundary if needed.
3. **Foundational L4 completion, rework, and archive support (L1–L4 workers):**
   - Update `rulesets/niko/skills/niko/SKILL.md` Step 2/2a so an L4 task whose milestones are all `- [x]` supports both **Archive** and **Rework** (appending a rework milestone to `milestones.md` and `## Rework` to `projectbrief.md`), and update `rulesets/niko/skills/niko-archive/SKILL.md` Step 2 so `milestones.md` presence identifies Level 4. Workers in isolated worktrees may therefore run at any complexity level (L1–L4).
4. **Open-ended `Playbill` architecture (`DoD Workflows` × `Slot Overrides`) with ≥2 options per juncture:**
   - Resolve `Workflow: <slug>` openly to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (without hardcoding a fixed workflow count in workflow prompts), shipping `draft` (default), `basic`, `review-loop`, and `software-factory` today.
   - Author `rules/gh-open-pr/SKILL.md` (and symlink `rulesets/niko/skills/gh-open-pr`) as the clean default `OpenPR` skill that natively supports both `draft` (default) and `non-draft` PR specs and bakes in base-branch fetch/rebase and conflict resolution before pushing, while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
   - Bundle `pr-feedback-judge` into `rulesets/niko/skills/` via symlink, and define at least two concrete shipped or supported options at every slot (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, and `Landing`).
5. **Niko prompt craftsmanship:** Author all rules, skills, and references in accordance with `/prompt-authoring`, `/illustrate-complexity`, `/style-asd-ste100`, `/style-orwell-6`, and `/style-iso-24495`, keeping `rulesets/niko/README.md` concise and human-oriented.

## Constraints

1. Edit only canonical sources under `rules/` and `rulesets/` — never edit generated copies under `.cursor/` or `.claude/`, and do not modify `rules/github-open-a-pull-request-gh/SKILL.md`.
2. Maintain `ai-rizz` and `a16n` compatibility and pass all repository checks (`make test`, symlink targets, README internal links, REUSE licensing).

## Acceptance Criteria

1. All architectural and Playbill design questions are explored, visualized, and locked with Director approval in `memory-bank/active/creative/`.
2. `rulesets/niko/skills/niko/SKILL.md` and `rulesets/niko/skills/niko-archive/SKILL.md` support L4 rework and `milestones.md`-based L4 archive routing so workers of any level (L1–L4) work seamlessly.
3. `rules/gh-open-pr/SKILL.md` ships (and is symlinked into `rulesets/niko/skills/gh-open-pr`) supporting `draft` (default) and `non-draft` specs plus base-branch rebase hygiene, while `rules/github-open-a-pull-request-gh/SKILL.md` remains untouched.
4. `rulesets/niko/` ships `/nk-operator`, the curated DoD workflows (`draft`, `basic`, `review-loop`, `software-factory`), `landing-modes.md`, the `milestones.mdc` lifecycle entry, and the `pr-feedback-judge` symlink with ≥2 concrete shipped or supported options documented at every plug-in slot.
5. All prompts and diagrams adhere to `/prompt-authoring`, `/illustrate-complexity`, and the target writing styles (`/style-asd-ste100`, `/style-orwell-6`, `/style-iso-24495`), and `make test` passes cleanly.
