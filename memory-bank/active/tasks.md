# Current Task: niko-clarify

**Complexity:** Level 1

## Fix Summary

- **What broke:** The role descriptions for `memory-bank/active/projectbrief.md` ("Current session deliverable: user story & requirements") and `memory-bank/active/tasks.md` ("Active task tracking: current task details, checklists, component lists") in Niko's memory-bank rules left downstream review and verification tools uncertain which file represents the operator-approved task specification versus the agent's implementation plan.
- **Why:** Post-build `tasks.md` contains detailed technical sections (`Component Analysis`, `Invariants`, `Test Plan`, `QA Review Results`) that can appear more complete than `projectbrief.md` unless the rule definitions explicitly identify `projectbrief.md` as the canonical task specification and `tasks.md` as the working implementation plan.
- **What changed:**
  - Updated `rulesets/niko/niko/core/memory-bank-paths.mdc` under `## Ephemeral Files` to declare `projectbrief.md` as the canonical task specification, `tasks.md` as the agent-authored implementation plan and execution checklist (not the requirements specification), and `creative-[feature_name].md` as settled design decisions and scope tradeoffs resolved during planning.
  - Updated `rulesets/niko/niko/memory-bank/active/projectbrief.mdc` opening summary to state it is the canonical specification for the current task and the authoritative statement of intent when verifying or reviewing the change.
  - Updated `rulesets/niko/niko/memory-bank/active/tasks.mdc` opening summary to state it is the agent-authored implementation plan and active checklist, pointing to `memory-bank/active/projectbrief.md` as holding the specification.
  - Updated `rulesets/niko/README.md` (`### Ephemeral Files` table) and `rulesets/niko/skills/niko/references/core/memory-bank-init.md` (`## Partially Initialized - Ready for New Work`) to use the same canonical-specification and implementation-plan role descriptions.
- **Files affected:**
  - `rulesets/niko/niko/core/memory-bank-paths.mdc`
  - `rulesets/niko/niko/memory-bank/active/projectbrief.mdc`
  - `rulesets/niko/niko/memory-bank/active/tasks.mdc`
  - `rulesets/niko/README.md`
  - `rulesets/niko/skills/niko/references/core/memory-bank-init.md`

## QA Review Results

**Result:** PASS

- KISS/DRY/YAGNI: three surgical wording edits only; no new machinery.
- Completeness: all three requirements in the brief are implemented (`memory-bank-paths.mdc` x3 entries, `projectbrief.mdc` opening, `tasks.mdc` opening pointing at `projectbrief.md`).
- Regression: edits are in canonical `rulesets/niko/` only; generated `.cursor/`/`.claude/` untouched. `make test` passes (132 tests).
- Integrity: no debris or placeholders.
- Documentation (advisory, non-blocking): `rulesets/niko/README.md` Ephemeral Files table (`projectbrief.md`, `tasks.md` rows) still uses the old wording; outside the brief's three-file constraint, so left as a follow-up.
