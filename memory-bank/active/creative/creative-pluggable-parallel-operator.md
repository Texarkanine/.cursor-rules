# Architecture Decision: Pluggable Parallel Operator (`niko-parallel-operator`)

## Requirements & Constraints

### Ranked Quality Attributes
1. **Prompt Precision & Anti-Overprompting (Highest):** Subagent dispatch prompts must never compete with a skill's own instructions. They open with the skill invocation the way a human would (`Run the /niko-build skill`, `Run /code-review`, etc.) and pass only what the skill cannot discover from disk (worktree path, target ticket/scope, and stop boundary when needed).
2. **Extensibility & Pluggability:** Every plug-in juncture must ship with sensible default behavior and **at least two concrete options**, supporting both skills owned by this repository (e.g., `/pr-feedback-judge`) and external skills neither owned nor shipped here (e.g., Claude Code's `/code-review`, `/slobac-audit`).
3. **Durability & Re-Entrancy on Disk:** Context windows are disposable; `memory-bank/active/` on disk is the durable state machine. Both the coordinator and every worker worktree must survive session restarts or context exhaustion and resume cleanly without inventing a second milestone-tracking format.
4. **Simplicity & Harness Compatibility (Flat Depth-1):** Agent harnesses commonly enforce a depth-1 subagent spawning ceiling (root session = depth 0; `Task` subagent = depth 1; grandchildren = blocked). The architecture must not depend on depth-2+ recursion unless a plug-in runs at depth 0 or through a non-nested mechanism.
5. **Maintainability:** No copy-pasted workflow instructions across files unless a verbatim grep-verifiable tripwire is deliberate.

### Technical Constraints
- Canonical source edits are restricted to `rules/` and `rulesets/`; `.cursor/` and `.claude/` are generated copies.
- `rulesets/niko/skills/niko-preflight/references/level4-preflight.md` enforces strict invariants on `memory-bank/active/milestones.md` (Check 2: only the contiguous GFM checkbox list under `## Execution Order` may contain `- [ ]` / `- [x]`).
- Canonical Niko prompts must remain setup-agnostic regarding machine-local session memory (`~/.optmem/memo`, `.summem/summem`); ambient workspace rules govern memory wake/skip.
- All ruleset symlinks and README internal links must pass `make test`.

### Scope Boundaries
- **In scope:** Entrypoint and L4 coordinator architecture, flat depth-1 window dispatch protocol, plug-in juncture topology, Post-QA / Pre-Reflect Quality Gate contract + ≥2 options, Pluggable Definition of Done (DoD) contract + ≥2 options, and documentation in `rulesets/niko/README.md`.
- **Out of scope:** Modifying external skills (`/code-review`, `/slobac-audit`) themselves, or hardcoding machine-specific worktree helper aliases (`git wt go`) as mandatory dependencies.

---

## Components

The system decomposes into two isolated filesystem planes (**Coordinator Worktree** vs. **Worker Worktrees**) and a flat **Depth-0 → Depth-1 Window Dispatch Loop** with two pluggable extension slots (**Slot 1: Post-QA Quality Gates** and **Slot 2: Post-Reflect Definition of Done**).

### 1. End-to-End Coordinator & Worker Window Lifecycle

```mermaid
flowchart TD
    classDef coord fill:#e1f5fe,stroke:#01579b;
    classDef window fill:#f3e5f5,stroke:#7b1fa2;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef gate fill:#e8f5e9,stroke:#2e7d32;

    Start(["Operator invokes Wave / L4"]) --> CoordInit["Coordinator Worktree:<br>L4 Plan + L4 Preflight<br>(milestones.md + active plugins)"]:::coord
    CoordInit --> EvalDAG{"Ready unchecked<br>milestones in DAG?"}::: gate

    EvalDAG -->|"Yes (parallel or serial)"| PrepWT["Provision Worker Worktree<br>git worktree add -b ..."]:::coord
    PrepWT --> W1["Window 1 (Depth 1):<br>Classify + Plan<br>(stops before Preflight)"]:::window
    W1 --> W2["Window 2 (Depth 1 Verifier):<br>Run /niko-preflight"]:::window
    W2 --> PreCheck{"Preflight<br>PASS?"}:::gate
    PreCheck -->|"FAIL (fixable)"| W1
    PreCheck -->|"PASS / ADVISORY"| W3["Window 3 (Depth 1):<br>Run /niko-build<br>(stops before QA)"]:::window
    W3 --> W4["Window 4 (Depth 1 Verifier):<br>Run /niko-qa"]:::window
    W4 --> QACheck{"QA<br>PASS?"}:::gate
    QACheck -->|"FAIL (fixable)"| W3
    QACheck -->|"PASS"| SlotQA[["🔌 Slot 1: Post-QA Quality Gates<br>(0..N gates before Reflect)"]]:::slot
    SlotQA --> W5["Window 5 (Depth 1):<br>Run /niko-reflect"]:::window
    W5 --> SlotDoD[["🔌 Slot 2: Definition of Done<br>(PR state, follow-up, archive, landing)"]]:::slot
    SlotDoD --> MarkDone["Coordinator marks milestone [x]<br>in milestones.md"]:::coord
    MarkDone --> EvalDAG

    EvalDAG -->|"All [x]"| Capstone(["Coordinator runs /niko-archive<br>+ worktree teardown"])
```

### 2. Where Every Plug-In Juncture Sits (From QA Pass to Merged PR)

Tracing all six [#119](https://github.com/Texarkanine/.cursor-rules/issues/119) field reports shows that everything from task kickoff through `/niko-qa` PASS follows standard Niko L1–L3 rules (with one optional pre-dispatch hook: worktree environment bootstrap, already governed by the repo's `memory-bank/techContext.md`). All workflow divergence across shops and waves concentrates in **two pluggable junctures after `/niko-qa` PASS**:

```mermaid
flowchart LR
    classDef core fill:#e1f5fe,stroke:#01579b;
    classDef slot1 fill:#fff3e0,stroke:#ef6c00;
    classDef slot2 fill:#fce4ec,stroke:#c2185b;

    QAPass(["/niko-qa PASS"]) --> GateSlot

    subgraph S1["🔌 Juncture 1: Post-QA Quality Gate Slot (Pre-Reflect)"]
        GateSlot{"Configured<br>Quality Gates?"}:::slot1
        GateAudit["Audit / Review Window<br>(e.g. /code-review, /slobac-audit)"]:::slot1
        GateFindings{"Actionable<br>findings?"}:::slot1
        GateFix["Remediation Window (TDD)<br>+ Re-verify QA/Tests"]:::slot1

        GateSlot -->|"Each gate"| GateAudit --> GateFindings
        GateFindings -->|"Yes"| GateFix --> GateSlot
    end

    GateFindings -->|"No / Done"| Reflect["/niko-reflect<br>(writes reflection-*.md)"]:::core
    GateSlot -->|"None"| Reflect

    Reflect --> DoDSlot

    subgraph S2["🔌 Juncture 2: Post-Reflect Definition of Done (DoD) Slot"]
        DoDSlot{"Selected<br>DoD Option?"}:::slot2
        DoD1["Option A: draft-reflect<br>Push active/ + Open Draft PR<br>→ STOP"]:::slot2
        DoD2["Option B: open-archived<br>Run /niko-archive + Open Ready PR<br>→ STOP"]:::slot2
        DoD3["Option C: pr-stabilized<br>Open Ready PR → Wait CI & Bots →<br>/pr-feedback-judge loop →<br>/niko-archive on branch → STOP"]:::slot2
        DoD4["Option D: merge-main / merge-l4<br>Stabilize + Archive → Serial Merge<br>+ Rebase sibling worktrees"]:::slot2

        DoDSlot --> DoD1
        DoDSlot --> DoD2
        DoDSlot --> DoD3
        DoDSlot --> DoD4
    end

    DoD1 --> Done(["Milestone Done"])
    DoD2 --> Done
    DoD3 --> Done
    DoD4 --> Done
```

---

## Options Evaluated

Because four design choices interact, we evaluate the options for each decision point (**D1–D4**):

### D1: Entrypoint & Level 4 Coordinator Relationship
- **Option D1-A — Unified L4 (`/niko` L4 *is* the wave operator; no separate command):** Upgrade `level4-workflow.md` and `level4-plan.md` so every L4 task executes milestones in isolated worktrees with configurable Quality Gates and DoD.
- **Option D1-B — Dedicated `/nk-operator` (or `/niko-operator`) Skill Driving L4 `milestones.md`:** Keep standard in-tree serial L4 intact for single-branch multi-milestone work, and provide `/nk-operator` (or `/niko-operator`) as the parallel worktree wave coordinator that uses `memory-bank/active/milestones.md` (and `level4-plan.md` / `level4-preflight.md` / `level4-archive.md`) as its on-disk state engine.
- **Option D1-C — Unified L4 with `/nk-operator` as an Explicit Alias / Course-of-Use Entry:** Upgrade L4 (`level4-workflow.md`, `level4-plan.md`, `milestones.mdc`) to support worktree-isolated parallel/serial execution and plug-ins, **and** provide `/nk-operator` (or `/niko-operator`) as the explicit operator skill that initializes/resumes the L4 coordinator wave and enforces the coordinator-only boundary ("never write product code in the coordinator checkout").

### D2: Flat Depth-1 Window Dispatch vs. Subagent Recursion Ceiling
- **Option D2-A — Coordinator-Driven Per-Phase Windows with Explicit Stop Boundary:** The coordinator (depth 0) spawns a fresh depth-1 subagent window for each phase (`Plan`, `Preflight`, `Build`, `QA`, `Quality Gate`, `Reflect`, `Archive/DoD`). Because `level2-plan.md`, `level2-build.md`, `level3-plan.md`, and `level3-build.md` normally end by spawning `/niko-preflight` or `/niko-qa` (which fails when a depth-1 subagent lacks the `Task` tool), either:
  1. The phase files gain a one-line subagent guard: *"If you are already running inside a subagent (no subagent-spawning tool available), stop after saving/committing before [Preflight/QA] so your parent coordinator can spawn it."* **OR**
  2. The coordinator's dispatch prompt states the stop boundary (`Stop once Plan is committed before /niko-preflight`).
  *(Combining both — the one-line guard in phase mappings + the coordinator's stop boundary — makes flat depth-1 dispatch reliable by construction without over-prompting.)*
- **Option D2-B — Long-Lived Worker Subagent per Milestone:** The coordinator spawns one depth-1 worker subagent for the entire milestone. This breaks on any harness that restricts subagents to depth 1 (workers cannot spawn `/niko-preflight`, `/niko-qa`, or `/slobac-audit` batch assessors) and suffers context degradation across 5+ phases.

### D3: Post-QA / Pre-Reflect Quality Gate Slot & Multi-Agent Gate Mechanics
- **Option D3-A — Universal Two-Step Gate Protocol (Audit Window → Conditional TDD Remediation Window):**
  - After `/niko-qa` writes `PASS`, the coordinator iterates through the wave's configured `Quality Gates` list (0..N gates) before running `/niko-reflect`.
  - For each gate:
    1. **Step A (Audit / Review):** Invoke the gate skill (e.g. `/code-review`, `/slobac-audit`, `/ponytail-review`, `/txrk9-basic-pr-review`).
       - *Depth-1 vs. Multi-Agent Gate nuance:* For a single-window review skill (like `/code-review` or `/ponytail-review`), the coordinator spawns a depth-1 window in the worker worktree (`In <worktree>, run /code-review`). For an orchestrator skill that itself spawns subagents (like `/slobac-audit`, which spawns `scout`, `batch`, and `cross-suite` subagents and stays pointer-only in its parent context), the coordinator either runs `/slobac-audit` from depth 0 pointed at `<worktree>/<test-dir> --workdir <worktree>/.slobac/<run-id>` (with an explicit context window budget, e.g. `200k` or `1M`), or spawns it if the harness permits depth 2.
    2. **Step B (Conditional TDD Remediation):** If Step A reports zero actionable blocking/high findings, move to the next gate (or `/niko-reflect`). If Step A reports findings (inline or in a report file like `.slobac/<run-id>/audit.md`), spawn a fresh depth-1 builder window in the worker worktree to remediate those findings under TDD, then re-run `/niko-qa` (or the test suite) before advancing to `/niko-reflect`.
  - **Shipped Quality Gate Options (≥2 out of the box):**
    1. `none` (Default): Skip directly from `/niko-qa` PASS to `/niko-reflect`.
    2. `code-review` (External/unowned single-window skill example — e.g. `/code-review` or `/ponytail-review`): Runs the review skill in a fresh window; if actionable defects are found, dispatches a TDD remediation window.
    3. `slobac-audit` (Multi-window disk-report skill example — `/slobac-audit`): Runs discovery writing `.slobac/<run-id>/audit.md` with explicit model & context-budget awareness, followed by a fresh TDD remediation window reading that report.
- **Option D3-B — Single-Window Quality Gates Only (Gate Both Audits and Edits in One Window):** Simpler dispatch, but violates `/slobac-audit`'s read-only contract and reliably exhausts context when auditing and fixing in the same window.

### D4: Pluggable Definition of Done (DoD) Architecture & Shipped Options
- **Option D4-A — Named Pluggable DoD Skills/Profiles (Discrete End-to-End Post-Reflect Workflows):**
  Each DoD option is a self-contained reference/skill defining the exact state machine from `REFLECT COMPLETE` to `Milestone [x]`. We ship **four concrete options** (exceeding the ≥2 minimum):
  1. **`draft-reflect` ("Draft PR waiting in Reflect"):**
     - Keeps `memory-bank/active/` (including `creative/` and `reflection/`) committed on the branch so human reviewers can see design rationale and so any rework folds into one final archive.
     - Pushes branch and opens a **Draft PR** (using ambient PR skill or `gh pr create --draft` with repo/fallback template).
     - **Stops** and marks milestone ready for operator review.
  2. **`open-archived` ("Open PR waiting in Archive"):**
     - Runs `/niko-archive` immediately after `/niko-reflect` so `memory-bank/active/` is consolidated into `memory-bank/archive/` and deleted from the branch.
     - Pushes branch and opens a **Ready (non-draft) PR**.
     - **Stops** without waiting for async review bots or auto-merging.
  3. **`pr-stabilized` ("Open PR + Async CI/Bot Review Loop + Clean Archive on Branch"):**
     - Opens a **Ready (non-draft) PR** while `memory-bank/active/` is still on the branch (so review-driven rework updates the active task/reflection rather than creating fragmented archives).
     - Waits for asynchronous CI checks and review bots (e.g. 60–180s registration window).
     - Evaluates feedback via `/pr-feedback-judge` (dismissing bot complaints about in-flight `memory-bank/active/` files by policy).
     - Runs `1 mandatory initial review check + up to 2 follow-up TDD fix rounds if critical blocking issues exist` (and max 2 CI fix attempts; escalates `BLOCKED` if still failing).
     - Once CI is green and zero critical blocking issues remain, runs `/niko-archive` on the PR branch, pushes the clean archive commit, and **stops** leaving the PR open and ready for human merge.
  4. **`merge-main` ("Stabilize + Archive + Serial Squash-Merge & Sibling Rebase"):**
     - Completes `pr-stabilized` (or `open-archived` + CI/review gate), then **serially lands** one PR at a time (`gh pr merge --squash --delete-branch=false`), confirms `state == MERGED`, pulls updated base, and **rebases remaining active worker worktrees** onto the new base tip (dispatching a worker window to reconcile shared-file conflicts and re-verify tests if needed).
  *(Plus optional **`merge-l4`** for tightly coupled single-PR epics where worker worktrees merge back into the coordinator's L4 branch instead of opening per-milestone PRs.)*
- **Option D4-B — Composable 3-Axis DoD Matrix (`PR-State × Follow-Up × Landing`):**
  Instead of named DoD profiles, the operator configures three separate flags (`pr: draft|ready|none`, `followup: none|ci-only|bots-and-ci`, `archive: before-pr|after-review`, `land: wait|serial-merge|merge-l4`). Maximum combinatorial flexibility, but some combinations are invalid (e.g., `draft` + `bots-and-ci` fails because draft PRs suppress review bots; `archive: before-pr` + `bots-and-ci` produces multiple archives if rework is needed).

---

## Analysis

| Criterion | D1-A (Pure L4 Only) | D1-B (Separate `/nk-operator` Only) | D1-C (Unified L4 + `/nk-operator` Entry) |
|---|---|---|---|
| **Fitness for requirements** | High for L4 users; less discoverable when operator thinks "run wave of 5 issues" | High for issue waves; duplicates L4 DAG/milestone machinery | **Highest:** One state machine (`milestones.md`), two natural entry doors (`/niko` L4 and `/nk-operator`) |
| **Simplicity** | Fewest files, but overloads `level4-workflow.md` with both solo in-tree and parallel worktree rules | Invents or duplicates state tracking unless it delegates to L4 | Clean separation: L4 owns `milestones.md` + DAG + capstone; coordinator skill/reference owns worktree + window dispatch + plug-ins |
| **Maintainability** | Medium (`level4-workflow.md` grows dense) | Low if state machines diverge | **High:** Zero state duplication; `milestones.md` is the single source of truth |
| **Risk** | Could disrupt simple in-tree L4 runs if worktrees are mandatory | Drift between L4 and `/nk-operator` | Low; in-tree serial vs. worktree parallel is a simple execution mode |

| Criterion | D4-A (Named Pluggable DoD Skills/Profiles) | D4-B (3-Axis Combinatorial Matrix) |
|---|---|---|
| **Fitness for requirements** | **High:** Directly models the real workflows (`draft-reflect`, `open-archived`, `pr-stabilized`, `merge-main`, `merge-l4`) | High, but exposes invalid combinations (`draft` + bot wait) |
| **Anti-overprompting & Clarity** | **High:** Coordinator records one DoD name in `milestones.md` and loads only that DoD's reference | Medium: Coordinator must synthesize 4 flags into custom instructions |
| **Extensibility** | **High:** Users can add a custom DoD skill/reference (e.g., UI screenshot PR flow) | Medium: Custom flows don't fit neatly into fixed boolean flags |

Key insights:
- **Why L4 + `milestones.md` is the right backbone (D1):** `milestones.mdc` and `level4-preflight.md` already validate dependency DAGs (`## Execution Order`), shared-file handoff rules (`## Cross-milestone invariants & constraints`), and per-milestone `Done:` / `Risks:` blocks (`## Per-milestone done and risks`). Recording the wave's selected **Quality Gates** and **Definition of Done** in `milestones.md` (either under `Cross-milestone invariants & constraints` as wave-wide defaults or in each milestone's `Done:` line for per-milestone overrides) requires **zero breaking changes** to `level4-preflight.md`!
- **Why the Subagent Guard in Phase Mappings is crucial (D2):** Today, `level2-workflow.md` and `level3-workflow.md` tell the agent at the end of Plan and Build to `Spawn a subagent ... Do not run the skill in this conversation`. When a worker is *already* a depth-1 subagent spawned by the coordinator, it has no subagent-spawning tool. Adding a crisp rule — that when running in a worker window without subagent-spawning capability (or when dispatched for a single phase), the agent commits and stops at `==Spawn==>` boundaries so the coordinator can spawn the verifier window at depth 1 — makes flat depth-1 orchestration seamless without breaking solo `/niko`.
- **Why `/slobac-audit` needs depth-0 or CLI awareness (D3):** Unlike `/code-review` (which runs in a single subagent window), `/slobac-audit` is itself an orchestrator that spawns `scout`, `batch`, and `cross-suite` subagents and keeps only lightweight metadata pointers in its own context (`slobac-audit/SKILL.md` Step 7). If the harness blocks depth-2 grandchildren, running `/slobac-audit`'s pointer-only orchestration in the depth-0 coordinator (pointed at `<worktree>/<test-dir> --workdir <worktree>/.slobac/<run-id>`) — and then spawning a depth-1 builder window in `<worktree>` to remediate `.slobac/<run-id>/audit.md` — keeps maximum subagent depth at **1** while still isolating all heavy token work in subagents!
- **Why Archive Timing is coupled to PR Follow-Up (D4):** If a DoD stops immediately after opening a PR (`open-archived`), archiving *before* opening the PR is mandatory so `memory-bank/active/` isn't left dangling on a ready PR. Conversely, if the DoD includes an automated review/rework loop (`pr-stabilized` / `merge-main`) or waits for human review in Reflect (`draft-reflect`), keeping `memory-bank/active/` until review stabilizes produces **one unified archive** instead of N fragmented rework archives.

---

## Decision

### Choice Pre-Mortem

- **Premise risk 1 — Depth-1 worker subagents get stuck or self-run `/niko-preflight` / `/niko-qa` when `Task` is unavailable:** *Checked.* Handled by D2-A: explicit phase-boundary stop in the coordinator's window dispatch prompt plus a clean subagent-boundary rule in `level{1,2,3}-workflow.md`.
- **Premise risk 2 — `level4-preflight.md` rejects `milestones.md` if wave metadata uses checkboxes:** *Checked.* `level4-preflight.md` Check 2 fails any `- [ ]` / `- [x]` outside `## Execution Order`. Wave-level plug-in selections (Quality Gates, DoD, Landing Topology) and per-milestone worktree/PR tracking must use plain bullets or `Done:` fields, never GFM checkboxes.
- **Premise risk 3 — Wrong default DoD or wrong entrypoint naming for the operator's actual shop workflow:** *Unchecked (requires operator choice).* Whether the entrypoint should be `/niko` L4 alone vs. `/nk-operator` + L4, which DoD option should be the out-of-the-box default (`draft-reflect` vs. `open-archived` vs. `pr-stabilized`), and whether any additional plug-in junctures are desired are product/ergonomic choices owned by the operator.

**Low-Confidence Result**: The architectural mechanics and options are mapped and verified against codebase constraints, but locking the final design requires operator selection on the four core design choices below.

### Recommended Choices for Operator Confirmation

1. **D1 (Entrypoint & State Machine):** **Option D1-C** — Unify around L4's `memory-bank/active/milestones.md` state machine (so L4 Plan, L4 Preflight, `/niko` Step 2 re-entry, and L4 Capstone Archive all work out of the box), and provide `/nk-operator` (or `/niko-operator` — your preference on prefix!) as the coordinator workflow skill that drives `milestones.md` milestones across isolated git worktrees via flat depth-1 windows.
2. **D2 (Flat Depth-1 Window Dispatch & Anti-Overprompting Contract):** **Option D2-A** — Coordinator dispatches one depth-1 subagent window per phase (`Plan`, `Preflight`, `Build`, `QA`, `Quality Gate(s)`, `Reflect`, `DoD/Archive`), opening each prompt with the skill invocation (`In <worktree>, run the /niko-build skill...`) and never restating ticket bodies, file lists, or skill internals. Add a one-line rule to `level{1,2,3}-workflow.md` so a worker running without subagent-spawning capability stops cleanly after the pre-phase commit at `==Spawn==>` boundaries and hands control back to the parent coordinator.
3. **D3 (Plug-In Junctures & Post-QA Quality Gate Slot):** **Option D3-A** — Standardize on **two plug-in junctures** (Slot 1: **Post-QA / Pre-Reflect Quality Gates**; Slot 2: **Post-Reflect Definition of Done**), using the **Audit Window → Conditional TDD Remediation Window (+ QA/test re-verify)** protocol for Slot 1. Ship three concrete Slot 1 options: `none` (default), `code-review` (external single-window skill adapter, e.g. `/code-review` or `/ponytail-review`), and `slobac-audit` (two-window disk-report adapter with explicit model/context-budget pass-through).
4. **D4 (Pluggable Definition of Done Slot & Default):** **Option D4-A** — Ship four concrete named DoD options (`draft-reflect`, `open-archived`, `pr-stabilized`, and `merge-main`, plus `merge-l4` for single-branch epics), recorded durably in `milestones.md`. *(Need operator pick on which of `draft-reflect`, `open-archived`, or `pr-stabilized` should be the out-of-the-box default when none is specified!)*
