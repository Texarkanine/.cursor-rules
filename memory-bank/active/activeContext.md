# Active Context

## Current Task: niko-single-entrypoint-boundaries
**Phase:** PLAN - COMPLETE

## What Was Done
- Incorporated all three `FAIL (fixable)` findings and the single-gate-per-invocation advisory from the first Preflight pass into `memory-bank/active/tasks.md`:
  1. Excluded `Reflect -> Archive` from Step 6's generic boundary-crossing rule so post-Reflect completion stays governed by Step 2a (L4 sub-run) or Step 3a (explicit `rework` vs `archive` disposition, asking when bare `/niko` is invoked).
  2. Updated Step 6 to read the latest QA findings in `tasks.md` and `progress.md` when `activeContext.md` is `QA - COMPLETE (FAIL)` so `Build` (fixable) vs `Plan` (rearchitect) is selected before loading the target phase.
  3. Updated Step 2 and Step 6 L4 routing so milestone revision requests take precedence over a prior passing preflight, `PLAN - COMPLETE` always routes to a fresh `Preflight` regardless of any stale `.preflight-status`, and `Not started` requires `activeContext.md` at `PREFLIGHT - COMPLETE (PASS / PASS WITH ADVISORY)` with no revision request (or no `progress.md` between milestones).
  4. Added the entry-snapshot rule in Step 6 so each `/niko` invocation crosses at most one parked gate at entry, and ordinary workflow stops apply once the target phase begins executing.

## Next Step
- Commit revised plan and spawn Level 2 Preflight subagent (`Run the /niko-preflight skill`).
