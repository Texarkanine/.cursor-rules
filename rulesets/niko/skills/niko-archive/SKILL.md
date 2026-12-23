---
name: niko-archive
description: Niko Memory Bank System - Archive Phase - Task Archiving & Cleanup
---

# Archive Phase - Task Archiving & Cleanup

This command creates a self-contained archive document for the completed task, inlines all ephemeral content, clears task-specific files from the memory bank, and commits everything. Archive depth scales with complexity level - this file routes to the appropriate level-specific archive document.

## Step 1: Load Memory Bank Files

Read:
- `memory-bank/active/milestones.md` (if present)
- `memory-bank/active/tasks.md` (if present)
- `memory-bank/active/activeContext.md` (if present)
- `memory-bank/active/progress.md` (if present)

The task is every cycle `progress.md` records, reworks included. `tasks.md` and `activeContext.md` hold only the latest cycle. After `/niko` Step 2a completes the final sub-run of a Level 4 task, `tasks.md`, `activeContext.md`, and `progress.md` may already be absent while `milestones.md`, `projectbrief.md`, and `reflection/` remain.

## Step 2: Determine Complexity Level

If `memory-bank/active/milestones.md` exists, the task's complexity level is Level 4.

Otherwise, the task's complexity level is the highest level any of its cycles was classified at. A rework can lower the `**Complexity:**` header, so the header alone is not enough.

If `memory-bank/active/milestones.md` does not exist and either no complexity level is set or `memory-bank/active/progress.md` does not exist: 🛑 STOP! It doesn't make sense to archive before a task has been completed.

Ask the operator for clarification, and wait for their instructions. You're done for now.

## Step 3: Route to Level-Specific Archive

Load the appropriate complexity level-specific Niko workflow file, then use its Phase Mappings to execute the Archive phase.
