# Project Brief

## User Story

As a developer operating Niko across repositories and issue queues, I want a pluggable, durable entrypoint and workflow for running multiple Niko tasks in parallel across isolated git worktrees so that I can orchestrate waves of independent or sequenced tasks without context rot, harness recursion failures, over-prompting, or hardcoded repository-specific quality/PR flows.

## Use-Case(s)

### Use-Case 1: Multi-Task Issue Wave with Configurable Definition of Done

An operator invokes Niko with a wave of issues/tickets (independent and/or dependency-ordered). A coordinator session manages the wave from its own durable on-disk state (`memory-bank/active/milestones.md`), provisions isolated worker git worktrees per task, dispatches flat depth-1 fresh context windows per phase using minimal skill-first prompts, runs configured post-QA quality gates, and drives each task to the chosen Definition of Done (e.g., draft PR waiting after Reflect, open PR waiting after Archive, or open PR with automated CI/review-bot stabilization, archive, and serial landing/rebase).

### Use-Case 2: Slottable Post-QA Quality Gates (Owned and External Skills)

Before a worker transitions from a passing `/niko-qa` into `/niko-reflect` and PR creation, the workflow can slot in repository- or operator-selected quality gates — whether multi-window skills owned by this ecosystem (such as `/slobac-audit` discovery + remediation) or external skills neither owned nor shipped by this repo (such as Claude Code's `/code-review`).

### Use-Case 3: Mid-Wave Context Exhaustion and Re-Entry

When a coordinator window or any worker window exhausts its context budget or terminates mid-wave, opening a fresh session and invoking the entrypoint resumes from on-disk state (`memory-bank/active/` in the coordinator worktree and each worker worktree) without losing wave progress, reclassifying in-flight tasks, or inventing a second parallel tracking format.

## Requirements

1. **Synthesize [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field learnings around Brave:** Anchor on Brave's architecture (reusing L4 as the durable coordinator state machine, flat depth-1 fresh context windows per phase, and isolated worker worktrees) while preserving key operational lessons from Tachi, Niko, Operator, and Ox Alpha (worktree isolation, branch preservation, memory wake/skip boundaries across tiers, warm vs. fresh window tradeoffs on PR feedback, serial landing/rebase discipline, lockfile/shared-file ownership, and close-without-PR dispositions for invalid issues).
2. **Anti-overprompting & human-like skill invocation:** When launching any subagent, open directly with the skill invocation the way a human (and existing `/niko-preflight` / `/niko-qa` phase transitions) would. Pass only the worktree location, memory wake/skip rule, target, and stop boundary. Never restate ticket bodies, file lists, workflow tutorials, or speculative negative guardrails that short-circuit discovery or compete with the skill's own instructions.
3. **Pluggable architecture with ≥2 options per juncture:**
   - Identify and design every necessary plug-in juncture across the workflow (including post-QA / pre-Reflect quality gates and the Definition of Done governing PR creation, draft/open state, async CI/review-bot follow-up, archiving timing, and landing topology).
   - Provide sensible default behavior out of the gate and ship at least two concrete options at every plug-in juncture, including support for slotting external/unowned quality-gate skills (e.g., `/code-review`).
4. **Thorough design and visual exploration before authoring:** Explore, visualize, and lock down all open design questions (entrypoint & L4 relationship, plug-in junctures and composition mechanics, subagent dispatch & anti-overprompting contract, and DoD/PR-lifecycle variants) before authoring production prompts.
5. **Niko prompt craftsmanship:** Study git history and Stockroom history for how existing Niko prompts were hand-crafted. Author all rules, skills, and references in accordance with `/prompt-authoring`, `/illustrate-complexity`, `/style-asd-ste100`, `/style-orwell-6`, and `/style-iso-24495` (including decompression keys where appropriate), ensuring every word, repetition, diagram, emoji, and omission is deliberate.

## Constraints

1. Edit only canonical sources under `rules/` and `rulesets/` — never edit generated copies under `.cursor/` or `.claude/`.
2. Maintain `ai-rizz` and `a16n` compatibility and pass all repository checks (`make test`, symlink targets, README internal links, REUSE licensing if new files require it).
3. Respect single-level subagent recursion limits common across agent harnesses (coordinator -> depth-1 subagent window).

## Acceptance Criteria

1. All architectural and plug-in juncture design questions are explored, visualized, and locked with operator approval via Creative phase artifacts before prompt authoring begins.
2. The resulting ruleset/skill changes implement the approved parallel/L4 operator architecture, anti-overprompting subagent launch contract, and pluggable junctures with at least two concrete options per juncture.
3. All prompts and diagrams adhere to `/prompt-authoring`, `/illustrate-complexity`, and the target writing styles (`/style-asd-ste100`, `/style-orwell-6`, `/style-iso-24495`).
4. Repository verification (`make test`) passes cleanly.
