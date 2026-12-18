# Task: Pluggable Parallel Niko Operator (`/nk-operator`)

* Task ID: niko-parallel-operator
* Complexity: Level 3
* Type: feature

Design and build `/nk-operator` — the pluggable parallel operation system for Niko workflows ([#119](https://github.com/Texarkanine/.cursor-rules/issues/119)) — synthesizing the field learnings from Brave, Ox Alpha, Operator, Niko, and Tachi into a durable coordinator skill with natural-breakpoint context window dispatch, strict anti-overprompting subagent invocation, and a two-dimensional **Playbill** architecture (`Curated DoD Workflows` × `Slot Overrides`) shipping with sensible defaults and at least two concrete options at every plug-in juncture.

## Pinned Info

### 1. Three-Tier Role Hierarchy & Coordinator Loop

`/nk-operator` establishes a three-tier hierarchy (`Director` → `Operator` → `Worker`), reuses `memory-bank/active/milestones.md` in the coordinator checkout for durable wave state (distinguished from a solo L4 run by the `**Playbill:**` header in `projectbrief.md`), and drives isolated worker git worktrees across natural Niko breakpoints within the depth-2 subagent ceiling (`Operator [depth 0] → Worker window [depth 1] → Preflight/QA [depth 2]`).

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef win fill:#f3e5f5,stroke:#7b1fa2;
    classDef dod fill:#fff3e0,stroke:#ef6c00;

    Director(["Director invokes /nk-operator<br>(with tasks + optional Playbill)"]) --> Reentry{"Coordinator active/<br>milestones.md + Playbill?"}:::op
    Reentry -->|"Yes"| Resume["Resume Wave from milestones.md<br>+ reconcile worktrees & PRs"]:::op
    Reentry -->|"No"| Init["Resolve Playbill (Workflow + Slot Overrides),<br>write projectbrief.md & milestones.md,<br>confirm restatement with Director"]:::op

    Init --> DAG{"Ready unchecked<br>milestones in DAG?"}:::op
    Resume --> DAG

    DAG -->|"Yes"| PrepWT["Provision isolated worker worktree<br>git worktree add -b ..."]:::op
    PrepWT --> WinNiko["Spawn Worker Window (Depth 1):<br>Run /niko <task> (approved intent)<br>through natural breakpoint"]:::win
    WinNiko --> Stopped{"Worker state at<br>natural stop?"}:::op
    Stopped -->|"L3 Preflight PASS /<br>L4 Milestone next"| NextWin["Spawn fresh Worker Window:<br>Run next /niko* command"]:::win
    NextWin --> Stopped
    Stopped -->|"Complete<br>(REFLECT COMPLETE / L1 QA PASS)"| RunDoD[["Execute Resolved DoD Workflow<br>(draft | bare-bones | review-loop | software-factory)"]]:::dod
    RunDoD --> Harvest["Harvest worker reflection/archive summary<br>into coordinator memory-bank/active/reflection/<br>+ mark milestone [x] in milestones.md"]:::op
    Harvest --> DAG

    DAG -->|"All [x]"| Capstone(["Remove worker worktrees (keep branches)<br>+ run /niko-archive (capstone) in coordinator"])
```

### 2. Two-Dimensional Playbill & Four Curated DoD Workflows

A **Playbill** names one of four curated **DoD Workflows** (`draft`, `bare-bones`, `review-loop`, `software-factory`) and supplies non-strict **Slot Overrides** for any subset of its plug-in slots. Because `/github-open-a-pull-request-gh` opens a draft PR by design and must not have its instructions contradicted, workflows that require a ready (non-draft) PR run the `OpenPR` skill and then promote the PR with `gh pr ready`.

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    subgraph WF1["1. draft (Default)"]
        D0(["REFLECT COMPLETE"]) --> D_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        D_LR -->|"Issues"| D_RW["/niko rework"]:::niko --> D_LR
        D_LR -->|"Clean / none"| D1[["🔌 OpenPR<br>(draft)"]]:::slot --> D2(["Done"])
    end

    subgraph WF2["2. bare-bones"]
        B0(["REFLECT COMPLETE"]) --> B_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        B_LR -->|"Issues"| B_RW["/niko rework"]:::niko --> B_LR
        B_LR -->|"Clean / none"| B1["/niko-archive"]:::niko --> B2[["🔌 OpenPR<br>+ gh pr ready"]]:::slot --> B3[["🔌 Landing<br>(default: none)"]]:::slot --> B4(["Done"])
    end

    subgraph WF3["3. review-loop (Remote PR Checks Drive Rework)"]
        R0(["REFLECT COMPLETE"]) --> R_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        R_LR -->|"Issues"| R_RW0["/niko rework"]:::niko --> R_LR
        R_LR -->|"Clean / none"| R1[["🔌 OpenPR<br>+ gh pr ready (in Reflect)"]]:::slot
        R1 --> R2[["🔌 RequiredChecks<br>(default: all-registered)"]]:::slot
        R2 --> R3[["🔌 PRReviewTriage<br>(default: /pr-feedback-judge)"]]:::slot
        R3 -->|"Issues"| R4["/niko rework + push"]:::niko --> R2
        R3 -->|"Clean"| R5["/niko-archive + push"]:::niko --> R6[["🔌 Landing<br>(default: none)"]]:::slot --> R7(["Done"])
    end

    subgraph WF4["4. software-factory (Local Adversarial QA Drives Rework)"]
        S0(["REFLECT COMPLETE"]) --> S1[["🔌 LocalReview<br>(default: /code-review)"]]:::slot
        S1 --> S2[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        S2 -->|"Issues"| S3["/niko rework"]:::niko --> S1
        S2 -->|"Clean"| S4["/niko-archive"]:::niko --> S5[["🔌 OpenPR<br>+ gh pr ready"]]:::slot --> S6[["🔌 Landing<br>(default: none)"]]:::slot --> S7(["Done"])
    end
```

## Component Analysis

### Affected Components
- `rulesets/niko/skills/github-open-a-pull-request-gh` & `rulesets/niko/skills/pr-feedback-judge`: Symlinks to `../../../rules/github-open-a-pull-request-gh` and `../../../rules/pr-feedback-judge` so the default `OpenPR` and `PRReviewTriage` slot skills ship with the `niko` ruleset.
- `rulesets/niko/niko/memory-bank/active/milestones.mdc`: Adds `/nk-operator` wave initialization and milestone check-off to the `milestones.md` Lifecycle table so coordinator usage of `milestones.md` is an explicit part of the contract.
- `rulesets/niko/skills/nk-operator/SKILL.md`: The `/nk-operator` wave coordinator skill — defines the `Director` → `Operator` → `Worker` hierarchy, the 4-item anti-overprompting subagent dispatch contract, Playbill resolution and DoD workflow routing table (using installed `.cursor/skills/shared/nk-operator/references/...` paths), durable wave state in `memory-bank/active/milestones.md` + `projectbrief.md`, natural-breakpoint window dispatch, worker reflection harvesting, and wave capstone archive/teardown.
- `rulesets/niko/skills/nk-operator/references/dod/{draft,bare-bones,review-loop,software-factory}-workflow.md`: Curated DoD workflow state machines with explicit prerequisites, Mermaid diagrams, default slot mappings (with ≥2 concrete options per slot), and execution procedures.
- `rulesets/niko/skills/nk-operator/references/landing-modes.md`: Pluggable `Landing` slot modes (`none` [default], `auto-merge`, `serial-merge`, `wave-branch`) and branch rebase / conflict-reconciliation procedures.
- `rulesets/niko/README.md`: Updates the `nk-*` namespace description and adds a concise, human-oriented overview of `/nk-operator` and Playbills, plus links to the newly bundled skills.

### Cross-Module Dependencies
- `nk-operator/SKILL.md` → `memory-bank/active/milestones.md` (`milestones.mdc` & `level4-preflight.md`): Coordinator wave state uses `milestones.md` on the coordinator's orchestration branch (never on `<base>` before workers branch). Only `## Execution Order` may contain `- [ ]` / `- [x]` checkboxes so `level4-preflight.md` Check 2 remains satisfied. `projectbrief.md` records `**Playbill:** <workflow>` so Step 0 distinguishes an active `/nk-operator` wave from a solo L4 task.
- `nk-operator/SKILL.md` → `level4-archive.md`: Before removing worker worktrees, `/nk-operator` harvests each worker's reflection (or archive summary) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` so `level4-archive.md` Step 1 has all milestone outcomes ready to inline into `memory-bank/archive/systems/YYYYMMDD-<wave-id>.md`.
- `nk-operator/SKILL.md` & DoD workflows → `rulesets/niko/skills/niko/SKILL.md` Step 3 (`Rework`): Rework loops (`LocalReview` findings or `PRReviewTriage` findings) invoke `/niko` with the `rework` disposition and the findings/pointer when the worker is at `REFLECT COMPLETE` (or L1 `QA PASS`). If an L1 rework runs on an L2+ task, the worker runs `/niko-reflect` after QA passes so `reflection-<task-id>.md` stays current and `activeContext.md` returns to `REFLECT COMPLETE`.
- `bare-bones`, `review-loop`, and `software-factory` → `rules/github-open-a-pull-request-gh/SKILL.md`: Because `github-open-a-pull-request-gh` opens a `--draft` PR by design and must remain untouched, non-draft workflows run the `OpenPR` skill as-is (without contradicting its `--draft` instruction) and then run `gh pr ready <pr>` as a separate step to mark the PR ready for review.
- `rulesets/niko/README.md` → `scripts/check-ruleset-readme-links.sh`: Links in `rulesets/niko/README.md` to symlinked skills (`github-open-a-pull-request-gh`, `pr-feedback-judge`) must target `../../rules/<name>/SKILL.md`, while links to native files under `rulesets/niko/skills/nk-operator/` target `./skills/nk-operator/...`.

### Boundary Changes
- Adds `/nk-operator` skill and `references/` tree under `rulesets/niko/skills/nk-operator/`.
- Bundles `github-open-a-pull-request-gh` and `pr-feedback-judge` into `rulesets/niko/skills/` via symlinks without modifying either skill in `rules/`.
- Updates `rulesets/niko/niko/memory-bank/active/milestones.mdc` Lifecycle table to include `/nk-operator`.
- Leaves `level{1,2,3,4}-workflow.md` and `niko/SKILL.md` untouched.

### Invariants & Constraints
- **Never compete with a skill's own instructions when launching a subagent:** Subagent prompts open with the skill invocation the way a person would, passing only the four permitted context items: (1) worktree path and isolation boundary, (2) ticket/scope and pre-approved intent on initial `/niko` kickoff, (3) `rework` disposition plus findings/report-path/PR-URL on `/niko` rework, and (4) branch rebase/up-to-date responsibility.
- **Depth-2 subagent ceiling:** `Operator [depth 0] → Worker window [depth 1] → Preflight/QA [depth 2]`. Even if a worker task classifies as Level 4 inside its worktree, it runs standard in-tree L4 and never invokes `/nk-operator`.
- **Role vocabulary:** `Director` (caller of `/nk-operator`) → `Operator` (`you`, the `/nk-operator` session) → `Worker` (subagent running `/niko*` in an isolated worktree). Never use the word "human".
- **Setup-agnostic memory:** Do not hardcode `~/.optmem/memo` or `.summem/summem` in canonical Niko files.
- **Operator never edits product code:** All product, test, and rebase-conflict edits occur in worker worktrees via dispatched worker windows.
- **Branches are permanent:** Teardown removes worktree directories (`git worktree remove`) after harvesting reflections and never deletes local or remote git branches.
- **Canonical edits only:** Edit only `rulesets/` (and leave `rules/github-open-a-pull-request-gh/SKILL.md` untouched); never edit `.cursor/` or `.claude/`.

## Open Questions

- [x] **Pluggable Parallel Operator Architecture (D1–D4)** → Resolved: `/nk-operator` in `nk-*` namespace; trust natural Niko breakpoints; rework via `/niko rework` at `REFLECT COMPLETE`; default DoD is `draft` (see `memory-bank/active/creative/creative-pluggable-parallel-operator.md`).
- [x] **Naming, Role Vocabulary, and Plug-In Packaging (`Playbill`, `Director`, 4 DoD Workflows, `Landing` Slot)** → Resolved: `Director` → `Operator` → `Worker`; `Playbill` = `Workflow` (`draft`, `bare-bones`, `review-loop`, `software-factory`) + `Slot Overrides`; `Landing` slot defaults to `none`; `github-open-a-pull-request-gh` symlinked untouched and followed by `gh pr ready` when non-draft is needed (see `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`).

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior.

### Test Infrastructure

- Framework: POSIX shell verification scripts invoked via `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`) and Python `unittest` (`tests/choose-verification-model`).
- Test location: `scripts/` and `Makefile`.
- Conventions: Every symlink in `rulesets/` must resolve on disk; every internal link in `rulesets/**/README*` must resolve and point to canonical `rules/` paths rather than symlink stubs.
- New test files: none (all deliverables are prose/policy skill, workflow reference, rule table, symlink, and README artifacts).

### Integration Tests

- `make test`: Verifies that the new symlinks (`rulesets/niko/skills/github-open-a-pull-request-gh`, `rulesets/niko/skills/pr-feedback-judge`) resolve and that all links in `rulesets/niko/README.md` satisfy `check-ruleset-readme-links.sh`.

## Implementation Plan

### 1. Bundle Default Slot Skills & Update `milestones.mdc` Lifecycle — prose/policy

- Files:
  - `rulesets/niko/skills/github-open-a-pull-request-gh`
  - `rulesets/niko/skills/pr-feedback-judge`
  - `rulesets/niko/niko/memory-bank/active/milestones.mdc`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Create relative symlink `rulesets/niko/skills/github-open-a-pull-request-gh` pointing to `../../../rules/github-open-a-pull-request-gh` without modifying `rules/github-open-a-pull-request-gh/SKILL.md`.
2. Create relative symlink `rulesets/niko/skills/pr-feedback-judge` pointing to `../../../rules/pr-feedback-judge`.
3. Update the `## Lifecycle` table in `rulesets/niko/niko/memory-bank/active/milestones.mdc` to record that `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`) also creates `memory-bank/active/milestones.md` on the coordinator's orchestration branch at wave initialization and checks off milestones (`- [ ]` → `- [x]`) as each worker completes its Playbill DoD workflow.
4. Run `make test-symlinks` to confirm both symlinks resolve cleanly.

### 2. Author Landing Slot Reference (`landing-modes.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/landing-modes.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Create `rulesets/niko/skills/nk-operator/references/landing-modes.md` as a flat, scannable reference (`reference-prompts.md` + `/style-asd-ste100` / `/style-iso-24495` / `/style-orwell-6`) defining the four concrete options for the `Landing` slot shared by `bare-bones`, `review-loop`, and `software-factory`:
   - **`none` (Default — Leave PR Open):** Leave the verified, archived PR open for the Director to review and merge. If a later milestone in the wave's `Execution Order` DAG depends on this milestone's changes being on `<base>`, pause that dependent branch of the DAG and inform the Director which PR must be merged before the dependent milestone can branch its worktree.
   - **`auto-merge` (GitHub Auto-Merge):**
     - *Prerequisites:* Repository has GitHub Auto-Merge enabled and at least one required status check configured on `<base>`.
     - *Procedure:* Enable auto-merge (`gh pr merge <pr> --auto --squash --delete-branch=false`, or invoke the custom skill bound to `Landing`). If a sibling PR merges into `<base>` first and causes this PR's `mergeStateStatus` to become `DIRTY` (`CONFLICTING`) or `BEHIND`, dispatch a worker window in this milestone's worktree to `git fetch origin <base> && git rebase origin/<base>`, resolve any shared-file conflicts (`techContext.md`, `systemPatterns.md`, lockfiles, etc.) under TDD, verify the full test suite passes, and `git push --force-with-lease`.
   - **`serial-merge` (Autonomous Serial Squash-Merge & Sibling Rebase):**
     - *Prerequisites:* Director explicitly selected `serial-merge` (or a skill implementing it) and `gh` CLI has merge permissions on `<base>`.
     - *Procedure:* Merge ready PRs one at a time — never in bulk. Verify `mergeable == "MERGEABLE"` and green checks (`gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`), run `gh pr merge <pr> --squash --delete-branch=false`, confirm `state == "MERGED"`, update `<base>`, and before landing the next ready PR, rebase its worktree onto `origin/<base>` (dispatching a worker window to resolve any conflicts under TDD and `--force-with-lease`) and await green checks.
   - **`wave-branch` (Aggregate Wave Branch Merge):**
     - *When to use:* Milestones are tightly coupled internal stages of a single epic that must ship as one combined PR from the coordinator's wave branch.
     - *Procedure:* Instead of opening per-milestone PRs to `<base>`, merge each completed worker branch into the coordinator's wave branch, verify tests, and open one PR from the wave branch when all milestones complete.
   - **Custom Skill Override:** If `Landing` is set to any `/skill-name`, spawn a worker window in the worktree to invoke that skill, while preserving the Operator's sibling conflict-reconciliation check whenever a PR merges into `<base>`.

### 3. Author the Four Curated DoD Workflows (`references/dod/*-workflow.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/bare-bones-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/review-loop-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/software-factory-workflow.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`, `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Author `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md` (`draft` — Default DoD Workflow):
   - Include operator consent header, `## Prerequisites` (worker at `REFLECT COMPLETE` or L1 `QA PASS`), `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (enumerating ≥2 concrete options per slot: `LocalReview`: `none` [default], `/code-review`, `/slobac-audit`, `/txrk9-basic-pr-review`; `LocalReviewJudge`: `operator` [default LLM judgment], `/pr-feedback-judge`, or custom judge skill; `OpenPR`: `/github-open-a-pull-request-gh` [default], or custom PR-opening skill), and `## Phase Execution`:
     1. If `LocalReview` is not `none`, run the `LocalReview` loop (spawn worker window to run the skill; evaluate with `LocalReviewJudge`; if actionable defects survive within the 2-round cap, spawn worker window with `/niko` + `rework` disposition and findings, and run `/niko-reflect` if an L1 rework ran on an L2+ task).
     2. Keep `memory-bank/active/` intact in `REFLECT COMPLETE` on the branch.
     3. Spawn worker window in the worktree to fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), and invoke the `OpenPR` skill (`Run /github-open-a-pull-request-gh` or overridden skill) to open a **Draft PR** linking the ticket.
     4. Record the Draft PR URL and stop.
2. Author `rulesets/niko/skills/nk-operator/references/dod/bare-bones-workflow.md` (`bare-bones` — Archive & Open Ready PR):
   - Include operator consent header, `## Prerequisites`, `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview`: `none` [default] or `/code-review` / `/slobac-audit`; `LocalReviewJudge`: `operator` [default] or custom judge skill; `OpenPR`: `/github-open-a-pull-request-gh` [default] or custom PR skill; `Landing`: `none` [default], `auto-merge`, `serial-merge`, `wave-branch` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. Optional `LocalReview` loop (if overridden from `none`).
     2. **Harvest & Archive:** Copy or extract the worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`, then spawn a worker window in the worktree to run `/niko-archive` (or for a standalone Level 1 task with no prior L2+ cycle, delete `memory-bank/active/` and commit `chore: clean up memory-bank/active after <task-id>` per `level1-workflow.md`).
     3. **Rebase, Open PR & Mark Ready:** Spawn a worker window to fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), invoke the `OpenPR` skill (`Run /github-open-a-pull-request-gh` without contradicting its `--draft` instruction), and then run `gh pr ready <pr>` to mark the PR ready for review (if still in draft state).
     4. **Landing:** Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute the configured `Landing` mode (default `none`: leave PR open).
3. Author `rulesets/niko/skills/nk-operator/references/dod/review-loop-workflow.md` (`review-loop` — Remote PR Checks & Review Bot Loop):
   - Include operator consent header, `## Prerequisites` (repository triggers CI and/or automated review bots on non-draft PRs; `gh` CLI or GitHub MCP authenticated), `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview`: `none` [default] or `/code-review` / `/slobac-audit`; `LocalReviewJudge`: `operator` [default] or custom judge skill; `OpenPR`: `/github-open-a-pull-request-gh` [default] or custom PR skill; `RequiredChecks`: `all-registered` [default: all registered PR checks + 60–180s review-bot registration window], named check/bot list e.g. `CodeRabbit, test`, or `none`; `PRReviewTriage`: `/pr-feedback-judge` [default], `/txrk9-basic-pr-review`, `/wiggum-niko-coderabbit-pr`, or custom triage skill; `Landing`: `none` [default], `auto-merge`, `serial-merge`, `wave-branch` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. Optional `LocalReview` loop (if overridden from `none`).
     2. **Rebase, Open PR & Mark Ready (in Reflect State):** Keep `memory-bank/active/` in `REFLECT COMPLETE` on the branch so review rework folds into one final archive. Spawn a worker window to rebase onto `origin/<base>`, invoke `OpenPR` (`Run /github-open-a-pull-request-gh`), and run `gh pr ready <pr>` so non-draft CI and review bots trigger.
     3. **Check & Review Loop** (`1 mandatory initial round + up to 2 rework rounds`; max 2 CI fix attempts):
        - Wait for `RequiredChecks` to register and complete (allowing 60–180s after push for async review bots to register).
        - If CI checks fail (and `< 2` CI fix attempts have run): spawn worker window in the worktree with `/niko` (`rework` disposition + failing check details) to fix under TDD, push, and re-enter the wait. If CI fails after 2 attempts, halt and escalate `BLOCKED` to the Director with diagnosis and recommendation.
        - Once CI is green, run the `PRReviewTriage` skill (default: `Run /pr-feedback-judge <pr-url>`) in a fresh window.
        - **Operator LLM Judgment:** Evaluate the triage output. Dismiss any comment whose sole critique is the presence or checkbox state of `memory-bank/active/` files (in-flight state removed at Archive). If actionable, in-scope defects remain (e.g., `fix in this PR` or critical/blocking issues):
          - If 2 review rework rounds have already run, halt and escalate `BLOCKED` to the Director.
          - Otherwise, spawn a worker window in the worktree with `/niko` (`rework` disposition + the approved items/links; if the rework classifies as L1 on an L2+ task, run `/niko-reflect` after QA passes), push to the PR branch, and repeat Step 3.
     4. **Harvest, Archive & Push:** Once CI is green and zero actionable review defects remain, harvest the worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`, then spawn a worker window in the worktree to run `/niko-archive` (or L1 `active/` cleanup), rebase onto `origin/<base>` if `<base>` advanced, verify tests, and push the clean commit.
     5. **Landing:** Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute the configured `Landing` mode (default `none`).
4. Author `rulesets/niko/skills/nk-operator/references/dod/software-factory-workflow.md` (`software-factory` — Local Adversarial QA Loop, Archive & Open PR):
   - Include operator consent header, `## Prerequisites` (at least one local adversarial review or audit skill available for `LocalReview`, e.g. `/code-review`, `/slobac-audit`, `/ponytail-review`, `/txrk9-basic-pr-review`), `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview`: `/code-review` [default], `/slobac-audit`, `/txrk9-basic-pr-review`, `/ponytail-review`; `LocalReviewJudge`: `operator` [default LLM judgment], `/pr-feedback-judge`, or custom judge skill; `OpenPR`: `/github-open-a-pull-request-gh` [default] or custom PR skill; `RequiredChecks`: `all-registered` [default], named check list, or `none`; `Landing`: `none` [default], `auto-merge`, `serial-merge`, `wave-branch` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. **Local Adversarial QA Loop** (`1 mandatory initial audit + up to 2 rework rounds`):
        - For each skill in `LocalReview`:
          - Spawn a fresh window in the worktree to run the skill (`Run /<skill>`).
          - *Multi-window / context-budget awareness (e.g. `/slobac-audit`):* When invoking a suite-sharding audit skill like `/slobac-audit` that writes its report to disk (`.slobac/<run-id>/audit.md`) and requires model/context-window sizing, select an appropriate model and pass its context window budget and target test directory in the skill invocation (or run its pointer-only orchestrator at depth 0 pointed at the worktree's test directory and `--workdir`), keeping discovery in its own window separate from remediation.
          - Evaluate findings via `LocalReviewJudge` (default `operator`: Operator LLM judgment filtering to valid, worth-fixing, in-scope defects; or invoke the skill bound to `LocalReviewJudge`).
          - If actionable defects survive: if 2 local rework rounds have already run, halt and escalate `BLOCKED` to the Director; otherwise spawn a fresh worker window in the worktree with `/niko` (`rework` disposition + the surviving defects or report path, and running `/niko-reflect` if an L1 rework ran on an L2+ task), then re-run the `LocalReview` check.
     2. **Harvest & Archive:** Once `LocalReview` passes with zero actionable defects, harvest the worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`, then spawn a worker window in the worktree to run `/niko-archive` (or L1 `active/` cleanup).
     3. **Rebase, Open PR & Mark Ready:** In the worker worktree, fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), invoke `OpenPR` (`Run /github-open-a-pull-request-gh`), and run `gh pr ready <pr>`.
     4. **Verify Checks & Land:** Confirm `RequiredChecks` pass on the opened PR (up to 2 TDD fix attempts if CI fails), then load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute `Landing` (default `none`).

### 4. Author `/nk-operator` Core Skill (`rulesets/niko/skills/nk-operator/SKILL.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/SKILL.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`, `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Author `rulesets/niko/skills/nk-operator/SKILL.md` applying `/prompt-authoring` (`workflow-prompts.md` + `skill-frontmatter.md`), `/illustrate-complexity`, `/style-asd-ste100`, `/style-iso-24495`, and `/style-orwell-6`:
   - **Frontmatter:** `name: nk-operator` and a trigger-accurate `description` stating when to use `/nk-operator` (operating multiple parallel or sequenced Niko tasks across isolated git worktrees, or driving a task hands-free through a Playbill/Definition of Done workflow) and excluding single-task in-place `/niko` runs.
   - **Operator consent header:** Standard verbatim Niko consent paragraph.
   - **Role Hierarchy & Hard Boundaries:**
     - `Director` (caller of `/nk-operator`: sets tasks, Playbill, and constraints; receives escalations with problem + recommendation only when genuinely blocked).
     - `Operator` (`you`: the `/nk-operator` session acting as the `🧑‍💻 operator` to every worker; never writes product code or fixes tests in the coordinator checkout; never deletes local or remote git branches).
     - `Worker` (subagent window running `/niko*` in an isolated git worktree within the depth-2 ceiling `Operator [depth 0] → Worker [depth 1] → Preflight/QA [depth 2]`; answers to its Operator without knowing or caring that its Operator is an agent; owns keeping its branch rebased onto `origin/<base>` and resolving merge conflicts under TDD).
   - **Subagent Dispatch Contract (Anti-Overprompting):**
     - State the rule succinctly: **Never compete with a skill's own instructions when launching a subagent.**
     - Open the subagent prompt with the skill invocation the way a person would (`Run /niko for <target>`, `Run the /niko-build skill`, `Run the /niko-archive skill`, `Run /code-review`).
     - Include only the four permitted context items that the skill cannot read from disk:
       1. **Worktree path & isolation boundary:** `Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.`
       2. **Initial kickoff target & intent:** On initial `/niko` kickoff, the ticket/task identifier and `"Treat the task definition as approved intent"` (plus evaluating first whether a bug/issue is already resolved or invalid, returning `CLOSE_CANDIDATE` or `DEFERRED` without a PR if so).
       3. **Rework disposition & payload:** When invoking `/niko` for rework (at `REFLECT COMPLETE` or L1 `QA PASS`), explicitly state `rework` and pass the concise findings, report file path, or PR comment URLs so `/niko` Step 3a proceeds directly to Step 3b without stalling.
       4. **Branch hygiene & conflict duty:** When preparing or updating a PR, fetch `origin/<base>`, keep the worktree branch rebased onto `origin/<base>`, and resolve any conflicts under TDD.
     - Do not paste ticket bodies, file lists, TDD tutorials, or machine-local memory commands (`optmem` / `summem` are governed by workspace rules).
     - **Think before delegating:** Choose each subagent's model deliberately (respecting verification model selection rules for Preflight/QA and context-window budgets for heavy audit skills like `/slobac-audit`).
   - **Playbill Resolution & DoD Workflow Routing Table:**
     - Define a **Playbill** (`Workflow` slug + optional `Slot Overrides`).
     - Embed the 4-row routing table using the installed path convention:
       - `draft` *(Default)* → `.cursor/skills/shared/nk-operator/references/dod/draft-workflow.md`
       - `bare-bones` → `.cursor/skills/shared/nk-operator/references/dod/bare-bones-workflow.md`
       - `review-loop` → `.cursor/skills/shared/nk-operator/references/dod/review-loop-workflow.md`
       - `software-factory` → `.cursor/skills/shared/nk-operator/references/dod/software-factory-workflow.md`
     - Show the canonical ~10-line Playbill skill format so Directors can pass a custom Playbill skill (e.g. `/txrk9-shop-dod` with `disable-model-invocation: true`) or inline overrides.
   - **State Machine Diagram & Step Definitions (`Step 0` through `Step 6`):**
     - **Step 0: Ensure Memory Bank & Detect Active Wave:** Ensure persistent memory-bank files exist in the coordinator checkout. Check `memory-bank/active/milestones.md` and `memory-bank/active/projectbrief.md`:
       - If `milestones.md` exists and `projectbrief.md` records a `**Playbill:**`, resume the active wave (reconciling `milestones.md` against `git worktree list` and `gh pr list` without re-asking the Director for the Playbill).
       - If `milestones.md` exists without a `**Playbill:**` in `projectbrief.md` (a solo Level 4 project is in flight), warn the Director and ask whether to convert it into an `/nk-operator` wave or stop.
     - **Step 1: Clarify Wave Intent & Playbill:** Parse tasks, identify independent vs. sequenced dependencies (grouping two issues into one worker only when they modify the exact same files inseparably), resolve the Playbill (`Workflow` + effective `Slot Mappings`), verify any workflow prerequisites, and present a concise Wave Preview (Tasks, Execution DAG/order, Playbill Workflow, and effective Slot Mappings) to the Director for confirmation.
     - **Step 2: Initialize Coordinator Memory Bank (`milestones.md`):** Ensure the coordinator is on an orchestration branch or worktree (so `milestones.md` is not committed to `<base>` before workers branch). Write `projectbrief.md` (recording `**Playbill:** <workflow>` and the effective Slot Mappings), `milestones.md` (following `milestones.mdc` and `level4-preflight.md` — `- [ ]` checkboxes only under `## Execution Order`, shared-artifact handoff rules under `## Cross-milestone invariants & constraints`, and `### <checkbox text>` with `Done:` and `Risks:` under `## Per-milestone done and risks`), `tasks.md`, `activeContext.md`, and `progress.md`, then commit.
     - **Step 3: Provision Worker Worktrees:** For each ready milestone in the `Execution Order` DAG (whose predecessors are complete and, if required, merged into `<base>`), create an isolated git worktree (`git worktree add -b <branch> <worktree-path> <base>`) and run any environment bootstrap specified in `memory-bank/techContext.md`.
     - **Step 4: Drive Worker Windows Across Natural Niko Breakpoints:** Launch background worker windows (`run_in_background: true` when parallel). Whenever a worker stops at a natural Niko breakpoint (e.g., L3 `PREFLIGHT - COMPLETE (PASS)` waiting for `/niko-build`, L4 milestone transition inside a worker's own worktree, or a context limit/crash), inspect the worker's `memory-bank/active/activeContext.md` and launch a **fresh context window** in that worktree with the next `/niko*` skill. If a worker reports `CLOSE_CANDIDATE`, `DEFERRED`, or `BLOCKED`, verify the claim (ensuring unused shipped production symbols are moved to test files rather than closed without a PR) and escalate genuine forks to the Director with a recommendation.
     - **Step 5: Execute the Playbill's DoD Workflow & Harvest Outcome:** Once a worker reaches its natural completion stop (`REFLECT COMPLETE` for L2+, `QA PASS` for L1), load the Playbill's DoD workflow file from `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` and execute it using the effective Slot Mappings. Ensure the worker's reflection (or outcome summary for standalone L1) is harvested into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before archive/teardown deletes the worker's `active/` directory. Mark the milestone `- [x]` in the coordinator's `milestones.md` and loop back to Step 3 for any newly unblocked milestones.
     - **Step 6: Wave Capstone Archive & Teardown:** When all milestones in the coordinator's `milestones.md` are `- [x]`, remove completed worker worktrees (`git worktree remove <path>`, never deleting branches), run `/niko-archive` in the coordinator checkout (`level4-archive.md`) to inline the harvested `memory-bank/active/reflection/` files into `memory-bank/archive/systems/YYYYMMDD-<wave-id>.md` and clear the coordinator's `memory-bank/active/`, and report final wave outcomes (plus a recommendation on whether to open a PR for or discard the coordinator orchestration branch based on `git diff <base>..HEAD`).

### 5. Update `rulesets/niko/README.md` — prose/policy

- Files:
  - `rulesets/niko/README.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Add `[pr-feedback-judge](../../rules/pr-feedback-judge/SKILL.md)` and `[github-open-a-pull-request-gh](../../rules/github-open-a-pull-request-gh/SKILL.md)` to the supplementary rules/skills list under `## Niko, the Dev` in `rulesets/niko/README.md` (using canonical `../../rules/` paths so `check-ruleset-readme-links.sh` passes).
2. Update the `nk-*` namespace bullet under `## Usage` in `rulesets/niko/README.md` so it accurately describes `nk-*` as out-of-band interventions, read-only Q&A, and outer multi-task wave orchestration outside the single-task `niko-*` core loop.
3. Under `### Ad-Hoc Entrypoints` in `rulesets/niko/README.md`, add a concise `#### Multi-Task Wave Operator` (`/nk-operator`) subsection explaining the `Director` → `Operator` → `Worker` model, isolated git worktrees, and how a **Playbill** pairs one of the four DoD workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`) with pluggable skills.
4. Run `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`) to verify all checks pass.

## Technology Validation

No new technology - validation not required.

## Challenges & Mitigations

- **Challenge 1 — `check-ruleset-readme-links.sh` rejects links to symlink stubs inside `rulesets/`:**
  - *Mitigation:* In `rulesets/niko/README.md`, link `pr-feedback-judge` and `github-open-a-pull-request-gh` via their canonical `../../rules/<name>/SKILL.md` paths, and link `nk-operator` (which is authored directly under `rulesets/niko/skills/nk-operator/`) via `./skills/nk-operator/SKILL.md`. Verify with `make test-readme-links`.
- **Challenge 2 — `level4-preflight.md` Check 2 rejects extra `- [ ]` / `- [x]` checkboxes in `milestones.md`:**
  - *Mitigation:* `nk-operator/SKILL.md` Step 2 explicitly instructs that only `## Execution Order` in `milestones.md` uses GFM checkboxes (`- [ ]` / `- [x]`); Playbill settings live in `projectbrief.md` and per-milestone worktree/PR tracking uses `Done:` / `Risks:` fields.
- **Challenge 3 — L1 rework on an L2/L3 task skips Reflect, leaving `activeContext.md` at L1 completion and `reflection-<task-id>.md` un-updated:**
  - *Mitigation:* In both `nk-operator/SKILL.md` and the rework loops of the DoD workflows, specify that when a `/niko` rework on a task with an L2+ cycle classifies as L1, the Operator spawns `/niko-reflect` after the L1 rework passes QA so `reflection-<task-id>.md` is refreshed and `activeContext.md` returns to `REFLECT COMPLETE`.
- **Challenge 4 — Multi-agent audit skills like `/slobac-audit` exhaust context if discovery and remediation share a window, or stall if invoked without a context-window budget:**
  - *Mitigation:* Document in `software-factory-workflow.md` (and `nk-operator/SKILL.md`'s "Think before delegating" rule) that report-writing audit skills like `/slobac-audit` run discovery in a dedicated window with an explicit model and context-window size argument, writing their report to disk, before `/niko` rework runs in a fresh window against that saved report.
- **Challenge 5 — `rules/github-open-a-pull-request-gh/SKILL.md` hard-codes `--draft`:**
  - *Mitigation:* Rather than telling the subagent "do not pass `--draft`" (which would compete with the skill's own text), non-draft DoD workflows (`bare-bones`, `review-loop`, `software-factory`) invoke `/github-open-a-pull-request-gh` as-is and then promote the PR with `gh pr ready <pr>`.

## Pre-Mortem

- **Likely cause 1 — Operator over-prompts worker subagents, causing workers to skip discovery or fight their own phase rules:**
  - *Plan response:* Addressed in Unit 4 by making the 4-item Subagent Dispatch Contract (`"Never compete with a skill's own instructions when launching a subagent"`) a prominent section in `nk-operator/SKILL.md` and using `gh pr ready <pr>` after `/github-open-a-pull-request-gh` instead of overriding `--draft` in the prompt.
- **Likely cause 2 — Wave capstone archive (`level4-archive.md`) has no worker reflections to inline because worker worktrees archived/deleted `active/` or were torn down:**
  - *Plan response:* Addressed in Units 3 and 4 by harvesting each worker's reflection into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before the worker runs `/niko-archive` and before `git worktree remove`.
- **Likely cause 3 — Sibling PRs go `DIRTY` (`CONFLICTING`) after the first PR in a wave merges to `<base>`:**
  - *Plan response:* Addressed in Units 2, 3, and 4 by baking base-branch fetch/rebase into worker PR preparation *and* into `landing-modes.md` whenever any wave PR lands on `<base>`.
- **Likely cause 4 — In-flight `memory-bank/active/` files on a `review-loop` PR cause automated review bots to post checkbox complaints that trigger pointless rework loops:**
  - *Plan response:* Addressed in Unit 3 (`review-loop-workflow.md`) via the explicit standing rule in Operator LLM Judgment that comments critiquing in-flight `memory-bank/active/` files are dismissed by policy because `/niko-archive` removes `memory-bank/active/` as soon as the review loop clears.

## Status

- [x] Component analysis complete
- [x] Open questions resolved
- [x] Test planning complete (TDD)
- [x] Implementation plan complete
- [x] Technology validation complete
- [x] Pre-Mortem complete
- [ ] Preflight
- [ ] Build
- [ ] QA
