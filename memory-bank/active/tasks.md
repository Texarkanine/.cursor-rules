# Task: Pluggable Parallel Niko Operator

* Task ID: niko-parallel-operator
* Complexity: Level 3
* Type: feature

Design and build `/nk-operator` — the pluggable parallel operation system for Niko workflows ([#119](https://github.com/Texarkanine/.cursor-rules/issues/119)) — synthesizing the field learnings from Brave, Ox Alpha, Operator, Niko, and Tachi into a durable coordinator architecture with natural-breakpoint context window dispatch, strict anti-overprompting subagent invocation, a slottable Quality Gate ("Polish") juncture that feeds into `/niko rework`, and a pluggable Definition of Done (DoD) defaulting to Draft PR in Reflect state.

## Component Analysis

### Affected Components
- `rulesets/niko/skills/nk-operator/SKILL.md`: The `/nk-operator` wave coordinator skill — manages durable wave state on disk, provisions isolated worker git worktrees, dispatches fresh context windows at natural Niko breakpoints using minimal skill-first prompts, orchestrates Slot 1 (Polish / Quality Gate) via `/niko rework`, and executes Slot 2 (Definition of Done).
- `rulesets/niko/skills/nk-operator/references/`: On-demand plug-in profiles for Slot 1 (`polish/review-rework.md`, `polish/slobac-rework.md`) and Slot 2 (`dod/draft-reflect.md` [Default], `dod/open-reflect.md`, `dod/open-archived.md`, `dod/draft-archived.md`, `dod/merge-main.md`), plus the fallback PR template (`default-pr-template.md`).
- `rulesets/niko/skills/pr-feedback-judge`: Symlink (`../../../rules/pr-feedback-judge`) bundling `/pr-feedback-judge` into the `niko` ruleset for PR review stabilization loops.
- `rulesets/niko/README.md`: Documentation of `/nk-operator`, its plug-in slots (Polish & DoD), and shipped options.

### Cross-Module Dependencies
- `/nk-operator` → `memory-bank/active/milestones.md` (and `level4-plan.md` / `level4-archive.md`): Coordinator wave state lives in the coordinator checkout's `memory-bank/active/` (`milestones.md`, `projectbrief.md`, `activeContext.md`, `progress.md`), while each worker operates in its own isolated git worktree with its own `memory-bank/active/`.
- `/nk-operator` → `/niko` Step 3 (`Assess Standalone Task` / `Rework`): Slot 1 (Polish) and PR-feedback rework both invoke `/niko rework to fix ...` in a fresh worker window. In `rulesets/niko/skills/niko/SKILL.md`, Step 3a (`Rework`) requires the task to be in the `Complete` state (`REFLECT COMPLETE` for L2+, or `QA PASS` for L1).
- `/nk-operator` → `rules/pr-feedback-judge/SKILL.md`: Used when a DoD includes PR review stabilization (`open-reflect` with review loop, `merge-main`).

### Boundary Changes
- Adds `nk-operator` (and `pr-feedback-judge` symlink) to `rulesets/niko/skills/`.
- Leaves `level{1,2,3,4}-workflow.md` untouched so solo `/niko` and worker `/niko` runs behave identically.

### Invariants & Constraints
- **Never compete with a skill's own instructions when launching a subagent:** Subagent dispatch prompts open with the skill invocation the way a human would, passing only worktree path, target ticket/scope, and stop boundary if needed.
- **Setup-agnostic memory:** Do not hardcode machine-local memory commands (`~/.optmem/memo`, `.summem/summem`) inside canonical Niko ruleset files.
- **Coordinator never edits product code:** All code, test, and conflict-resolution edits happen inside isolated worker worktrees via dispatched worker windows.
- **Branches are permanent:** Worktree directories are removed on teardown (`git worktree remove`), but local and remote git branches are never deleted by automation.
- **Canonical edits only:** Edit only `rules/` and `rulesets/`; never edit generated `.cursor/` or `.claude/` trees.

## Open Questions

- [x] **Pluggable Parallel Operator Architecture (D1–D4)** → Resolved by operator direction (see `memory-bank/active/creative/creative-pluggable-parallel-operator.md`):
  - **D1:** Use `/nk-operator` in the `nk-*` namespace (distinct from `niko-*` core loop; allows L4 tasks inside a worker worktree to run standard L4 without recursion).
  - **D2:** Do not modify `level{1,2,3,4}-workflow.md`; trust natural Niko breakpoints and start a fresh context window whenever a worker stops.
  - **D3:** Slot 1 (Quality Gate / "Polish") runs adversarial review/audit skills (e.g. `/code-review`, `/slobac-audit`, `/txrk9-basic-pr-review`) and feeds surviving findings into `/niko rework to fix ...`.
  - **D4:** Default DoD is **Draft PR in Reflect state (`draft-reflect`)**, shipped alongside Open PR in Reflect state, Archived + Open PR, Archived + Draft PR, and Serial Merge to Base.
- [ ] **Naming, Role Vocabulary, Plug-In Packaging, and Polish Timing (`M1` vs `M2`)** → Explored (awaiting operator confirmation; see `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`):
  - *Problem statement:* Confirm (1) `/nk-operator` name and `Operator` / `you (Coordinator)` / `Worker` role vocabulary, (2) packaging built-in Polish & DoD options as on-demand reference files under `nk-operator/references/` vs. top-level `/nk-*` skills, and (3) running Slot 1 ("Polish") at the natural `REFLECT COMPLETE` stop (**Path M1**, where `/niko rework` works natively without editing `/niko/SKILL.md` or fighting the solid `QA -> Reflect` edge) vs. forcing a stop before Reflect (**Path M2**, which requires widening `/niko/SKILL.md` Step 3 so `/niko rework` doesn't error with `Work in-progress`).
