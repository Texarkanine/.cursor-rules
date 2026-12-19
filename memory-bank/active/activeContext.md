# Active Context

## Current Task: niko-parallel-operator
**Phase:** PLAN - COMPLETE (REVISION 4)

## What Was Done
- Updated `memory-bank/active/projectbrief.md` and `memory-bank/active/tasks.md` to resolve the single `FAIL (fixable)` finding and integrate the advisories from Preflight Run 3 (`d6442763-104e-42b3-81b5-b5aa790d7407`):
  1. **L1–L3 Milestone Scoping & Level 4 Worker Guard:** Enforced that wave milestones are L1–L3 scoped (matching `milestones.mdc`). If a worker classifies its task as Level 4, the Operator halts that worker before DoD and escalates to the Director to split it into L1–L3 wave milestones. Added the same guard to each DoD workflow's `## Prerequisites`.
  2. **`wave-branch` Landing & Aggregate PR Ordering:** Specified that `wave-branch` merges archived worker branches (with no `memory-bank/active/` files) into the coordinator's orchestration branch, and opens the single aggregate PR *after* Step 6's capstone `/niko-archive` deletes the coordinator's `memory-bank/active/`.
  3. **`software-factory` Diagram & Durable Round Counters:** Added `RequiredChecks` to the `WF4` Mermaid diagram and specified logging DoD stage transitions and rework/CI round counters to the coordinator's `progress.md` so round caps survive context exhaustion.
  4. **Acceptance Criterion 2 Wording:** Clarified "at least two concrete shipped or supported options at every plug-in slot" in `projectbrief.md`.

## Next Step
- Commit changes (`chore: saving work before preflight phase`) and spawn a verification subagent to run `/niko-preflight`.
