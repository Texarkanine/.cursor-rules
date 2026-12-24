# Project Brief

## User Story

As a Director operating Niko across repositories and issue queues, I want a pluggable, durable `/nk-operator` skill and Playbill Definition of Done (DoD) workflow system for running multiple Niko tasks in parallel or sequence across isolated git worktrees so that I can orchestrate waves of tasks without context rot, over-prompting, or hardcoded repository-specific quality and PR flows.

## Use-Case(s)

### Use-Case 1: Multi-Task DAG Wave Driven by a Playbill

A Director invokes `/nk-operator` with a set of tasks/tickets and an optional **Playbill** (pairing a curated DoD workflow `<slug>` with non-strict slot overrides). Using standard Level 4 `milestones.md` bookkeeping, the Operator identifies unblocked chunks of the `Execution Order` DAG as waves, provisions an isolated worker git worktree per milestone, dispatches fresh context windows across natural Niko breakpoints (supporting L1, L2, L3, and L4 workers) using minimal skill-first prompts, and executes the Playbill's DoD workflow for each completed worker.

### Use-Case 2: Slottable Quality Gates and PR Lifecycle Skills (Owned and External)

Within the curated DoD workflows (`draft`, `basic`, and any future `<slug>-workflow.md`), slots accept both bundled skills (`/gh-open-pr`) and external/unowned skills (such as Claude Code's `/code-review` or `/slobac-audit`), feeding actionable findings into `/niko` rework so all Niko quality gates, reflections, and single-archive guarantees stay intact.

### Use-Case 3: Mid-Wave Context Exhaustion and Re-Entry

When an Operator window or any Worker window exhausts its context budget or terminates mid-wave, opening a fresh session and invoking `/nk-operator` resumes from standard on-disk state (`memory-bank/active/` in the coordinator checkout and each worker worktree) without losing progress or Playbill settings.

## Requirements

1. **Synthesize [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field learnings:** Combine standard L4 `milestones.md` DAG state tracking, fresh context windows at natural breakpoints, and skill-first prompting from Brave with the operational lessons from Tachi, Niko, Operator, and Ox Alpha (worktree isolation, branch preservation, setup-agnostic memory, base-branch rebase and conflict reconciliation, and close-without-PR dispositions for invalid issues).
2. **Three-tier hierarchy (`Director` → `Operator` → `Worker`) & anti-overprompting contract:**
   - The caller of `/nk-operator` is the **Director**; the `/nk-operator` session is the **Operator** (`🧑‍💻`); the subagent in a worktree is the **Worker**.
   - Never compete with a skill's own instructions when launching a subagent. Open subagent prompts with the skill invocation the way a person would, passing only worktree path, target scope (or rework disposition + findings, or slot spec such as `draft` / `non-draft`), and stop boundary if needed.
3. **Foundational L4 completion, rework, and archive support (L1–L4 workers):**
   - Update `rulesets/niko/skills/niko/SKILL.md` Step 2/2a so an L4 task whose milestones are all `- [x]` supports both **Archive** and **Rework** (appending a rework milestone to `milestones.md` and `## Rework` to `projectbrief.md`), and update `rulesets/niko/skills/niko-archive/SKILL.md` Step 2 so `milestones.md` presence identifies Level 4. Workers in isolated worktrees may therefore run at any complexity level (L1–L4).
4. **Open-ended `Playbill` architecture (`DoD Workflows` × `Slot Overrides`) with ≥2 options per juncture:**
   - Resolve `Workflow: <slug>` openly to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (without hardcoding a fixed workflow count in workflow prompts), shipping **`draft`** (default) and **`basic`** in this initial release.
   - Author `rules/gh-open-pr/SKILL.md` (and symlink `rulesets/niko/skills/gh-open-pr`) as the clean default `OpenPR` skill that natively supports both `draft` (default) and `non-draft` PR specs and bakes in base-branch fetch/rebase and conflict resolution before pushing, while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
   - Define at least two concrete shipped or supported options at every slot (`LocalReview`, `LocalReviewJudge`, `OpenPR`, and `Landing`).
5. **Niko prompt craftsmanship:** Author all rules, skills, and references in accordance with `/prompt-authoring`, `/illustrate-complexity`, `/style-asd-ste100`, `/style-orwell-6`, and `/style-iso-24495`, keeping `rulesets/niko/README.md` concise and human-oriented.

## Constraints

1. Edit only canonical sources under `rules/` and `rulesets/` — never edit generated copies under `.cursor/` or `.claude/`, and do not modify `rules/github-open-a-pull-request-gh/SKILL.md`.
2. Maintain `ai-rizz` and `a16n` compatibility and pass all repository checks (`make test`, symlink targets, README internal links, REUSE licensing).

## Acceptance Criteria

1. All architectural and Playbill design questions are explored, visualized, and locked with Director approval in `memory-bank/active/creative/`.
2. `rulesets/niko/skills/niko/SKILL.md` and `rulesets/niko/skills/niko-archive/SKILL.md` support L4 rework and `milestones.md`-based L4 archive routing so workers of any level (L1–L4) work seamlessly.
3. `rules/gh-open-pr/SKILL.md` ships (and is symlinked into `rulesets/niko/skills/gh-open-pr`) supporting `draft` (default) and `non-draft` specs plus base-branch rebase hygiene, while `rules/github-open-a-pull-request-gh/SKILL.md` remains untouched.
4. `rulesets/niko/` ships `/nk-operator`, the curated `draft` and `basic` DoD workflows, `landing-modes.md`, and the `milestones.mdc` lifecycle entry, with ≥2 concrete shipped or supported options documented at every plug-in slot.
5. All prompts and diagrams adhere to `/prompt-authoring`, `/illustrate-complexity`, and the target writing styles (`/style-asd-ste100`, `/style-orwell-6`, `/style-iso-24495`), and `make test` passes cleanly.

## Rework

Refine `/nk-operator`, its DoD and Landing references, and `niko/SKILL.md` per the 15-point design review:

1. **Core Niko Touch Surface (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`):**
   - Revert all edits to `rulesets/niko/niko/memory-bank/active/milestones.mdc` so it is untouched against `main` (preserving its existing `## Lifecycle` table and keeping vanilla L4's `L1/L2/L3 scoped — not itself L4` rule intact as the single-checkout recursive base-case).
   - Keep the 2-line `If memory-bank/active/milestones.md exists, the task's complexity level is Level 4` check in `rulesets/niko/skills/niko-archive/SKILL.md`.
   - In `/nk-operator`, state explicitly that while vanilla `/niko` L4 forbids nesting L4 sub-milestones in the same checkout, `/nk-operator` runs each milestone in an isolated worker git worktree with its own `memory-bank/active/` and therefore allows a worker task to classify and run as L1, L2, L3, or L4 inside its worktree.
   - Simplify L4 rework in `rulesets/niko/skills/niko/SKILL.md`: remove `Step 2b` (`S2b`) and the split `Rework (L4)` / `Rework (Standalone)` edges from the flowchart, folding the `if milestones.md exists` rework procedure into `Step 3b: Clear Stale State` so `niko/SKILL.md`'s flowchart adds zero new nodes and keeps a single `S3a -.->|"Rework"| S3b --> Classify` edge (with `S2 -->|"All done"| S3a` and `S2a -->|"All done"| S3a`).
2. **On-Demand Landing References (`delete-branch-phrasing`, `on-demand-landing-modes`, `landing-modes-references-vs-skills`):**
   - Delete `rulesets/niko/skills/nk-operator/references/landing-modes.md`.
   - Handle `Landing: none` and `Landing: /<skill-name>` inline in `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md` (`### Step 4: Landing`), and load `.cursor/skills/shared/nk-operator/references/landing/<mode>.md` on demand for built-in wave landing modes (`auto-merge`, `serial-merge`, `wave-branch`).
   - Create `rulesets/niko/skills/nk-operator/references/landing/{auto-merge,serial-merge,wave-branch}.md`, stating `never pass --delete-branch` (without `without =false`) and omitting `--delete-branch=false` from all `gh pr merge` commands.
3. **Subagent Dispatch Contract & Frontmatter (`entry-skill-description`, `skill-invocation-phrasing`, `beyond-disk-discovery`, `omit-local-memory-mention`, `playbill-format-placement`):**
   - Set `nk-operator/SKILL.md` frontmatter `description` to `Niko Memory Bank System - Parallel Multi-Task & Playbill Operator`.
   - Standardize every subagent invocation across `nk-operator/SKILL.md`, `wave-loop.md`, `draft-workflow.md`, `basic-workflow.md`, and `references/landing/*.md` on `` Run the `/<skill-name>` skill ``.
   - Change `"Include only what the skill cannot read from disk"` to `"Include only what the worker cannot discover for itself"` (noting filesystem, git history, CLIs like `gh`/`acli`, and MCP tools).
   - Remove `, and do not include machine-local memory commands` from `nk-operator/SKILL.md`.
   - Move `### Reusable Playbill Skill Format` out of `nk-operator/SKILL.md` into `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md` (and reference it from `rulesets/niko/README.md`).
4. **Proven `/niko` Structure, Atomic Headings, Diagrams & Long-Session Anchoring (`step-heading-granularity`, `diagram-type-and-legend`, `copy-proven-patterns`, `long-session-context-anchor`):**
   - Copy `niko/SKILL.md`'s exact `## Step 0: Ensure Memory Bank`, `## How to Navigate`, and `## Step 1: Detect Active State` structure into `nk-operator/SKILL.md`.
   - Rename `## State Machine` to `## Workflow Phases`, use role emojis (`🐱`, `🐈`, `🔌`, `🧑‍💻`) in the flowchart node labels, and key the `> Legend:` to those emojis + solid/dashed edges instead of `:::class` names.
   - Use single-stage functional step headings (`Step 0: Ensure Memory Bank`, `Step 1: Detect Active State`, `Step 2: Clarify Wave and Playbill`, `Step 3: Plan Milestones`, `Step 4: Provision Worktrees`, `Step 5: Drive Worker Windows`, `Step 6: Execute DoD Workflow`, `Step 7: Capstone Archive`; `Step 1: Local Review`, `Step 2: Harvest Reflections` / `Step 2: Archive`, `Step 3: Open Pull Request`, `Step 4: Record Result` / `Step 4: Landing`).
   - Split the ongoing wave execution loop (Steps 4–7) and a compact copy of the Operator Hard Boundaries + 2-line Subagent Dispatch Contract into `rulesets/niko/skills/nk-operator/references/wave-loop.md`, loaded upon entering Step 4 (or on active-wave re-entry in Step 1), and have `draft-workflow.md` and `basic-workflow.md` Step 4 re-read `.cursor/skills/shared/nk-operator/references/wave-loop.md` and `memory-bank/active/milestones.md` when returning to `/nk-operator`.

## Rework (PR #144 Review)

Address the 16 accepted findings from [PR #144](https://github.com/Texarkanine/.cursor-rules/pull/144) across 9 outcome-oriented refinements:

1. **DoD Return Target & Remove Redundant `## Prerequisites` (Items 1, 15):**
   - In `draft-workflow.md` and `basic-workflow.md` Step 4, change `return to /nk-operator Step 6` to `continue at Step 6.2 in wave-loop.md`.
   - Remove the redundant `## Prerequisites` section from `draft-workflow.md` and `basic-workflow.md`, and in `wave-loop.md` Step 5.2 state `Worker /niko Complete` with the `milestones.md` check first (`If milestones.md exists in the worktree, every milestone is - [x] and no sub-run is active; otherwise activeContext.md records REFLECT COMPLETE or a Level 1 .qa-validation-status starts with PASS`).
2. **Use Resolved `OpenPR` Slot Skill (Items 3, 9):**
   - Replace hardcoded `/gh-open-pr` with `/<OpenPR-skill>` in the dispatch prompts of `draft-workflow.md` Step 3, `basic-workflow.md` Step 3, and `wave-loop.md` Step 7.3.
3. **Outcome-Oriented `serial-merge.md` and `auto-merge.md` (Items 4, 10, 11):**
   - In `serial-merge.md`, state the outcome cleanly without CLI micromanagement or post-archive `/niko rework`: before merging `<pr>`, ensure it is up-to-date with `<base>`, mergeable, and passing all checks (if behind or conflicting with `<base>`, spawn a Worker window in the worktree to update onto `origin/<base>`, resolve conflicts under TDD, pass tests, and push; if checks fail or merge is blocked, escalate to the Director). Drop Step 4's separate sibling-rebase step since Step 2 handles each PR when its turn arrives.
   - In `auto-merge.md` and `wave-loop.md` Step 7.1, state the intended outcome without text while-loops: enable auto-merge (`gh pr merge <pr> --auto --squash`) and ensure all auto-merge PRs in the wave finish landing (reconciling any open wave PR that becomes behind or conflicting after a sibling merges) before Step 7 removes their worktrees, escalating to the Director if a PR is blocked by failing checks.
4. **Wave Loop Continuation on `CLOSE_CANDIDATE` vs `DEFERRED` (Items 5, 14):**
   - In `wave-loop.md` Step 5.2: for `CLOSE_CANDIDATE` (already resolved on `<base>` or invalid with no dependent milestones), log in `progress.md`, write `reflection-<milestone-id>.md`, mark `- [x]` in `milestones.md`, report to the Director, and return to **Step 4**. For `DEFERRED`, log in `progress.md`, leave the milestone unchecked (`- [ ]`) so dependent milestones stay blocked, report to the Director for disposition, and return to **Step 4** for any other unblocked branches.
5. **Idempotent `/gh-open-pr` Outcome (Items 6, 7):**
   - In `rules/gh-open-pr/SKILL.md` Step 5, state the idempotent contract: ensure the branch's pull request against `<base>` exists in the requested state (`draft` by default, or `non-draft` / `ready`) with the current title and body — creating it if none exists, or updating the existing pull request's title and body (and marking it ready when `non-draft` is requested on a draft PR).
6. **Artifact-Driven Reflection Harvest (Item 8):**
   - In `draft-workflow.md` Step 2 and `basic-workflow.md` Step 2.1, key on file presence: if `memory-bank/active/reflection/reflection-*.md` exists in the worker worktree, copy it into the coordinator's `memory-bank/active/reflection/`; otherwise write `reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `memory-bank/active/` files.
7. **Never Branch Milestones Off Unmerged Predecessors (Items 12, 13):**
   - In `wave-loop.md` Step 4.1 and `basic-workflow.md` Step 4.1, remove branching from unmerged predecessor branches: every worker worktree branches from `origin/<base>`. If a milestone in `milestones.md` depends on a predecessor whose PR is not yet merged into `<base>`, pause that dependent DAG branch until the predecessor merges into `<base>`; when all unblocked work in the wave reaches its Playbill stop, report to the Director and wait for prerequisite PR(s) to merge before continuing.
8. **Resolve DoD Workflow Path Once in the Playbill (Item 16):**
   - Resolve `Workflow` to a concrete file path once during Playbill resolution in `nk-operator/SKILL.md` Step 2.2 and record that path in `memory-bank/active/projectbrief.md`. In `wave-loop.md` Step 6.1 (and the `Workflow Phases` diagram), load the resolved workflow path recorded in `projectbrief.md`.
9. **Require External Task Definitions for `/nk-operator` (Item 17):**
   - In `nk-operator/SKILL.md` (`Role Hierarchy`, `Subagent Dispatch Contract`, and `Step 2`), state that `/nk-operator` requires established external task definitions (GitHub issues, pull requests, Jira tickets, etc.) that workers can fetch for themselves; the Director may provide handling color/constraints in chat, but inline-only task definitions are not valid inputs (stop and direct the caller to use regular `/niko` or create tickets first).


