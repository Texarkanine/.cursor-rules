# Progress

Design and build a pluggable system for parallel operation of individual Niko workflows (issue #119), anchored on Brave's L4 coordinator + flat depth-1 context window architecture, strict anti-overprompting subagent invocation, and pluggable quality gates and Definitions of Done with at least two options at every juncture.

**Complexity:** Level 2

## 2026-12-18 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Ingested GitHub issue #119 and all six comments (Tachi, Niko, Operator, Ox Alpha, reflection, Brave).
    - Confirmed intent restatement with Director, explicitly capturing the anti-overprompting principle ("never compete with the skill's own instructions when launching a subagent"), post-QA quality gate slot, and pluggable Definition of Done.
    - Classified task as Level 3 and initialized ephemeral memory bank files.
* Decisions made
    - Classified as Level 3 rather than Level 4 because the deliverable is a cohesive ruleset/skill architecture within `rulesets/niko/` and `rules/` that requires deep `/niko-creative` design exploration and visualization before authoring.
* Insights
    - Level 3's Plan -> Creative loop is the exact mechanism needed to explore and visualize the plug-in junctures, L4/operator unification, and DoD options before locking the implementation plan.

## 2026-12-18 - CREATIVE - COMPLETE

* Work completed
    - Researched git history, archives, and Stockroom transcripts (`a16n` oxlint wave `267db437`, `SumMem` waves `12d98f81` and `a1ca43db`, earlier `/nk-operator` exploration `afff9337`, and `/slobac-audit` build runs).
    - Authored and finalized `memory-bank/active/creative/creative-pluggable-parallel-operator.md` and `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`.
* Decisions made
    - **Entrypoint & Hierarchy:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`), with the three-tier hierarchy **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
    - **Natural Breakpoints (Path M1):** Leave `level{1,2,3,4}-workflow.md` untouched. Workers run to their natural terminal stop, starting a fresh context window at each stop.
    - **Two-Dimensional `Playbill` Architecture:** A **Playbill** pairs an open-ended **DoD Workflow** `<slug>` with non-strict **Slot Overrides**.
* Insights
    - Modeling DoD as a curated workflow with named skill slots (and user customizations as a `Playbill` that selects a workflow slug and overrides a subset of slots) gives users battle-tested state machines plus arbitrary third-party skill pluggability without ugly `/nkdod` prefixes.

## 2026-12-18 - PLAN & PREFLIGHT (RUNS 1–6) - COMPLETE

* Work completed
    - Iterated through six plan and preflight passes, aligning the foundation in `niko/SKILL.md` (L4 rework disposition) and `niko-archive/SKILL.md` (`milestones.md` = Level 4) and designing `/gh-open-pr` to support `draft` and `non-draft` specs plus base-branch rebase hygiene. Reached `PASS WITH ADVISORY` on Run 6 (`2793c53d-dc09-49f5-b90a-2319bdabad98`).
* Decisions made
    - Evaluated with Director whether shipping four DoD workflows was overreach; recognized that `basic` with `LocalReview` overridden already covers local adversarial QA ("software-factory"), and decided to ship `draft` and `basic` first while deferring `review-loop`.
* Insights
    - `basic` + `LocalReview` override is the exact same state machine as `software-factory`, so shipping `draft` and `basic` proves the entire Playbill and slot-override architecture with half the workflow files.

## 2026-12-23 - PLAN (REVISION 7 — `draft` AND `basic` SCOPE) - COMPLETE

* Work completed
    - Scoped Unit 3 and `projectbrief.md` to ship the `draft` and `basic` curated DoD workflows (plus `landing-modes.md`) while keeping Playbill workflow resolution open-ended (`references/dod/<slug>-workflow.md`).
    - Folded all three Run 6 advisories into `tasks.md`.
* Decisions made
    - Defer `review-loop` (and bundling `pr-feedback-judge` into `rulesets/niko/skills/`) until a remote-bot-waiting workflow is authored on top of the Playbill system.
* Insights
    - Shipping `draft` and `basic` first separates proving the `/nk-operator` + Playbill state machine from tuning remote review-bot settle timers.

## 2026-12-23 - PREFLIGHT (RUN 7 — REVISION 7 PLAN) - COMPLETE (`PASS WITH ADVISORY`)

* Work completed
    - Ran Level 3 default-preflight over the Revision 7 plan: all seven checks passed with no plan edits (all five units are prose/policy, so zero new tests is correct per always-tdd.mdc; all anchors verified on disk).
* Decisions made
    - Verdict `PASS WITH ADVISORY` — the plan is acceptable as-is and gates Build; the single advisory (a uniform worker-completion contract to collapse Step 5's three level-dependent completion signals) is deferred, not a plan change.
* Insights
    - Anchoring every Unit 1 edit to exact on-disk text (All-done line, Step 3a/3b, archive Steps 1–2, milestones.mdc Lifecycle) is what made this preflight pass without fixes.

## 2026-12-23 - BUILD - COMPLETE

* Work completed
    - Implemented Unit 1 (`rulesets/niko/skills/niko/SKILL.md`, `rulesets/niko/skills/niko-archive/SKILL.md`, `rulesets/niko/niko/memory-bank/active/milestones.mdc`) to support L4 rework (`Step 2b`) and `milestones.md`-based Level 4 archive detection.
    - Implemented Unit 2 (`rules/gh-open-pr/SKILL.md`, `rules/gh-open-pr/references/pull_request_template.md`, `rulesets/niko/skills/gh-open-pr` symlink) for `draft` and `non-draft` PR specs and base-branch rebase hygiene.
    - Implemented Unit 3 (`rulesets/niko/skills/nk-operator/references/landing-modes.md`, `rulesets/niko/skills/nk-operator/references/dod/{draft,basic}-workflow.md`).
    - Implemented Unit 4 (`rulesets/niko/skills/nk-operator/SKILL.md`).
    - Implemented Unit 5 (`rulesets/niko/README.md`) and verified `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`, 132 tests OK).
* Decisions made
    - Kept all headings free of parentheticals per `markdown-style.mdc` and escaped `&` as `#amp;` in Mermaid node labels per `illustrate-complexity`.
* Insights
    - Handling L4 rework in `niko/SKILL.md` (`Step 2b`) and L4 archive routing in `niko-archive/SKILL.md` (`Step 2`) keeps worker completion, rework, and archiving uniform across L1–L4 without special-casing L4 inside DoD workflows.

## 2026-12-23 - QA - COMPLETE (PASS)

* Work completed
    - Ran semantic QA over the Unit 1–5 build against `tasks.md` (plan), `projectbrief.md` (requirements/acceptance criteria), both creative decision docs, and `systemPatterns.md`.
    - Verified mechanical gates: `make test` passes (`check-ruleset-symlinks.sh`, `check-ruleset-readme-links.sh`, 132 `choose-verification-model` unit tests, 0 errors).
    - Verified invariants: canonical-only edits (`rules/`, `rulesets/`); `.cursor/`, `.claude/`, and `rules/github-open-a-pull-request-gh/SKILL.md` untouched; `gh-open-pr` symlink resolves; no `human` vocabulary; no hardcoded `optmem`/`summem`; consent headers on all five new skill/reference files; no TODO/placeholder debris; no parenthetical headings.
    - Verified routing soundness: `niko/SKILL.md` Step 2 reachable only when `milestones.md` exists; All-done → Step 3a → Step 2b/3b fan-out covers stale-file and clean states with no dead ends; `niko-archive/SKILL.md` milestones-first Level 4 detection matches.
* Decisions made
    - Verdict PASS: implementation is acceptable as-is. Two non-blocking advisories recorded (draft/basic review-loop duplication is intentional self-containment; Step 2 state-ordering invariant noted for future editors).
* Insights
    - The deferred preflight advisory (uniform worker-completion contract) remains deferred by Director decision and is out of QA scope to re-litigate.

## 2026-12-23 - REFLECT - COMPLETE

* Work completed
    - Authored `memory-bank/active/reflection/reflection-niko-parallel-operator.md`.
    - Tightened all new/updated workflow and skill files (`basic-workflow.md`, `draft-workflow.md`, `landing-modes.md`, `nk-operator/SKILL.md`, `gh-open-pr/SKILL.md`, `niko-archive/SKILL.md`, `rulesets/niko/README.md`) per `/style-asd-ste100` and `/prompt-authoring`, stripping page-about-page restatements and cross-file summaries.
    - Reconciled persistent memory bank files (`productContext.md`, `systemPatterns.md`, `techContext.md`); all three skipped with standing-contract probe receipts.
* Decisions made
    - No persistent memory-bank file edits needed: `/gh-open-pr` and `/nk-operator` follow existing `rules/` symlink and `rulesets/niko/skills/<name>/references/` conventions in `systemPatterns.md`.
* Insights
    - Extending downstream skills (`niko` L4 rework, `niko-archive` L4 detection, `gh-open-pr` draft/non-draft spec) rather than working around their limits in caller prompts is what makes the anti-overprompting Subagent Dispatch Contract hold up in practice.

## 2026-12-23 - REWORK - INITIATED

* Work completed
    - Initiated rework on `niko-parallel-operator` (prior cycle classified at Level 3) to incorporate the Director's 15-point design review (`milestones-lifecycle-table`, `single-complexity-source`, `l4-rework-in-niko`, `step-heading-granularity`, `delete-branch-phrasing`, `on-demand-landing-modes`, `landing-modes-references-vs-skills`, `entry-skill-description`, `skill-invocation-phrasing`, `beyond-disk-discovery`, `omit-local-memory-mention`, `playbill-format-placement`, `diagram-type-and-legend`, `copy-proven-patterns`, and `long-session-context-anchor`).
* Decisions made
    - Revert changes to `rulesets/niko/niko/memory-bank/active/milestones.mdc` and keep the 2-line `milestones.md` Level 4 check in `niko-archive/SKILL.md`.
    - Simplify L4 rework in `niko/SKILL.md` by removing `Step 2b` (`S2b`) and folding the `milestones.md` rework procedure into `Step 3b: Clear Stale State`, while explicitly permitting `/nk-operator` to run L1–L4 workers in isolated worktrees.
    - Split `landing-modes.md` into on-demand references under `references/landing/{auto-merge,serial-merge,wave-branch}.md` (with `none` and `/<skill-name>` handled inline in `basic-workflow.md`), drop `--delete-branch=false`, and move the Playbill template to `assets/playbill-skill-template.md`.
    - Align `nk-operator/SKILL.md` with proven `/niko` structures (`Step 0`, `How to Navigate`, `Step 1`), role-emoji `Workflow Phases` diagram + legend, single-stage step headings, `Run the /<skill-name> skill` dispatch phrasing, and split the ongoing wave loop (Steps 4–7) into `references/wave-loop.md` with re-anchoring at the end of each DoD workflow.
* Insights
    - Separating one-time startup/planning (Steps 0–3 in `nk-operator/SKILL.md`) from the ongoing wave loop (`references/wave-loop.md`, reloaded on DoD completion) mirrors `/niko`'s own phase-file architecture and keeps subagent dispatch boundaries anchored across 12–20 milestones without context bloat.

## 2026-12-23 - COMPLEXITY-ANALYSIS (REWORK) - COMPLETE

* Work completed
    - Classified rework cycle as Level 2 (Simple Enhancement) and initialized `activeContext.md` and `tasks.md` stub.
* Decisions made
    - Classified rework at Level 2 because all 15 design decisions were resolved and locked in `/nk-chat` with zero open questions, while the initial Level 3 cycle recorded above ensures `/niko-archive` still performs a full Level 3 archive.
* Insights
    - Level 2 provides a structured linear plan and preflight check without requiring an extra manual stop between preflight and build.

## 2026-12-23 - PLAN (REWORK) - COMPLETE

* Work completed
    - Authored the Level 2 rework implementation plan in `memory-bank/active/tasks.md` across 4 prose/policy units covering all 15 design review items.
* Decisions made
    - Sequenced the rework so `references/landing/*.md` and `assets/playbill-skill-template.md` are created before `rulesets/niko/README.md` links them and `make test` runs.
* Insights
    - Folding L4 rework initiation into `Step 3b: Clear Stale State` keeps `niko/SKILL.md`'s flowchart completely free of new nodes while preserving L1–L4 rework support.

## 2026-12-23 - PREFLIGHT (REWORK) - COMPLETE (PASS WITH ADVISORY)

* Work completed
    - Ran Level 2 default-preflight over the rework plan in `memory-bank/active/tasks.md`: all seven checks passed with no plan edits (all four units are prose/policy, so zero new tests is correct; every anchor verified on disk).
* Decisions made
    - Verdict `PASS WITH ADVISORY` — the plan is acceptable as-is and gates Build; the single advisory (a machine-checkable Playbill contract probe for a future task) is deferred, not a plan change.
* Insights
    - Quoting exact on-disk anchor text for every Unit 1–4 edit (S2b edges, dispatch contract lines, landing-modes.md invariant, README link) is what let this preflight pass without fixes.

## 2026-12-23 - BUILD (REWORK) - COMPLETE

* Work completed
    - Implemented Units 1–4 of the rework plan across `rulesets/niko/niko/memory-bank/active/milestones.mdc`, `rulesets/niko/skills/niko/SKILL.md`, `rulesets/niko/skills/nk-operator/**`, and `rulesets/niko/README.md`.
    - Verified `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`, 132 tests OK).
* Decisions made
    - Used `assets/playbill-skill-template.md` per the Agent Skills specification for static template assets.
* Insights
    - Splitting Steps 4–7 into `references/wave-loop.md` (~60 lines) and re-reading it upon DoD workflow completion keeps the Operator's hard boundaries and 2-line Subagent Dispatch template anchored at the bottom of context across 12–20 milestones without reloading one-time startup/planning steps.

## 2026-12-23 - QA (REWORK) - COMPLETE (PASS)

* Work completed
    - Ran semantic QA over the Units 1–4 rework build against `tasks.md` (plan), `projectbrief.md` (Rework requirements), and `systemPatterns.md`.
    - Verified mechanical gates: `make test` passes (`check-ruleset-symlinks.sh`, `check-ruleset-readme-links.sh`, 132 `choose-verification-model` unit tests, 0 errors).
    - Verified all 15 design review items: `milestones.mdc` zero diff against `main`; 2-line Level 4 check in `niko-archive/SKILL.md` intact; `niko/SKILL.md` carries zero new flowchart nodes with the `milestones.md` rework branch folded into `Step 3b`; `landing-modes.md` deleted and replaced by on-demand `references/landing/{auto-merge,serial-merge,wave-branch}.md` with the never-delete-branches invariant and no `--delete-branch=false`; dispatch standardized on `Run the /<skill-name> skill`; `beyond-disk-discovery` phrasing with no machine-local memory mention; Playbill template extracted to `assets/playbill-skill-template.md`; `Workflow Phases` emoji legend; single-stage headings; `wave-loop.md` split with DoD Step 4 re-anchoring; `README.md` relinked.
    - Verified invariants: canonical-only edits (`rules/`, `rulesets/`); `.cursor/`, `.claude/`, and `rules/github-open-a-pull-request-gh/SKILL.md` untouched; no TODO/placeholder debris; no parenthetical headings.
* Decisions made
    - Verdict PASS: implementation is acceptable as-is with zero blocking findings and zero advisories carried as QA debt.
* Insights
    - The rework's drift class (stale links, mixed dispatch phrasings) is exactly what the deferred preflight advisory (machine-checkable Playbill contract probe) would catch; that probe remains a future-task decision, not a QA blocker.

## 2026-12-23 - REFLECT (REWORK) - COMPLETE

* Work completed
    - Updated `memory-bank/active/reflection/reflection-niko-parallel-operator.md` with outcomes and insights from the 15-point rework cycle.
    - Reconciled persistent memory bank files (`productContext.md`, `systemPatterns.md`, `techContext.md`); all three skipped with standing-contract probe receipts.
* Decisions made
    - No persistent memory-bank file edits needed: `references/wave-loop.md`, `references/landing/*.md`, and `assets/playbill-skill-template.md` follow existing conventions in `systemPatterns.md` and `techContext.md`.
* Insights
    - Splitting one-time startup/planning (`nk-operator/SKILL.md` Steps 0–3) from the recurring wave loop (`references/wave-loop.md` Steps 4–7, reloaded at the end of each DoD workflow) gives long-running `/nk-operator` sessions the same context re-anchoring that `/niko` gets from level workflow phase transitions.

## 2026-12-24 - REWORK (PR #144 REVIEW) - INITIATED

* Work completed
    - Initiated rework on `niko-parallel-operator` (prior cycle classified at Level 2; initial task cycle classified at Level 3) to address the 16 valid findings from PR #144 review (collapsed into 9 outcome-oriented refinements across `rules/gh-open-pr/SKILL.md`, `rulesets/niko/skills/nk-operator/SKILL.md`, `references/wave-loop.md`, `references/dod/{draft,basic}-workflow.md`, and `references/landing/{auto-merge,serial-merge}.md`).
* Decisions made
    - State intended outcomes rather than text while-loops, corner-case branches, or obvious CLI commands in `serial-merge.md`, `auto-merge.md`, and `gh-open-pr/SKILL.md`.
    - Milestones never branch off unmerged predecessor branches: every worker worktree branches from `origin/<base>`, and dependent milestones pause until their prerequisite PR merges into `<base>`.
    - `/nk-operator` requires established external task definitions (GitHub issues, PRs, Jira tickets, etc.) rather than inline chat task definitions.
    - Resolve the DoD workflow file path once during Playbill resolution into `projectbrief.md` and load that resolved path in `wave-loop.md` Step 6.1.
    - Drop the redundant `## Prerequisites` blocks from `draft-workflow.md` and `basic-workflow.md`, put the `milestones.md` check first in `wave-loop.md` `Worker /niko Complete`, key reflection harvesting on `reflection-*.md` presence, use `/<OpenPR-skill>`, and return from DoD Step 4 to `Step 6.2` in `wave-loop.md`.
* Insights
    - Unlike code, every line of a prompt enters the context window; stating the required outcome and invariant rather than enumerating CLI retry loops keeps orchestrator prompts both shorter and more resilient.

## 2026-12-24 - COMPLEXITY-ANALYSIS (PR #144 REWORK) - COMPLETE

* Work completed
    - Classified the PR #144 rework cycle as Level 2 (Simple Enhancement) and initialized `activeContext.md` and `tasks.md` stub.
* Decisions made
    - Classified as Level 2 because the 9 refinements span 6 prose/policy files in `rules/gh-open-pr/` and `rulesets/niko/skills/nk-operator/` with all design decisions locked with the Director.
* Insights
    - Level 2 provides a linear plan and preflight check while `progress.md` preserves the earlier Level 3 cycle for final `/niko-archive` routing.

## 2026-12-24 - PLAN (PR #144 REWORK) - COMPLETE

* Work completed
    - Authored the 4-unit Level 2 rework plan in `memory-bank/active/tasks.md` covering `rules/gh-open-pr/SKILL.md`, `rulesets/niko/skills/nk-operator/SKILL.md`, `assets/playbill-skill-template.md`, `references/wave-loop.md`, `references/dod/{draft,basic}-workflow.md`, and `references/landing/{auto-merge,serial-merge,wave-branch}.md`.
* Decisions made
    - Removed redundant `## Prerequisites` blocks from `draft-workflow.md` and `basic-workflow.md` and collapsed `serial-merge.md` Steps 2–4 into 3 outcome-oriented steps so the rework reduces net prompt size while closing all 16 valid PR findings.
* Insights
    - Resolving `<workflow-path>` once in `nk-operator/SKILL.md` Step 2.2 and storing it in `projectbrief.md` eliminates the need for `wave-loop.md` to know how workflow slugs map to file paths.

## 2026-12-24 - PREFLIGHT - COMPLETE

* Work completed
    - Checked the four Level 2 rework units against the nine canonical files, the approved refinements, and downstream skill contracts. No TDD edits applied.
* Decisions made
    - `FAIL (fixable)` — re-plan deferred work selection, dependent `wave-branch` milestones, chart routing, `OpenPR` compatibility, and existing PR state reconciliation before Build.
* Insights
    - A checked milestone can satisfy its Playbill before its changes reach the base branch. An unchecked milestone can be deferred. Neither checkbox alone determines dispatch eligibility.

## 2026-12-24 - PLAN (REVISION 2 — PREFLIGHT FIXES) - COMPLETE

* Work completed
    - Updated `memory-bank/active/tasks.md` to address all five Preflight Run 1 findings across Units 1–4.
* Decisions made
    - Exclude `DEFERRED` and unmerged-predecessor milestones in `wave-loop.md` Step 4.1, require independent milestones for `Landing: wave-branch`, remove draft-only `/github-open-a-pull-request-gh` from `basic-workflow.md`'s non-draft `OpenPR` options, add the `CLOSE_CANDIDATE / DEFERRED` and blocked-wait transitions to `nk-operator/SKILL.md`'s `Workflow Phases` diagram, and converge existing PR draft/ready state in `rules/gh-open-pr/SKILL.md`.
* Insights
    - Requiring predecessors to be both `- [x]` in `milestones.md` and merged into `<base>` before Step 4.1 selects a dependent milestone makes the base-only branching invariant self-consistent across all Playbills.

## 2026-12-24 - PREFLIGHT (RUN 2 — REVISION 2 PLAN) - COMPLETE (FAIL (fixable))

* Work completed
    - Checked the Revision 2 plan against the nine canonical files, the nine PR #144 refinements, and the five Run 1 findings. No plan edits applied.
* Decisions made
    - `FAIL (fixable)` — two Unit 3 gaps need re-planning before Build: a `DEFERRED` entry is never cleared after the Director's disposition, and Step 5.1 can launch a second Worker for a milestone already in flight.
    - Run 1 findings 2–5 are resolved; finding 1 is partly resolved. Four advisories are recorded in `.preflight-status`.
* Insights
    - `progress.md` is append-only, so the presence of an entry cannot stand for current state. Eligibility must read the latest disposition.

## 2026-12-24 - PLAN (REVISION 3 — RUN 2 FIXES) - COMPLETE

* Work completed
    - Updated `memory-bank/active/tasks.md` (Units 1 and 3) to resolve both Run 2 findings and fold in the three low-cost advisories.
* Decisions made
    - Key `DEFERRED` exclusion in Step 4.1 on the milestone's latest disposition in `progress.md` and specify how the Director's "drop/close" vs "resume" decision updates `progress.md` and `milestones.md`.
    - Restrict Step 5.1 initial `/niko` dispatch to newly provisioned worktrees where `<worktree-path>/memory-bank/active/` is absent so in-flight worktrees are never double-launched on return to Step 4.
* Insights
    - Keying Step 5.1 on `<worktree-path>/memory-bank/active/` absence gives a simple on-disk test separating newly provisioned worktrees from already in-flight workers.

## 2026-12-24 - PREFLIGHT (RUN 3 — REVISION 3 PLAN) - COMPLETE (FAIL (fixable))

* Work completed
    - Checked the Revision 3 plan against the nine canonical files, the nine PR #144 refinements, and the Run 2 findings. No plan edits applied.
* Decisions made
    - `FAIL (fixable)` — two Unit 3 wording gaps need re-planning before Build: dropping a `DEFERRED` milestone strands its dependents, and an absent `memory-bank/active/` does not reliably mean the Worker has not started.
    - Units 1, 2, and 4 are acceptable as written. Three advisories are recorded in `.preflight-status`.
* Insights
    - `memory-bank/active/` is tracked, so a new worktree can inherit a finished task's state from the base branch. Four of the last 60 first-parent commits on `main` contain it.

## 2026-12-24 - PLAN (REVISION 4 — RUN 3 FIXES) - COMPLETE

* Work completed
    - Updated `memory-bank/active/tasks.md` Unit 3 to resolve both Run 3 findings and Advisory 1.
* Decisions made
    - When dropping a `DEFERRED` milestone, either drop its dependents or remove the dependency edge in `milestones.md` per the Director's instruction; when resuming, pass the Director's guidance into the Worker prompt.
    - Clear any inherited `<worktree-path>/memory-bank/active/` when creating a worktree from `origin/<base>`, and gate Step 5.1 initial launch on whether an initial launch is recorded in `progress.md` / `activeContext.md`.
* Insights
    - Recording the initial Worker launch in `progress.md` / `activeContext.md` and clearing inherited `memory-bank/active/` on worktree creation avoids relying on `memory-bank/active/` presence as a proxy for launch state.

## 2026-12-24 - PREFLIGHT (RUN 4 — REVISION 4 PLAN) - COMPLETE (PASS WITH ADVISORY)

* Work completed
    - Checked all four Level 2 units against the nine canonical files, downstream Niko contracts, and the previous findings. No plan edits were needed.
* Decisions made
    - `PASS WITH ADVISORY` — both Run 3 findings are resolved. Recorded non-blocking suggestions for worktree cleanup, input documentation, and capstone recovery.
* Insights
    - The coordinator's launch record answers whether a Worker started. The worker's active files describe its task, not its launch history.

## 2026-12-24 - BUILD (PR #144 REWORK) - COMPLETE

* Work completed
    - Executed Units 1–4 across `rules/gh-open-pr/SKILL.md` and `rulesets/niko/skills/nk-operator/**` (`SKILL.md`, `assets/playbill-skill-template.md`, `references/wave-loop.md`, `references/dod/{draft,basic}-workflow.md`, and `references/landing/{auto-merge,serial-merge,wave-branch}.md`).
    - Verified `make test` (`check-ruleset-symlinks.sh`, `check-ruleset-readme-links.sh`, and 132 `choose-verification-model` unit tests OK).
* Decisions made
    - Built strictly to the Revision 4 plan with zero deviations.
* Insights
    - Removing the duplicate `## Prerequisites` blocks from `draft-workflow.md` and `basic-workflow.md` and collapsing `serial-merge.md` to 3 outcome-oriented steps reduced total prompt line count while closing all 16 valid PR findings.

## 2026-12-24 - QA (PR #144 REWORK) - COMPLETE (PASS)

* Work completed
    - Reviewed the nine changed files against the Revision 4 plan and the nine PR #144 refinements. All are implemented.
    - Ran `make test` (symlink check, README link check, 132 unit tests OK) and rendered the three Mermaid charts with `mmdc` without errors.
    - Confirmed that `.cursor/`, `.claude/`, `rules/github-open-a-pull-request-gh/`, and `milestones.mdc` have no diff against `origin/main`.
* Decisions made
    - PASS. Three low advisories are recorded in `.qa-validation-status`; none blocks Reflect.
* Insights
    - The PR skill is what normally leaves a worker worktree clean. Paths that end without a pull request need their own commit before worktree removal.

## 2026-12-24 - REFLECT (PR #144 REWORK) - COMPLETE

* Work completed
    - Updated `memory-bank/active/reflection/reflection-niko-parallel-operator.md` with outcomes and insights from the PR #144 rework cycle.
    - Reconciled persistent memory bank files (`productContext.md`, `systemPatterns.md`, `techContext.md`); all three skipped with standing-contract probe receipts.
* Decisions made
    - No persistent memory-bank file edits needed: all changes refine `/gh-open-pr` and `/nk-operator` within the existing `rules/` and `rulesets/niko/skills/` architecture documented in `systemPatterns.md`.
* Insights
    - Stating required outcomes rather than text polling loops or exhaustive CLI error trees reduced total prompt lines while closing all 16 valid PR review findings.













