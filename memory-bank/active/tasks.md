# Task: Pluggable Parallel Niko Operator (`/nk-operator`)

* Task ID: niko-parallel-operator
* Complexity: Level 3
* Type: feature

Design and build `/nk-operator` — the pluggable parallel operation system for Niko workflows ([#119](https://github.com/Texarkanine/.cursor-rules/issues/119)) — synthesizing the field learnings from Brave, Ox Alpha, Operator, Niko, and Tachi into a durable coordinator skill with natural-breakpoint context window dispatch, strict anti-overprompting subagent invocation, and a two-dimensional **Playbill** architecture (`Curated DoD Workflows` × `Slot Overrides`) shipping with sensible defaults and at least two concrete options at every plug-in juncture.

## Pinned Info

### 1. Three-Tier Role Hierarchy & Coordinator Loop

`/nk-operator` establishes a three-tier hierarchy (`Director` → `Operator` → `Worker`), reuses `memory-bank/active/milestones.md` in the coordinator checkout for durable wave state (recording `**Complexity:** Level 4` in `progress.md` for capstone archive routing and `**Playbill:** <workflow>` in `projectbrief.md` to distinguish a wave from a solo L4 run), and drives isolated worker git worktrees across natural L1–L3 Niko breakpoints within the depth-2 subagent ceiling (`Operator [depth 0] → Worker window [depth 1] → Preflight/QA [depth 2]`). If a worker classifies a milestone as Level 4, the Operator escalates to the Director to split it into L1–L3 wave milestones.

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef win fill:#f3e5f5,stroke:#7b1fa2;
    classDef dod fill:#fff3e0,stroke:#ef6c00;
    classDef halt fill:#ffebee,stroke:#c62828;

    Director(["Director invokes /nk-operator<br>(with tasks + optional Playbill)"]) --> Reentry{"Coordinator active/<br>milestones.md + Playbill?"}:::op
    Reentry -->|"Yes"| Resume["Resume Wave from milestones.md<br>& progress.md round counters"]:::op
    Reentry -->|"No"| Init["Resolve Playbill (Workflow + Slot Overrides),<br>write projectbrief.md, milestones.md,<br>tasks.md & progress.md (Level 4),<br>confirm restatement with Director"]:::op

    Init --> DAG{"Ready unchecked<br>milestones in DAG?"}:::op
    Resume --> DAG

    DAG -->|"Yes"| PrepWT["Provision isolated worker worktree<br>git worktree add -b ..."]:::op
    PrepWT --> WinNiko["Spawn Worker Window (Depth 1):<br>Run /niko <task> (approved intent)<br>through natural breakpoint"]:::win
    WinNiko --> Stopped{"Worker state at<br>natural stop?"}:::op
    Stopped -->|"L4 classified"| EscalateL4(["🚨 Escalate to Director:<br>Split L4 task into L1-L3 wave milestones"]):::halt
    Stopped -->|"L3 Preflight PASS"| NextWin["Spawn fresh Worker Window:<br>Run /niko-build"]:::win
    NextWin --> Stopped
    Stopped -->|"Complete<br>(REFLECT COMPLETE / L1 QA PASS)"| RunDoD[["Execute Resolved DoD Workflow<br>(draft | bare-bones | review-loop | software-factory)"]]:::dod
    RunDoD --> Harvest["Harvest worker reflection (or L1 progress/tasks summary)<br>into coordinator memory-bank/active/reflection/<br>+ mark milestone [x] in milestones.md"]:::op
    Harvest --> DAG

    DAG -->|"All [x]"| Capstone(["Remove worker worktrees (keep branches)<br>+ run /niko-archive (capstone) in coordinator"])
```

### 2. Two-Dimensional Playbill & Four Curated DoD Workflows

A **Playbill** names one of four curated **DoD Workflows** (`draft`, `bare-bones`, `review-loop`, `software-factory`) and supplies non-strict **Slot Overrides** for any subset of its plug-in slots. When `OpenPR` uses `/github-open-a-pull-request-gh` (which opens a draft PR by design and remains untouched), workflows that require a ready (non-draft) PR run `/github-open-a-pull-request-gh` as-is and then promote the PR with `gh pr ready <pr>`.

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    subgraph WF1["1. draft (Default)"]
        D0(["Complete"]) --> D_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        D_LR --> D_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        D_LRJ -->|"Issues"| D_RW["/niko rework"]:::niko --> D_LR
        D_LRJ -->|"Clean / none"| D1[["🔌 OpenPR<br>(draft)"]]:::slot --> D2(["Done"])
    end

    subgraph WF2["2. bare-bones"]
        B0(["Complete"]) --> B_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        B_LR --> B_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        B_LRJ -->|"Issues"| B_RW["/niko rework"]:::niko --> B_LR
        B_LRJ -->|"Clean / none"| B1["/niko-archive"]:::niko --> B2[["🔌 OpenPR<br>+ gh pr ready"]]:::slot --> B3[["🔌 Landing<br>(default: none)"]]:::slot --> B4(["Done"])
    end

    subgraph WF3["3. review-loop (Remote PR Checks Drive Rework)"]
        R0(["Complete"]) --> R_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        R_LR --> R_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        R_LRJ -->|"Issues"| R_RW0["/niko rework"]:::niko --> R_LR
        R_LRJ -->|"Clean / none"| R1[["🔌 OpenPR<br>+ gh pr ready (pre-archive)"]]:::slot
        R1 --> R2[["🔌 RequiredChecks<br>(default: all-registered)"]]:::slot
        R2 --> R3[["🔌 PRReviewTriage<br>(default: /pr-feedback-judge)"]]:::slot
        R3 -->|"Issues"| R4["/niko rework + push"]:::niko --> R2
        R3 -->|"Clean"| R5["/niko-archive + push"]:::niko --> R6[["🔌 Landing<br>(default: none)"]]:::slot --> R7(["Done"])
    end

    subgraph WF4["4. software-factory (Local Adversarial QA Drives Rework)"]
        S0(["Complete"]) --> S1[["🔌 LocalReview<br>(default: /code-review)"]]:::slot
        S1 --> S2[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        S2 -->|"Issues"| S3["/niko rework"]:::niko --> S1
        S2 -->|"Clean"| S4["/niko-archive"]:::niko --> S5[["🔌 OpenPR<br>+ gh pr ready"]]:::slot --> S6[["🔌 RequiredChecks<br>(default: all-registered)"]]:::slot --> S7[["🔌 Landing<br>(default: none)"]]:::slot --> S8(["Done"])
    end
```

### 3. Complete Slot Catalog & Concrete Options (≥2 Concrete Options at Every Slot)

| Slot Name | Workflows Using Slot | Default Option | Concrete Shipped or Supported Options (≥2 per slot) |
|---|---|---|---|
| **`LocalReview`** | `draft`, `bare-bones`, `review-loop`, `software-factory` | `none` *(in `draft`, `bare-bones`, `review-loop`)*;<br>`/code-review` *(in `software-factory`)* | 1. `none` *(skip pre-PR local review)*<br>2. `/code-review` *(single-window adversarial code review)*<br>3. `/slobac-audit` *(two-window test suite smell audit writing `.slobac/<run-id>/audit.md`)*<br>4. `/ponytail-review` *(over-engineering review)* or any custom review skill |
| **`LocalReviewJudge`** | `draft`, `bare-bones`, `review-loop`, `software-factory` | `operator` | 1. `operator` *(Filtered Operator LLM Judgment: evaluates `LocalReview` findings against Valid? Worth fixing? In scope? and passes only surviving defects to `/niko` rework)*<br>2. `pass-through` *(Direct Rework: sends all `LocalReview` findings or report path directly into `/niko` rework without filtering)*<br>3. Any custom local-findings judge skill |
| **`OpenPR`** | `draft`, `bare-bones`, `review-loop`, `software-factory` | `/github-open-a-pull-request-gh` | 1. `/github-open-a-pull-request-gh` *(bundled skill: resolves repo/owner/fallback PR template and opens draft PR via `gh pr create --draft`; non-draft workflows then run `gh pr ready <pr>`)*<br>2. `gh-cli-direct` *(built-in direct CLI mode: pushes branch and runs `gh pr create` — with `--draft` in `draft`, or without `--draft` in ready workflows — using `.github/pull_request_template.md` if present or a concise `Fixes #<id>` body)*<br>3. Any custom PR-opening skill |
| **`RequiredChecks`** | `review-loop`, `software-factory` | `all-registered` | 1. `all-registered` *(waits for all status checks registered on the PR via `gh pr checks`, plus a 60–180s settle window for review bots in `review-loop`)*<br>2. `named: <check1, check2, ...>` *(waits specifically for the Director-listed CI check and review bot names to register and finish)*<br>3. `none` *(do not wait on remote status checks)* |
| **`PRReviewTriage`** | `review-loop` | `/pr-feedback-judge` | 1. `/pr-feedback-judge` *(bundled skill: fetches PR reviews and inline diff comments with anchor-state resolution and outputs per-item Valid/Worth-fixing/In-scope dispositions)*<br>2. `/wiggum-niko-coderabbit-pr` *(CodeRabbit PR review loop skill in `rules/`)* or `/txrk9-basic-pr-review` *(PR review skill in `rules/`)*<br>3. Any custom PR review triage skill |
| **`Landing`** | `bare-bones`, `review-loop`, `software-factory` | `none` | 1. `none` *(leave the verified, archived PR open for the Director to merge)*<br>2. `auto-merge` *(enable `gh pr merge <pr> --auto --squash --delete-branch=false` and rebase on sibling conflict)*<br>3. `serial-merge` *(serially squash-merge one ready PR at a time into `<base>` and rebase remaining active worktrees)*<br>4. `wave-branch` *(merge completed, archived worker branches into the coordinator's orchestration branch for one aggregate PR after capstone archive)* |

## Component Analysis

### Affected Components
- `rulesets/niko/skills/github-open-a-pull-request-gh` & `rulesets/niko/skills/pr-feedback-judge`: Symlinks to `../../../rules/github-open-a-pull-request-gh` and `../../../rules/pr-feedback-judge` so the default `OpenPR` and `PRReviewTriage` slot skills ship with the `niko` ruleset.
- `rulesets/niko/niko/memory-bank/active/milestones.mdc`: Adds `/nk-operator` wave initialization and milestone check-off to the `milestones.md` Lifecycle table so coordinator usage of `milestones.md` is an explicit part of the contract.
- `rulesets/niko/skills/nk-operator/SKILL.md`: The `/nk-operator` wave coordinator skill — defines the `Director` → `Operator` → `Worker` hierarchy, the 4-item anti-overprompting subagent dispatch contract, Playbill resolution and DoD workflow routing table (using installed `.cursor/skills/shared/nk-operator/references/...` paths), durable wave state in `memory-bank/active/milestones.md` + `projectbrief.md` + `tasks.md` + `progress.md` (`**Complexity:** Level 4`, plus durable DoD stage and round/attempt counters), L1–L3 milestone scoping (escalating to the Director to split if a worker classifies a milestone as L4), natural-breakpoint window dispatch, worker reflection harvesting (copying existing `reflection-<task-id>.md` or synthesizing a summary from `tasks.md`/`progress.md` for standalone L1), and wave capstone archive/teardown.
- `rulesets/niko/skills/nk-operator/references/dod/{draft,bare-bones,review-loop,software-factory}-workflow.md`: Curated DoD workflow state machines with explicit prerequisites (L1–L3 worker at `REFLECT COMPLETE` or L1 `QA PASS`), Mermaid diagrams, default slot mappings (with ≥2 concrete options per slot), durable round-counter logging in coordinator `progress.md`, missing-skill halt guard, and execution procedures.
- `rulesets/niko/skills/nk-operator/references/landing-modes.md`: Pluggable `Landing` slot modes (`none` [default], `auto-merge`, `serial-merge`, `wave-branch`) and branch rebase / conflict-reconciliation procedures.
- `rulesets/niko/README.md`: Updates the `nk-*` namespace description and adds a concise, human-oriented overview of `/nk-operator` and Playbills, plus links to the newly bundled skills.

### Cross-Module Dependencies
- `nk-operator/SKILL.md` → `memory-bank/active/milestones.md` & `progress.md` (`milestones.mdc`, `level4-preflight.md`, `niko-archive/SKILL.md`): Coordinator wave state uses `milestones.md` on the coordinator's orchestration branch (never on `<base>` before workers branch). Only `## Execution Order` may contain `- [ ]` / `- [x]` checkboxes so `level4-preflight.md` Check 2 remains satisfied, and `tasks.md` carries `* Task ID: <wave-id>` matching `# Milestones: <wave-id>` per `level4-preflight.md` Check 1. Every wave milestone must be L1–L3 scoped per `milestones.mdc`; if a worker classifies a milestone as L4, the Operator halts that worker and escalates to the Director to split the milestone into L1–L3 wave milestones. `progress.md` records `**Complexity:** Level 4` at initialization (so `niko-archive/SKILL.md` Step 2 routes capstone archiving to `level4-archive.md`) and logs each worker's DoD stage and rework/CI round counters (`LocalReview round N/2`, `PRReviewTriage round N/2`, `CI fix attempt N/2`) so resume after context loss is deterministic. `activeContext.md` in the coordinator checkout uses `**Phase:** OPERATOR WAVE - <STAGE>` (never `REFLECT COMPLETE` or an L1–L3 sub-run phase), and `nk-operator/SKILL.md` (and `milestones.mdc`) states that the coordinator checkout runs only `/nk-operator` and capstone `/niko-archive`.
- `nk-operator/SKILL.md` → `level4-archive.md`: Before worker archive/teardown, `/nk-operator` harvests each worker's reflection (`memory-bank/active/reflection/reflection-<task-id>.md` if present, plus any rework updates from `progress.md`, or for a standalone Level 1 worker that has no reflection file, synthesizes a brief reflection summary from the worker's `tasks.md`, `progress.md`, and `.qa-validation-status`) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` so `level4-archive.md` Step 1 has all milestone outcomes ready to inline into `memory-bank/archive/systems/YYYYMMDD-<wave-id>.md`.
- `nk-operator/SKILL.md` & DoD workflows → `rulesets/niko/skills/niko/SKILL.md` Step 3 (`Rework`): Rework loops (`LocalReview` findings or `PRReviewTriage` findings) invoke `/niko` with the `rework` disposition and the findings/pointer when the L1–L3 worker is in `/niko` Step 3's `Complete` state (`activeContext.md` shows `REFLECT COMPLETE`, or latest cycle in `progress.md` is `Level 1` and `.qa-validation-status` shows `PASS`). Notice that if a rework cycle on an L2+ task classifies as Level 1, `level1-workflow.md` finishes at L1 Wrap-Up with `.qa-validation-status` showing `PASS` (which `/niko` Step 3 already recognizes as `Complete` for any subsequent rework, and which `niko-archive/SKILL.md` Step 2 archives using the highest complexity level across `progress.md` alongside the preserved `reflection-<task-id>.md` from the earlier L2+ cycle).
- `bare-bones`, `review-loop`, and `software-factory` → `rules/github-open-a-pull-request-gh/SKILL.md`: Because `github-open-a-pull-request-gh` opens a `--draft` PR by design and must remain untouched, non-draft workflows using `/github-open-a-pull-request-gh` run the skill as-is (without contradicting its `--draft` instruction) and then run `gh pr ready <pr>` as a separate step to mark the PR ready for review.
- `rulesets/niko/README.md` → `scripts/check-ruleset-readme-links.sh`: Links in `rulesets/niko/README.md` to symlinked skills (`github-open-a-pull-request-gh`, `pr-feedback-judge`) must target `../../rules/<name>/SKILL.md`, while links to native files under `rulesets/niko/skills/nk-operator/` target `./skills/nk-operator/...`.

### Boundary Changes
- Adds `/nk-operator` skill and `references/` tree under `rulesets/niko/skills/nk-operator/`.
- Bundles `github-open-a-pull-request-gh` and `pr-feedback-judge` into `rulesets/niko/skills/` via symlinks without modifying either skill in `rules/`.
- Updates `rulesets/niko/niko/memory-bank/active/milestones.mdc` Lifecycle table to include `/nk-operator`.
- Leaves `level{1,2,3,4}-workflow.md`, `niko/SKILL.md`, and `niko-reflect/SKILL.md` untouched.

### Invariants & Constraints
- **Never compete with a skill's own instructions when launching a subagent:** Subagent prompts open with the skill invocation the way a person would, passing only the four permitted context items: (1) worktree path and isolation boundary, (2) ticket/scope and pre-approved intent on initial `/niko` kickoff, (3) `rework` disposition plus findings/report-path/PR-URL on `/niko` rework, and (4) branch rebase/up-to-date responsibility.
- **L1–L3 Milestone Scoping & Depth-2 Subagent Ceiling:** `Operator [depth 0] → Worker window [depth 1] → Preflight/QA [depth 2]`. Wave milestones must be L1–L3 scoped per `milestones.mdc`; if a worker classifies a milestone as Level 4, the Operator halts that worker and escalates to the Director with a recommendation to split it into L1–L3 wave milestones.
- **Role vocabulary:** `Director` (caller of `/nk-operator`) → `Operator` (`you`, the `/nk-operator` session) → `Worker` (subagent running `/niko*` in an isolated worktree). Never use the word "human".
- **Setup-agnostic memory:** Do not hardcode `~/.optmem/memo` or `.summem/summem` in canonical Niko files.
- **Operator never edits product code:** All product, test, and rebase-conflict edits occur in worker worktrees via dispatched worker windows.
- **Branches are permanent:** Teardown removes worktree directories (`git worktree remove`) after harvesting reflections and never deletes local or remote git branches.
- **Canonical edits only:** Edit only `rulesets/` (and leave `rules/github-open-a-pull-request-gh/SKILL.md` untouched); never edit `.cursor/` or `.claude/`.

## Open Questions

- [x] **Pluggable Parallel Operator Architecture (D1–D4)** → Resolved: `/nk-operator` in `nk-*` namespace; trust natural Niko breakpoints; rework via `/niko rework` at `Complete` (`REFLECT COMPLETE` or L1 `QA PASS`); default DoD is `draft` (see `memory-bank/active/creative/creative-pluggable-parallel-operator.md`).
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
3. Update the `## Lifecycle` table in `rulesets/niko/niko/memory-bank/active/milestones.mdc` to record that `/nk-operator` (`.cursor/skills/shared/nk-operator/SKILL.md`) also creates `memory-bank/active/milestones.md` on the coordinator's orchestration branch at wave initialization and checks off milestones (`- [ ]` → `- [x]`) as each worker completes its Playbill DoD workflow, and that a coordinator checkout with a wave `Playbill` in `projectbrief.md` runs only `/nk-operator` and capstone `/niko-archive`.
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
   - **`wave-branch` (Aggregate Orchestration Branch Merge):**
     - *When to use:* Milestones are tightly coupled internal stages of a single epic that must ship as one combined PR from the coordinator's orchestration branch (`wave-branch` = the coordinator's orchestration branch).
     - *Prerequisites:* Each worker milestone has already harvested its reflection into the coordinator and run `/niko-archive` (or L1 `active/` cleanup) in its worktree so the worker branch has no `memory-bank/active/` files that could conflict with the coordinator's `memory-bank/active/`.
     - *Procedure:* Merge each archived worker branch into the coordinator's orchestration branch (resolving any shared-file conflicts under TDD in the worker worktree before merging) and verify the test suite. Once all milestones are `- [x]` and Step 6's capstone `/niko-archive` has deleted the coordinator's `memory-bank/active/`, open the single aggregate PR from the coordinator's orchestration branch against `<base>`.
   - **Custom Skill Override:** If `Landing` is set to any `/skill-name`, spawn a worker window in the worktree to invoke that skill (halting to ask the Director if the named skill is not installed), while preserving the Operator's sibling conflict-reconciliation check whenever a PR merges into `<base>`.

### 3. Author the Four Curated DoD Workflows (`references/dod/*-workflow.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/bare-bones-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/review-loop-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/software-factory-workflow.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`, `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. In each of the four DoD workflow files:
   - State in `## Prerequisites` that the worker task is L1–L3 scoped and has reached `/niko` Step 3's `Complete` state (`activeContext.md` shows `REFLECT COMPLETE`, or latest cycle in `progress.md` is `Level 1` and `.qa-validation-status` shows `PASS`) — if a worker classified its task as Level 4, do not run the DoD workflow; escalate to the Director to split the task into L1–L3 wave milestones.
   - Include a `## Default Slot Mappings` table listing every slot used by that workflow, its default value, and at least two concrete options (matching Pinned Info Table 3: `LocalReview`: `none` | `/code-review` | `/slobac-audit` | `/ponytail-review`; `LocalReviewJudge`: `operator` [filtered LLM judgment] | `pass-through` [direct rework without filtering]; `OpenPR`: `/github-open-a-pull-request-gh` | `gh-cli-direct`; `RequiredChecks`: `all-registered` | `named: <list>` | `none`; `PRReviewTriage`: `/pr-feedback-judge` | `/wiggum-niko-coderabbit-pr` | `/txrk9-basic-pr-review`; `Landing`: `none` | `auto-merge` | `serial-merge` | `wave-branch`).
   - State that if any configured skill is not installed in the harness environment, the Operator halts and asks the Director rather than silently skipping the slot, and that every rework/CI-attempt round (`LocalReview round N/2`, `PRReviewTriage round N/2`, `CI fix attempt N/2`) is logged to the coordinator's `memory-bank/active/progress.md` so round caps survive context exhaustion.
2. Author `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md` (`draft` — Default DoD Workflow):
   - Include operator consent header, `## Prerequisites`, `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview: none`, `LocalReviewJudge: operator`, `OpenPR: /github-open-a-pull-request-gh`), and `## Phase Execution`:
     1. If `LocalReview` is not `none`, run the `LocalReview` loop (spawn worker window to run the skill; evaluate with `LocalReviewJudge` — `operator` filters to valid, worth-fixing, in-scope defects, while `pass-through` forwards all findings directly; if actionable defects survive within the 2-round cap logged in coordinator `progress.md`, spawn worker window with `/niko` + `rework` disposition and findings, which runs through completion and returns to `LocalReview`).
     2. Harvest the worker's outcome into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` (copying `memory-bank/active/reflection/reflection-<task-id>.md` if present and appending any L1 rework notes from `progress.md`, or synthesizing a summary from `tasks.md`, `progress.md`, and `.qa-validation-status` for a standalone L1 task), while keeping `memory-bank/active/` intact on the worker branch.
     3. Spawn worker window in the worktree to fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), and execute `OpenPR` in draft mode (`/github-open-a-pull-request-gh` or `gh-cli-direct` with `--draft`).
     4. Record the Draft PR URL in the coordinator's `milestones.md` / `progress.md` and stop.
3. Author `rulesets/niko/skills/nk-operator/references/dod/bare-bones-workflow.md` (`bare-bones` — Archive & Open Ready PR):
   - Include operator consent header, `## Prerequisites`, `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview: none`, `LocalReviewJudge: operator`, `OpenPR: /github-open-a-pull-request-gh`, `Landing: none` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. Optional `LocalReview` loop (if overridden from `none`).
     2. **Harvest & Archive:** Harvest the worker's reflection (`reflection-<task-id>.md` plus any L1 rework notes from `progress.md`, or synthesize from `tasks.md`, `progress.md`, and `.qa-validation-status` for a standalone L1 worker) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`. Then spawn a worker window in the worktree to run `/niko-archive` (or for a standalone L1 task where no cycle in `progress.md` was classified above Level 1, delete `memory-bank/active/` and commit `chore: clean up memory-bank/active after <task-id>` per `level1-workflow.md`).
     3. **Rebase, Open PR & Mark Ready:** If `Landing` is not `wave-branch`, spawn a worker window to fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), execute `OpenPR` (if `/github-open-a-pull-request-gh`, run it as-is and then run `gh pr ready <pr>`; if `gh-cli-direct`, run `gh pr create` without `--draft`), and record the PR URL.
     4. **Landing:** Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute the configured `Landing` mode (default `none`: leave PR open).
4. Author `rulesets/niko/skills/nk-operator/references/dod/review-loop-workflow.md` (`review-loop` — Remote PR Checks & Review Bot Loop):
   - Include operator consent header, `## Prerequisites` (L1–L3 worker in `Complete` state; repository triggers CI and/or automated review bots on non-draft PRs; `gh` CLI or GitHub MCP authenticated), `## Workflow Phases` Mermaid diagram + Legend, `## Default Slot Mappings` (`LocalReview: none`, `LocalReviewJudge: operator`, `OpenPR: /github-open-a-pull-request-gh`, `RequiredChecks: all-registered`, `PRReviewTriage: /pr-feedback-judge`, `Landing: none` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. Optional `LocalReview` loop (if overridden from `none`).
     2. **Rebase, Open PR & Mark Ready (Pre-Archive):** Keep `memory-bank/active/` on the branch so review rework folds into one final archive. Spawn a worker window to rebase onto `origin/<base>`, execute `OpenPR` (if `/github-open-a-pull-request-gh`, run it as-is and then run `gh pr ready <pr>`; if `gh-cli-direct`, run `gh pr create` without `--draft`) so non-draft CI and review bots trigger.
     3. **Check & Review Loop** (`1 mandatory initial round + up to 2 rework rounds`; max 2 CI fix attempts, logged in coordinator `progress.md`):
        - Wait for `RequiredChecks` (`all-registered` waits for all PR checks + 60–180s review-bot registration window; `named: <list>` waits for the specified check/bot names; `none` skips waiting).
        - If CI checks fail (and `< 2` CI fix attempts have run): log the attempt in coordinator `progress.md`, spawn worker window in the worktree with `/niko` (`rework` disposition + failing check details) to fix under TDD, push, and re-enter the wait. If CI fails after 2 attempts, halt and escalate `BLOCKED` to the Director with diagnosis and recommendation.
        - Once CI is green, run the `PRReviewTriage` skill (default: `Run /pr-feedback-judge <pr-url>`, or `/wiggum-niko-coderabbit-pr` / `/txrk9-basic-pr-review`) in a fresh window.
        - **Operator LLM Judgment:** Evaluate the triage output. Dismiss any comment whose sole critique is the presence or checkbox state of `memory-bank/active/` files (in-flight state removed at Archive). If actionable, in-scope defects remain (e.g., `fix in this PR` or critical/blocking issues):
          - If 2 review rework rounds have already run, halt and escalate `BLOCKED` to the Director.
          - Otherwise, log the rework round in coordinator `progress.md`, spawn a worker window in the worktree with `/niko` (`rework` disposition + the approved items/links), push to the PR branch once the rework completes, and repeat Step 3.
     4. **Harvest, Archive & Push:** Once CI is green and zero actionable review defects remain, harvest the worker's reflection (or standalone L1 summary from `tasks.md`/`progress.md`) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`, then spawn a worker window in the worktree to run `/niko-archive` (or standalone L1 `active/` cleanup), rebase onto `origin/<base>` if `<base>` advanced, verify tests, and push the clean commit.
     5. **Landing:** Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute the configured `Landing` mode (default `none`).
5. Author `rulesets/niko/skills/nk-operator/references/dod/software-factory-workflow.md` (`software-factory` — Local Adversarial QA Loop, Archive & Open PR):
   - Include operator consent header, `## Prerequisites` (L1–L3 worker in `Complete` state; at least one local adversarial review or audit skill installed and configured in `LocalReview`, e.g. `/code-review`, `/slobac-audit`, `/ponytail-review`; halt and ask Director if the configured skill is absent), `## Workflow Phases` Mermaid diagram + Legend (including `RequiredChecks` between `OpenPR + gh pr ready` and `Landing`, matching Pinned Info WF4), `## Default Slot Mappings` (`LocalReview: /code-review`, `LocalReviewJudge: operator`, `OpenPR: /github-open-a-pull-request-gh`, `RequiredChecks: all-registered`, `Landing: none` — Load `.cursor/skills/shared/nk-operator/references/landing-modes.md`), and `## Phase Execution`:
     1. **Local Adversarial QA Loop** (`1 mandatory initial audit + up to 2 rework rounds`, logged in coordinator `progress.md`):
        - For each skill in `LocalReview`:
          - Spawn a fresh window in the worktree to run the skill (`Run /<skill>`).
          - *Multi-window / context-budget awareness (e.g. `/slobac-audit`):* When invoking a suite-sharding audit skill like `/slobac-audit` that writes its report to disk (`.slobac/<run-id>/audit.md`) and requires model/context-window sizing, select an appropriate model and pass its context window budget and target test directory in the skill invocation (or run its pointer-only orchestrator at depth 0 pointed at the worktree's test directory and `--workdir`), keeping discovery in its own window separate from remediation.
          - Evaluate findings via `LocalReviewJudge`: under `operator` (default), filter to valid, worth-fixing, in-scope defects; under `pass-through`, forward all reported findings (or the report path) directly; under a custom judge skill, invoke that skill.
          - If actionable defects survive: if 2 local rework rounds have already run, halt and escalate `BLOCKED` to the Director; otherwise log the rework round in coordinator `progress.md`, spawn a fresh worker window in the worktree with `/niko` (`rework` disposition + the surviving defects or report path), and once the rework completes, re-run the `LocalReview` check.
     2. **Harvest & Archive:** Once `LocalReview` passes with zero actionable defects, harvest the worker's reflection (or standalone L1 summary from `tasks.md`/`progress.md`) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md`, then spawn a worker window in the worktree to run `/niko-archive` (or standalone L1 `active/` cleanup).
     3. **Rebase, Open PR & Mark Ready:** If `Landing` is not `wave-branch`, in the worker worktree fetch `origin/<base>`, rebase onto `origin/<base>` (resolving any conflicts under TDD and verifying tests), execute `OpenPR` (if `/github-open-a-pull-request-gh`, run it as-is and then run `gh pr ready <pr>`; if `gh-cli-direct`, run `gh pr create` without `--draft`).
     4. **Verify Checks & Land:** Confirm `RequiredChecks` pass on the opened PR (up to 2 TDD fix attempts logged in coordinator `progress.md` if CI fails), then load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute `Landing` (default `none`).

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
     - `Operator` (`you`: the `/nk-operator` session acting as the `🧑‍💻 operator` to every worker; never writes product code or fixes tests in the coordinator checkout; never deletes local or remote git branches; the coordinator checkout runs only `/nk-operator` and the final capstone `/niko-archive`, never a sub-run `/niko`).
     - `Worker` (subagent window running `/niko*` in an isolated git worktree within the depth-2 ceiling `Operator [depth 0] → Worker [depth 1] → Preflight/QA [depth 2]`; answers to its Operator without knowing or caring that its Operator is an agent; owns keeping its branch rebased onto `origin/<base>` and resolving merge conflicts under TDD).
   - **Subagent Dispatch Contract (Anti-Overprompting):**
     - State the rule succinctly: **Never compete with a skill's own instructions when launching a subagent.**
     - Open the subagent prompt with the skill invocation the way a person would (`Run /niko for <target>`, `Run the /niko-build skill`, `Run the /niko-archive skill`, `Run /code-review`).
     - Include only the four permitted context items that the skill cannot read from disk:
       1. **Worktree path & isolation boundary:** `Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.`
       2. **Initial kickoff target & intent:** On initial `/niko` kickoff, the ticket/task identifier and `"Treat the task definition as approved intent"` (plus evaluating first whether a bug/issue is already resolved or invalid, returning `CLOSE_CANDIDATE` or `DEFERRED` without a PR if so).
       3. **Rework disposition & payload:** When invoking `/niko` for rework (when the worker is in `/niko` Step 3's `Complete` state), explicitly state `rework` and pass the concise findings, report file path, or PR comment URLs so `/niko` Step 3a proceeds directly to Step 3b without stalling.
       4. **Branch hygiene & conflict duty:** When preparing or updating a PR, fetch `origin/<base>`, keep the worktree branch rebased onto `origin/<base>`, and resolve any conflicts under TDD.
     - Do not paste ticket bodies, file lists, TDD tutorials, or machine-local memory commands (`optmem` / `summem` are governed by workspace rules).
     - **Think before delegating:** Choose each subagent's model deliberately (respecting verification model selection rules for Preflight/QA and context-window budgets for heavy audit skills like `/slobac-audit`). If a Playbill names a skill that is not installed in the harness environment, halt and ask the Director rather than silently skipping it.
   - **Playbill Resolution, Slot Catalog & DoD Workflow Routing Table:**
     - Define a **Playbill** (`Workflow` slug + optional `Slot Overrides`).
     - Embed the 4-row DoD Workflow routing table using the installed path convention:
       - `draft` *(Default)* → `.cursor/skills/shared/nk-operator/references/dod/draft-workflow.md`
       - `bare-bones` → `.cursor/skills/shared/nk-operator/references/dod/bare-bones-workflow.md`
       - `review-loop` → `.cursor/skills/shared/nk-operator/references/dod/review-loop-workflow.md`
       - `software-factory` → `.cursor/skills/shared/nk-operator/references/dod/software-factory-workflow.md`
     - Include the Complete Slot Catalog table (with ≥2 concrete options per slot) and show the canonical ~10-line Playbill skill format so Directors can pass a custom Playbill skill (e.g. `/txrk9-shop-dod` with `disable-model-invocation: true`) or inline overrides.
   - **State Machine Diagram & Step Definitions (`Step 0` through `Step 6`):**
     - **Step 0: Ensure Memory Bank & Detect Active Wave:** Ensure persistent memory-bank files exist in the coordinator checkout. Check `memory-bank/active/milestones.md` and `memory-bank/active/projectbrief.md`:
       - If `milestones.md` exists and `projectbrief.md` records a `**Playbill:**`, resume the active wave (reconciling `milestones.md` and the round/attempt counters in `progress.md` against `git worktree list` and `gh pr list` without re-asking the Director for the Playbill).
       - If `milestones.md` exists without a `**Playbill:**` in `projectbrief.md` (a solo Level 4 project is in flight), warn the Director and ask whether to convert it into an `/nk-operator` wave or stop.
     - **Step 1: Clarify Wave Intent & Playbill:** Parse tasks (ensuring each milestone is L1–L3 scoped per `milestones.mdc`; split any epic-sized item before starting), identify independent vs. sequenced dependencies (grouping two issues into one worker only when they modify the exact same files inseparably), resolve the Playbill (`Workflow` + effective `Slot Mappings`), verify any workflow prerequisites, and present a concise Wave Preview (Tasks, Execution DAG/order, Playbill Workflow, and effective Slot Mappings) to the Director for confirmation.
     - **Step 2: Initialize Coordinator Memory Bank (`milestones.md`, `tasks.md` & `progress.md`):** Ensure the coordinator is on an orchestration branch or worktree (so `milestones.md` is not committed to `<base>` before workers branch). Write:
       - `projectbrief.md` (recording `**Playbill:** <workflow>` and the effective Slot Mappings)
       - `milestones.md` (following `milestones.mdc` and `level4-preflight.md` — `# Milestones: <wave-id>` header, `- [ ]` checkboxes only under `## Execution Order`, shared-artifact handoff rules under `## Cross-milestone invariants & constraints`, and `### <checkbox text>` with `Done:` and `Risks:` under `## Per-milestone done and risks`)
       - `tasks.md` (stub carrying `* Task ID: <wave-id>` matching the `# Milestones: <wave-id>` header in `milestones.md`)
       - `activeContext.md` (`**Phase:** OPERATOR WAVE - IN-PROGRESS` — never `REFLECT COMPLETE` or an L1–L3 sub-run phase)
       - `progress.md` (recording `**Complexity:** Level 4` so capstone `/niko-archive` routes to `level4-archive.md`)
       Then commit.
     - **Step 3: Provision Worker Worktrees:** For each ready milestone in the `Execution Order` DAG (whose predecessors are complete and, if required, merged into `<base>`), create an isolated git worktree (`git worktree add -b <branch> <worktree-path> <base>`) and run any environment bootstrap specified in `memory-bank/techContext.md`.
     - **Step 4: Drive Worker Windows Across Natural Niko Breakpoints:** Launch background worker windows (`run_in_background: true` when parallel). Whenever a worker stops at a natural Niko breakpoint (e.g., L3 `PREFLIGHT - COMPLETE (PASS)` waiting for `/niko-build`, or a context limit/crash), inspect the worker's `memory-bank/active/activeContext.md` and launch a **fresh context window** in that worktree with the next `/niko*` skill. If a worker classifies its task as **Level 4**, halt that worker and escalate to the Director with a recommendation to split it into L1–L3 wave milestones rather than running a DoD workflow on it. If a worker reports `CLOSE_CANDIDATE`, `DEFERRED`, or `BLOCKED`, verify the claim (ensuring unused shipped production symbols are moved to test files rather than closed without a PR) and escalate genuine forks to the Director with a recommendation.
     - **Step 5: Execute the Playbill's DoD Workflow & Harvest Outcome:** Once an L1–L3 worker reaches `/niko` Step 3's `Complete` state (`activeContext.md` shows `REFLECT COMPLETE`, or latest cycle in `progress.md` is `Level 1` and `.qa-validation-status` shows `PASS`), load the Playbill's DoD workflow file from `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` and execute it using the effective Slot Mappings (logging DoD stage transitions and rework/CI round counters to the coordinator's `progress.md`). Ensure the worker's reflection (copying `reflection-<task-id>.md` if present and appending any L1 rework notes from `progress.md`, or synthesizing a summary from `tasks.md`, `progress.md`, and `.qa-validation-status` for a standalone L1 worker) is harvested into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before archive/teardown deletes the worker's `active/` directory. Mark the milestone `- [x]` in the coordinator's `milestones.md` and loop back to Step 3 for any newly unblocked milestones.
     - **Step 6: Wave Capstone Archive & Teardown:** When all milestones in the coordinator's `milestones.md` are `- [x]`, remove completed worker worktrees (`git worktree remove <path>`, never deleting branches), verify `progress.md` has `**Complexity:** Level 4`, and run `/niko-archive` in the coordinator checkout (`level4-archive.md`) to inline the harvested `memory-bank/active/reflection/` files into `memory-bank/archive/systems/YYYYMMDD-<wave-id>.md` and clear the coordinator's `memory-bank/active/`. (If `Landing` is `wave-branch`, open the single aggregate PR from the coordinator's orchestration branch against `<base>` now that `memory-bank/active/` is clean.) Report final wave outcomes and recommend whether to open a PR for or discard the coordinator orchestration branch based on `git diff <base>..HEAD`.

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
- **Challenge 2 — `level4-preflight.md` Check 1 and Check 2 validate `# Milestones: <task-id>` against `tasks.md` and reject extra `- [ ]` / `- [x]` checkboxes in `milestones.md`:**
  - *Mitigation:* `nk-operator/SKILL.md` Step 2 writes `* Task ID: <wave-id>` in `tasks.md` matching `# Milestones: <wave-id>` in `milestones.md`, and uses GFM checkboxes (`- [ ]` / `- [x]`) only under `## Execution Order`.
- **Challenge 3 — A rework cycle on an L2/L3 task may classify as Level 1 (which has no `/niko-reflect` phase mapping in `level1-workflow.md`):**
  - *Mitigation:* Do not invoke `/niko-reflect` on an L1 cycle. `/niko` Step 3 already recognizes a latest `Level 1` cycle in `progress.md` with `.qa-validation-status` `PASS` as `Complete`, `level1-workflow.md` Wrap-Up already routes rework of an L2+ task to `/niko-archive`, and `niko-archive/SKILL.md` Step 2 routes on the highest complexity level across `progress.md` while inlining the preserved `reflection-<task-id>.md` from the earlier L2+ cycle plus all `progress.md` cycles.
- **Challenge 4 — Multi-agent audit skills like `/slobac-audit` exhaust context if discovery and remediation share a window, or stall if invoked without a context-window budget:**
  - *Mitigation:* Document in `software-factory-workflow.md` (and `nk-operator/SKILL.md`'s "Think before delegating" rule) that report-writing audit skills like `/slobac-audit` run discovery in a dedicated window with an explicit model and context-window size argument, writing their report to disk, before `/niko` rework runs in a fresh window against that saved report.
- **Challenge 5 — `rules/github-open-a-pull-request-gh/SKILL.md` hard-codes `--draft`:**
  - *Mitigation:* Rather than telling the subagent "do not pass `--draft`" (which would compete with the skill's own text), non-draft DoD workflows (`bare-bones`, `review-loop`, `software-factory`) invoke `/github-open-a-pull-request-gh` as-is and then promote the PR with `gh pr ready <pr>` (or use the second concrete `OpenPR` option `gh-cli-direct`).
- **Challenge 6 — `/pr-feedback-judge` requires GitHub PR URLs and cannot judge pre-PR `LocalReview` findings:**
  - *Mitigation:* `/pr-feedback-judge` is scoped exclusively to `PRReviewTriage` (post-PR). Pre-PR `LocalReviewJudge` ships with `operator` (filtered LLM judgment using the Valid/Worth-fixing/In-scope rubric) and `pass-through` (direct forwarding into `/niko` rework).
- **Challenge 7 — A worker task that classifies as Level 4 never reaches `REFLECT COMPLETE` or L1 `QA PASS` and has no `/niko` Step 3a rework path:**
  - *Mitigation:* Wave milestones must be L1–L3 scoped (matching `milestones.mdc`). If a worker classifies its task as Level 4, the Operator halts that worker before DoD and escalates to the Director with a recommendation to split the task into L1–L3 wave milestones.

## Pre-Mortem

- **Likely cause 1 — Operator over-prompts worker subagents, causing workers to skip discovery or fight their own phase rules:**
  - *Plan response:* Addressed in Unit 4 by making the 4-item Subagent Dispatch Contract (`"Never compete with a skill's own instructions when launching a subagent"`) a prominent section in `nk-operator/SKILL.md` and using `gh pr ready <pr>` after `/github-open-a-pull-request-gh` instead of overriding `--draft` in the prompt.
- **Likely cause 2 — Wave capstone archive (`level4-archive.md`) fails to route or has no worker reflections to inline:**
  - *Plan response:* Addressed in Units 3 and 4 by recording `**Complexity:** Level 4` in the coordinator's `progress.md` at wave initialization and harvesting each worker's reflection (or synthesized L1 summary from `tasks.md`/`progress.md`) into the coordinator's `memory-bank/active/reflection/reflection-<milestone-id>.md` before the worker runs `/niko-archive` and before `git worktree remove`.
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
