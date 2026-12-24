# Task: Pluggable Parallel Niko Operator (`/nk-operator`) — Rework

* Task ID: niko-parallel-operator
* Complexity: Level 2
* Type: simple enhancement (rework)

Refine `/nk-operator`, its Definition of Done and Landing references, `rulesets/niko/README.md`, `rulesets/niko/niko/memory-bank/active/milestones.mdc`, and `rulesets/niko/skills/niko/SKILL.md` to implement all 15 design review items locked with the Director (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`, `step-heading-granularity`, `delete-branch-phrasing`, `on-demand-landing-modes`, `landing-modes-references-vs-skills`, `entry-skill-description`, `skill-invocation-phrasing`, `beyond-disk-discovery`, `omit-local-memory-mention`, `playbill-format-placement`, `diagram-type-and-legend`, `copy-proven-patterns`, and `long-session-context-anchor`).

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior.

### Test Infrastructure

- Framework: POSIX shell verification scripts invoked via `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`) and Python `unittest` (`tests/choose-verification-model`).
- Test location: `scripts/` and `Makefile`.
- Conventions: Every symlink in `rulesets/` must resolve on disk; every internal link in `rulesets/**/README*` must resolve and point to canonical paths rather than deleted files or symlink stubs.
- New test files: none (all deliverables are prose/policy skill, workflow reference, template asset, and README artifacts).

## Implementation Plan

### 1. Minimize Core Niko Touch Surface and Simplify L4 Rework (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`) — prose/policy

- Files:
  - `rulesets/niko/niko/memory-bank/active/milestones.mdc`
  - `rulesets/niko/skills/niko-archive/SKILL.md`
  - `rulesets/niko/skills/niko/SKILL.md`
- No tests: prose/policy artifact

1. [x] Revert all changes to `rulesets/niko/niko/memory-bank/active/milestones.mdc` so the file has zero diff against `main` (preserving its existing `## Lifecycle` table and keeping vanilla L4's `L1/L2/L3 scoped — not itself L4` rule intact as the single-checkout recursive base-case).
2. [x] Keep the 2-line `If memory-bank/active/milestones.md exists, the task's complexity level is Level 4.` check in `rulesets/niko/skills/niko-archive/SKILL.md` untouched.
3. [x] Simplify L4 rework in `rulesets/niko/skills/niko/SKILL.md`:
   - In the `## State Machine` Mermaid flowchart: remove node `S2b["Step 2b:<br>Initiate L4<br>Rework"]`, remove `S3a -.->|"Rework (L4)"| S2b` and `S2b --> Classify`, and restore `S3a -.->|"Rework"| S3b` while keeping `S2 -->|"All done"| S3a` and `S2a -->|"All done"| S3a`.
   - In `## How to Navigate`: restore `Lettered sub-steps (2a, 3a, 3b, 3c) belong to their parent step's subgraph.`
   - Remove section `### Step 2b: Initiate L4 Rework`.
   - In `### Step 3a: Determine Disposition`: restore `- **Rework** → gather rework context from the operator (PR feedback, reviewer comments, specific issues). → Step 3b`.
   - In `### Step 3b: Clear Stale State`: fold the `milestones.md` rework procedure directly into `Step 3b`:
     1. When `milestones.md` exists: append `- [ ] Rework: <concise summary>` to the checklist under `## Execution Order` in `milestones.md`, append a matching `### Rework: <concise summary>` Done and Risks block under `## Per-milestone done and risks`, and delete any leftover `progress.md` and `creative/` from `memory-bank/active/`. When `milestones.md` does not exist: append rework initiation, the operator's feedback, and the current complexity level to `progress.md`.
     2. Append a **Rework** section to `projectbrief.md` (preserve the original brief above).
     3. Delete from `memory-bank/active/` all of the following that exist: `tasks.md`, `activeContext.md`, `troubleshooting/`, `.qa-validation-status`, `.preflight-status`.
     4. Commit: `chore: initiating rework on [task-id]`
     → Step 7

### 2. Split Landing Modes into On-Demand References and Tighten DoD Workflows (`delete-branch-phrasing`, `on-demand-landing-modes`, `landing-modes-references-vs-skills`, `step-heading-granularity`, `skill-invocation-phrasing`, `long-session-context-anchor`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/landing-modes.md` (delete)
  - `rulesets/niko/skills/nk-operator/references/landing/auto-merge.md` (create)
  - `rulesets/niko/skills/nk-operator/references/landing/serial-merge.md` (create)
  - `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md` (create)
  - `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`
- No tests: prose/policy artifact

1. [x] Delete `rulesets/niko/skills/nk-operator/references/landing-modes.md`.
2. [x] Create `rulesets/niko/skills/nk-operator/references/landing/auto-merge.md`, `serial-merge.md`, and `wave-branch.md`:
   - Include the standard operator consent header and the invariant: `Git branches are permanent: never pass --delete-branch, and never delete local or remote branches.`
   - Omit `--delete-branch=false` from all `gh pr merge` commands (`gh pr merge <pr> --auto --squash` in `auto-merge.md`; `gh pr merge <pr> --squash` in `serial-merge.md`).
   - Standardize all worker subagent dispatches on `` Run the `/<skill-name>` skill `` (e.g., `Run the /niko skill`, `Run the /gh-open-pr skill (non-draft)`).
3. [x] Update `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`:
   - Use single-stage headings: `### Step 1: Local Review`, `### Step 2: Harvest Reflections`, `### Step 3: Open Pull Request`, `### Step 4: Record Result`.
   - Standardize all subagent dispatches on `` Run the `/<skill-name>` skill `` (`Run the /<skill-name> skill`, `Run the /niko skill`, `Run the /gh-open-pr skill (draft)`).
   - In `### Step 4: Record Result`, record the draft pull request URL in the coordinator's `memory-bank/active/progress.md`, then re-read `.cursor/skills/shared/nk-operator/references/wave-loop.md` and `memory-bank/active/milestones.md` and return to `/nk-operator` Step 6.
4. [x] Update `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`:
   - Use single-stage headings: `### Step 1: Local Review`, `### Step 2: Archive`, `### Step 3: Open Pull Request`, `### Step 4: Landing`.
   - Standardize all subagent dispatches on `` Run the `/<skill-name>` skill `` (`Run the /<skill-name> skill`, `Run the /niko skill`, `Run the /niko-archive skill`, `Run the /gh-open-pr skill (non-draft)`).
   - In `### Step 4: Landing`:
     - **`none` (default):** Leave the pull request open for the Director to review and merge, record the URL in the coordinator's `memory-bank/active/progress.md`, and if a downstream milestone in `memory-bank/active/milestones.md` requires this milestone's changes on `<base>`, pause that dependent DAG branch and inform the Director which pull request must merge first.
     - **`auto-merge`, `serial-merge`, or `wave-branch`:** Load `.cursor/skills/shared/nk-operator/references/landing/<mode>.md` and execute it.
     - **`/<skill-name>`:** Verify `/<skill-name>` is installed in the harness environment (stopping to ask the Director if missing), then spawn a fresh Worker window in the milestone's worktree (`Run the /<skill-name> skill`) with the worktree boundary and pull request URL.
     - Record the landing status in the coordinator's `memory-bank/active/progress.md`, then re-read `.cursor/skills/shared/nk-operator/references/wave-loop.md` and `memory-bank/active/milestones.md` and return to `/nk-operator` Step 6.

### 3. Extract Playbill Template Asset, Split `wave-loop.md`, and Align `nk-operator/SKILL.md` (`entry-skill-description`, `skill-invocation-phrasing`, `beyond-disk-discovery`, `omit-local-memory-mention`, `playbill-format-placement`, `diagram-type-and-legend`, `copy-proven-patterns`, `step-heading-granularity`, `l4-rework-in-niko`, `long-session-context-anchor`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md` (create)
  - `rulesets/niko/skills/nk-operator/references/wave-loop.md` (create)
  - `rulesets/niko/skills/nk-operator/SKILL.md`
- No tests: prose/policy artifact

1. [x] Create `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md` containing the reusable Playbill `SKILL.md` template (`disable-model-invocation: true`, `Workflow`, `Slot Overrides`).
2. [x] Create `rulesets/niko/skills/nk-operator/references/wave-loop.md` containing the active wave execution loop (Steps 4–7):
   - Include the operator consent header, the Operator Hard Boundaries (`Never edit product code or test files directly, and never delete local or remote git branches`), and the 2-line Subagent Dispatch template (`Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.` + `Run the /<skill-name> skill ...`).
   - `## Step 4: Provision Worktrees`: Select unchecked `- [ ]` milestones in `memory-bank/active/milestones.md` whose DAG predecessors are `- [x]`; if all are `- [x]`, go to `Step 7`; provision isolated git worktrees (`git --no-pager fetch origin <base> && git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>`).
   - `## Step 5: Drive Worker Windows`: Launch background Worker windows using `` Run the `/<skill-name>` skill ``; state explicitly that because each worker runs in its own isolated git worktree with its own `<worktree-path>/memory-bank/active/`, a worker task may classify and run as L1, L2, L3, or L4 inside its worktree without kicking L4 tasks back to the Director; handle `CLOSE_CANDIDATE`/`DEFERRED`, routine breakpoints (`Run the /niko-build skill`, `Run the /niko skill`, `Run the /nk-save skill`), blocking breakpoints (`Run the /niko-plan skill`), and Worker `/niko` completion (`→ Step 6`).
   - `## Step 6: Execute DoD Workflow`: Read `memory-bank/active/projectbrief.md` (for the resolved Playbill and `<base>` branch), load `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`, execute it, confirm the milestone's reflection file exists in the coordinator's `memory-bank/active/reflection/`, mark the milestone `- [x]` in `memory-bank/active/milestones.md`, update `activeContext.md` and `progress.md`, commit `chore: complete milestone <milestone-id> on <task-id>`, and return to `Step 4`.
   - `## Step 7: Capstone Archive`: Remove completed worker worktrees (`git --no-pager worktree remove <worktree-path>`, never deleting branches), invoke `/niko-archive` in the coordinator checkout, invoke `OpenPR` (`Run the /gh-open-pr skill (non-draft)`) on the coordinator orchestration branch if `Landing` is `wave-branch`, and print the final wave summary table.
3. [x] Update `rulesets/niko/skills/nk-operator/SKILL.md`:
   - Frontmatter: set `description: Niko Memory Bank System - Parallel Multi-Task & Playbill Operator`.
   - Subagent Dispatch Contract: standardize all invocations on `` Run the `/<skill-name>` skill ``; change `"Include only what the skill cannot read from disk"` to `"Include only what the worker cannot discover for itself"` (noting filesystem, git history, CLIs like `gh`/`acli`, and MCP tools); remove `, and do not include machine-local memory commands`.
   - Playbill Resolution and Slot Catalog: remove `### Reusable Playbill Skill Format` and note that reusable Playbill skills follow `.cursor/skills/shared/nk-operator/assets/playbill-skill-template.md`.
   - Copy `niko/SKILL.md`'s exact `## Step 0: Ensure Memory Bank` section above the diagram.
   - Rename `## State Machine` to `## Workflow Phases`, put role emojis (`🐱` Operator in coordinator checkout, `🐈` Worker window in isolated worktree, `🔌` Pluggable Playbill DoD workflow, `🧑‍💻` Director confirmation/input) in the flowchart node labels, and key the `> Legend:` to those emojis + solid/dashed edges instead of `:::class` names.
   - Include `niko/SKILL.md`'s `## How to Navigate` contract block below the diagram.
   - Use single-stage startup/planning steps:
     - `## Step 1: Detect Active State` (copying `niko/SKILL.md`'s 3-way `List the files in memory-bank/active/. Exactly one of three states applies:` structure; when `milestones.md` exists, reconcile against `git --no-pager worktree list` and `gh pr list`, then load `.cursor/skills/shared/nk-operator/references/wave-loop.md` to resume at Step 4, 5, 6, or 7).
     - `## Step 2: Clarify Wave and Playbill`
     - `## Step 3: Plan Milestones` (stating explicitly that while vanilla `/niko` L4 forbids L4 sub-milestones in a single checkout as the recursive base-case, `/nk-operator` isolates each milestone in its own worker git worktree and therefore allows worker tasks to classify and run as L1, L2, L3, or L4; once committed, load `.cursor/skills/shared/nk-operator/references/wave-loop.md` and proceed to Step 4).

### 4. Update `rulesets/niko/README.md` and Run Verification Suite — prose/policy

- Files:
  - `rulesets/niko/README.md`
- No tests: prose/policy artifact

1. [x] Update `rulesets/niko/README.md` under `#### Multi-Task Operator` so links point to the new landing reference files (`./skills/nk-operator/references/landing/auto-merge.md`, `./skills/nk-operator/references/landing/serial-merge.md`, `./skills/nk-operator/references/landing/wave-branch.md`) and `./skills/nk-operator/assets/playbill-skill-template.md` instead of the deleted `landing-modes.md`.
2. [x] Run `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`) and confirm zero errors.

## Technology Validation

No new technology - validation not required.

## Dependencies

- `rulesets/niko/README.md` link check (`./scripts/check-ruleset-readme-links.sh`) depends on Unit 2 creating `references/landing/{auto-merge,serial-merge,wave-branch}.md` and Unit 3 creating `assets/playbill-skill-template.md` before Unit 4 runs `make test`.

## Challenges & Mitigations

- **Challenge 1 — `check-ruleset-readme-links.sh` fails if any link in `rulesets/niko/README.md` still points to the deleted `landing-modes.md`:**
  - *Mitigation:* Update `rulesets/niko/README.md` in Unit 4 to link the new `references/landing/*.md` and `assets/playbill-skill-template.md` files and verify with `make test-readme-links`.
- **Challenge 2 — `niko/SKILL.md` Step 3b must handle both L4 (`milestones.md` present) and standalone (`milestones.md` absent) reworks without re-introducing a second node (`S2b`) in the flowchart:**
  - *Mitigation:* Keep a single `S3a -.->|"Rework"| S3b --> Classify` path in the flowchart and branch Step 1 of `### Step 3b: Clear Stale State` on whether `memory-bank/active/milestones.md` exists.
- **Challenge 3 — Mermaid node labels in `nk-operator/SKILL.md` containing `&` or unquoted special characters fail rendering:**
  - *Mitigation:* Quote all node labels with double quotes and escape `&` as `#amp;` per `illustrate-complexity`.

## Pre-Mortem

- **Likely cause 1 — Operator loses the Subagent Dispatch Contract or active Playbill after several milestones in a wave:**
  - *Plan response:* Addressed in Units 2 and 3 by splitting Steps 4–7 and the compact Operator Hard Boundaries + 2-line Subagent Dispatch template into `references/wave-loop.md`, reading `projectbrief.md` on DoD entry (Step 6), and re-reading `references/wave-loop.md` + `milestones.md` at Step 4 of `draft-workflow.md` and `basic-workflow.md`.
- **Likely cause 2 — Stale references to `landing-modes.md` or old step numbers remain in `nk-operator/SKILL.md`, `draft-workflow.md`, or `basic-workflow.md`:**
  - *Plan response:* Audit all cross-references across `rulesets/niko/skills/nk-operator/**` and `rulesets/niko/README.md` during Units 2–4 and verify with `Grep` and `make test`.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [x] Preflight
- [x] Build
- [x] QA (PASS — all 15 rework items verified, make test clean; see .qa-validation-status)
