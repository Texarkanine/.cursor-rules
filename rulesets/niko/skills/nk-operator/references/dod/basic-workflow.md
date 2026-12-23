# Basic Definition of Done Workflow

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Prerequisites

Confirm the worker worktree satisfies one of the following `/niko` completion states:

- **Level 1:** `memory-bank/active/progress.md` records `Level 1` and `memory-bank/active/.qa-validation-status` starts with `PASS`.
- **Level 2 or Level 3:** `memory-bank/active/activeContext.md` records `REFLECT COMPLETE`.
- **Level 4:** Every milestone in `memory-bank/active/milestones.md` is `- [x]` and no sub-run is active.

## Workflow Phases

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    B0(["Worker /niko Complete"]):::start --> B_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
    B_LR --> B_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
    B_LRJ -->|"Actionable issues<br>(round <= 2)"| B_RW["🐈 Worker Window:<br>Run the /niko skill (rework)"]:::niko
    B_RW --> B_LR
    B_LRJ -->|"Clean or LocalReview = none"| B_HA["🐱 Harvest Reflections<br>+ 🐈 Run the /niko-archive skill"]:::niko
    B_HA --> B_PR[["🔌 OpenPR<br>(spec: non-draft)"]]:::slot
    B_PR --> B_Land[["🔌 Landing<br>(default: none)"]]:::slot
    B_Land --> B_Done(["Done"]):::done
```

> Legend:
> - `🔌` = Pluggable Playbill slot
> - `🐱` = Executed by the Operator in the coordinator checkout
> - `🐈` = Executed in a fresh Worker context window inside the milestone's worktree
> - Solid edge = Autonomous transition driven by the Operator

## Default Slot Mappings

| Slot | Default | Options |
|---|---|---|
| `LocalReview` | `none` | `none`, `/code-review`, `/slobac-audit`, `/ponytail-review`, or any review skill |
| `LocalReviewJudge` | `operator` | `operator`, `pass-through`, or any judge skill |
| `OpenPR` | `/gh-open-pr` | `/gh-open-pr` (`spec: non-draft`), `/github-open-a-pull-request-gh`, or any PR skill |
| `Landing` | `none` | `none`, `auto-merge`, `serial-merge`, `wave-branch`, or any landing skill |

- If a configured skill is not installed in the harness environment, stop and ask the Director. Do not skip a configured slot.
- Record each `LocalReview` round (`LocalReview round N/2`) in the coordinator's `memory-bank/active/progress.md`.

## Phase Execution

### Step 1: Local Review

If `LocalReview` is `none`, go to **Step 2**.

Otherwise, execute up to **1 initial audit + 2 rework rounds**:

1. **Run `LocalReview`:** For each skill configured in `LocalReview`, spawn a fresh Worker window in the milestone's worktree (`Run the /<skill-name> skill`). When the skill accepts a target path or context-window budget (such as `/slobac-audit`), pass those arguments on the invocation line.
2. **Run `LocalReviewJudge`:**
   - **`operator`:** Evaluate each finding against three criteria: (a) factually valid, (b) worth fixing, and (c) in scope for the milestone. Log a one-line dismissal in the coordinator's `progress.md` for each rejected finding.
   - **`pass-through`:** Keep all findings (or the on-disk report path) without filtering.
   - **`/<judge-skill>`:** Spawn a fresh Worker window in the worktree (`Run the /<judge-skill> skill`) on the review output.
3. **Act on Findings:**
   - **No surviving findings:** Log `LocalReview clean` in the coordinator's `progress.md` and go to **Step 2**.
   - **Surviving findings and `round <= 2`:** Log `LocalReview round N/2` in the coordinator's `progress.md`. Spawn a fresh Worker window in the worktree (`Run the /niko skill` with `rework` disposition and the surviving findings or report path), drive the worker back to `/niko` completion, and repeat from **Step 1.1**.
   - **Surviving findings after 2 rework rounds:** 🛑 Stop this milestone and escalate `BLOCKED` to the Director with the remaining findings and a recommendation.

### Step 2: Archive

1. **Harvest Reflections:**
   - **L2, L3, or L4 worker:** Copy `memory-bank/active/reflection/reflection-*.md` from the worker's worktree into the coordinator's `memory-bank/active/reflection/`.
   - **Standalone L1 worker:** Write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `tasks.md`, `progress.md`, and `.qa-validation-status` using sections `## What Was Built`, `## Key Decisions`, and `## Friction`.
2. **Archive Worker Worktree:**
   - **L2, L3, L4, or L1 with an earlier cycle above Level 1:** Spawn a fresh Worker window in the milestone's worktree:
     ~~~text
     Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.
     Run the /niko-archive skill
     ~~~
   - **Standalone L1 (no cycle above Level 1):** In the worker's worktree, run `rm -rf memory-bank/active && git --no-pager add memory-bank/active && git --no-pager commit --no-gpg-sign -m "chore: clean up memory-bank/active after <task-id>"`.

### Step 3: Open Pull Request

If `Landing` is `wave-branch`, skip to **Step 4**.

Otherwise, spawn a fresh Worker window in the milestone's worktree to run the `OpenPR` skill with spec `non-draft`:

~~~text
Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
Run the /gh-open-pr skill (non-draft)
~~~

### Step 4: Landing

1. Execute the configured `Landing` option:
   - **`none` (default):** Leave the pull request open for the Director to review and merge. If a downstream milestone in `memory-bank/active/milestones.md` (`Execution Order` DAG) requires this milestone's changes on `<base>`, pause that dependent DAG branch and tell the Director which pull request must be merged before the dependent milestone can branch its worktree.
   - **`auto-merge`, `serial-merge`, or `wave-branch`:** Load `.cursor/skills/shared/nk-operator/references/landing/<mode>.md` and follow its procedure.
   - **`/<skill-name>`:** Verify `/<skill-name>` is installed in the harness environment (🛑 if missing, stop and ask the Director), then spawn a fresh Worker window in the milestone's worktree (`Run the /<skill-name> skill`) with the worktree boundary and pull request URL.
2. Record the pull request URL and landing status in the coordinator's `memory-bank/active/progress.md`.
3. Re-read `.cursor/skills/shared/nk-operator/references/wave-loop.md` and `memory-bank/active/milestones.md`, then return to `/nk-operator` Step 6.
