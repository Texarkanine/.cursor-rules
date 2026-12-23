---
name: nk-operator
description: Operate multiple Niko tasks in parallel or sequence across isolated git worktrees, or drive a task hands-free through a pluggable Playbill Definition of Done workflow. Use when given a list of issues, tickets, or milestones to run across worktrees, or when asked to act as the Niko operator through a Playbill. Not for running a single task in-place in the current checkout with /niko.
---

# Pluggable Parallel Niko Operator

`/nk-operator` orchestrates waves of Niko tasks across isolated git worktrees using standard Level 4 `milestones.md` bookkeeping, fresh Worker context windows at natural Niko breakpoints, and an open-ended **Playbill** Definition of Done (DoD) architecture.

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Role Hierarchy and Hard Boundaries

`/nk-operator` establishes a strict three-tier hierarchy:

| Tier | Who | Responsibility & Hard Boundaries |
|---|---|---|
| **Director** | The caller who invoked `/nk-operator` | Supplies the target tasks/tickets, selects or overrides the **Playbill**, approves the initial wave plan restatement, and resolves escalated `BLOCKED`, `CLOSE_CANDIDATE`, or genuine product-fork decisions. |
| **Operator** | **You** (the `/nk-operator` coordinator session) | Acts as the `🧑‍💻 operator` to every Worker. Maintains the coordinator's Level 4 `memory-bank/active/milestones.md` and `progress.md`, provisions isolated git worktrees, dispatches fresh Worker context windows across natural Niko breakpoints, runs the Playbill's DoD workflow, harvests worker reflections, and runs the capstone `/niko-archive`. **Never edits product code or test files directly, and never deletes local or remote git branches.** |
| **Worker** | A subagent context window inside an isolated git worktree | Executes standard `/niko*` phases (`L1`, `L2`, `L3`, or `L4`), local review skills, or PR skills inside its assigned worktree. Answers to its Operator without needing to know that its Operator is an agent. |

## Subagent Dispatch Contract

**Never compete with a skill's own instructions when launching a subagent.**

A skill already defines its own steps, memory-bank reads, TDD rules, and verification gates. Re-explaining how `/niko`, `/niko-build`, `/gh-open-pr`, or `/code-review` works inside the subagent prompt wastes context and causes the subagent to fight or skip its own workflow.

1. **Open the prompt with the skill invocation the way a person would:**
   - Initial task kickoff: `Run /niko for <ticket-or-task-id>`
   - Next phase after a natural stop: `Run the /niko-build skill`, `Run the /niko-plan skill`, `Run the /niko-archive skill`
   - DoD slot skill: `Run /gh-open-pr (draft)`, `Run /gh-open-pr (non-draft)`, `Run /code-review`, `Run /slobac-audit on <test-dir> — context window: 200k tokens`
2. **Include only what the skill cannot read from disk:**
   - **Worktree path and isolation boundary:** `Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.`
   - **Initial kickoff target and pre-approved intent:** On initial `/niko` kickoff, pass the ticket/task identifier, `"Treat the task definition as approved intent"`, and: `"If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence instead of opening a PR."`
   - **Rework disposition and findings:** When invoking `/niko` on a completed worker for rework, state `rework` and pass the concise surviving findings or on-disk report path (for example, `.slobac/<run-id>/audit.md`).
   - **Slot spec or runtime arguments:** Pass caller specs required by the slot skill (such as `draft` or `non-draft` for `/gh-open-pr`, or target directory and context-window budget for `/slobac-audit`).
3. **Omit everything else:** Do not paste ticket bodies that the worker can fetch with `gh issue view`, do not pre-list files to edit, do not paste TDD tutorials, and do not hardcode machine-local memory commands.
4. **Choose each subagent's model deliberately:** Before spawning a window, pick a model suited to the phase (respecting verification model rules when a skill spawns Preflight/QA and ensuring an adequate context-window budget for multi-agent audit skills like `/slobac-audit`).

~~~text
Work strictly in /path/to/worktree-issue-42 on branch feat/issue-42 (base branch: main); never edit /path/to/coordinator.
Run /niko for issue #42. Treat the issue description as approved intent. If investigation shows #42 is already resolved on main or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence.
~~~

## Playbill Resolution and Slot Catalog

A **Playbill** pairs a **DoD Workflow** `<slug>` with optional, non-strict **Slot Overrides**.

- **Open-ended workflow resolution:** `Workflow: <slug>` resolves to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (or a custom workflow file path if the Playbill provides an explicit path). When no Playbill or workflow is specified, `Workflow` defaults to `draft`.
- **Initial curated DoD workflows:**
  1. **`draft` (Default):** Optional `LocalReview` + `LocalReviewJudge` → `/niko` rework loop, harvest worker reflection(s) to coordinator while keeping `memory-bank/active/` intact on the worker branch, and open a **draft** pull request via `OpenPR (spec: draft)`.
  2. **`basic`:** Optional `LocalReview` + `LocalReviewJudge` → `/niko` rework loop, harvest worker reflection(s) to coordinator, run `/niko-archive` in the worker worktree, open a **non-draft (ready)** pull request via `OpenPR (spec: non-draft)`, and execute `Landing`.
- **Non-strict slot overrides:** A Playbill may override any subset of slots (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `Landing`, or slots defined by a future `<slug>-workflow.md`). Unspecified slots use the selected DoD workflow's default; slots unused by the selected workflow are ignored.

| Slot Name | Workflows Using Slot | Default Option | Concrete Shipped or Supported Options |
|---|---|---|---|
| `LocalReview` | `draft`, `basic` | `none` | 1. `none` — skip pre-PR local review.<br>2. `/code-review` — single-window adversarial code review.<br>3. `/slobac-audit` — two-window test suite smell audit writing `.slobac/<run-id>/audit.md`.<br>4. `/ponytail-review` — over-engineering review, or any custom review skill (or list of skills). |
| `LocalReviewJudge` | `draft`, `basic` | `operator` | 1. `operator` — filtered Operator LLM judgment (*Valid? Worth fixing? In scope?*).<br>2. `pass-through` — pass all `LocalReview` findings or report path directly into `/niko` rework.<br>3. Any custom local-findings judge skill. |
| `OpenPR` | `draft`, `basic` | `/gh-open-pr` | 1. `/gh-open-pr` — bundled skill: fetches `origin/<base>`, rebases under TDD, resolves repo/owner/fallback PR template, and opens a `draft` or `non-draft` PR per the workflow's spec.<br>2. `/github-open-a-pull-request-gh` — legacy draft-only PR skill.<br>3. Any custom PR-opening skill. |
| `Landing` | `basic` | `none` | 1. `none` — leave the verified, archived PR open for the Director to merge.<br>2. `auto-merge` — enable `gh pr merge <pr> --auto --squash --delete-branch=false` and rebase on sibling conflict.<br>3. `serial-merge` — serially squash-merge one ready PR at a time into `<base>` and rebase remaining active worktrees.<br>4. `wave-branch` — merge completed, archived worker branches into the coordinator's orchestration branch for one aggregate PR after capstone archive, or any custom landing skill (see `.cursor/skills/shared/nk-operator/references/landing-modes.md`). |

### Reusable Playbill Skill Format

A Director can pass Playbill settings inline (`/nk-operator #41 #42 — workflow: basic, LocalReview: /code-review`) or attach a ~10-line personal/org Playbill skill (`disable-model-invocation: true`):

~~~markdown
---
name: my-team-dod
description: Playbill for /nk-operator — basic workflow with /code-review and /slobac-audit
disable-model-invocation: true
---
# Playbill: my-team-dod

- **Workflow:** `basic`
- **Slot Overrides:**
  - `LocalReview`: `/code-review`, `/slobac-audit`
  - `Landing`: `auto-merge`
~~~

## State Machine

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef win fill:#f3e5f5,stroke:#7b1fa2;
    classDef dod fill:#fff3e0,stroke:#ef6c00;

    S0(("Step 0:<br>Ensure Memory Bank<br>#amp; Detect State")):::op --> Reentry{"Coordinator active/<br>milestones.md exists?"}:::op
    Reentry -->|"Yes"| Resume["Reconcile milestones.md, progress.md,<br>git worktree list #amp; gh pr list"]:::op
    Reentry -->|"No"| S1["Step 1: Clarify Intent, DAG #amp; Playbill<br>(verify workflow #amp; slot skills exist;<br>confirm Preview with Director)"]:::dir
    S1 -.-> S2["Step 2: Plan Coordinator L4 Milestones<br>(write projectbrief.md, milestones.md DAG,<br>tasks.md, activeContext.md, progress.md)"]:::op

    S2 --> S3{"Step 3: Unblocked [ ]<br>milestones in DAG?"}:::op
    Resume --> S3

    S3 -->|"Yes (current wave)"| PrepWT["Provision isolated worker worktree per ready milestone<br>git worktree add -b ..."]:::op
    PrepWT --> S4["Step 4: Spawn Worker Window<br>Run /niko <task> through natural breakpoint"]:::win
    S4 --> Stopped{"Worker state at<br>natural stop?"}:::op
    Stopped -->|"In-flight breakpoint<br>(e.g. L3 Preflight PASS /<br>L4 next sub-milestone)"| NextWin["Spawn fresh Worker Window:<br>Run next /niko* command"]:::win
    NextWin --> Stopped
    Stopped -->|"Complete<br>(L2/L3 REFLECT COMPLETE |<br>L1 QA PASS | L4 all [x])"| S5[["Step 5: Execute Playbill DoD Workflow<br>(references/dod/<slug>-workflow.md)<br>+ harvest reflection(s) #amp; mark [x]"]]:::dod
    S5 --> S3

    S3 -->|"All [x]"| S6(["Step 6: Remove worker worktrees (keep branches)<br>+ run /niko-archive (capstone) in coordinator"]):::op
```

> Legend:
> - `:::dir` = Requires Director confirmation
> - `:::op` = Executed by the Operator in the coordinator checkout
> - `:::win` = Executed in a fresh Worker context window inside an isolated worktree
> - `:::dod` = Pluggable DoD workflow sub-process
> - Dashed edge = Wait for Director confirmation before continuing

## How to Navigate

Execute Steps 0 through 6 in order, using `memory-bank/active/milestones.md` and `memory-bank/active/progress.md` in the coordinator checkout as the durable state of the wave.

## Step 0: Ensure Memory Bank and Detect Active State

1. Load `.cursor/rules/shared/niko/core/memory-bank-paths.mdc`. If any persistent file (`memory-bank/productContext.md`, `memory-bank/systemPatterns.md`, `memory-bank/techContext.md`) is missing in the coordinator checkout, initialize it via `.cursor/skills/shared/niko/references/core/memory-bank-init.md`, then read all three persistent files.
2. Check whether `memory-bank/active/milestones.md` exists in the coordinator checkout:
   - **Exists (Re-entry):** Read `memory-bank/active/projectbrief.md`, `memory-bank/active/milestones.md`, `memory-bank/active/activeContext.md`, and `memory-bank/active/progress.md`. Run `git --no-pager worktree list` and `gh pr list` to reconcile the on-disk state of each active worker worktree (`memory-bank/active/` inside each worktree) against `milestones.md` and `progress.md`, then resume at **Step 3**, **Step 4**, **Step 5**, or **Step 6** accordingly.
   - **Does not exist (Fresh Wave):** If a standalone (non-L4) task is currently in progress in `memory-bank/active/`, warn the Director and stop. Otherwise proceed to **Step 1**.

## Step 1: Clarify Intent, DAG, and Playbill

1. **Inspect Targets and Overlap:** Read the tasks, issues, or tickets provided by the Director. Determine which tasks are independent and which depend on another task's changes or touch the exact same files:
   - Independent tasks become parallel roots in the `Execution Order` DAG.
   - Tasks that depend on an earlier task's output become downstream nodes in the `Execution Order` DAG.
   - Group two issues into a single milestone **only** when they modify the exact same code lines inseparably; otherwise keep one milestone per task.
2. **Resolve the Playbill and Fast-Fail on Missing Skills:**
   - Determine the `Workflow` `<slug>` (default: `draft`) and verify that `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (or the custom workflow path) exists.
   - Read the selected workflow's `## Default Slot Mappings`, apply any Playbill `Slot Overrides`, and verify that every skill (`/<skill-name>`) in the effective slot table exists in the harness environment.
   - 🛑 If the workflow file or any configured slot skill is missing, stop immediately and ask the Director how to proceed before creating any branches or worktrees.
3. **Confirm Wave Preview with Director:** Present a concise preview to the Director and wait for confirmation:
   - **Milestones and Execution Order DAG:** Which milestones run in Wave 1 (parallel) and which wait on DAG predecessors.
   - **Playbill:** Selected `Workflow` (`<slug>`) and effective `Slot Mappings` (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `Landing`).
   - **Base branch:** Target `<base>` branch (default: `main` or `master`).

## Step 2: Plan Coordinator L4 Milestones

Once the Director confirms the preview:

1. **Ensure Coordinator Orchestration Branch:** Ensure the coordinator checkout is on a dedicated orchestration branch (for example, `chore/wave-<task-id>`) rather than committing `memory-bank/active/milestones.md` directly to `<base>` where worker worktrees would inherit it.
2. **Write Coordinator Memory Bank Files:** Follow `.cursor/rules/shared/niko/memory-bank/active/milestones.mdc` and `.cursor/skills/shared/niko/references/level4/level4-plan.md`:
   - `memory-bank/active/projectbrief.md`: Record the wave's user story, scope, resolved **Playbill** (`Workflow` + effective `Slot Mappings`), and base branch `<base>`.
   - `memory-bank/active/milestones.md`:
     - Header `# Milestones: <task-id>` matching `* Task ID: <task-id>` in `tasks.md`.
     - `## Cross-milestone invariants & constraints`: State shared-file rules, worktree isolation boundaries, and Playbill constraints.
     - `## Execution Order`: Include a Mermaid DAG flowchart when any milestones run in parallel, followed by the serial-safe GFM checkbox list (`- [ ]`). Frame each milestone as an L1–L3 worker-operation envelope: `- [ ] Operate worker on <task-or-ticket> through Playbill DoD`. Do not put `- [ ]` or `- [x]` checkboxes anywhere else in `milestones.md`.
     - `## Per-milestone done and risks`: For each milestone (`### <exact checkbox text>`), state `Done` and `Risks`.
   - `memory-bank/active/tasks.md`: Write the coordinator task stub beginning with `# Task: <Wave Name>` and `* Task ID: <task-id>`.
   - `memory-bank/active/activeContext.md` and `memory-bank/active/progress.md`: Record `Level 4` and the advisory complexity estimate for each milestone.
3. **Commit Coordinator Plan:** Stage `memory-bank/active/` in the coordinator checkout and commit: `chore: plan <task-id> wave milestones`.

## Step 3: Provision Worktrees for Unblocked DAG Milestones

1. Read `memory-bank/active/milestones.md` and identify the **current wave**: all unchecked `- [ ]` milestones whose predecessors in the `Execution Order` DAG are already checked `- [x]`.
   - If a ready milestone depends on code changes from a predecessor milestone whose pull request has not yet been merged into `<base>` (for example, when `Landing` is `none`), either branch the dependent worktree from the predecessor's completed branch or pause that DAG branch and notify the Director which pull request must be merged first.
2. If all milestones in `milestones.md` are `- [x]`, proceed to **Step 6**.
3. For each ready milestone in the current wave that does not yet have a worktree:
   1. Create an isolated git worktree and branch from `<base>`:
      ```bash
      git --no-pager fetch origin <base>
      git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>
      ```
   2. Run any worktree environment bootstrap documented in `memory-bank/techContext.md`.
   3. Record the milestone's `<worktree-path>` and `<branch-name>` in the coordinator's `memory-bank/active/progress.md` and `memory-bank/active/activeContext.md`.

## Step 4: Drive Worker Windows Across Natural Niko Breakpoints

Workers run unmodified `/niko*` workflows (`level1-workflow.md` through `level4-workflow.md`) inside their isolated worktrees. Whenever a worker reaches a terminal node in its workflow, its subagent window ends naturally and returns control to you.

1. **Initial Worker Kickoff:** For each provisioned worktree in the current wave, spawn a Worker subagent window (`run_in_background: true` when running multiple milestones in parallel) following the **Subagent Dispatch Contract**:
   ~~~text
   Work strictly in <worktree-path> on branch <branch-name> (base branch: <base>); never edit <coordinator-path>.
   Run /niko for <task-or-ticket>. Treat the task definition as approved intent. If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence.
   ~~~
2. **Inspect Worker State at Each Natural Stop:** When a Worker window returns, inspect `<worktree-path>/memory-bank/active/` (`activeContext.md`, `progress.md`, `.preflight-status`, `.qa-validation-status`, and `milestones.md` if the worker classified as Level 4):
   - **Pre-build disposition (`CLOSE_CANDIDATE` or `DEFERRED`):**
     - Verify the worker's evidence. If a bug or dead-code ticket targets a shipped production symbol that is only referenced by tests, do **not** close it as a false positive — instruct the worker to move the test-only helper into the test suite and remove it from the production module.
     - Otherwise, record `CLOSE_CANDIDATE` or `DEFERRED` in the coordinator's `progress.md`, write a concise `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout documenting why no PR was needed, mark the milestone `- [x]` in the coordinator's `milestones.md`, and report the recommendation to the Director.
   - **Routine in-flight Niko breakpoint:** Spawn a **fresh Worker context window** in `<worktree-path>` with the next `/niko*` command:
     - `PREFLIGHT - COMPLETE` (`PASS` or `PASS WITH ADVISORY` in `.preflight-status` on an L2/L3 worker) → `Run the /niko-build skill`
     - `PLAN - COMPLETE` + `PASS` / `PASS WITH ADVISORY` on a worker that itself classified as Level 4 → review the worker's `milestones.md` against the approved intent and spawn `Run /niko` to start its first sub-milestone
     - Worker L4 sub-milestone complete (`REFLECT COMPLETE` or L1 `QA PASS` while unchecked sub-milestones remain in `<worktree-path>/memory-bank/active/milestones.md`) → spawn `Run /niko` to advance the worker's L4 milestone list
     - Context window exhausted or crashed mid-phase → spawn `Run the /nk-save skill` (if uncommitted work remains) followed by `Run /niko` in a fresh window to resume from disk
   - **Attention-needed breakpoint (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`):**
     - Read the worker's findings in `<worktree-path>/memory-bank/active/`.
     - If the approved brief and codebase conventions already answer the design question, provide that guidance in a fresh Worker window (`Run the /niko-plan skill — <guidance>`).
     - If the issue exposes a genuine product decision or broken requirement, escalate to the Director with a one-paragraph diagnosis and your recommended option.
   - **Worker `/niko` Complete:**
     - **Level 2 or Level 3:** `<worktree-path>/memory-bank/active/activeContext.md` shows `REFLECT COMPLETE`.
     - **Level 1:** `<worktree-path>/memory-bank/active/progress.md` shows `Level 1` and `<worktree-path>/memory-bank/active/.qa-validation-status` starts with `PASS`.
     - **Level 4:** Every milestone in `<worktree-path>/memory-bank/active/milestones.md` is `- [x]` and no sub-run is active (or the final sub-run just completed and `/niko` Step 2a advanced the last milestone to `- [x]`).
     - Proceed to **Step 5** for this milestone.

## Step 5: Execute Playbill DoD Workflow and Advance DAG

For each milestone whose worker has reached `/niko` completion:

1. **Load and Execute the DoD Workflow:** Load `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (where `<slug>` is the Playbill's `Workflow`, defaulting to `draft`) and execute its phases in order using the Playbill's effective `Slot Mappings`.
   - Record each DoD transition (`LocalReview round N/2`, `Harvested reflection`, `PR Opened: ...`, `Landing: ...`) in the coordinator's `memory-bank/active/progress.md`.
2. **Verify Reflection Harvest:** Confirm that the worker's reflection file(s) have been copied (or synthesized with `## What Was Built`, `## Key Decisions`, and `## Friction` sections for a standalone L1 worker) into the coordinator's `memory-bank/active/reflection/` before any worker archive or worktree removal deletes `<worktree-path>/memory-bank/active/`.
3. **Advance Coordinator Milestone and Loop:**
   1. Mark the completed milestone as `- [x]` in the coordinator's `memory-bank/active/milestones.md`.
   2. Update the coordinator's `memory-bank/active/activeContext.md` and `memory-bank/active/progress.md`, and commit: `chore: complete milestone <milestone-id> on <task-id>`.
   3. Return to **Step 3** to check whether completing this milestone unblocked the next wave of `- [ ]` milestones in the `Execution Order` DAG.

## Step 6: Capstone Archive and Worktree Teardown

When every milestone in the coordinator's `memory-bank/active/milestones.md` is `- [x]`:

1. **Remove Completed Worker Worktrees (Keep Branches):**
   - For each completed worker worktree, verify its working tree is clean (`git -C <worktree-path> --no-pager status --porcelain`), then remove the worktree directory without deleting its branch:
     ```bash
     git --no-pager worktree remove <worktree-path>
     ```
   - Never run `git branch -d` / `-D` or delete remote branches.
2. **Run Coordinator Capstone Archive:**
   - Load `.cursor/skills/shared/niko/references/level4/level4-archive.md` (via `/niko-archive`) in the coordinator checkout.
   - Inline all harvested reflections from `memory-bank/active/reflection/` into `memory-bank/archive/<category>/YYYYMMDD-<task-id>.md`, delete the coordinator's ephemeral `memory-bank/active/` files (including `milestones.md`), and commit `chore: archive <task-id> and clear memory bank`.
3. **Handle Aggregate Wave-Branch PR (When `Landing` is `wave-branch`):**
   - If the Playbill's `Landing` slot is `wave-branch`, invoke the `OpenPR` skill (`spec: non-draft`) on the coordinator's orchestration branch against `<base>` now that the coordinator's `memory-bank/active/` is clean.
4. **Report Wave Summary to Director:**
   - Print a summary table of all milestones, their complexity levels, pull request URLs (or `CLOSE_CANDIDATE` / `DEFERRED` outcomes), and landing statuses.
   - Inspect `git --no-pager diff --stat <base>..HEAD` on the coordinator's orchestration branch and recommend to the Director whether to open a pull request for the coordinator branch (to land the capstone archive in `memory-bank/archive/`) or leave the branch as an historical record.
