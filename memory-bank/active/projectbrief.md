# Project Brief

## User Story

As a developer or review tool working in a Niko-managed repository, I want the memory-bank rule definitions to clearly distinguish `memory-bank/active/projectbrief.md` (the canonical task specification) from `memory-bank/active/tasks.md` (the agent-authored implementation plan) and `memory-bank/active/creative/creative-[feature_name].md` (settled design decisions) so that downstream review and verification tools locate the operator-approved specification rather than validating the agent's implementation plan against itself.

## Use-Case(s)

### Locating the Task Specification During Review or Verification

An external code review agent, PR generator, or verification tool inspects `memory-bank-paths.mdc` (or the per-file `.mdc` rules) to identify which file defines the specification or intent of an in-flight change, and selects `memory-bank/active/projectbrief.md` rather than `memory-bank/active/tasks.md`.

## Requirements

1. In `rulesets/niko/niko/core/memory-bank-paths.mdc` under `## Ephemeral Files`:
   - Update `Project Brief File` (`memory-bank/active/projectbrief.md`) to state that it is the canonical task specification (operator-approved user story, requirements, constraints, and acceptance criteria) and should be used whenever a tool or reviewer asks for the spec or intent of the change.
   - Update `Tasks File` (`memory-bank/active/tasks.md`) to state that it is the agent-authored implementation plan and execution checklist (component analysis, TDD steps, and phase results) — the working plan, not the requirements specification.
   - Update `Creative Phase Docs` (`memory-bank/active/creative/creative-[feature_name].md`) to include a description noting it holds settled design decisions and scope tradeoffs for individual design questions resolved during planning.
2. In `rulesets/niko/niko/memory-bank/active/projectbrief.mdc` under `# Project Brief`:
   - Update the opening summary to state that it is the canonical specification for the current task (operator-approved user story, requirements, constraints, and acceptance criteria) and serves both as the "north star" guiding development and as the authoritative statement of intent when verifying or reviewing the change.
3. In `rulesets/niko/niko/memory-bank/active/tasks.mdc` under `# Tasks`:
   - Update the opening summary to state that it is the agent-authored implementation plan and active checklist (component analysis, invariants, test plan, and step-by-step build tasks) recording how the agent plans to build and verify the task, and point to `memory-bank/active/projectbrief.md` as holding the upstream specification.

## Constraints

1. Edit only the canonical source files under `rulesets/niko/`; never edit generated copies under `.cursor/` or `.claude/`.
2. Keep the changes surgical and restricted to the three specified rule files and line ranges.

## Acceptance Criteria

1. `rulesets/niko/niko/core/memory-bank-paths.mdc`, `rulesets/niko/niko/memory-bank/active/projectbrief.mdc`, and `rulesets/niko/niko/memory-bank/active/tasks.mdc` contain the updated role declarations.
2. `make test` passes with no regressions.
