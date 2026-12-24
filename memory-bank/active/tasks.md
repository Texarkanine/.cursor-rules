# Task: Pluggable Parallel Niko Operator (`/nk-operator`) — PR #144 Rework

* Task ID: niko-parallel-operator
* Complexity: Level 2
* Type: simple enhancement (rework)

Refine `rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/nk-operator/**` (`SKILL.md`, `assets/playbill-skill-template.md`, `references/wave-loop.md`, `references/dod/{draft,basic}-workflow.md`, and `references/landing/{auto-merge,serial-merge,wave-branch}.md`) to implement the 9 outcome-oriented refinements resolving the 16 accepted findings from PR #144 and the 5 preflight findings.

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior.

### Test Infrastructure

- Framework: POSIX shell verification scripts invoked via `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`) and Python `unittest` (`tests/choose-verification-model`).
- Test location: `scripts/` and `Makefile`.
- Conventions: Every symlink in `rulesets/` must resolve on disk; every internal link in `rulesets/**/README*` must resolve to canonical paths.
- New test files: none (all deliverables are prose/policy skill and workflow reference files).

## Implementation Plan

### 1. Make `/gh-open-pr` Idempotent by Outcome (`rules/gh-open-pr/SKILL.md`) — prose/policy

- Files:
  - `rules/gh-open-pr/SKILL.md`
- No tests: prose/policy artifact

1. [x] In `## Preparation and Pull Request Creation` Step 5 of `rules/gh-open-pr/SKILL.md`, replace the split `gh pr create` / `gh pr edit` sub-cases with an outcome-oriented idempotent step:
   - Ensure an open pull request for the current branch against `<base>` exists in the requested state (`draft` by default, or `non-draft` / `ready`) with `<conventional-title>` and `${TEMPFILE}` as its body:
     - If no open pull request exists for the current branch against `<base>`, create it (`gh pr create --base "<base>" --title "<conventional-title>" --body-file "${TEMPFILE}"`, adding `--draft` when the spec is `draft`).
     - If an open pull request `<pr>` already exists for the current branch against `<base>`, update its title and body (`gh pr edit <pr> --title "<conventional-title>" --body-file "${TEMPFILE}"`) and converge its state if needed (`gh pr ready <pr>` when `non-draft` is requested on a draft PR; `gh pr ready <pr> --undo` when `draft` is requested on a ready PR).

### 2. Require External Task Definitions, Resolve DoD Workflow Path in Playbill, and Align Flowchart (`nk-operator/SKILL.md`, `assets/playbill-skill-template.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/SKILL.md`
  - `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md`
- No tests: prose/policy artifact

1. [x] In `rulesets/niko/skills/nk-operator/SKILL.md`:
   - Under `## Role Hierarchy and Hard Boundaries` (`Director` row), state that the Director supplies established external tasks/tickets (GitHub issues, pull requests, Jira tickets, etc.) and Playbill, confirms the wave plan preview, and resolves escalated `BLOCKED`, `CLOSE_CANDIDATE`, `DEFERRED`, or product-fork decisions.
   - Under `## Subagent Dispatch Contract` (`2. Include only what the worker cannot discover for itself` → `Initial kickoff intent`), state: `Pass the external ticket/task identifier (plus any handling color from the Director), "Treat the task definition as approved intent", and "If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence instead of opening a pull request."`
   - Under `## Playbill Resolution and Slot Catalog`:
     - Keep workflow path resolution localized here (`draft` → `.cursor/skills/shared/nk-operator/references/dod/draft-workflow.md`, `basic` → `.cursor/skills/shared/nk-operator/references/dod/basic-workflow.md`, or a custom workflow file path) so only the Playbill section maps workflow names to file paths.
     - In the `OpenPR` row of the slot catalog table, note `(/github-open-a-pull-request-gh for draft workflows)` under Options.
   - In `## Workflow Phases`:
     - Update node `S6` to `S6[["🔌 Step 6: Execute DoD Workflow<br>(resolved path in projectbrief.md)<br>+ mark [x]"]]:::dod` and `> Legend:` to `` - `🔌` = Pluggable Playbill DoD workflow (resolved path in `projectbrief.md`) ``.
     - Add the `Stopped -->|"CLOSE_CANDIDATE / DEFERRED"| S4` edge from `Stopped` back to `S4`.
     - Add the blocked/waiting path from `S4`: `S4 -.->|"Blocked on merge / DEFERRED"| Wait["🧑‍💻 Wait for prerequisite merge<br>or Director disposition"]:::dir` and `Wait -.-> S4`.
   - In `## Step 2: Clarify Wave and Playbill`:
     - In `1. Build the Execution Order DAG`, state that every milestone must reference an established task definition outside the current chat (GitHub issue, pull request, Jira ticket, etc.); 🛑 if the Director provides task definitions only in chat with no external ticket or artifact, stop and direct them to use regular `/niko` or create tickets first.
     - In `2. Resolve Playbill and Verify Skills`:
       - Resolve `Workflow` to its concrete `<workflow-path>`, read the workflow's `## Default Slot Mappings`, apply any Playbill `Slot Overrides`, and verify that `<workflow-path>` and every skill (`/<skill-name>`) in the effective slot table exist in the harness environment and support the workflow's required slot specs (for example, `basic` requires an `OpenPR` skill that supports `non-draft` PRs, and `Landing: wave-branch` requires all milestones in the wave to be independent roots since milestones only merge into `<base>` at Step 7).
       - 🛑 If `<workflow-path>` or any configured skill is missing or incompatible with the wave/workflow, stop and ask the Director before creating branches or worktrees.
   - In `## Step 3: Plan Milestones` (`2. Write Coordinator Memory Bank Files`), record the wave scope, resolved `<workflow-path>` and effective `Slot Mappings`, and `<base>` branch in `memory-bank/active/projectbrief.md`.
2. [x] In `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md`, show `- **Workflow:** basic` (or an explicit workflow file path) so Playbill authors see both options at the point of definition.

### 3. Refine `wave-loop.md` for Base-Only Branching, `CLOSE_CANDIDATE` vs `DEFERRED` Eligibility, L4 Completion Ordering, and Resolved Workflow Loading — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/wave-loop.md`
- No tests: prose/policy artifact

1. [x] In `## Step 4: Provision Worktrees`:
   - In `1.`, read `memory-bank/active/milestones.md` and `memory-bank/active/progress.md`:
     - If all milestones in `memory-bank/active/milestones.md` are `- [x]`, go to **Step 7**.
     - Select all unchecked `- [ ]` milestones whose latest disposition in `progress.md` is not an unresolved `DEFERRED` and whose DAG predecessors are `- [x]` and either merged into `<base>` or completed as `CLOSE_CANDIDATE`.
     - Never branch a milestone worktree from an unmerged predecessor branch. If a predecessor's `auto-merge` pull request is still pending checks, let it finish landing (reconciling if needed) before launching its dependents. Otherwise, when an unchecked milestone's predecessor has an open pull request not yet merged into `<base>` or a milestone's latest disposition in `progress.md` is an unresolved `DEFERRED`, keep that milestone and its downstream DAG branch paused; when no unblocked milestones remain to provision or drive, report to the Director which pull request(s) must merge into `<base>` or which `DEFERRED` milestone needs disposition, and stop and wait. (When the Director resolves a `DEFERRED` milestone: if dropped/closed, log the resolution in `progress.md`, write `reflection-<milestone-id>.md`, mark the milestone `- [x]` in `milestones.md`, and per the Director's instruction either drop its dependent milestones the same way or remove the dependency from `## Execution Order` in `milestones.md`; if resumed with guidance, log the resolution in `progress.md` so it is no longer `DEFERRED` and pass the Director's guidance in a fresh Worker window in Step 5.)
   - In `2.`, for each selected ready milestone without a worktree, branch strictly from `origin/<base>` (`git --no-pager fetch origin <base> && git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>`), remove any inherited `<worktree-path>/memory-bank/active/`, run any environment bootstrap in `memory-bank/techContext.md`, and record `<worktree-path>` and `<branch-name>` in `progress.md` and `activeContext.md`.
2. [x] In `## Step 5: Drive Worker Windows` (`1. Launch Initial Worker Window` and `2. Handle Each Natural Stop`):
   - In `1.`, launch an initial `/niko` Worker window only for provisioned milestones that have no initial launch recorded in `progress.md` / `activeContext.md`, and record that launch in `progress.md` and `activeContext.md`; milestones already launched continue under `2. Handle Each Natural Stop`.
   - In `2.`, separate `CLOSE_CANDIDATE` and `DEFERRED` handling:
     - Verify the worker's evidence. If a ticket targets an unused production symbol that is still referenced by tests, instruct the worker to move the test-only symbol into the test suite and remove it from production code rather than closing without a pull request.
     - For `CLOSE_CANDIDATE` (already resolved on `<base>` or invalid with no downstream milestone depending on unbuilt changes): log `CLOSE_CANDIDATE` in the coordinator's `progress.md`, write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout, mark the milestone `- [x]` in `memory-bank/active/milestones.md`, report to the Director, and return to **Step 4**.
     - For `DEFERRED` (or when a downstream milestone depends on unbuilt prerequisite work): log `DEFERRED` in the coordinator's `progress.md`, leave the milestone `- [ ]` in `memory-bank/active/milestones.md` (which excludes it and its dependents in Step 4.1 until the Director resolves the disposition), report to the Director for disposition, and return to **Step 4**.
   - Under `Worker /niko Complete`, put the `milestones.md` check first without parentheticals:
     - If `<worktree-path>/memory-bank/active/milestones.md` exists: every milestone is `- [x]` and no sub-run is active.
     - Otherwise: `<worktree-path>/memory-bank/active/activeContext.md` records `REFLECT COMPLETE`, or `<worktree-path>/memory-bank/active/progress.md` records `Level 1` and `.qa-validation-status` starts with `PASS`.
     - Go to **Step 6** for this milestone.
3. [x] In `## Step 6: Execute DoD Workflow`:
   - In `1. Run DoD Workflow`, read the coordinator's `memory-bank/active/projectbrief.md` for the resolved DoD `<workflow-path>`, effective `Slot Mappings`, and `<base>` branch, then load `<workflow-path>` and execute it.
4. [x] In `## Step 7: Capstone Archive`:
   - In `1. Remove Worker Worktrees`, ensure any pending `auto-merge` pull requests in the wave have finished landing before removing their worktrees, then verify `git -C <worktree-path> --no-pager status --porcelain` is empty and remove each completed worker worktree (`git --no-pager worktree remove <worktree-path>`), never deleting local or remote branches.
   - In `3. Open Aggregate Wave PR (only when Landing is wave-branch)`, invoke the resolved `OpenPR` skill (`Run the /<OpenPR-skill> skill (non-draft)`) on the coordinator's orchestration branch against `<base>`.

### 4. Tighten DoD Workflows and Landing References (`draft-workflow.md`, `basic-workflow.md`, `auto-merge.md`, `serial-merge.md`, `wave-branch.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/landing/auto-merge.md`
  - `rulesets/niko/skills/nk-operator/references/landing/serial-merge.md`
  - `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`
- No tests: prose/policy artifact

1. [x] In `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`:
   - Remove the redundant `## Prerequisites` section.
   - In `### Step 2: Harvest Reflections`, key on file presence:
     1. When `memory-bank/active/reflection/reflection-*.md` exists in the worker's worktree, copy those file(s) into the coordinator's `memory-bank/active/reflection/`.
     2. Otherwise, write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `memory-bank/active/` files using sections `## What Was Built`, `## Key Decisions`, and `## Friction`.
     3. Leave `memory-bank/active/` intact in the worker's worktree.
   - In `### Step 3: Open Pull Request`, change `Run the /gh-open-pr skill (draft)` in the dispatch fence to `Run the /<OpenPR-skill> skill (draft)`.
   - In `### Step 4: Record Result`, change `then return to /nk-operator Step 6.` to `then continue at Step 6.2 in wave-loop.md.`.
2. [x] In `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`:
   - Remove the redundant `## Prerequisites` section.
   - In `## Default Slot Mappings`:
     - In the `OpenPR` row, list `` `/gh-open-pr` (`spec: non-draft`), or any PR skill supporting non-draft pull requests `` (omitting draft-only `/github-open-a-pull-request-gh`).
   - In `### Step 2: Archive` (`1. Harvest Reflections`), key on file presence matching `draft-workflow.md`:
     - When `memory-bank/active/reflection/reflection-*.md` exists in the worker's worktree, copy those file(s) into the coordinator's `memory-bank/active/reflection/`.
     - Otherwise, write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `memory-bank/active/` files using sections `## What Was Built`, `## Key Decisions`, and `## Friction`.
   - In `### Step 3: Open Pull Request`, change `Run the /gh-open-pr skill (non-draft)` in the dispatch fence to `Run the /<OpenPR-skill> skill (non-draft)`.
   - In `### Step 4: Landing`:
     - Under `none (default)`, state that if a downstream milestone in `memory-bank/active/milestones.md` depends on this milestone, that dependent DAG branch pauses until the Director merges this pull request into `<base>`.
     - In item 3, change `then return to /nk-operator Step 6.` to `then continue at Step 6.2 in wave-loop.md.`.
3. [x] In `rulesets/niko/skills/nk-operator/references/landing/auto-merge.md`:
   - Replace the `While other milestones in the wave are active...` phrasing in Step 3 (`Reconcile Sibling Merges`) with an outcome-oriented instruction: ensure all auto-merge pull requests in the wave finish landing before Step 7 removes their worktrees; if a sibling merge leaves an open pull request behind or conflicting with `<base>`, spawn a fresh Worker window in its worktree to update the branch onto `origin/<base>` under Test-Driven Development, pass the test suite, and push (or escalate to the Director if blocked by failing checks).
4. [x] In `rulesets/niko/skills/nk-operator/references/landing/serial-merge.md`:
   - Replace Steps 2–4 with a concise outcome-oriented sequence:
     - **Step 2 (`Ensure Ready to Merge`):** Before merging `<pr>`, ensure it is up-to-date with `<base>`, mergeable, and passing all checks. If `<pr>` is behind or conflicting with `<base>` (for example after an earlier sibling merged), spawn a fresh Worker window in the worktree to update the branch onto `origin/<base>` under Test-Driven Development, pass the test suite, and push. If checks fail or merge is blocked after archive, escalate to the Director.
     - **Step 3 (`Merge Single Pull Request`):** Merge `<pr>` (`gh pr merge <pr> --squash`) and confirm it is merged before landing the next ready pull request.
5. [x] In `rulesets/niko/skills/nk-operator/references/landing/wave-branch.md`:
   - In Step 1 (`Verify Prerequisites`), note that all milestones in a `wave-branch` wave must be independent (no milestone depending on another milestone's changes on `<base>`), confirm the worker's reflection file(s) are in the coordinator's `memory-bank/active/reflection/`, and confirm no `memory-bank/active/` files remain on the worker branch.
   - In Step 3, change `Run the /gh-open-pr skill (non-draft)` to `Run the /<OpenPR-skill> skill (non-draft)`.
6. [x] Run `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`) and confirm all checks pass.

## Technology Validation

No new technology - validation not required.

## Dependencies

- Unit 2 (`nk-operator/SKILL.md` Playbill `<workflow-path>` resolution and flowchart transitions) and Unit 3 (`wave-loop.md` Step 4.1 `DEFERRED`/unmerged-predecessor exclusion, Step 6.1 loading `<workflow-path>`, and Step 6.2 continuation target) pair with Unit 4 (`draft-workflow.md` and `basic-workflow.md` Step 4 returning to `Step 6.2 in wave-loop.md`).

## Challenges & Mitigations

- **Challenge 1 — Prompt bloat from over-specifying error recovery or CLI polling loops in `serial-merge.md` and `auto-merge.md`:**
  - *Mitigation:* State the required outcome (up-to-date with `<base>`, conflicts resolved under TDD, tests passing, pushed; escalate if checks fail or blocked) and drop redundant steps (`serial-merge.md` Step 4 and `## Prerequisites` in both DoD workflows), reducing total line count across the ruleset.
- **Challenge 2 — Hardcoded `/gh-open-pr` or draft-only `/github-open-a-pull-request-gh` in `basic-workflow.md`:**
  - *Mitigation:* Update all four dispatch sites (`draft-workflow.md` Step 3, `basic-workflow.md` Step 3, `wave-loop.md` Step 7.3, `wave-branch.md` Step 3) to `/<OpenPR-skill>`, remove `/github-open-a-pull-request-gh` from `basic-workflow.md`'s non-draft `OpenPR` options table, and verify with `Grep`.

## Pre-Mortem

- **Likely cause 1 — A `DEFERRED` root milestone gets re-selected on return to Step 4 because it remains `- [ ]` in `milestones.md`:**
  - *Plan response:* Addressed in Unit 3.1 by excluding milestones recorded as `DEFERRED` in `progress.md` from Step 4.1 selection and stopping to wait for the Director when only blocked or deferred milestones remain.
- **Likely cause 2 — A dependent milestone starts before its prerequisite is on `<base>` when using `draft`, `Landing: none`, or `wave-branch`:**
  - *Plan response:* Addressed in Units 2, 3, and 4 by rejecting dependent DAGs under `Landing: wave-branch` during Step 2 Playbill validation and requiring all predecessors to be both `- [x]` and merged into `<base>` before Step 4.1 selects a dependent milestone.

## Status

- [x] Initialization complete
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [x] Preflight
- [x] Build
- [x] QA

## QA Results

PASS. No blocking findings. Three low advisories are recorded in `.qa-validation-status`:

- A worktree closed early as `CLOSE_CANDIDATE` can be dirty when Step 7.1 checks it.
- `rules/gh-open-pr/SKILL.md` Step 5 shows `--draft` only in a trailing shell comment, although draft is the default.
- `rulesets/niko/README.md` does not mention the external task definition requirement.
