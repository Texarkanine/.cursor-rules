# Task: Pluggable Parallel Niko Operator

* Task ID: niko-parallel-operator
* Complexity: Level 3
* Type: feature

Design and build the pluggable parallel operation system for Niko workflows ([#119](https://github.com/Texarkanine/.cursor-rules/issues/119)), synthesizing the field learnings from Brave, Ox Alpha, Operator, Niko, and Tachi into a durable coordinator architecture with flat depth-1 context window dispatch, strict anti-overprompting subagent invocation, a slottable Post-QA / Pre-Reflect quality gate juncture, and a pluggable Definition of Done (DoD) with at least two concrete options at every plug-in juncture.

## Component Analysis

### Affected Components
- `rulesets/niko/skills/niko/SKILL.md`: Top-level `/niko` state router — evaluates `memory-bank/active/` (`milestones.md` for L4 vs. standalone vs. fresh) and routes to complexity analysis, resume, or milestone advancement.
- `rulesets/niko/skills/niko/references/level4/level4-workflow.md`, `level4-plan.md`, `level4-archive.md`: Level 4 milestone orchestration workflow, milestone decomposition/planning, and capstone archive synthesis.
- `rulesets/niko/niko/memory-bank/active/milestones.mdc` & `rulesets/niko/skills/niko-preflight/references/level4-preflight.md`: Format, invariants, Execution Order DAG, and preflight validation contract for `memory-bank/active/milestones.md`.
- `rulesets/niko/niko/core/memory-bank-paths.mdc`: Canonical registry of persistent and ephemeral memory-bank file locations and level workflow pointers.
- New/updated operator & plug-in skills/references under `rulesets/niko/skills/` and `rules/`: Coordinator workflow, Post-QA Quality Gate plug-in juncture + concrete options (including owned multi-window `/slobac-audit` and external/unowned `/code-review`), and Definition of Done (DoD) plug-in juncture + concrete options (`draft-reflect`, `open-archived`, `pr-stabilized` / `merge-main`, etc.).
- `rulesets/niko/README.md` & root `README.md`: User-facing documentation, workflow diagrams, and plug-in configuration reference.

### Cross-Module Dependencies
- Entrypoint (`niko` / operator skill) → `milestones.md` (`milestones.mdc` & `level4-preflight.md`): Any wave configuration persisted in `milestones.md` (such as selected Quality Gates, selected DoD, landing topology, or worktree/PR tracking) must not violate `level4-preflight.md` Check 2 ("The real checklist is the contiguous GFM checkbox list under Execution Order. Extra `- [ ]` / `- [x]` in Cross-milestone invariants or in Per-milestone done and risks are extra milestones: write `FAIL (blocking)`").
- Coordinator (depth 0) → Worker worktree phase skills (`niko`, `niko-plan`, `niko-preflight`, `niko-build`, `niko-qa`, quality gates, `niko-reflect`, `niko-archive`, DoD): Because harnesses enforce a depth-1 subagent spawning ceiling, subagents launched by the Coordinator cannot reliably spawn grandchildren (`Task` tool is absent in depth-1 subagents). Phase transitions that normally `==Spawn==>` a subagent must either be orchestrated by the depth-0 Coordinator across flat depth-1 windows or respect explicit window stop boundaries.
- Post-QA Quality Gates → `niko-qa` & `niko-reflect`: Quality gates slot in after `/niko-qa` writes `PASS` to `.qa-validation-status` and before `/niko-reflect` runs, so that any TDD remediation performed by a quality gate is verified and reflected upon in the milestone's single reflection document.
- Definition of Done (DoD) → `niko-reflect`, `niko-archive`, `pr-feedback-judge`, and ambient PR skills: DoD governs whether a PR is opened in Draft or Ready state, whether `/niko-archive` runs before PR creation or after review stabilization, whether async CI/review bots are awaited and triaged, and whether PRs are left open or serially landed with sibling worktree rebasing.

### Boundary Changes
- Extends the Niko ruleset surface (`rulesets/niko/`) with parallel multi-worktree orchestration, a Post-QA Quality Gate plug-in contract, and a Definition of Done plug-in contract.
- Must preserve existing solo L1–L4 `/niko` ergonomics and `ai-rizz` / `a16n` distribution contracts.

### Invariants & Constraints
- **Never compete with a skill's own instructions when launching a subagent:** Subagent dispatch prompts must open with the skill invocation the way a human would, providing only context the skill cannot read from disk (worktree path, target ticket/scope, and window stop boundary if needed) — never restating ticket bodies, file lists, TDD rules, or speculative negative guardrails.
- **Setup-agnostic memory:** Do not hardcode machine-local memory commands (`~/.optmem/memo`, `.summem/summem`) inside canonical Niko ruleset files; ambient workspace rules (`AGENTS.md`, `optmem.mdc`) govern session memory.
- **Coordinator never edits product code:** All code, test, and conflict-resolution edits happen inside isolated worker worktrees via dispatched worker windows; the coordinator checkout tracks only wave state and the capstone archive.
- **Branches are permanent:** Worktree directories are removed on teardown (`git worktree remove`), but local and remote git branches are never deleted by automation.
- **Canonical edits only:** Edit only `rules/` and `rulesets/`; never edit generated `.cursor/` or `.claude/` trees.

## Open Questions

- [x] **Pluggable Parallel Operator Architecture (Entrypoint, Flat Depth-1 Dispatch, Post-QA Quality Gate Slot, and Definition of Done Slot)** → Explored (Low Confidence — awaiting operator selection across 4 coupled design decisions; see `memory-bank/active/creative/creative-pluggable-parallel-operator.md`):
  - *Problem statement:* We need to lock down four interlocking architectural decisions before authoring prompts:
    1. **D1 — Entrypoint & L4 Relationship:** Should parallel worktree orchestration live directly inside upgraded Level 4 (`/niko` → L4 with worktree isolation), in a dedicated `/nk-operator` (or `/niko-operator`) skill that uses L4's `milestones.md` state machine on disk, or as a thin `/nk-operator` coordinator skill that drives L4 `milestones.md`?
    2. **D2 — Flat Depth-1 Window Dispatch vs. Standard Phase Transitions:** How does the coordinator keep subagent depth flat at 1 when L2/L3 `plan` and `build` phases normally try to `==Spawn==>` `/niko-preflight` and `/niko-qa` themselves, and when multi-agent quality gates like `/slobac-audit` internally spawn `scout`/`batch`/`cross-suite` subagents?
    3. **D3 — Post-QA / Pre-Reflect Quality Gate Slot & Options:** Where else (if anywhere) beyond Post-QA and DoD are plug-in junctures needed, how does the Post-QA Quality Gate slot invoke both owned multi-window skills (`/slobac-audit`) and unowned external skills (`/code-review`) without over-prompting, and should post-QA remediation re-trigger `/niko-qa` before `/niko-reflect`?
    4. **D4 — Pluggable Definition of Done (DoD) Slot & Options:** How should DoD options be structured (atomic preset skills vs. composable axes covering PR state, archive timing, async bot/CI review loop, and landing topology), which concrete DoD options ship out of the box (`draft-reflect`, `open-archived`, `pr-stabilized`, `merge-main`, `merge-l4`), and which one is the default?
  - *Why it's ambiguous:* The six [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field reports evolved from standalone `/nk-operator` playbooks (Tachi, Niko, Ox Alpha) to "L4 is already the operator" (Reflection, Brave), while introducing new constraints around pluggable quality gates after QA, multiple DoD termination states, and harness subagent recursion limits.
  - *Constraints:* Must ship with reasonable out-of-the-box defaults and ≥2 concrete options at every plug-in juncture; must obey the anti-overprompting contract; must remain 100% re-entrant on disk via `memory-bank/active/`; must pass `level4-preflight.md` and `make test`.
