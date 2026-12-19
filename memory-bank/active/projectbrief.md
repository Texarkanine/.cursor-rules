# Project Brief

## User Story

As a Director operating Niko across repositories and issue queues, I want a pluggable, durable `/nk-operator` skill and Definition of Done (DoD) workflow system for running multiple Niko tasks in parallel or sequence across isolated git worktrees so that I can orchestrate waves of tasks without context rot, over-prompting, or hardcoded repository-specific quality and PR flows.

## Use-Case(s)

### Use-Case 1: Multi-Task Issue Wave Driven by a Playbill

A Director invokes `/nk-operator` with a wave of issues/tickets and an optional **Playbill** (pairing a curated DoD workflow — `draft`, `bare-bones`, `review-loop`, or `software-factory` — with non-strict slot overrides). The Operator manages the wave from durable on-disk state (`memory-bank/active/milestones.md`, `projectbrief.md`, and `progress.md`), provisions isolated worker git worktrees per L1–L3 milestone, dispatches fresh context windows across natural Niko breakpoints using minimal skill-first prompts, and executes the Playbill's DoD workflow for each completed worker.

### Use-Case 2: Slottable Quality Gates and PR Lifecycle Skills (Owned and External)

Within the curated DoD workflows, slots accept both bundled skills (`/github-open-a-pull-request-gh`, `/pr-feedback-judge`) and external/unowned skills (such as Claude Code's `/code-review` or `/slobac-audit`), feeding actionable findings into `/niko` rework so all Niko quality gates, reflections, and single-archive guarantees stay intact.

### Use-Case 3: Mid-Wave Context Exhaustion and Re-Entry

When an Operator window or any Worker window exhausts its context budget or terminates mid-wave, opening a fresh session and invoking `/nk-operator` resumes from on-disk state (`memory-bank/active/` in the coordinator checkout and each worker worktree, including recorded rework/CI round counters in `progress.md`) without losing wave progress or Playbill settings.

## Requirements

1. **Synthesize [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field learnings:** Combine the durable L4 `milestones.md` state tracking, fresh context windows at natural breakpoints, and skill-first prompting from Brave with the operational lessons from Tachi, Niko, Operator, and Ox Alpha (worktree isolation, branch preservation, setup-agnostic memory, base-branch rebase and conflict reconciliation, and close-without-PR dispositions for invalid issues).
2. **Three-tier hierarchy (`Director` → `Operator` → `Worker`) & anti-overprompting contract:**
   - The caller of `/nk-operator` is the **Director**; the `/nk-operator` session is the **Operator** (`🧑‍💻`); the subagent in a worktree is the **Worker**.
   - Never compete with a skill's own instructions when launching a subagent. Open subagent prompts with the skill invocation the way a person would, passing only worktree path, branch/rebase duty, target scope (or rework disposition + findings), and stop boundary if needed.
3. **Two-dimensional `Playbill` architecture (`Curated DoD Workflows` × `Slot Overrides`) with ≥2 options per juncture:**
   - Ship four curated DoD workflows under `rulesets/niko/skills/nk-operator/references/dod/`: `draft` (default), `bare-bones`, `review-loop`, and `software-factory`.
   - Define at least two concrete shipped or supported options at every slot (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `RequiredChecks`, `PRReviewTriage`, and `Landing`).
   - Bundle `github-open-a-pull-request-gh` (untouched; followed by `gh pr ready` when a workflow requires a non-draft PR) and `pr-feedback-judge` into `rulesets/niko/skills/` via symlinks.
4. **Thorough design and visual exploration before authoring:** Explore, visualize, and lock down all open design questions via Creative phase artifacts before authoring production prompts.
5. **Niko prompt craftsmanship:** Author all rules, skills, and references in accordance with `/prompt-authoring`, `/illustrate-complexity`, `/style-asd-ste100`, `/style-orwell-6`, and `/style-iso-24495`, keeping `rulesets/niko/README.md` concise and human-oriented.

## Constraints

1. Edit only canonical sources under `rules/` and `rulesets/` — never edit generated copies under `.cursor/` or `.claude/`, and do not modify `rules/github-open-a-pull-request-gh/SKILL.md` or `level{1,2,3,4}-workflow.md`.
2. Maintain `ai-rizz` and `a16n` compatibility and pass all repository checks (`make test`, symlink targets, README internal links, REUSE licensing).
3. Respect the depth-2 subagent ceiling across harnesses (`Operator [depth 0] → Worker window [depth 1] → Preflight/QA [depth 2]`). Wave milestones must be L1–L3 scoped (per `milestones.mdc`); if a worker classifies a milestone as Level 4, the Operator escalates to the Director to split it into L1–L3 milestones rather than running a single-task DoD workflow on an L4 worker.

## Acceptance Criteria

1. All architectural and Playbill design questions are explored, visualized, and locked with Director approval in `memory-bank/active/creative/`.
2. `rulesets/niko/` ships `/nk-operator`, the four curated DoD workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`), `landing-modes.md`, the `milestones.mdc` lifecycle entry, and the bundled skill symlinks with ≥2 concrete shipped or supported options documented at every plug-in slot.
3. All prompts and diagrams adhere to `/prompt-authoring`, `/illustrate-complexity`, and the target writing styles (`/style-asd-ste100`, `/style-orwell-6`, `/style-iso-24495`).
4. Repository verification (`make test`) passes cleanly.
