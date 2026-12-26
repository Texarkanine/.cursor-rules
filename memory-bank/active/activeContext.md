# Active Context

## Current Task: nk-operator-feedback-1
**Phase:** PLAN - COMPLETE (revised after Preflight FAIL (fixable))

## What Was Done
- Incorporated all 6 must-fix findings and advisories from Preflight (`fe103bff-92a9-4e15-9ce0-4878abbc4382`) into `memory-bank/active/tasks.md`:
  1. Scoped quiet background-notification handling (harness-agnostic: no tool or XML tag names) to intermediate shells inside still-running Worker subagents so `ci-check`'s background CI wait notification resumes `ci-check.md` Step 2.
  2. Replaced `Run the /niko-build skill` with `Run the /niko skill` in `nk-operator/SKILL.md` Subagent Dispatch Contract item 1.
  3. Capped `OpenPR` post-rebase rework at 2 rounds (`OpenPR rework round N/2`) with a fresh `LocalReview` round counter per rework cycle and `BLOCKED` escalation.
  4. Added `"Treat the rework findings as approved intent"` to existing `LocalReview` rework dispatches in `basic-workflow.md` and `draft-workflow.md` Step 1.3.
  5. Made coordinator reflection harvesting append-safe when `reflection-<milestone-id>.md` already exists.
  6. Completed `ci-check.md` stop paths (`BLOCKED` logged in `progress.md` and excluded in `wave-loop.md` Step 4.1, bounded registration/completion wait, and external-app CI detection via `<base>` / prior PR checks), plus updated Mermaid flowcharts in `basic-workflow.md` and `draft-workflow.md`, keyed Intent Clarification `resume` on stopping at `/niko` Step 5, and removed `--no-gpg-sign` from `basic-workflow.md` and `wave-branch.md`.

## Next Step
- Commit revised plan (`chore: saving work before preflight phase`) and re-run `/niko-preflight` subagent.
