---
name: nk-operator
description: Niko Memory Bank System - Parallel Multi-Task & Playbill Operator
---

# Pluggable Parallel Niko Operator

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Role Hierarchy and Hard Boundaries

| Tier | Who | Boundaries |
|---|---|---|
| **Director** | Caller of `/nk-operator` | Supplies established external tasks/tickets (GitHub issues, pull requests, Jira tickets, etc.) and Playbill, confirms the wave plan preview, and resolves escalated `BLOCKED`, `CLOSE_CANDIDATE`, `DEFERRED`, or product-fork decisions. |
| **Operator** | **You** (the `/nk-operator` session) | Acts as the `🧑‍💻 operator` to every Worker. **Never edits product code or test files directly, and never deletes local or remote git branches.** |
| **Worker** | Subagent window inside an isolated git worktree | Executes `/niko*`, review, or PR skills inside its assigned worktree (supporting Level 1, Level 2, Level 3, and Level 4 tasks). |

## Subagent Dispatch Contract

**Never compete with a skill's own instructions when launching a subagent.**

1. **Open the prompt with the skill invocation:**
   - Initial kickoff: `Run the /niko skill for <ticket-or-task-id>`
   - Next phase: `Run the /niko skill`, `Run the /niko-plan skill`, `Run the /niko-archive skill`
   - DoD slot skill: `Run the /gh-open-pr skill (draft)`, `Run the /gh-open-pr skill (non-draft)`, `Run the /code-review skill`, `Run the /slobac-audit skill on <test-dir> — context window: 200k tokens`
2. **Include only what the worker cannot discover for itself:**
   - **Worktree boundary:** `Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.`
   - **Initial kickoff intent:** Pass the external ticket/task identifier (plus any handling color from the Director), `"Treat the task definition as approved intent"`, and `"If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence. Do not open a pull request during /niko."`
   - **Rework disposition:** When invoking `/niko` on a worker for rework, state `rework`, pass `"Treat the rework findings as approved intent"`, and include the surviving findings or on-disk report path.
   - **Slot spec:** Pass caller arguments required by the slot skill (`draft` or `non-draft` for `/gh-open-pr`; target path and context-window budget for `/slobac-audit`).
3. **Omit everything else:** The worker has the same filesystem, git history, CLIs (`gh`, `acli`), and MCP tools as the Operator. Do not paste ticket bodies the worker can fetch for itself, do not list files to edit, and do not paste TDD instructions.
4. **Select the subagent model deliberately:** Pick a model suited to the task and ensure an adequate context-window budget for multi-agent audit skills.

~~~text
Work strictly in /path/to/worktree-issue-42 on branch feat/issue-42 (base branch: main); never edit /path/to/coordinator.
Run the /niko skill for issue #42. Treat the issue description as approved intent. If investigation shows #42 is already resolved on main or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence. Do not open a pull request during /niko.
~~~

## Playbill Resolution and Slot Catalog

A **Playbill** pairs a **DoD Workflow** with optional **Slot Overrides** (passed inline by the Director or via an attached Playbill skill authored from `.cursor/skills/shared/nk-operator/assets/playbill-skill-template.md`):

- **Workflow resolution:** `Workflow` resolves to a concrete `<workflow-path>` (`draft` (default) → `.cursor/skills/shared/nk-operator/references/dod/draft-workflow.md`; `basic` → `.cursor/skills/shared/nk-operator/references/dod/basic-workflow.md`; or an explicit custom workflow file path).
- **Slot overrides:** A Playbill may override any subset of slots. Unspecified slots use the selected workflow's default; slots not used by the selected workflow are ignored.

| Slot | Workflows | Default | Options |
|---|---|---|---|
| `LocalReview` | `draft`, `basic` | `none` | `none`, `/code-review`, `/slobac-audit`, `/ponytail-review`, or any review skill |
| `LocalReviewJudge` | `draft`, `basic` | `operator` | `operator`, `pass-through`, or any judge skill |
| `OpenPR` | `draft`, `basic` | `/gh-open-pr` | `/gh-open-pr`, `/github-open-a-pull-request-gh` (draft workflows), or any PR skill |
| `Landing` | `basic` | `none` | `none`, `ci-check`, `auto-merge`, `serial-merge`, `wave-branch` (`.cursor/skills/shared/nk-operator/references/landing/<mode>.md`), or any `/<skill-name>` |

## Step 0: Ensure Memory Bank

Before entering the workflow, ensure the memory bank exists in the coordinator checkout.

```
Load: .cursor/rules/shared/niko/core/memory-bank-paths.mdc
```

If any persistent file (`productContext.md`, `systemPatterns.md`, `techContext.md`) does not exist, initialize immediately by loading `.cursor/skills/shared/niko/references/core/memory-bank-init.md` and following its instructions.

Otherwise, read the following files:

- `memory-bank/productContext.md`
- `memory-bank/systemPatterns.md`
- `memory-bank/techContext.md`

Then, proceed to the workflow phases.

## Workflow Phases

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef win fill:#f3e5f5,stroke:#7b1fa2;
    classDef dod fill:#fff3e0,stroke:#ef6c00;

    S0(("🐱 Step 0:<br>Ensure Memory Bank")):::op --> S1{"🐱 Step 1:<br>Detect Active<br>State"}:::op
    S1 -->|"L4 Wave"| Resume["🐱 Reconcile milestones.md, progress.md,<br>git worktree list #amp; gh pr list"]:::op
    S1 -->|"Standalone"| Warn("⚠️ STOP:<br>Standalone task in-progress"):::dir
    S1 -->|"Fresh"| S2["🧑‍💻 Step 2: Clarify Wave #amp; Playbill<br>(verify workflow #amp; slot skills exist;<br>confirm Preview with Director)"]:::dir
    S2 -.-> S3["🐱 Step 3: Plan Milestones<br>(write projectbrief.md, milestones.md DAG,<br>tasks.md, activeContext.md, progress.md)"]:::op

    S3 --> S4{"🐱 Step 4: Unblocked [ ]<br>milestones in DAG?"}:::op
    Resume --> S4

    S4 -->|"Yes (provision worktrees)"| S5["🐈 Step 5: Drive Worker Windows<br>Run the /niko skill through natural breakpoints"]:::win
    S5 --> Stopped{"🐱 Worker state at<br>natural stop?"}:::op
    Stopped -->|"In-flight breakpoint"| S5
    Stopped -->|"CLOSE_CANDIDATE /<br>BLOCKED / DEFERRED"| S4
    Stopped -->|"Complete<br>(L1 / L2 / L3 / L4)"| S6[["🔌 Step 6: Execute DoD Workflow<br>(resolved path in projectbrief.md)<br>+ mark [x]"]]:::dod
    S6 --> S4

    S4 -.->|"Blocked on merge /<br>BLOCKED / DEFERRED"| Wait["🧑‍💻 Wait for prerequisite merge<br>or Director disposition"]:::dir
    Wait -.-> S4
    S4 -->|"All [x]"| S7(["🐱 Step 7: Capstone Archive<br>(remove worktrees + run /niko-archive)"]):::op
```

> Legend:
> - `🐱` = Executed by the Operator in the coordinator checkout
> - `🐈` = Executed in a fresh Worker context window inside an isolated worktree
> - `🔌` = Pluggable Playbill DoD workflow (resolved path in `projectbrief.md`)
> - `🧑‍💻` = Requires Director confirmation or input
> - Solid edge = Autonomous transition driven by the Operator
> - Dashed edge = Wait for Director confirmation before continuing

## How to Navigate

The flowchart above and the step definitions form a single contract. The flowchart is the **authoritative routing map** — it shows every legal path through the workflow. The step definitions explain **how to evaluate conditions and execute procedures** at each node.

To execute `/nk-operator`:

1. Begin at **Step 1**, whose definition is below.
2. **Decision node**: the definition describes what to evaluate and what each outcome means. Your evaluation result maps to one of the labeled edges leaving that node. Follow it to the next step.
3. **Action node**: the definition describes a procedure to execute. When complete, follow the outgoing edge to the next step.
4. Repeat from (2).
5. **Terminal nodes** (`⚠️ STOP`, `Step 7: Capstone Archive`) mean stop — do not continue.

---

## Step 1: Detect Active State

List the files in `memory-bank/active/`. Exactly one of three states applies:

1. `milestones.md` exists → **L4 Wave**:
   - Read `memory-bank/active/projectbrief.md`, `memory-bank/active/milestones.md`, `memory-bank/active/activeContext.md`, and `memory-bank/active/progress.md`.
   - Run `git --no-pager worktree list` and `gh pr list` to reconcile each active worktree's `memory-bank/active/` against `milestones.md` and `progress.md`.
   - Load `.cursor/skills/shared/nk-operator/references/wave-loop.md` and resume at **Step 4**, **Step 5**, **Step 6**, or **Step 7**.
2. All four core ephemeral files exist (`projectbrief.md`, `activeContext.md`, `tasks.md`, `progress.md`) but no `milestones.md` → **Standalone** → ⚠️ Warn the Director that a standalone task is in-progress in the coordinator checkout and stop.
3. Neither condition is met → **Fresh** → Step 2.

## Step 2: Clarify Wave and Playbill

1. **Build the Execution Order DAG:** Inspect the tasks or tickets from the Director:
   - Every milestone must reference an established task definition outside the current chat (GitHub issue, pull request, Jira ticket, etc.) that workers can fetch for themselves. 🛑 If the Director provides task definitions only in chat with no external ticket or artifact, stop and direct them to use regular `/niko` or create tickets first.
   - Place independent tasks as parallel roots.
   - Place tasks that depend on another task's output as downstream nodes.
   - Group two issues into one milestone **only** when they modify the exact same lines inseparably.
2. **Resolve Playbill and Verify Skills:**
   - Resolve `Workflow` to its concrete `<workflow-path>`, read `<workflow-path>`'s `## Default Slot Mappings`, apply any Playbill `Slot Overrides`, and verify that `<workflow-path>` and every skill (`/<skill-name>`) in the effective slot table exist in the harness environment and support the workflow's required slot specs (for example, `basic` and `Landing: ci-check` require an `OpenPR` skill that supports `non-draft` pull requests and updating an existing pull request, and `Landing: wave-branch` requires all milestones in the wave to be independent roots since milestones only merge into `<base>` at Step 7).
   - 🛑 If `<workflow-path>` or any configured skill is missing or incompatible with the wave/workflow, stop and ask the Director before creating branches or worktrees.
3. **Confirm Preview with Director:** Present the wave preview (Milestones and DAG waves, Playbill `<workflow-path>` and effective `Slot Mappings`, and target `<base>` branch) and wait for Director confirmation.

## Step 3: Plan Milestones

1. **Ensure Coordinator Branch:** If the coordinator checkout is on `<base>`, create and switch to `chore/wave-<task-id>`; otherwise stay on the current branch.
2. **Write Coordinator Memory Bank Files:** Follow `.cursor/rules/shared/niko/memory-bank/active/milestones.mdc` and `.cursor/skills/shared/niko/references/level4/level4-plan.md`:
   - `memory-bank/active/projectbrief.md`: Record the wave scope, resolved `<workflow-path>` and effective `Slot Mappings`, and `<base>` branch.
   - `memory-bank/active/milestones.md`: Write `# Milestones: <task-id>` (matching `* Task ID: <task-id>` in `tasks.md`), `## Cross-milestone invariants & constraints`, `## Execution Order` (optional Mermaid DAG plus `- [ ] Operate worker on <task-or-ticket> through Playbill DoD` checkboxes — no checkboxes elsewhere in the file), and `## Per-milestone done and risks`. While vanilla `/niko` L4 forbids nesting L4 sub-milestones in the same checkout (the recursive base-case), `/nk-operator` isolates each milestone in its own worker git worktree with its own `<worktree-path>/memory-bank/active/` and therefore allows worker tasks to classify and run as Level 1, Level 2, Level 3, or Level 4.
   - `memory-bank/active/tasks.md`, `memory-bank/active/activeContext.md`, and `memory-bank/active/progress.md`: Record `* Task ID: <task-id>`, `Level 4`, and advisory complexity estimates.
3. **Commit and Enter Wave Loop:** Stage `memory-bank/active/`, commit `chore: plan <task-id> wave milestones`, load `.cursor/skills/shared/nk-operator/references/wave-loop.md`, and proceed to **Step 4**.
