---
task_id: niko-parallel-operator
complexity_level: 3
date: 2026-12-24
status: completed
---

# TASK ARCHIVE: Pluggable Parallel Niko Operator (`/nk-operator`)

## SUMMARY

Designed, built, and refined `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), its phase-split wave execution loop (`references/wave-loop.md`), its open-ended Playbill Definition of Done architecture (`references/dod/{draft,basic}-workflow.md`, `references/landing/{auto-merge,serial-merge,wave-branch}.md`, `assets/playbill-skill-template.md`), the bundled `/gh-open-pr` skill (`rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/gh-open-pr` symlink), and foundational Level 4 rework and archive routing in `rulesets/niko/skills/niko/SKILL.md` and `rulesets/niko/skills/niko-archive/SKILL.md`.

## REQUIREMENTS

1. **Synthesize [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field learnings:** Combine standard Level 4 `milestones.md` DAG state tracking, fresh context windows at natural breakpoints, and skill-first prompting from Brave with the operational lessons from Tachi, Niko, Operator, and Ox Alpha (worktree isolation, permanent branches, setup-agnostic memory, base-branch rebase reconciliation, and `CLOSE_CANDIDATE` / `DEFERRED` pre-build dispositions).
2. **Three-tier hierarchy (`Director` → `Operator` → `Worker`) & anti-overprompting contract:**
   - The caller of `/nk-operator` is the **Director**; the `/nk-operator` session is the **Operator** (`🧑‍💻`); the subagent in an isolated git worktree is the **Worker**.
   - Require established external task definitions (GitHub issues, pull requests, Jira tickets, etc.) that workers can fetch for themselves; inline-only chat task definitions are rejected in favor of regular `/niko`.
   - Never compete with a skill's own instructions when launching a subagent: open with the worktree boundary and `Run the /<skill-name> skill`, passing only what the worker cannot discover for itself.
3. **Foundational L4 completion, rework, and archive support (L1–L4 workers):**
   - Route an all-`[x]` Level 4 task in `rulesets/niko/skills/niko/SKILL.md` (`Step 2` and `Step 2a`) to `Step 3a: Determine Disposition` (**Archive** or **Rework**) and fold the `milestones.md` rework procedure into `Step 3b: Clear Stale State` with zero new flowchart nodes, while keeping `rulesets/niko/niko/memory-bank/active/milestones.mdc` at zero diff against `main`.
   - Identify `memory-bank/active/milestones.md` presence as Level 4 in `rulesets/niko/skills/niko-archive/SKILL.md` (`Step 2`).
   - Allow workers in isolated worktrees to classify and run at any complexity level (Level 1, Level 2, Level 3, or Level 4).
4. **Open-ended `Playbill` architecture (`DoD Workflows` × `Slot Overrides`) with ≥2 options per juncture:**
   - Resolve `Workflow` to a concrete `<workflow-path>` once during Playbill resolution in `nk-operator/SKILL.md` (`draft` default → `references/dod/draft-workflow.md`; `basic` → `references/dod/basic-workflow.md`; or a custom workflow file path) and persist `<workflow-path>` and effective `Slot Mappings` in `memory-bank/active/projectbrief.md`.
   - Author `rules/gh-open-pr/SKILL.md` (and symlink `rulesets/niko/skills/gh-open-pr`) as the default `OpenPR` skill supporting idempotent `draft` (default) and `non-draft` pull requests with base-branch rebase hygiene, while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
   - Ship on-demand landing mode references (`references/landing/{auto-merge,serial-merge,wave-branch}.md`) and reusable Playbill template (`assets/playbill-skill-template.md`).

## IMPLEMENTATION

### Creative Phase Decisions (Inlined)

1. **D1 — Entrypoint, Role Hierarchy & L4 Bookkeeping (`creative-pluggable-parallel-operator.md`, `creative-naming-and-plugin-packaging.md`):**
   - Selected `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`) under the `nk-*` outer-orchestration namespace with the three-tier hierarchy **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
   - Used standard Level 4 bookkeeping (`projectbrief.md` + `milestones.md`) in the coordinator checkout on an orchestration branch (`chore/wave-<task-id>`), where each milestone operates a worker in an isolated git worktree (`git worktree add -b <branch-name> <worktree-path> origin/<base>`) and parallel waves emerge naturally from unblocked `- [ ]` nodes in `milestones.md`'s `Execution Order` DAG.
2. **D2 — Natural Breakpoints, L1–L4 Worker Support & Phase-Split Wave Loop:**
   - Left `level{1,2,3,4}-workflow.md` untouched so workers run to their natural terminal stops and start a fresh context window at each stop.
   - Separated one-time startup and planning (`nk-operator/SKILL.md`, Steps 0–3) from the recurring wave execution loop (`references/wave-loop.md`, Steps 4–7), and had `draft-workflow.md` and `basic-workflow.md` Step 4 re-read `wave-loop.md` and `milestones.md` before continuing at `Step 6.2` so the Operator's hard boundaries and 2-line dispatch template stay anchored at the bottom of context across 12–20 milestones.
   - Required worker worktrees to branch strictly from `origin/<base>` (never from unmerged predecessor branches), clearing any inherited `memory-bank/active/` on worktree creation and recording initial Worker launches in the coordinator's `progress.md` / `activeContext.md`.
3. **D3 & D4 — Open-Ended Playbill Architecture, Curated `draft` & `basic` DoD Workflows, and `/gh-open-pr`:**
   - Defined a **Playbill** as pairing a DoD workflow (`draft`, `basic`, or a custom workflow path) with non-strict **Slot Overrides** (`LocalReview`, `LocalReviewJudge`, `OpenPR`, `Landing`), shipping `draft` (default: harvest reflections while keeping the worker's `memory-bank/active/` intact on the draft PR branch) and `basic` (harvest reflections, archive the worker worktree, open a ready PR via `/<OpenPR-skill>`, and execute `Landing`: `none`, `auto-merge`, `serial-merge`, `wave-branch`, or `/<skill-name>`).
   - Authored `/gh-open-pr` (`rules/gh-open-pr/SKILL.md` and `rules/gh-open-pr/references/pull_request_template.md`) to rebase onto `origin/<base>`, resolve the pull request template, and idempotently ensure an open pull request for the branch against `<base>` exists in the requested `draft` or `non-draft` state.

### Key Files Created or Modified

- `rules/gh-open-pr/SKILL.md` and `rules/gh-open-pr/references/pull_request_template.md` (new skill and fallback PR template)
- `rulesets/niko/skills/gh-open-pr` (symlink to `../../../rules/gh-open-pr`)
- `rulesets/niko/skills/nk-operator/SKILL.md` (entrypoint, role hierarchy, subagent dispatch contract, Playbill resolution, Steps 0–3)
- `rulesets/niko/skills/nk-operator/assets/playbill-skill-template.md` (reusable Playbill skill template)
- `rulesets/niko/skills/nk-operator/references/wave-loop.md` (Steps 4–7 wave execution loop)
- `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md` and `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md` (curated DoD workflows)
- `rulesets/niko/skills/nk-operator/references/landing/auto-merge.md`, `serial-merge.md`, and `wave-branch.md` (on-demand wave landing references)
- `rulesets/niko/skills/niko/SKILL.md` (`Step 2` and `Step 2a` all-`[x]` → `Step 3a`, and `milestones.md` rework branch in `Step 3b: Clear Stale State`)
- `rulesets/niko/skills/niko-archive/SKILL.md` (`Step 2` Level 4 detection via `milestones.md` presence)
- `rulesets/niko/README.md` (documentation and links for `/gh-open-pr` and `/nk-operator`)

## TESTING

- Ran `make test` across all build and rework passes (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`, and 132 `tests/choose-verification-model` unit tests — all passing).
- Validated all Mermaid diagrams with `mmdc` and checked invariants (zero diff on `.cursor/`, `.claude/`, `rules/github-open-a-pull-request-gh/SKILL.md`, and `rulesets/niko/niko/memory-bank/active/milestones.mdc`).
- Completed three full Preflight + semantic QA cycles across the initial Level 3 build (`muse-spark-1.3-high`), the 15-point design review rework (`muse-spark-1.3-high`), and the PR #144 review rework (`gpt-6.3-astra-high` preflight `PASS WITH ADVISORY`, `claude-opus-5-6-high` QA `PASS`).

## LESSONS LEARNED

- **Prompts enter context on every turn — prescribe outcomes, not text while-loops:** Unlike code, every branch in a workflow prompt pays a recurring context-window tax across a long session. Stating the target invariant (`ensure an open pull request for the current branch against <base> exists in the requested state`, `ensure all auto-merge pull requests in the wave finish landing before Step 7 removes their worktrees`) is shorter and more resilient than spelling out shell polling loops or corner-case recovery trees.
- **Resolve paths and slot overrides once at the Playbill boundary:** Resolving `Workflow` to `<workflow-path>` in `nk-operator/SKILL.md` Step 2.2 and recording it in `projectbrief.md` frees `wave-loop.md` from hardcoding path templates, while using `/<OpenPR-skill>` in DoD dispatch fences ensures Playbill overrides actually execute.
- **Never branch milestone worktrees from unmerged predecessors or infer launch state from `memory-bank/active/` absence:** Branching strictly from `origin/<base>` (clearing any inherited `memory-bank/active/` on creation), pausing dependent DAG branches until prerequisite PRs merge into `<base>`, and tracking initial Worker launches in the coordinator's `progress.md` / `activeContext.md` eliminates cross-milestone state collisions and double-launches on re-entry.

## PROCESS IMPROVEMENTS

- **Phase-splitting long-running orchestrator skills prevents context drift:** Splitting one-time startup/planning (`nk-operator/SKILL.md`, Steps 0–3) from the recurring wave loop (`references/wave-loop.md`, Steps 4–7) and re-reading `wave-loop.md` at the end of each DoD workflow gives `/nk-operator` the same context re-anchoring that `/niko` gets from `level{1,2,3,4}-workflow.md` phase transitions.
- **Folding L4 rework into `Step 3b` instead of adding a new router node:** Handling the `milestones.md` presence branch inside `Step 3b: Clear Stale State` preserved full L4 rework support without adding nodes or cross-subgraph edges to `niko/SKILL.md`'s state machine.

## TECHNICAL IMPROVEMENTS

- Future follow-up workflows (such as a remote bot-polling `review-loop` DoD workflow) can be authored as standalone `references/dod/<slug>-workflow.md` files without modifying `/nk-operator` or `wave-loop.md`.

## NEXT STEPS

- Merge [PR #144](https://github.com/Texarkanine/.cursor-rules/pull/144) and run `ai-rizz sync` in consumer repositories before running `/nk-operator` waves.
