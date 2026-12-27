# Current Task: niko-single-entrypoint-boundaries

**Complexity:** Level 1

## Fix Summary

- **What broke / why**:
  1. `rulesets/niko/skills/niko/SKILL.md` replaced `Archive[/"🧑‍💻 /niko-archive"/]` with `Archive("Archive Task")` in `subgraph "End States"`, hiding the actual `/niko-archive` command name from the state-machine diagram instead of matching `level2-workflow.md`, `level3-workflow.md`, and `level4-workflow.md` (`🧑‍💻 = Phase initiated by operator (/niko or explicit phase command)`).
  2. `rulesets/niko/skills/niko/references/level2/level2-workflow.md` and `rulesets/niko/skills/niko/references/level3/level3-workflow.md` named `niko/SKILL.md`'s internal step numbers (`Step 6`, `Step 2a or Step 3a`) in prose, creating a cross-file drift hazard.
- **What changed**:
  1. Restored `Archive[/"🧑‍💻 /niko-archive"/]` and added `- 🧑‍💻 = Phase initiated by operator (/niko or explicit phase command)` to the legend in `rulesets/niko/skills/niko/SKILL.md` while keeping `🧑‍💻 /niko-archive` out of `How to Navigate` item 5's stop list and keeping Step 3a executing archive on `/niko archive`.
  2. Removed the `Step 6` and `Step 2a or Step 3a` step numbers from `level2-workflow.md` and `level3-workflow.md` (`When /niko resumes a task already parked at an in-progress boundary at turn entry ... (except Reflect -> Archive):`).
- **Files affected**:
  - `rulesets/niko/skills/niko/SKILL.md`
  - `rulesets/niko/skills/niko/references/level2/level2-workflow.md`
  - `rulesets/niko/skills/niko/references/level3/level3-workflow.md`

## Status

- [x] Build complete
- [x] QA complete — PASS

## QA Findings

- The diagram names `/niko-archive` and explains operator initiation. Only `Done` and `⚠️ STOP` halt navigation. On a completed task, bare `/niko` asks for disposition and `/niko archive` executes it directly.
- Both Level 2 and Level 3 workflows drop the step numbers, preserve the stop on arrival and resume on re-entry, and exclude `Reflect -> Archive` from automatic resume. The plan inputs, consent paragraphs, and nine Spawn instructions remain intact.
- Advisory: `git diff --check 35066ce..661b763` flags a trailing blank line only in `progress.md`. This does not affect the prompts. The canonical diff is clean and `make test` passed.
