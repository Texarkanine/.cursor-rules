---
name: niko
description: Niko Memory Bank System - Niko Phase - Initialization & Entry Point
---

# Niko Phase - Initialization & Entry Point

`/niko` is the single entry point for the Niko system. It initializes the memory bank, detects current state, and routes to the appropriate workflow.

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Step 0: Ensure Memory Bank

Before entering the state machine, ensure the memory bank exists.

```
Load: .cursor/rules/shared/niko/core/memory-bank-paths.mdc
```

If any persistent file (`productContext.md`, `systemPatterns.md`, `techContext.md`) does not exist, initialize immediately by loading `.cursor/skills/shared/niko/references/core/memory-bank-init.md` and following its instructions.

If the user's only input was to initialize the memory bank, you are done — exit and do nothing else. Otherwise, read the following files:

- `memory-bank/productContext.md`
- `memory-bank/systemPatterns.md`
- `memory-bank/techContext.md`

Then, proceed to the state machine.

## State Machine

```mermaid
flowchart TD
    S0(("Step 0:<br>Ensure Memory Bank"))
    S1{"Step 1:<br>Detect Active<br>State"}
    S4{"Step 4:<br>Check for<br>User Input"}

    S0 --> S1
    S1 -->|"L4"| S2
    S1 -->|"Standalone"| S3
    S1 -->|"Fresh"| S4

    subgraph L4["L4 Re-entry"]
        S2{"Step 2:<br>Assess L4<br>Sub-run"}
        S2a["Step 2a:<br>Advance L4<br>Milestone"]

        S2 -->|"Complete"| S2a
    end

    subgraph Standalone["Standalone Re-entry"]
        S3{"Step 3:<br>Assess Standalone<br>Task"}
        S3a{"Step 3a:<br>Determine<br>Disposition"}
        S3b["Step 3b:<br>Clear Stale<br>State"]
        S3c{"Step 3c:<br>Check for<br>Conflicting Input"}

        S3 -->|"Incomplete"| S3c
        S3 -->|"Complete"| S3a
        S3a -.->|"Rework"| S3b
    end

    
    S2 -->|"All done"| S3a
    S2a -->|"All done"| S3a
    S3a -.->|"Archive"| Archive

    
    
    S2 -->|"Not started"| Classify
    S2a -->|"Milestones remain"| Classify
    S3b --> Classify
    S4 -->|"Has input"| S5

    S5["Step 5:<br>Clarify Intent"] --> Classify

    S2 -->|"In-progress"| Resume
    S2 -->|"Conflicting<br>input"| Warn
    S3c -->|"No input or<br>in-task guidance"| Resume

    S3c -->|"Conflicting<br>input"| Warn

    
    
    S4 -->|"No input"| Done

    subgraph "End States" 
        Archive[/"🧑‍💻 /niko-archive"/]
        Warn("⚠️ STOP:<br>Work in-progress")
        Resume("Step 6:<br>Resume Workflow")
        Classify("Step 7:<br>Classify Complexity")
        Done("Done")
    end
```

> Legend:
> - 🧑‍💻 = Phase initiated by operator (`/niko` or explicit phase command)
> - Solid edge = Transition does not require operator input
> - Dashed edge = Transition requires operator input (supplied alongside `/niko` or asked of the operator)

## How to Navigate

The flowchart above and the step definitions below form a single contract. The flowchart is the **authoritative routing map** — it shows every legal path through the state machine. The step definitions explain **how to evaluate conditions and execute procedures** at each node.

To execute `/niko`:

1. Begin at **Step 1**, whose definition is below.
2. **Decision node**: the definition describes what to evaluate and what each outcome means. Your evaluation result maps to one of the labeled edges leaving that node. Follow it to the next step.
3. **Action node**: the definition describes a procedure to execute. When complete, follow the outgoing edge to the next step.
4. Repeat from (2).
5. **Terminal nodes** (`Done`, `⚠️ STOP`) mean stop — do not continue.

Lettered sub-steps (2a, 3a, 3b, 3c) belong to their parent step's subgraph. While inside a subgraph, your next step is another sub-step or a top-level step — the edges make this explicit.

---

## Step 1: Detect Active State

List the files in `memory-bank/active/`. Exactly one of three states applies:

1. `milestones.md` exists → **L4** → Step 2
2. All four core ephemeral files exist (`projectbrief.md`, `activeContext.md`, `tasks.md`, `progress.md`) but no `milestones.md` → **Standalone** → Step 3
3. Neither condition is met → **Fresh** → Step 4

## Step 2: Assess L4 Sub-run

Read 

- `memory-bank/active/milestones.md`
- `memory-bank/active/projectbrief.md` (if present)
- `memory-bank/active/activeContext.md` (if present)
- `memory-bank/active/progress.md` (if present)
- `memory-bank/active/.preflight-status` (if present)
- `memory-bank/active/.qa-validation-status` (if present)

Determine which state applies:

1. **All done**: every milestone in `milestones.md` is already `- [x]` and no sub-run is in progress (`tasks.md`, `activeContext.md`, and `progress.md` are absent). → Step 3a
2. **Conflicting input**: user input provided alongside `/niko` introduces a user story outside `projectbrief.md`, asks to abandon the project, or passes a post-completion `archive` or `rework` disposition when the final milestone is not yet complete (either more than one unchecked `- [ ]` milestone remains in `milestones.md`, or the single remaining milestone's sub-run is not yet complete). Revisions to the current plan or phase are in-task guidance, not conflicting input. → ⚠️ Warn the operator that work is in-progress (or milestones remain) and confirm how to proceed before modifying any files. STOP and wait.
3. **No input or in-task guidance**: if the operator provided in-task guidance or milestone-plan revisions alongside `/niko` (other than a final-milestone `rework` or `archive` disposition that Step 3a will consume after Step 2a checks off the last milestone), record the guidance in `memory-bank/active/projectbrief.md` and, when not entering Step 2a, in `memory-bank/active/activeContext.md` (plus `memory-bank/active/creative/` and `memory-bank/active/tasks.md` if resolving an open question). Then evaluate:
   - **Complete**: `activeContext.md` shows `REFLECT COMPLETE`, or the sub-run's complexity (from `progress.md`) is Level 1 and `.qa-validation-status` shows `PASS`. → Step 2a
   - **Not started**: unchecked `- [ ]` milestones remain in `milestones.md`, and either `progress.md` does not exist or the `**Complexity:**` field in `progress.md` is `Level 4` with `activeContext.md` at `PREFLIGHT - COMPLETE (PASS)` or `PREFLIGHT - COMPLETE (PASS WITH ADVISORY)` and no milestone-plan revision requested alongside `/niko`. → Step 7
   - **In-progress**: a sub-run is active, or the `**Complexity:**` field in `progress.md` is `Level 4` and the L4 plan is not yet approved (`COMPLEXITY-ANALYSIS - COMPLETE`, `PLAN - IN-PROGRESS`, `PLAN - COMPLETE`, `PREFLIGHT - COMPLETE (FAIL ...)`, or the operator requested milestone-plan revisions at `review plan`). → Step 6

### Step 2a: Advance L4 Milestone

1. Mark the completed sub-run's milestone as `- [x]` in `milestones.md`.
2. Delete sub-run ephemeral files from `memory-bank/active/`:
    - **Delete** all of the following that exist: `tasks.md`, `activeContext.md`, `progress.md`, `creative/`, `troubleshooting/`, `.qa-validation-status`, `.preflight-status`
    - **Preserve:** `milestones.md`, `projectbrief.md`, `reflection/`
3. Re-read `milestones.md`:
    - Every milestone is `- [x]` → **All done** → Step 3a
    - Unchecked milestones remain → **Milestones remain** → Step 7

## Step 3: Assess Standalone Task

Read 

- `memory-bank/active/activeContext.md`
- `memory-bank/active/progress.md` (if present)
- `memory-bank/active/.qa-validation-status` (if present)

Determine which state applies:

1. **Complete**: `activeContext.md` shows `REFLECT COMPLETE`, or the task's complexity (from `progress.md`) is Level 1 and `.qa-validation-status` shows `PASS`. → Step 3a
2. **Incomplete**: task is in-progress but not yet complete. → Step 3c

### Step 3a: Determine Disposition

The previous task is complete but not yet archived. If the operator already specified **rework** or **archive** alongside `/niko`, use that disposition directly; otherwise, ask the operator (**rework** or **archive?**) and STOP and wait for their response.

- **Archive** → If `milestones.md` exists or any cycle in `progress.md` (including the current one) was classified above Level 1, load `.cursor/skills/shared/niko-archive/SKILL.md` and follow its instructions. Otherwise (standalone task where every cycle was Level 1), delete `memory-bank/active/` and commit `chore: clean up memory-bank/active after [task-id]`.
- **Rework** → If rework context (PR feedback, reviewer comments, specific issues) was not already provided alongside `/niko`, gather it from the operator. → Step 3b

### Step 3b: Clear Stale State

1. Record rework initiation:
   - When `milestones.md` exists: append `- [ ] Rework: <concise summary>` to the checklist under `## Execution Order` in `milestones.md`, append a matching `### Rework: <concise summary>` Done and Risks block under `## Per-milestone done and risks`, and delete any leftover `progress.md` and `creative/` from `memory-bank/active/`.
   - When `milestones.md` does not exist: append rework initiation, the operator's feedback, and the current complexity level to `progress.md`.
2. Append a **Rework** section to `projectbrief.md` (preserve the original brief above).
3. Delete from `memory-bank/active/` all of the following that exist: `tasks.md`, `activeContext.md`, `troubleshooting/`, `.qa-validation-status`, `.preflight-status`.
4. Commit: `chore: initiating rework on [task-id]`

→ Step 7

### Step 3c: Check for Conflicting Input

A standalone task is incomplete. Evaluate any input provided alongside the `/niko` invocation against `memory-bank/active/projectbrief.md`. Input is conflicting if it introduces a user story outside `projectbrief.md`, asks to abandon the task, or passes a post-completion `archive` or `rework` disposition on unfinished work (revisions or feedback for the current plan or phase are in-task guidance):

1. **Conflicting input** → ⚠️ Warn the operator that work is in-progress (and must be completed before archiving/reworking, or explicitly abandoned before starting new work). STOP and wait.
2. **No input or in-task guidance** → If guidance was provided, record it in `memory-bank/active/projectbrief.md` and `memory-bank/active/activeContext.md` (and in the relevant `memory-bank/active/creative/` document and `memory-bank/active/tasks.md` if resolving an open question). → Step 6

## Step 4: Check for User Input

No work is in-flight. Evaluate whether the user provided task input alongside the `/niko` invocation:

1. **Has input** → Step 5
2. **No input** → Done (nothing to do; exit)

## Step 5: Clarify Intent

```
Load: .cursor/skills/shared/niko/references/core/intent-clarification.md
```

Follow the instructions to validate the user's intent. Once the user approves the restatement, proceed to Step 7.

## Step 6: Resume Workflow

Read `progress.md` for the `**Complexity:**` field, `activeContext.md` for the `**Phase:**` field, `tasks.md`, and `.preflight-status` and `.qa-validation-status` (if present).

Snapshot the phase recorded in `activeContext.md` at entry. This `/niko` invocation authorizes crossing at most one parked outbound transition from that entry snapshot; once the selected target phase starts executing in this turn, ordinary workflow stops apply (even if the same phase or result recurs later in the turn). Do not stop at entry to ask the operator to run `/niko-plan` or `/niko-build`.

Load the appropriate level-specific workflow and execute the target phase for the entry snapshot via its Phase Mappings:

- Phase not marked `COMPLETE` (for example `IN-PROGRESS` or a mid-phase `/nk-save` checkpoint) → resume that phase in place.
- `COMPLEXITY-ANALYSIS - COMPLETE` → `Build` (Level 1) or `Plan` (Level 2, 3, 4).
- `CREATIVE - COMPLETE` (or `Plan` paused on a Low Confidence open question) → `Plan` (when resumed via bare `/niko` with no new guidance, treat the recommendation recorded in the creative document's `**Low-Confidence Result**` as the operator's direction, or ask the operator if none is recorded).
- `PLAN - COMPLETE` → `Preflight` (regardless of any prior `.preflight-status`).
- `PREFLIGHT - COMPLETE` → read the first line of `.preflight-status`: `FAIL (fixable)` or `FAIL (blocking)` routes to `Plan` (when `FAIL (blocking)` is resumed via bare `/niko` with no new guidance, treat the recommendation in `.preflight-status` as the operator's direction); `PASS` or `PASS WITH ADVISORY` routes to `Build` (Level 2 or Level 3) or `Plan` (Level 4 when entered via Step 2 with operator milestone-plan revisions).
- `BUILD - COMPLETE` → `QA`.
- `QA - COMPLETE (PASS)` (Level 2 or Level 3 paused before Reflect) → `Reflect`.
- `QA - COMPLETE (FAIL)` → for Level 1, `Build`; for Level 2 or Level 3, read the latest QA findings in `tasks.md` and `progress.md` to run `Build` (`FAIL (fixable)`) or `Plan` (`FAIL (rearchitect)`).

Level-specific workflows:

- Level 1: `.cursor/skills/shared/niko/references/level1/level1-workflow.md`
- Level 2: `.cursor/skills/shared/niko/references/level2/level2-workflow.md`
- Level 3: `.cursor/skills/shared/niko/references/level3/level3-workflow.md`
- Level 4: `.cursor/skills/shared/niko/references/level4/level4-workflow.md`

## Step 7: Classify Complexity

```
Load: .cursor/skills/shared/niko/references/core/complexity-analysis.md
```

Follow the instructions to determine the complexity level. Complexity analysis will populate the memory bank's ephemeral files and guide you to the next step.
