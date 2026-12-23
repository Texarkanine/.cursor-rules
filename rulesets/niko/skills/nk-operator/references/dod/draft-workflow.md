# Draft Definition of Done Workflow

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

The `draft` Definition of Done (DoD) workflow is the default Playbill workflow for `/nk-operator`. It optionally runs a pre-PR local review loop in the worker's worktree, harvests the worker's reflection(s) into the coordinator checkout while preserving `memory-bank/active/` on the worker branch, and opens a **draft** pull request for the Director to inspect.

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

    D0(["Worker /niko Complete"]):::start --> D_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
    D_LR --> D_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
    D_LRJ -->|"Actionable issues<br>(round <= 2)"| D_RW["🐈 Worker Window:<br>/niko rework"]:::niko
    D_RW --> D_LR
    D_LRJ -->|"Clean or LocalReview = none"| D_HR["Harvest reflection(s) to coordinator<br>(keep worker active/ intact)"]:::niko
    D_HR --> D_PR[["🔌 OpenPR<br>(spec: draft)"]]:::slot
    D_PR --> D_Done(["Done (Draft PR Open)"]):::done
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
| `OpenPR` | `/gh-open-pr` | 1. `/gh-open-pr` — bundled PR skill (`spec: draft`): fetches `origin/<base>`, rebases under TDD, resolves the PR template, and opens a draft pull request.<br>2. `/github-open-a-pull-request-gh` — legacy draft-only PR skill.<br>3. Any custom PR-opening skill. |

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

### Step 2: Harvest Worker Reflections

Copy the worker's reflection document(s) into the coordinator checkout so the coordinator's capstone `/niko-archive` has every milestone's retrospective on disk:

- **Level 2, Level 3, or Level 4 worker:** Copy `memory-bank/active/reflection/reflection-*.md` from the worker's worktree into the coordinator's `memory-bank/active/reflection/` (prefixing or disambiguating filenames by milestone if needed).
- **Standalone Level 1 worker (no `reflection/` file generated by L1 workflow):** Synthesize `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator's `memory-bank/active/reflection/` from the worker's `tasks.md`, `progress.md`, and `.qa-validation-status` using three concise sections: `## What Was Built`, `## Key Decisions`, and `## Friction`.
- **Preserve Worker Active State:** In the `draft` workflow, leave `memory-bank/active/` intact on the worker branch so the branch remains ready for follow-up `/niko` rework after Director review.

### Step 3: Open Draft Pull Request

Spawn a fresh worker window in the milestone's worktree to invoke the `OpenPR` skill with spec `draft`:

~~~text
Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
Run /gh-open-pr (draft)
~~~

### Step 4: Record and Stop

Record the opened Draft PR URL in the coordinator's `memory-bank/active/progress.md` and return control to `/nk-operator` Step 5 to mark the milestone `- [x]` in the coordinator's `memory-bank/active/milestones.md`.
