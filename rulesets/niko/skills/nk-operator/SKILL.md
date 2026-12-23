---
name: nk-operator
description: Operate multiple Niko tasks in parallel or sequence across isolated git worktrees, or drive a task hands-free through a pluggable Playbill Definition of Done workflow. Use when given a list of issues, tickets, or milestones to run across worktrees, or when asked to act as the Niko operator through a Playbill. Not for running a single task in-place in the current checkout with /niko.
---

# Pluggable Parallel Niko Operator

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Role Hierarchy and Hard Boundaries

| Tier | Who | Boundaries |
|---|---|---|
| **Director** | Caller of `/nk-operator` | Supplies tasks and Playbill, confirms the wave plan preview, and resolves escalated `BLOCKED`, `CLOSE_CANDIDATE`, or product-fork decisions. |
| **Operator** | **You** (the `/nk-operator` session) | Acts as the `🧑‍💻 operator` to every Worker. **Never edits product code or test files directly, and never deletes local or remote git branches.** |
| **Worker** | Subagent window inside an isolated git worktree | Executes `/niko*`, review, or PR skills inside its assigned worktree. |

## Subagent Dispatch Contract

**Never compete with a skill's own instructions when launching a subagent.**

1. **Open the prompt with the skill invocation:**
   - Initial kickoff: `Run /niko for <ticket-or-task-id>`
   - Next phase: `Run the /niko-build skill`, `Run the /niko-plan skill`, `Run the /niko-archive skill`
   - DoD slot skill: `Run /gh-open-pr (draft)`, `Run /gh-open-pr (non-draft)`, `Run /code-review`, `Run /slobac-audit on <test-dir> — context window: 200k tokens`
2. **Include only what the skill cannot read from disk:**
   - **Worktree boundary:** `Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.`
   - **Initial kickoff intent:** Pass the ticket/task identifier, `"Treat the task definition as approved intent"`, and `"If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence instead of opening a PR."`
   - **Rework disposition:** When invoking `/niko` on a completed worker for rework, state `rework` and pass the surviving findings or on-disk report path.
   - **Slot spec:** Pass caller arguments required by the slot skill (`draft` or `non-draft` for `/gh-open-pr`; target path and context-window budget for `/slobac-audit`).
3. **Omit everything else:** Do not paste ticket bodies the worker can read via `gh issue view`, do not list files to edit, do not paste TDD instructions, and do not include machine-local memory commands.
4. **Select the subagent model deliberately:** Pick a model suited to the task and ensure an adequate context-window budget for multi-agent audit skills.

~~~text
Work strictly in /path/to/worktree-issue-42 on branch feat/issue-42 (base branch: main); never edit /path/to/coordinator.
Run /niko for issue #42. Treat the issue description as approved intent. If investigation shows #42 is already resolved on main or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence.
~~~

## Playbill Resolution and Slot Catalog

A **Playbill** pairs a **DoD Workflow** `<slug>` with optional **Slot Overrides**:

- **Workflow resolution:** `Workflow: <slug>` loads `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (default: `draft`; shipped workflows: `draft`, `basic`; or an explicit workflow file path).
- **Slot overrides:** A Playbill may override any subset of slots. Unspecified slots use the selected workflow's default; slots not used by the selected workflow are ignored.

| Slot | Workflows | Default | Options |
|---|---|---|---|
| `LocalReview` | `draft`, `basic` | `none` | `none`, `/code-review`, `/slobac-audit`, `/ponytail-review`, or any review skill |
| `LocalReviewJudge` | `draft`, `basic` | `operator` | `operator`, `pass-through`, or any judge skill |
| `OpenPR` | `draft`, `basic` | `/gh-open-pr` | `/gh-open-pr`, `/github-open-a-pull-request-gh`, or any PR skill |
| `Landing` | `basic` | `none` | `none`, `auto-merge`, `serial-merge`, `wave-branch`, or any landing skill |

### Reusable Playbill Skill Format

A Director may pass Playbill settings inline (`/nk-operator #41 #42 — workflow: basic, LocalReview: /code-review`) or attach a Playbill skill (`disable-model-invocation: true`):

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
    Stopped -->|"Complete<br>(L2/L3 REFLECT COMPLETE |<br>L1 QA PASS | L4 all [x])"| S5[["Step 5: Execute Playbill DoD Workflow<br>(references/dod/<slug>-workflow.md)<br>+ mark [x]"]]:::dod
    S5 --> S3

    S3 -->|"All [x]"| S6(["Step 6: Remove worker worktrees (keep branches)<br>+ run /niko-archive in coordinator"]):::op
```

> Legend:
> - `:::dir` = Requires Director confirmation
> - `:::op` = Executed by the Operator in the coordinator checkout
> - `:::win` = Executed in a fresh Worker context window inside an isolated worktree
> - `:::dod` = Pluggable DoD workflow sub-process
> - Dashed edge = Wait for Director confirmation before continuing

## Step 0: Ensure Memory Bank and Detect Active State

1. Load `.cursor/rules/shared/niko/core/memory-bank-paths.mdc`. If any persistent file (`memory-bank/productContext.md`, `memory-bank/systemPatterns.md`, `memory-bank/techContext.md`) is missing in the coordinator checkout, initialize it via `.cursor/skills/shared/niko/references/core/memory-bank-init.md`, then read all three persistent files.
2. Check whether `memory-bank/active/milestones.md` exists in the coordinator checkout:
   - **Exists (Re-entry):** Read `memory-bank/active/projectbrief.md`, `memory-bank/active/milestones.md`, `memory-bank/active/activeContext.md`, and `memory-bank/active/progress.md`. Run `git --no-pager worktree list` and `gh pr list` to reconcile each active worktree's `memory-bank/active/` against `milestones.md` and `progress.md`, then resume at **Step 3**, **Step 4**, **Step 5**, or **Step 6**.
   - **Does not exist (Fresh Wave):** If a standalone task is active in `memory-bank/active/`, warn the Director and stop. Otherwise go to **Step 1**.

## Step 1: Clarify Intent, DAG, and Playbill

1. **Build the Execution Order DAG:** Inspect the tasks or tickets from the Director:
   - Place independent tasks as parallel roots.
   - Place tasks that depend on another task's output as downstream nodes.
   - Group two issues into one milestone **only** when they modify the exact same lines inseparably.
2. **Resolve Playbill and Verify Skills:**
   - Resolve `Workflow: <slug>` (default: `draft`) to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (or the custom path).
   - Read the workflow's `## Default Slot Mappings`, apply any Playbill `Slot Overrides`, and verify that the workflow file and every skill (`/<skill-name>`) in the effective slot table exist in the harness environment.
   - 🛑 If the workflow file or any configured skill is missing, stop and ask the Director before creating branches or worktrees.
3. **Confirm Preview with Director:** Present the wave preview (Milestones and DAG waves, Playbill `Workflow` and effective `Slot Mappings`, and target `<base>` branch) and wait for Director confirmation.

## Step 2: Plan Coordinator L4 Milestones

1. **Create or Switch to Coordinator Orchestration Branch:** Ensure the coordinator checkout is on an orchestration branch (`chore/wave-<task-id>`), not `<base>`.
2. **Write Coordinator Memory Bank Files:** Follow `.cursor/rules/shared/niko/memory-bank/active/milestones.mdc` and `.cursor/skills/shared/niko/references/level4/level4-plan.md`:
   - `memory-bank/active/projectbrief.md`: Record the wave scope, resolved Playbill, and `<base>` branch.
   - `memory-bank/active/milestones.md`: Write `# Milestones: <task-id>` (matching `* Task ID: <task-id>` in `tasks.md`), `## Cross-milestone invariants & constraints`, `## Execution Order` (optional Mermaid DAG plus `- [ ] Operate worker on <task-or-ticket> through Playbill DoD` checkboxes — no checkboxes elsewhere in the file), and `## Per-milestone done and risks`.
   - `memory-bank/active/tasks.md`, `memory-bank/active/activeContext.md`, and `memory-bank/active/progress.md`: Record `* Task ID: <task-id>`, `Level 4`, and advisory complexity estimates.
3. **Commit Coordinator Plan:** Stage `memory-bank/active/` and commit `chore: plan <task-id> wave milestones`.

## Step 3: Provision Worktrees for Unblocked DAG Milestones

1. Read `memory-bank/active/milestones.md` and select all unchecked `- [ ]` milestones whose DAG predecessors are `- [x]`.
   - If a ready milestone requires code from a predecessor whose pull request is not yet merged into `<base>`, either branch from the predecessor's completed branch or pause that DAG branch and notify the Director which pull request must merge first.
2. If all milestones in `milestones.md` are `- [x]`, go to **Step 6**.
3. For each ready milestone without a worktree:
   1. Run `git --no-pager fetch origin <base> && git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>`.
   2. Run any environment bootstrap in `memory-bank/techContext.md`.
   3. Record `<worktree-path>` and `<branch-name>` in the coordinator's `memory-bank/active/progress.md` and `memory-bank/active/activeContext.md`.

## Step 4: Drive Worker Windows Across Natural Niko Breakpoints

1. **Launch Initial Worker Window:** For each provisioned worktree in the current wave, spawn a Worker subagent window (`run_in_background: true` when parallel) per the **Subagent Dispatch Contract**.
2. **Handle Each Natural Stop:** When a Worker window returns, read `<worktree-path>/memory-bank/active/` (`activeContext.md`, `progress.md`, `.preflight-status`, `.qa-validation-status`, and `milestones.md` if present):
   - **`CLOSE_CANDIDATE` or `DEFERRED`:**
     - Verify the worker's evidence. If a ticket targets an unused production symbol that is still referenced by tests, instruct the worker to move the test-only symbol into the test suite and remove it from production code rather than closing without a PR.
     - Otherwise, log `CLOSE_CANDIDATE` or `DEFERRED` in the coordinator's `progress.md`, write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout, mark the milestone `- [x]` in `milestones.md`, and report to the Director.
   - **Routine in-flight breakpoint:** Spawn a **fresh Worker context window** in `<worktree-path>` with the next command:
     - L2/L3 `PREFLIGHT - COMPLETE` (`PASS` or `PASS WITH ADVISORY`) → `Run the /niko-build skill`
     - Worker L4 `PLAN - COMPLETE` (`PASS` or `PASS WITH ADVISORY`) or completed sub-milestone with unchecked sub-milestones remaining in `<worktree-path>/memory-bank/active/milestones.md` → `Run /niko`
     - Context window exhausted mid-phase → `Run the /nk-save skill` (if uncommitted work exists), then `Run /niko` in a fresh window
   - **Blocking breakpoint (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`):**
     - If the approved brief and codebase conventions resolve the question, pass that resolution in a fresh Worker window (`Run the /niko-plan skill — <guidance>`).
     - Otherwise, escalate to the Director with a one-paragraph diagnosis and your recommendation.
   - **Worker `/niko` Complete:**
     - **Level 1:** `<worktree-path>/memory-bank/active/progress.md` records `Level 1` and `.qa-validation-status` starts with `PASS`.
     - **Level 2 or Level 3:** `<worktree-path>/memory-bank/active/activeContext.md` records `REFLECT COMPLETE`.
     - **Level 4:** Every milestone in `<worktree-path>/memory-bank/active/milestones.md` is `- [x]` and no sub-run is active.
     - Go to **Step 5** for this milestone.

## Step 5: Execute Playbill DoD Workflow and Advance DAG

1. **Run DoD Workflow:** Load `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` and execute it using the effective `Slot Mappings`.
2. **Confirm Reflection Harvest:** Verify that the milestone's reflection file exists in the coordinator's `memory-bank/active/reflection/`.
3. **Advance Milestone:** Mark the milestone `- [x]` in the coordinator's `memory-bank/active/milestones.md`, update `activeContext.md` and `progress.md`, commit `chore: complete milestone <milestone-id> on <task-id>`, and return to **Step 3**.

## Step 6: Capstone Archive and Worktree Teardown

1. **Remove Worker Worktrees:** For each completed worker worktree, verify `git -C <worktree-path> --no-pager status --porcelain` is empty, then run `git --no-pager worktree remove <worktree-path>`. Never delete local or remote branches.
2. **Run Coordinator Capstone Archive:** Invoke `/niko-archive` in the coordinator checkout.
3. **Open Aggregate Wave PR (only when `Landing` is `wave-branch`):** Invoke the `OpenPR` skill (`spec: non-draft`) on the coordinator's orchestration branch against `<base>`.
4. **Report Wave Summary:** Print a summary table of all milestones, complexity levels, pull request URLs (or dispositions), and landing statuses, and recommend whether to open a pull request for the coordinator branch based on `git --no-pager diff --stat <base>..HEAD`.
