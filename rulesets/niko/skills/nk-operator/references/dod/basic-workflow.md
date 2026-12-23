# Basic Definition of Done Workflow

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

The `basic` Definition of Done (DoD) workflow takes a completed worker task through an optional pre-PR local review loop, harvests its reflection(s) into the coordinator checkout, runs `/niko-archive` in the worker's worktree so `memory-bank/active/` is clean on the worker branch, opens a **non-draft (ready)** pull request, and executes the `Landing` slot.

## Prerequisites

Verify that the worker task in its isolated worktree has reached `/niko` completion under one of the three level-specific completion signals:

1. **Level 2 or Level 3:** `memory-bank/active/activeContext.md` records `REFLECT COMPLETE`.
2. **Level 1:** `memory-bank/active/progress.md` records `Level 1` and `memory-bank/active/.qa-validation-status` begins with `PASS`.
3. **Level 4:** Every milestone in the worker worktree's `memory-bank/active/milestones.md` is checked (`- [x]`) and no sub-run is in progress.

## Workflow Phases

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    B0(["Worker /niko Complete"]):::start --> B_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
    B_LR --> B_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
    B_LRJ -->|"Actionable issues<br>(round <= 2)"| B_RW["🐈 Worker Window:<br>/niko rework"]:::niko
    B_RW --> B_LR
    B_LRJ -->|"Clean or LocalReview = none"| B_HA["Harvest reflection(s) to coordinator<br>+ 🐈 Worker /niko-archive"]:::niko
    B_HA --> B_PR[["🔌 OpenPR<br>(spec: non-draft)"]]:::slot
    B_PR --> B_Land[["🔌 Landing<br>(default: none)"]]:::slot
    B_Land --> B_Done(["Done"]):::done
```

> Legend:
> - `🔌` = Pluggable Playbill slot (resolved from Playbill `Slot Overrides` or the workflow's default below)
> - `🐈` = Executed in a fresh Worker context window inside the milestone's worktree
> - Solid edge = Autonomous transition driven by the Operator

## Default Slot Mappings

| Slot | Default | Concrete Shipped or Supported Options |
|---|---|---|
| `LocalReview` | `none` | 1. `none` — skip pre-PR local review.<br>2. `/code-review` — single-window adversarial code review.<br>3. `/slobac-audit` — two-window test suite smell audit writing `.slobac/<run-id>/audit.md`.<br>4. `/ponytail-review` — over-engineering review, or any custom review skill (or list of skills). |
| `LocalReviewJudge` | `operator` | 1. `operator` — filtered Operator LLM judgment: evaluate `LocalReview` findings against *Valid? Worth fixing? In scope?* and pass only surviving defects to `/niko` rework.<br>2. `pass-through` — direct rework: pass all `LocalReview` findings or the saved report path directly to `/niko` rework without filtering.<br>3. Any custom local-findings judge skill. |
| `OpenPR` | `/gh-open-pr` | 1. `/gh-open-pr` — bundled PR skill (`spec: non-draft`): fetches `origin/<base>`, rebases under TDD, resolves the PR template, and opens or promotes a ready pull request.<br>2. `/github-open-a-pull-request-gh` — legacy draft-only PR skill (followed by `gh pr ready` when used in `basic`).<br>3. Any custom PR-opening skill. |
| `Landing` | `none` | 1. `none` — leave the verified, archived pull request open for the Director to merge.<br>2. `auto-merge` — enable `gh pr merge <pr> --auto --squash --delete-branch=false` and rebase on sibling conflict.<br>3. `serial-merge` — serially squash-merge one ready pull request at a time into `<base>` and rebase remaining active worktrees.<br>4. `wave-branch` — merge completed, archived worker branches into the coordinator's orchestration branch for one aggregate pull request after capstone archive, or any custom landing skill. |

- **Missing-Skill Guard:** Before executing any slot bound to a skill (`/<skill-name>`), verify that the skill is available in the harness environment. 🛑 If a configured skill is missing, halt immediately and ask the Director how to proceed — never silently skip a configured slot.
- **Durable Round Logging:** Log every `LocalReview` round (`LocalReview round N/2`) and the resulting disposition in the coordinator's `memory-bank/active/progress.md` so re-entry never resets the rework cap.

## Phase Execution

### Step 1: Local Review Loop

If `LocalReview` is `none`, proceed directly to **Step 2**.

Otherwise, run up to **1 initial audit + 2 rework rounds** (tracked in the coordinator's `memory-bank/active/progress.md` as `LocalReview round N/2`):

1. **Dispatch Local Review Window:** For each skill configured in `LocalReview`, spawn a fresh worker window in the milestone's worktree whose prompt opens with the skill invocation (`Run /<skill-name>`).
   - For multi-window report-writing audit skills such as `/slobac-audit` that spawn internal subagents and write an on-disk report, select an appropriate model and pass the target test directory and context-window budget in the invocation (for example, `Run /slobac-audit on tests/ — context window: 200k tokens`) so discovery completes and writes `.slobac/<run-id>/audit.md` in its own dedicated window.
2. **Evaluate Findings via `LocalReviewJudge`:**
   - **`operator` (default):** Read the review output or on-disk audit report and evaluate each finding against three questions: (a) *Is the defect factually valid in this codebase?*, (b) *Is it worth fixing rather than pedantic noise?*, and (c) *Is it within this milestone's scope?* Record a one-line dismissal rationale in the coordinator's `progress.md` for any rejected finding.
   - **`pass-through`:** Treat all findings (or the on-disk report path such as `.slobac/<run-id>/audit.md`) as surviving defects without filtering.
   - **Custom judge skill (`/<judge-skill>`):** Spawn a fresh window in the worktree to invoke `/<judge-skill>` on the review output.
3. **Branch on Surviving Defects:**
   - **Zero surviving defects:** Log `LocalReview clean` in the coordinator's `progress.md` and proceed to **Step 2**.
   - **Surviving defects and `round <= 2`:** Increment the round counter in the coordinator's `progress.md` (`LocalReview round N/2`), spawn a fresh worker window in the worktree to run `/niko` with `rework` disposition and the surviving findings (or report file path), drive the worker back to `/niko` completion across its natural breakpoints, and return to **Step 1.1**.
   - **Surviving defects after 2 rework rounds:** 🛑 Halt this milestone and escalate `BLOCKED` to the Director with the remaining findings and a recommended course of action.

### Step 2: Harvest Worker Reflections and Archive

1. **Harvest Reflections into Coordinator First:** Before archiving the worker worktree (which deletes the worker's `memory-bank/active/` directory), copy the worker's reflection file(s) into the coordinator's `memory-bank/active/reflection/`:
   - **Level 2, Level 3, or Level 4 worker:** Copy `memory-bank/active/reflection/reflection-*.md` from the worker's worktree into the coordinator's `memory-bank/active/reflection/`.
   - **Standalone Level 1 worker (where no cycle in `progress.md` was classified above Level 1):** Synthesize `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `tasks.md`, `progress.md`, and `.qa-validation-status` using three concise sections: `## What Was Built`, `## Key Decisions`, and `## Friction`.
2. **Archive the Worker Worktree:**
   - **Level 2, Level 3, Level 4, or any Level 1 task with an earlier cycle classified above Level 1:** Spawn a fresh worker window in the milestone's worktree to run `/niko-archive`:
     ~~~text
     Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.
     Run the /niko-archive skill
     ~~~
   - **Standalone Level 1 task (no cycle in `progress.md` classified above Level 1):** Per `level1-workflow.md` Wrap-Up, delete the ephemeral files in the worker's `memory-bank/active/` (`projectbrief.md`, `activeContext.md`, `tasks.md`, `progress.md`, `.qa-validation-status`, `.preflight-status`, `troubleshooting/`) and commit `chore: clean up memory-bank/active after <task-id>` in the worker's worktree.

### Step 3: Open Ready Pull Request

If `Landing` is `wave-branch`, skip opening a per-milestone pull request here (`landing-modes.md` merges the archived worker branch into the coordinator's orchestration branch and opens one aggregate pull request after the wave's capstone archive).

Otherwise, spawn a fresh worker window in the milestone's worktree to invoke the `OpenPR` skill with spec `non-draft`:

~~~text
Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
Run /gh-open-pr (non-draft)
~~~

### Step 4: Execute Landing Slot

Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`, execute the configured `Landing` mode (default: `none`), record the pull request URL and landing state in the coordinator's `memory-bank/active/progress.md`, and return control to `/nk-operator` Step 5 to mark the milestone `- [x]` in the coordinator's `memory-bank/active/milestones.md`.
