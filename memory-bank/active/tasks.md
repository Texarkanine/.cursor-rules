# Task: Pluggable Parallel Niko Operator (`/nk-operator`)

* Task ID: niko-parallel-operator
* Complexity: Level 3
* Type: feature

Design and build `/nk-operator` — the pluggable parallel operation system for Niko workflows ([#119](https://github.com/Texarkanine/.cursor-rules/issues/119)) — along with `/gh-open-pr` and foundational L4 rework/archive support in `/niko` and `/niko-archive`. `/nk-operator` uses standard Level 4 `milestones.md` bookkeeping where waves emerge naturally from unblocked chunks of the `Execution Order` DAG, dispatches fresh context windows across natural Niko breakpoints for L1–L4 workers in isolated worktrees, and drives completion through an open-ended **Playbill** architecture (`DoD Workflow` × `Slot Overrides`).

## Pinned Info

### 1. Three-Tier Role Hierarchy & L4 DAG Wave Loop

`/nk-operator` establishes a three-tier hierarchy (`Director` → `Operator` → `Worker`) and uses standard Level 4 `milestones.md` bookkeeping in the coordinator checkout. Each milestone in `milestones.md` is a task to operate a worker on in an isolated git worktree, and waves emerge naturally from finding all currently unblocked `- [ ]` milestones in the `Execution Order` DAG. Workers may run at any complexity level (L1, L2, L3, or L4).

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef win fill:#f3e5f5,stroke:#7b1fa2;
    classDef dod fill:#fff3e0,stroke:#ef6c00;

    Director(["Director invokes /nk-operator<br>(with tasks + optional Playbill)"]) --> Reentry{"Coordinator active/<br>milestones.md exists?"}:::op
    Reentry -->|"Yes"| Resume["Resume from milestones.md<br>& progress.md"]:::op
    Reentry -->|"No"| Init["Resolve Playbill (Workflow + Slot Overrides),<br>write projectbrief.md, milestones.md (DAG),<br>tasks.md & progress.md,<br>confirm restatement with Director"]:::op

    Init --> DAG{"Unblocked [ ] milestones<br>in Execution Order DAG?"}:::op
    Resume --> DAG

    DAG -->|"Yes (current wave)"| PrepWT["Provision isolated worker worktree per ready milestone<br>git worktree add -b ..."]:::op
    PrepWT --> WinNiko["Spawn Worker Window:<br>Run /niko <task> (approved intent)<br>through natural breakpoint"]:::win
    WinNiko --> Stopped{"Worker state at<br>natural stop?"}:::op
    Stopped -->|"In-flight breakpoint<br>(e.g. L3 Preflight PASS /<br>L4 next sub-milestone)"| NextWin["Spawn fresh Worker Window:<br>Run next /niko* command"]:::win
    NextWin --> Stopped
    Stopped -->|"Complete<br>(L2/L3 REFLECT COMPLETE |<br>L1 QA PASS | L4 all [x])"| RunDoD[["Execute Playbill DoD Workflow<br>(references/dod/<slug>-workflow.md)"]]:::dod
    RunDoD --> Harvest["Harvest worker reflection(s) into<br>coordinator memory-bank/active/reflection/<br>+ mark milestone [x] in coordinator milestones.md"]:::op
    Harvest --> DAG

    DAG -->|"All [x]"| Capstone(["Remove worker worktrees (keep branches)<br>+ run /niko-archive (capstone) in coordinator"])
```

### 2. Open-Ended Playbill & Curated DoD Workflows (`draft`, `basic`, `review-loop`, `software-factory`)

A **Playbill** names a DoD workflow `<slug>` (resolved openly via `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`, defaulting to `draft`) and supplies non-strict **Slot Overrides** for any subset of its slots. The `OpenPR` slot defaults to `/gh-open-pr`, which natively accepts `draft` (default) or `non-draft` specs and rebases onto `origin/<base>` before pushing.

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    subgraph WF1["draft (Default)"]
        D0(["Complete"]) --> D_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        D_LR --> D_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        D_LRJ -->|"Issues"| D_RW["/niko rework"]:::niko --> D_LR
        D_LRJ -->|"Clean / none"| D1[["🔌 OpenPR<br>(spec: draft)"]]:::slot --> D2(["Done"])
    end

    subgraph WF2["basic"]
        B0(["Complete"]) --> B_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        B_LR --> B_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        B_LRJ -->|"Issues"| B_RW["/niko rework"]:::niko --> B_LR
        B_LRJ -->|"Clean / none"| B1["/niko-archive"]:::niko --> B2[["🔌 OpenPR<br>(spec: non-draft)"]]:::slot --> B3[["🔌 Landing<br>(default: none)"]]:::slot --> B4(["Done"])
    end

    subgraph WF3["review-loop (Remote PR Checks Drive Rework)"]
        R0(["Complete"]) --> R_LR[["🔌 LocalReview<br>(default: none)"]]:::slot
        R_LR --> R_LRJ[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        R_LRJ -->|"Issues"| R_RW0["/niko rework"]:::niko --> R_LR
        R_LRJ -->|"Clean / none"| R1[["🔌 OpenPR<br>(spec: non-draft, pre-archive)"]]:::slot
        R1 --> R2[["🔌 RequiredChecks<br>(default: all-registered)"]]:::slot
        R2 --> R3[["🔌 PRReviewTriage<br>(default: /pr-feedback-judge)"]]:::slot
        R3 -->|"Issues"| R4["/niko rework + push"]:::niko --> R2
        R3 -->|"Clean"| R5["/niko-archive + push"]:::niko --> R6[["🔌 Landing<br>(default: none)"]]:::slot --> R7(["Done"])
    end

    subgraph WF4["software-factory (Local Adversarial QA Drives Rework)"]
        S0(["Complete"]) --> S1[["🔌 LocalReview<br>(default: /code-review)"]]:::slot
        S1 --> S2[["🔌 LocalReviewJudge<br>(default: operator)"]]:::slot
        S2 -->|"Issues"| S3["/niko rework"]:::niko --> S1
        S2 -->|"Clean"| S4["/niko-archive"]:::niko --> S5[["🔌 OpenPR<br>(spec: non-draft)"]]:::slot --> S6[["🔌 RequiredChecks<br>(default: all-registered)"]]:::slot --> S7[["🔌 Landing<br>(default: none)"]]:::slot --> S8(["Done"])
    end
```

### 3. Complete Slot Catalog & Concrete Options (≥2 Concrete Options at Every Slot)

| Slot Name | Workflows Using Slot | Default Option | Concrete Shipped or Supported Options (≥2 per slot) |
|---|---|---|---|
| **`LocalReview`** | `draft`, `basic`, `review-loop`, `software-factory` | `none` *(in `draft`, `basic`, `review-loop`)*;<br>`/code-review` *(in `software-factory`)* | 1. `none` *(skip pre-PR local review)*<br>2. `/code-review` *(single-window adversarial code review)*<br>3. `/slobac-audit` *(two-window test suite smell audit writing `.slobac/<run-id>/audit.md`)*<br>4. `/ponytail-review` *(over-engineering review)* or any custom review skill |
| **`LocalReviewJudge`** | `draft`, `basic`, `review-loop`, `software-factory` | `operator` | 1. `operator` *(Filtered Operator LLM Judgment: evaluates `LocalReview` findings against Valid? Worth fixing? In scope? and passes only surviving defects to `/niko` rework)*<br>2. `pass-through` *(Direct Rework: sends all `LocalReview` findings or report path directly into `/niko` rework without filtering)*<br>3. Any custom local-findings judge skill |
| **`OpenPR`** | `draft`, `basic`, `review-loop`, `software-factory` | `/gh-open-pr` | 1. `/gh-open-pr` *(new bundled skill: fetches `origin/<base>`, rebases under TDD, resolves repo/owner/fallback PR template, and opens a `draft` [default] or `non-draft` PR per the workflow's spec)*<br>2. `/github-open-a-pull-request-gh` *(legacy draft-only skill in `rules/`)*<br>3. Any custom PR-opening skill |
| **`RequiredChecks`** | `review-loop`, `software-factory` | `all-registered` | 1. `all-registered` *(waits for all status checks registered on the PR via `gh pr checks`, plus a 60–180s settle window for review bots in `review-loop`)*<br>2. `named: <check1, check2, ...>` *(waits specifically for the Director-listed CI check and review bot names to register and finish)*<br>3. `none` *(do not wait on remote status checks)* |
| **`PRReviewTriage`** | `review-loop` | `/pr-feedback-judge` | 1. `/pr-feedback-judge` *(bundled skill: fetches PR reviews and inline diff comments with anchor-state resolution and outputs per-item Valid/Worth-fixing/In-scope dispositions)*<br>2. `/wiggum-niko-coderabbit-pr` *(CodeRabbit PR review loop skill in `rules/`)* or `/txrk9-basic-pr-review` *(PR review skill in `rules/`)*<br>3. Any custom PR review triage skill |
| **`Landing`** | `basic`, `review-loop`, `software-factory` | `none` | 1. `none` *(leave the verified, archived PR open for the Director to merge)*<br>2. `auto-merge` *(enable `gh pr merge <pr> --auto --squash --delete-branch=false` and rebase on sibling conflict)*<br>3. `serial-merge` *(serially squash-merge one ready PR at a time into `<base>` and rebase remaining active worktrees)*<br>4. `wave-branch` *(merge completed, archived worker branches into the coordinator's orchestration branch for one aggregate PR after capstone archive)* |

## Component Analysis

### Affected Components
- `rulesets/niko/skills/niko/SKILL.md`: Updates `Step 2` and `Step 2a` (and the state machine flowchart) so that when all milestones in `milestones.md` are `- [x]`, L4 routes to `Step 3a: Determine Disposition` (`Archive` or `Rework`) and a new `Step 2b: Initiate L4 Rework` (appending `- [ ] Rework: <summary>` to `milestones.md` and `## Rework` to `projectbrief.md`, clearing leftover sub-run files, committing `chore: initiating rework on [task-id]`, and routing to Step 7). This enables L4 tasks (both solo and inside `/nk-operator` worker worktrees) to undergo `/niko rework` seamlessly.
- `rulesets/niko/skills/niko-archive/SKILL.md`: Updates `Step 1` and `Step 2` so that if `memory-bank/active/milestones.md` exists, the complexity level is identified as **Level 4** even if `Step 2a` already deleted the sub-run `progress.md` and `tasks.md`.
- `rulesets/niko/niko/memory-bank/active/milestones.mdc`: Updates `## Lifecycle` to include `/niko` L4 Rework and `/nk-operator` milestone orchestration.
- `rules/gh-open-pr/SKILL.md` & `rules/gh-open-pr/references/pull_request_template.md`: New, lean PR-opening skill that rebases onto `origin/<base>` under TDD, resolves the PR template (repo → owner `.github` → bundled fallback), and opens either a `draft` (default) or `non-draft` PR per caller/workflow spec.
- `rulesets/niko/skills/gh-open-pr` & `rulesets/niko/skills/pr-feedback-judge`: Symlinks to `../../../rules/gh-open-pr` and `../../../rules/pr-feedback-judge`.
- `rulesets/niko/skills/nk-operator/SKILL.md`: The `/nk-operator` coordinator skill — defines the `Director` → `Operator` → `Worker` hierarchy, the anti-overprompting subagent dispatch contract, open-ended Playbill resolution (`.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`), standard L4 `milestones.md` DAG wave execution across L1–L4 workers, worker reflection harvesting, and wave capstone archive/teardown.
- `rulesets/niko/skills/nk-operator/references/dod/{draft,basic,review-loop,software-factory}-workflow.md`: Curated DoD workflow state machines with explicit prerequisites, Mermaid diagrams, default slot mappings, durable round-counter logging in coordinator `progress.md`, missing-skill halt guard, and execution procedures.
- `rulesets/niko/skills/nk-operator/references/landing-modes.md`: Pluggable `Landing` slot modes (`none` [default], `auto-merge`, `serial-merge`, `wave-branch`) and branch rebase / conflict-reconciliation procedures.
- `rulesets/niko/README.md`: Updates the `nk-*` namespace description and adds a concise, human-oriented overview of `/nk-operator` and Playbills, plus links to `gh-open-pr` and `pr-feedback-judge`.

### Cross-Module Dependencies
- `nk-operator/SKILL.md` → `memory-bank/active/milestones.md` (`milestones.mdc`, `level4-plan.md`, `level4-preflight.md`, `niko-archive/SKILL.md`): Coordinator bookkeeping is standard L4 (`projectbrief.md` + `milestones.md`) on the coordinator's orchestration branch. Waves emerge naturally by selecting all currently unblocked `- [ ]` milestones from the `Execution Order` DAG in `milestones.md`.
- `niko/SKILL.md` Step 2/2a/2b & `niko-archive/SKILL.md` Step 2 → Worker L1–L4 tasks: Because `niko/SKILL.md` routes an all-`[x]` L4 task to `Step 3a` (`Archive` or `Rework` → `Step 2b`) and `niko-archive/SKILL.md` recognizes `milestones.md` as Level 4, a worker in an isolated worktree reaches `Complete` at `REFLECT COMPLETE` (L2/L3), `Level 1` + `.qa-validation-status` `PASS` (L1), or all milestones `- [x]` in `milestones.md` (L4), and supports `/niko rework` and `/niko-archive` at all four levels!
- `nk-operator/SKILL.md` → `level4-archive.md`: Before worker archive/teardown deletes a worker's `memory-bank/active/`, `/nk-operator` harvests the worker's reflection file(s) (`memory-bank/active/reflection/reflection-*.md`, or synthesizes a summary from `tasks.md`, `progress.md`, and `.qa-validation-status` for a standalone L1 worker) into the coordinator's `memory-bank/active/reflection/` so `level4-archive.md` Step 1 has all milestone outcomes ready to inline.
- DoD workflows → `rules/gh-open-pr/SKILL.md`: The DoD workflow passes the PR spec (`draft` in `draft-workflow.md`; `non-draft` in `basic-workflow.md`, `review-loop-workflow.md`, and `software-factory-workflow.md`) to the `OpenPR` slot (`/gh-open-pr`), which natively honors both specs and rebases onto `origin/<base>` before pushing.
- `rulesets/niko/README.md` → `scripts/check-ruleset-readme-links.sh`: Links in `rulesets/niko/README.md` to symlinked skills (`gh-open-pr`, `pr-feedback-judge`) must target `../../rules/<name>/SKILL.md`, while links to native files under `rulesets/niko/skills/nk-operator/` target `./skills/nk-operator/...`.

### Boundary Changes
- Updates `rulesets/niko/skills/niko/SKILL.md`, `rulesets/niko/skills/niko-archive/SKILL.md`, and `rulesets/niko/niko/memory-bank/active/milestones.mdc` to support L4 rework and `milestones.md`-based archive routing.
- Adds `rules/gh-open-pr/SKILL.md` (and `references/pull_request_template.md`) and symlinks `gh-open-pr` and `pr-feedback-judge` into `rulesets/niko/skills/`.
- Adds `/nk-operator` skill and `references/` tree under `rulesets/niko/skills/nk-operator/`.
- Leaves `rules/github-open-a-pull-request-gh/SKILL.md` and `level{1,2,3,4}-workflow.md` untouched.

### Invariants & Constraints
- **Never compete with a skill's own instructions when launching a subagent:** Subagent prompts open with the skill invocation the way a person would, passing only what the skill requires from the caller: (1) worktree path and isolation boundary, (2) ticket/scope and pre-approved intent on initial `/niko` kickoff, (3) `rework` disposition plus findings/report-path/PR-URL on `/niko` rework, or (4) the workflow's slot spec (such as `draft` or `non-draft` for `OpenPR`, or context window budget for `/slobac-audit`).
- **Open-ended DoD workflow resolution:** Do not hardcode the count of DoD workflows in workflow prompts; resolve `Workflow: <slug>` to `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md`.
- **Role vocabulary:** `Director` (caller of `/nk-operator`) → `Operator` (`you`, the `/nk-operator` session) → `Worker` (subagent running `/niko*` in an isolated worktree). Never use the word "human".
- **Setup-agnostic memory:** Do not hardcode `~/.optmem/memo` or `.summem/summem` in canonical Niko files.
- **Operator never edits product code:** All product, test, and rebase-conflict edits occur in worker worktrees via dispatched worker windows.
- **Branches are permanent:** Teardown removes worktree directories (`git worktree remove`) after harvesting reflections and never deletes local or remote git branches.
- **Canonical edits only:** Edit only `rules/` and `rulesets/` (leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched); never edit `.cursor/` or `.claude/`.

## Open Questions

- [x] **Pluggable Parallel Operator Architecture (D1–D4)** → Resolved: `/nk-operator` in `nk-*` namespace; standard L4 `milestones.md` DAG bookkeeping where waves emerge from unblocked DAG nodes; support L1–L4 workers by adding L4 rework/archive support to `niko/SKILL.md` and `niko-archive/SKILL.md` (see `memory-bank/active/creative/creative-pluggable-parallel-operator.md`).
- [x] **Naming, Role Vocabulary, and Plug-In Packaging (`Playbill`, `Director`, Open-Ended DoD Workflows, `/gh-open-pr`, `Landing` Slot)** → Resolved: `Director` → `Operator` → `Worker`; open-ended `Playbill` = `Workflow` (`draft`, `basic`, `review-loop`, `software-factory`, ...) + `Slot Overrides`; new `/gh-open-pr` skill supports `draft` and `non-draft` specs plus base-branch rebase; `Landing` slot defaults to `none` (see `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`).

## Test Plan (TDD)

### Behaviors to Verify

No new executable behavior.

### Test Infrastructure

- Framework: POSIX shell verification scripts invoked via `make test` (`./scripts/check-ruleset-symlinks.sh`, `./scripts/check-ruleset-readme-links.sh`) and Python `unittest` (`tests/choose-verification-model`).
- Test location: `scripts/` and `Makefile`.
- Conventions: Every symlink in `rulesets/` must resolve on disk; every internal link in `rulesets/**/README*` must resolve and point to canonical `rules/` paths rather than symlink stubs.
- New test files: none (all deliverables are prose/policy skill, workflow reference, rule table, symlink, and README artifacts).

### Integration Tests

- `make test`: Verifies that all new symlinks (`rulesets/niko/skills/gh-open-pr`, `rulesets/niko/skills/pr-feedback-judge`) resolve and that all links in `rulesets/niko/README.md` satisfy `check-ruleset-readme-links.sh`.

## Implementation Plan

### 1. Add Foundational L4 Rework & Archive Support to `niko` and `niko-archive` — prose/policy

- Files:
  - `rulesets/niko/skills/niko/SKILL.md`
  - `rulesets/niko/skills/niko-archive/SKILL.md`
  - `rulesets/niko/niko/memory-bank/active/milestones.mdc`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`

1. Update `rulesets/niko/skills/niko/SKILL.md`:
   - In the State Machine Mermaid flowchart and `## Step 2: Assess L4 Sub-run`:
     - Add condition `All done`: every milestone in `milestones.md` is already `- [x]` and no sub-run is in progress → `Step 3a` (`Determine Disposition`).
     - In `### Step 2a: Advance L4 Milestone`, when every milestone is `- [x]` (`All done`), route to `Step 3a` (`Determine Disposition`: **rework** or **archive**?) instead of jumping straight to `Archive`.
     - In `### Step 3a: Determine Disposition`, if the operator selects **Rework**:
       - When `milestones.md` exists (`L4` rework → `Step 2b: Initiate L4 Rework`): append `- [ ] Rework: <concise summary>` to the checklist under `## Execution Order` in `milestones.md` (and a matching `### Rework: <concise summary>` Done/Risks block under `## Per-milestone done and risks`), append a **Rework** section to `projectbrief.md`, delete any leftover sub-run files (`tasks.md`, `activeContext.md`, `progress.md`, `creative/`, `troubleshooting/`, `.qa-validation-status`, `.preflight-status`), commit `chore: initiating rework on [task-id]`, and proceed to `Step 7` (`Classify Complexity`).
       - When `milestones.md` does not exist (Standalone rework): proceed to `Step 3b` as before.
2. Update `rulesets/niko/skills/niko-archive/SKILL.md`:
   - In `## Step 1: Load Memory Bank Files`, list `memory-bank/active/milestones.md` (if present) alongside `tasks.md`, `activeContext.md`, and `progress.md` (noting those three may be absent after `Step 2a` completed an L4 run).
   - In `## Step 2: Determine Complexity Level`, state first: `If memory-bank/active/milestones.md exists, the task's complexity level is Level 4.` Otherwise determine the highest level from `progress.md` as before.
3. Update `rulesets/niko/niko/memory-bank/active/milestones.mdc`:
   - In `## Lifecycle`, add rows for `/niko` Step 3a/2b (L4 rework appends a `- [ ] Rework: ...` milestone when all prior milestones were `- [x]`) and `/nk-operator` (`.cursor/skills/shared/nk-operator/SKILL.md` drives `milestones.md` DAG waves across isolated worker worktrees).

### 2. Author `/gh-open-pr` Skill & Bundle Default Slot Skills into `rulesets/niko/skills/` — prose/policy

- Files:
  - `rules/gh-open-pr/SKILL.md`
  - `rules/gh-open-pr/references/pull_request_template.md`
  - `rulesets/niko/skills/gh-open-pr`
  - `rulesets/niko/skills/pr-feedback-judge`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Create `rules/gh-open-pr/references/pull_request_template.md` with the canonical fallback PR template (`Goal`, `What's here`, `How I know it works`, `What changes for a user`).
2. Create `rules/gh-open-pr/SKILL.md` (`name: gh-open-pr`, trigger description covering opening a GitHub pull request with `gh` in either draft or ready/non-draft state, while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched):
   - **Pre-flight & Branch Hygiene:** Verify not on the default branch (`main`/`master`); fetch `origin/<base>` (`git --no-pager fetch origin <base>`); if behind `origin/<base>`, rebase onto `origin/<base>`, resolve any conflicts under TDD, and verify the test suite passes.
   - **Template Resolution (read only the one template used):**
     1. Repo `.github/pull_request_template.md` (or `.github/PULL_REQUEST_TEMPLATE.md`).
     2. Owner `.github` community-health default (`gh api "repos/<owner>/.github/contents/.github/pull_request_template.md" --jq .content`, base64-decoded).
     3. Fallback `references/pull_request_template.md` next to this skill.
   - **Preparation & PR Creation:** Commit any uncommitted work using Conventional Commits (`git --no-pager commit --no-gpg-sign ...`), push the branch (`git --no-pager push -u origin HEAD`), write the completed PR body to a `mktemp` file, and run `gh pr create --title "<conventional-title>" --body-file "${TEMPFILE}"`:
     - **Draft vs. Non-Draft Spec:** Default to passing `--draft`. If the caller or invoking workflow specifies **non-draft** (or **ready**), omit `--draft` (and if a draft PR already exists for the branch, run `gh pr ready`).
   - **Output:** Print `PR Opened: [<title>](<url>)`.
3. Create relative symlinks in `rulesets/niko/skills/`:
   - `rulesets/niko/skills/gh-open-pr` → `../../../rules/gh-open-pr`
   - `rulesets/niko/skills/pr-feedback-judge` → `../../../rules/pr-feedback-judge`
4. Run `make test-symlinks` to confirm all symlinks resolve cleanly.

### 3. Author Landing Slot Reference & Curated DoD Workflows (`references/`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/references/landing-modes.md`
  - `rulesets/niko/skills/nk-operator/references/dod/draft-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/basic-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/review-loop-workflow.md`
  - `rulesets/niko/skills/nk-operator/references/dod/software-factory-workflow.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`, `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Author `rulesets/niko/skills/nk-operator/references/landing-modes.md` defining the concrete options for the `Landing` slot shared by `basic`, `review-loop`, and `software-factory`:
   - **`none` (Default — Leave PR Open):** Leave the verified, archived PR open for the Director to review and merge. If a downstream milestone in `milestones.md`'s `Execution Order` DAG depends on this milestone's changes being on `<base>`, pause that dependent DAG branch and inform the Director which PR must be merged before the dependent milestone can branch its worktree.
   - **`auto-merge` (GitHub Auto-Merge):**
     - *Prerequisites:* Repository has GitHub Auto-Merge enabled and at least one required status check configured on `<base>`.
     - *Procedure:* Enable auto-merge (`gh pr merge <pr> --auto --squash --delete-branch=false`, or invoke the custom skill bound to `Landing`). If a sibling PR merges into `<base>` first and causes this PR's `mergeStateStatus` to become `DIRTY` (`CONFLICTING`) or `BEHIND`, dispatch a worker window in this milestone's worktree to `git fetch origin <base> && git rebase origin/<base>`, resolve any shared-file conflicts (`techContext.md`, `systemPatterns.md`, lockfiles, etc.) under TDD, verify the full test suite passes, and `git push --force-with-lease`.
   - **`serial-merge` (Autonomous Serial Squash-Merge & Sibling Rebase):**
     - *Prerequisites:* Director explicitly selected `serial-merge` and `gh` CLI has merge permissions on `<base>`.
     - *Procedure:* Merge ready PRs one at a time — never in bulk. Verify `mergeable == "MERGEABLE"` and green checks (`gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`), run `gh pr merge <pr> --squash --delete-branch=false`, confirm `state == "MERGED"`, update `<base>`, and before landing the next ready PR, rebase its worktree onto `origin/<base>` (dispatching a worker window to resolve any conflicts under TDD and `--force-with-lease`) and await green checks.
   - **`wave-branch` (Aggregate Orchestration Branch Merge):**
     - *Prerequisites:* Each worker milestone has harvested its reflection(s) into the coordinator and run `/niko-archive` (or standalone L1 `active/` cleanup) in its worktree so the worker branch has no `memory-bank/active/` files.
     - *Procedure:* Merge each archived worker branch into the coordinator's orchestration branch and verify the test suite. Once all milestones are `- [x]` and the coordinator's capstone `/niko-archive` has cleared the coordinator's `memory-bank/active/`, open one aggregate PR from the orchestration branch against `<base>` using `OpenPR`.
   - **Custom Skill Override:** If `Landing` is set to any `/skill-name`, spawn a worker window in the worktree to invoke that skill (halting to ask the Director if the named skill is not installed).
2. In each curated DoD workflow file (`draft-workflow.md`, `basic-workflow.md`, `review-loop-workflow.md`, `software-factory-workflow.md`), include:
   - Operator consent header.
   - `## Prerequisites`: Worker task in its worktree has reached `/niko` completion (`REFLECT COMPLETE` for L2/L3, `Level 1` + `.qa-validation-status` `PASS` for L1, or all milestones `- [x]` in `milestones.md` for L4), plus any workflow-specific prerequisites.
   - `## Workflow Phases`: Mermaid diagram + Legend.
   - `## Default Slot Mappings`: Table listing every slot in that workflow, its default, and ≥2 concrete options (matching Pinned Info Table 3), plus the rule that if any configured skill is not installed in the harness environment, the Operator halts and asks the Director rather than silently skipping the slot, and that rework/CI round counters are logged in the coordinator's `progress.md`.
   - `## Phase Execution`:
     - **`draft-workflow.md` (`draft` — Default):** (1) Optional `LocalReview` + `LocalReviewJudge` loop (max 2 rework rounds via `/niko` with `rework` disposition + findings); (2) Harvest worker reflection(s) (`memory-bank/active/reflection/reflection-*.md`, or synthesize from `tasks.md`/`progress.md` for standalone L1) into coordinator `memory-bank/active/reflection/` while keeping `memory-bank/active/` intact on the worker branch; (3) Spawn worker window to run `OpenPR` with spec `draft` (default: `Run /gh-open-pr (draft)`); (4) Record Draft PR URL and stop.
     - **`basic-workflow.md` (`basic` — Archive & Open Ready PR):** (1) Optional `LocalReview` + `LocalReviewJudge` loop; (2) Harvest worker reflection(s) into coordinator `memory-bank/active/reflection/`, then spawn worker window in worktree to run `/niko-archive` (or delete `memory-bank/active/` and commit for standalone L1); (3) If `Landing` is not `wave-branch`, spawn worker window to run `OpenPR` with spec `non-draft` (default: `Run /gh-open-pr (non-draft)`); (4) Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute `Landing` (default `none`).
     - **`review-loop-workflow.md` (`review-loop` — Remote PR Checks & Review Bot Loop):** (1) Optional `LocalReview` + `LocalReviewJudge` loop; (2) Keep `memory-bank/active/` on the worker branch so review rework folds into one final archive, and spawn worker window to run `OpenPR` with spec `non-draft` (default: `Run /gh-open-pr (non-draft)`); (3) **Check & Review Loop** (`1 initial + up to 2 rework rounds`; max 2 CI fix attempts, logged in coordinator `progress.md`): wait for `RequiredChecks` (`all-registered` + 60–180s review-bot registration window, `named: <list>`, or `none`), fix red CI via `/niko` (`rework` disposition), run `PRReviewTriage` (default: `Run /pr-feedback-judge <pr-url>`), apply Operator LLM Judgment (dismissing comments whose sole critique is in-flight `memory-bank/active/` files; if actionable in-scope defects remain within the 2-round cap, run `/niko` with `rework` disposition + approved items and push, else escalate `BLOCKED` to Director); (4) Harvest worker reflection(s) into coordinator `memory-bank/active/reflection/`, then spawn worker window in worktree to run `/niko-archive` (or standalone L1 cleanup) and push the clean commit; (5) Load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute `Landing` (default `none`).
     - **`software-factory-workflow.md` (`software-factory` — Local Adversarial QA Loop, Archive & Open PR):** (1) **Local Adversarial QA Loop** (`1 initial audit + up to 2 rework rounds`, logged in coordinator `progress.md`): run each skill in `LocalReview` (default: `/code-review`; for multi-window report-writing audit skills like `/slobac-audit`, select model & pass context-window budget and target test directory so discovery writes `.slobac/<run-id>/audit.md` in its own window), evaluate via `LocalReviewJudge` (`operator` filtered vs. `pass-through` direct), and if actionable defects survive within the 2-round cap, spawn worker window with `/niko` (`rework` disposition + surviving defects or report path) and re-run `LocalReview`; (2) Harvest worker reflection(s) into coordinator `memory-bank/active/reflection/`, then spawn worker window in worktree to run `/niko-archive` (or standalone L1 cleanup); (3) If `Landing` is not `wave-branch`, spawn worker window to run `OpenPR` with spec `non-draft` (default: `Run /gh-open-pr (non-draft)`); (4) Verify `RequiredChecks` pass on the opened PR (up to 2 TDD fix attempts if CI fails), then load `.cursor/skills/shared/nk-operator/references/landing-modes.md` and execute `Landing` (default `none`).

### 4. Author `/nk-operator` Core Skill (`rulesets/niko/skills/nk-operator/SKILL.md`) — prose/policy

- Files:
  - `rulesets/niko/skills/nk-operator/SKILL.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-pluggable-parallel-operator.md`, `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Author `rulesets/niko/skills/nk-operator/SKILL.md` applying `/prompt-authoring` (`workflow-prompts.md` + `skill-frontmatter.md`), `/illustrate-complexity`, `/style-asd-ste100`, `/style-iso-24495`, and `/style-orwell-6`:
   - **Frontmatter:** `name: nk-operator` and a trigger-accurate `description` stating when to use `/nk-operator` (operating multiple parallel or sequenced Niko tasks across isolated git worktrees, or driving a task hands-free through a Playbill Definition of Done workflow) and excluding single-task in-place `/niko` runs.
   - **Operator consent header:** Standard verbatim Niko consent paragraph.
   - **Role Hierarchy & Hard Boundaries:**
     - `Director` (caller of `/nk-operator`: sets tasks, Playbill, and constraints; receives escalations with problem + recommendation only when genuinely blocked).
     - `Operator` (`you`: the `/nk-operator` session acting as the `🧑‍💻 operator` to every worker; never writes product code or fixes tests in the coordinator checkout; never deletes local or remote git branches).
     - `Worker` (subagent window running `/niko*` in an isolated git worktree; answers to its Operator without knowing or caring that its Operator is an agent).
   - **Subagent Dispatch Contract (Anti-Overprompting):**
     - State the rule succinctly: **Never compete with a skill's own instructions when launching a subagent.**
     - Open the subagent prompt with the skill invocation the way a person would (`Run /niko for <target>`, `Run the /niko-build skill`, `Run the /niko-archive skill`, `Run /gh-open-pr (non-draft)`, `Run /code-review`).
     - Include only what the skill cannot read from disk:
       1. **Worktree path & isolation boundary:** `Work strictly in <worktree-path> on branch <branch>; never edit <coordinator-path>.`
       2. **Initial kickoff target & intent:** On initial `/niko` kickoff, the ticket/task identifier and `"Treat the task definition as approved intent"` (plus evaluating first whether a bug/issue is already resolved or invalid, returning `CLOSE_CANDIDATE` or `DEFERRED` without a PR if so).
       3. **Rework disposition & payload:** When invoking `/niko` for rework (when the worker is in `Complete` state), explicitly state `rework` and pass the concise findings, report file path, or PR comment URLs.
       4. **Slot spec / arguments:** When invoking a slot skill that accepts a caller spec (such as `draft` or `non-draft` for `/gh-open-pr`, or suite path and context-window budget for `/slobac-audit`), pass that spec cleanly in the skill invocation line.
     - Do not paste ticket bodies, file lists, TDD tutorials, or machine-local memory commands (`optmem` / `summem` are governed by workspace rules).
     - **Think before delegating:** Choose each subagent's model deliberately (respecting verification model selection rules for Preflight/QA and context-window budgets for heavy audit skills like `/slobac-audit`). If a Playbill names a skill that is not installed in the harness environment, halt and ask the Director rather than silently skipping it.
   - **Playbill Resolution & Open-Ended DoD Workflow Routing:**
     - Define a **Playbill** (`Workflow` `<slug>` + optional `Slot Overrides`).
     - State the open-ended resolution rule: `Workflow: <slug>` loads `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` (defaulting to `draft` when unspecified, or loading a custom path if a Playbill provides one). List the initial curated workflows shipped today (`draft`, `basic`, `review-loop`, `software-factory`) and the Complete Slot Catalog table, and show the ~10-line Playbill skill format so Directors can define reusable Playbill skills (e.g. `/txrk9-shop-dod` with `disable-model-invocation: true`) or pass inline overrides.
   - **State Machine Diagram & Step Definitions (`Step 0` through `Step 6`):**
     - **Step 0: Ensure Memory Bank & Detect Active State:** Ensure persistent memory-bank files exist in the coordinator checkout. If `memory-bank/active/milestones.md` exists, read `projectbrief.md`, `milestones.md`, `activeContext.md`, and `progress.md`, reconcile against `git worktree list` and `gh pr list`, and resume at the active step.
     - **Step 1: Clarify Intent, DAG & Playbill:** Parse tasks, identify independent vs. sequenced dependencies in the `Execution Order` DAG (grouping two issues into one milestone only when they modify the exact same files inseparably), resolve the Playbill (`Workflow` + effective `Slot Mappings`), verify any workflow prerequisites, and present a concise Preview (Milestones & DAG waves, Playbill Workflow, and effective Slot Mappings) to the Director for confirmation.
     - **Step 2: Plan Coordinator L4 Milestones (`milestones.md`):** Ensure the coordinator is on an orchestration branch or worktree (so `milestones.md` is not committed to `<base>` before workers branch). Follow standard L4 planning (`projectbrief.md` recording the Playbill and requirements; `milestones.md` following `milestones.mdc` with `# Milestones: <task-id>`, `## Cross-milestone invariants & constraints`, `## Execution Order` with optional Mermaid DAG and `- [ ]` checklist where each milestone is to operate a worker on that task, and `## Per-milestone done and risks`; `tasks.md` stub with matching `* Task ID: <task-id>`; `activeContext.md`; and `progress.md` with `**Complexity:** Level 4`), then commit.
     - **Step 3: Provision Worktrees for Unblocked DAG Milestones (Current Wave):** Identify all unchecked `- [ ]` milestones in `milestones.md` whose DAG predecessors are `- [x]` (and, if a predecessor's changes are required by the dependent task, confirmed merged into `<base>`). For each ready milestone, create an isolated git worktree (`git worktree add -b <branch> <worktree-path> <base>`) and run any environment bootstrap specified in `memory-bank/techContext.md`.
     - **Step 4: Drive Worker Windows Across Natural Niko Breakpoints:** Launch background worker windows (`run_in_background: true` when parallel). Whenever a worker stops at an in-flight Niko breakpoint (e.g., L3 `PREFLIGHT - COMPLETE (PASS)` waiting for `/niko-build`, L4 plan review or next sub-milestone inside a worker's own worktree, `Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, low-confidence `Creative`, or a context limit/crash), inspect the worker's `memory-bank/active/` and launch a **fresh context window** in that worktree with the next `/niko*` command (answering forks covered by the approved intent, or escalating genuine product forks and `CLOSE_CANDIDATE` / `DEFERRED` / `BLOCKED` items to the Director with a recommendation; ensure unused shipped production symbols are moved to test files rather than closed without a PR).
     - **Step 5: Execute the Playbill's DoD Workflow & Advance DAG:** Once a worker reaches `/niko` completion (`REFLECT COMPLETE` for L2/L3, `Level 1` + `.qa-validation-status` `PASS` for L1, or all milestones `- [x]` in the worker's `milestones.md` for L4), load `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` and execute it using the effective Slot Mappings (logging DoD stage transitions and rework/CI round counters in the coordinator's `progress.md`). Ensure the worker's reflection(s) are harvested into the coordinator's `memory-bank/active/reflection/` before worker archive/teardown deletes the worker's `active/` directory. Mark the milestone `- [x]` in the coordinator's `milestones.md` and loop back to Step 3 for the next wave of newly unblocked DAG milestones.
     - **Step 6: Capstone Archive & Worktree Teardown:** When all milestones in the coordinator's `milestones.md` are `- [x]`, remove completed worker worktrees (`git worktree remove <path>`, never deleting branches) and run `/niko-archive` in the coordinator checkout (`level4-archive.md`) to inline the harvested `memory-bank/active/reflection/` files into `memory-bank/archive/systems/YYYYMMDD-<task-id>.md` and clear the coordinator's `memory-bank/active/`. (If `Landing` is `wave-branch`, open the single aggregate PR from the coordinator's orchestration branch against `<base>` now that `memory-bank/active/` is clean.) Report final outcomes and recommend whether to open a PR for or discard the coordinator orchestration branch based on `git diff <base>..HEAD`.

### 5. Update `rulesets/niko/README.md` — prose/policy

- Files:
  - `rulesets/niko/README.md`
- No tests: prose/policy artifact
- Creative ref: `memory-bank/active/creative/creative-naming-and-plugin-packaging.md`

1. Add `[pr-feedback-judge](../../rules/pr-feedback-judge/SKILL.md)` and `[gh-open-pr](../../rules/gh-open-pr/SKILL.md)` to the supplementary rules/skills list under `## Niko, the Dev` in `rulesets/niko/README.md` (using canonical `../../rules/` paths so `check-ruleset-readme-links.sh` passes).
2. Update the `nk-*` namespace bullet under `## Usage` in `rulesets/niko/README.md` so it accurately describes `nk-*` as out-of-band interventions, read-only Q&A, and outer multi-task orchestration outside the single-task `niko-*` core loop.
3. Under `### Ad-Hoc Entrypoints` in `rulesets/niko/README.md`, add a concise `#### Multi-Task Operator` (`/nk-operator`) subsection explaining the `Director` → `Operator` → `Worker` model, isolated git worktrees driven from L4 `milestones.md` DAG waves, and how a **Playbill** pairs a DoD workflow (`draft`, `basic`, `review-loop`, `software-factory`) with pluggable skills.
4. Run `make test` (`test-symlinks`, `test-readme-links`, `test-choose-verification-model`) to verify all checks pass.

## Technology Validation

No new technology - validation not required.

## Challenges & Mitigations

- **Challenge 1 — `check-ruleset-readme-links.sh` rejects links to symlink stubs inside `rulesets/`:**
  - *Mitigation:* In `rulesets/niko/README.md`, link `pr-feedback-judge` and `gh-open-pr` via their canonical `../../rules/<name>/SKILL.md` paths, and link `nk-operator` via `./skills/nk-operator/SKILL.md`. Verify with `make test-readme-links`.
- **Challenge 2 — `level4-preflight.md` Check 1 and Check 2 validate `# Milestones: <task-id>` against `tasks.md` and reject extra `- [ ]` / `- [x]` checkboxes in `milestones.md`:**
  - *Mitigation:* `nk-operator/SKILL.md` Step 2 uses standard L4 `milestones.md` format (`* Task ID: <task-id>` in `tasks.md` matching `# Milestones: <task-id>`, and `- [ ]` / `- [x]` checkboxes only under `## Execution Order`).
- **Challenge 3 — A worker task that classifies as Level 4 needs a clean completion, rework, and archive path:**
  - *Mitigation:* Solved at the foundation in Unit 1 by updating `niko/SKILL.md` Step 2/2a (routing all-`[x]` L4 tasks to `Step 3a: Determine Disposition` with `Step 2b: Initiate L4 Rework`) and `niko-archive/SKILL.md` Step 2 (identifying `milestones.md` presence as Level 4).
- **Challenge 4 — Multi-agent audit skills like `/slobac-audit` exhaust context if discovery and remediation share a window, or stall if invoked without a context-window budget:**
  - *Mitigation:* Document in `software-factory-workflow.md` (and `nk-operator/SKILL.md`'s "Think before delegating" rule) that report-writing audit skills like `/slobac-audit` run discovery in a dedicated window with an explicit model and context-window size argument, writing their report to disk, before `/niko` rework runs in a fresh window against that saved report.
- **Challenge 5 — Opening draft vs. non-draft PRs without competing with the PR skill's instructions:**
  - *Mitigation:* Solved at the foundation in Unit 2 by authoring `rules/gh-open-pr/SKILL.md` (bundled via symlink as the default `OpenPR` skill), which natively accepts `draft` (default) or `non-draft` specs and rebases onto `origin/<base>` before pushing, while leaving `rules/github-open-a-pull-request-gh/SKILL.md` untouched.
- **Challenge 6 — `/pr-feedback-judge` requires GitHub PR URLs and cannot judge pre-PR `LocalReview` findings:**
  - *Mitigation:* `/pr-feedback-judge` is scoped exclusively to `PRReviewTriage` (post-PR). Pre-PR `LocalReviewJudge` ships with `operator` (filtered LLM judgment) and `pass-through` (direct forwarding into `/niko` rework).

## Pre-Mortem

- **Likely cause 1 — Operator over-prompts worker subagents, causing workers to skip discovery or fight their own phase rules:**
  - *Plan response:* Addressed in Units 2 and 4 by making the Subagent Dispatch Contract (`"Never compete with a skill's own instructions when launching a subagent"`) a prominent section in `nk-operator/SKILL.md` and building `/gh-open-pr` so the PR skill itself handles base-branch rebase and `draft` vs. `non-draft` specs.
- **Likely cause 2 — Wave capstone archive (`level4-archive.md`) fails to route or has no worker reflections to inline:**
  - *Plan response:* Addressed in Units 1, 3, and 4 by updating `niko-archive/SKILL.md` Step 2 to recognize `milestones.md` as Level 4 and harvesting each worker's reflection(s) into the coordinator's `memory-bank/active/reflection/` before the worker runs `/niko-archive` and before `git worktree remove`.
- **Likely cause 3 — Sibling PRs go `DIRTY` (`CONFLICTING`) after the first PR in a wave merges to `<base>`:**
  - *Plan response:* Addressed in Units 2 and 3 by baking base-branch fetch/rebase into `/gh-open-pr` *and* into `landing-modes.md` whenever any wave PR lands on `<base>`.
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
