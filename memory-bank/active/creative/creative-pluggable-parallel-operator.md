# Architecture Decision: Pluggable Parallel Operator (`niko-parallel-operator`)

## Requirements & Constraints

### Ranked Quality Attributes
1. **Prompt Precision & Anti-Overprompting (Highest):** Subagent dispatch prompts must never compete with a skill's own instructions. They open with the skill invocation the way a human would (`Run /niko ...`, `Run /niko-build`, `Run /code-review`, etc.) and pass only what the skill cannot discover from disk (worktree path, target ticket/scope, and stop boundary when needed).
2. **Extensibility & Pluggability:** Every plug-in juncture must ship with sensible default behavior and **at least two concrete options**, supporting both skills owned by this repository (e.g., `/pr-feedback-judge`, `/txrk9-basic-pr-review`) and external skills neither owned nor shipped here (e.g., Claude Code's `/code-review`, `/slobac-audit`).
3. **Durability & Re-Entrancy on Disk:** Context windows are disposable; `memory-bank/active/` on disk is the durable state machine. Both the coordinator and every worker worktree must survive session restarts or context exhaustion and resume cleanly without inventing a second milestone-tracking format.
4. **Trust Existing Niko Workflows & Natural Breakpoints:** Do not mutate `level{1,2,3,4}-workflow.md` to invent a parallel state machine. Workers run standard Niko workflows in isolated worktrees, starting a fresh context window whenever a workflow hits a natural stop, and feeding quality-gate or review findings into `/niko rework ...` so all Niko quality gates, `progress.md`, `reflection/`, and eventual single `archive/` remain in play.
5. **Maintainability:** No copy-pasted workflow instructions across files unless a verbatim grep-verifiable tripwire is deliberate.

### Technical Constraints
- Canonical source edits are restricted to `rules/` and `rulesets/`; `.cursor/` and `.claude/` are generated copies.
- `rulesets/niko/skills/niko-preflight/references/level4-preflight.md` enforces strict invariants on `memory-bank/active/milestones.md` (Check 2: only the contiguous GFM checkbox list under `## Execution Order` may contain `- [ ]` / `- [x]`).
- Canonical Niko prompts must remain setup-agnostic regarding machine-local session memory (`~/.optmem/memo`, `.summem/summem`); ambient workspace rules govern memory wake/skip.
- All ruleset symlinks and README internal links must pass `make test`.

### Scope Boundaries
- **In scope:** `/nk-operator` coordinator skill, `milestones.md` state durability, natural-breakpoint window dispatch, Post-QA / Pre-PR Quality Gate ("Polish") slot + ≥2 options, Post-Reflect Definition of Done (DoD) slot + ≥2 options (defaulting to Draft PR in Reflect state), and documentation in `rulesets/niko/README.md`.
- **Out of scope:** Modifying external skills (`/code-review`, `/slobac-audit`) themselves, or hardcoding machine-specific worktree helper aliases (`git wt go`) as mandatory dependencies.

---

## Operator Direction Recorded (D1–D4)

1. **D1 (Entrypoint & Namespace):** Use the `/nk-*` prefix (`/nk-operator`), keeping the outer multi-task loop distinct from the `niko-*` single-task core loop in autocomplete and ensuring that a worker task classifying as Level 4 inside a worktree simply runs standard L4 in its worktree without recurring into `/nk-operator`. Explore naming and plug-in packaging in a dedicated creative doc (`creative-naming-and-plugin-packaging.md`).
2. **D2 (Window Dispatch & Natural Breakpoints):** Do **not** modify `level{1,2,3,4}-workflow.md`. Both major harnesses support depth-2 subagents (`Coordinator [depth 0] -> Worker phase window [depth 1] -> Preflight/QA [depth 2]`). Trust existing Niko natural breakpoints: whenever a worker phase stops (e.g., L3 stopping after Preflight before `/niko-build`, L4 stopping between milestones, or any level stopping at completion/rework), start a **new context window** for the next step.
3. **D3 (Post-QA Quality Gate / "Polish" Slot & `/niko rework` Integration):**
   - Slot 1 runs local adversarial review / quality polish (e.g., Claude Code `/code-review`, Cursor equivalent, `/txrk9-basic-pr-review`, `/slobac-audit`, etc.) before opening a PR.
   - Findings from the quality gate are either sent directly to `/niko rework to fix ...` in a fresh worker window, or first filtered through a judge step before sending surviving actionable items to `/niko rework to fix ...`.
   - Using `/niko rework` keeps Niko's TDD, Preflight, QA, `progress.md`, `reflection/`, and single final `archive/` completely in play and re-entrant on disk.
4. **D4 (Pluggable Definition of Done & Default):**
   - **Default DoD:** **Draft PR in Reflect state (`draft-reflect`)** — leaves `memory-bank/active/` (including `reflection/` and `creative/`) on the branch so reviewers can inspect design decisions and so subsequent `/niko rework` cycles fold into one final archive rather than creating fragmented archives or unrecorded L1 fixes.
   - **Additional Shipped DoDs:**
     - **Open PR in Reflect state (`open-reflect`)** — opens a non-draft PR in the Reflect state (so shop review bots/automation trigger against the PR while rework still folds into one archive, optionally looping with `/pr-feedback-judge` → `/niko rework` → `/niko-archive`).
     - **Archived + Open PR (`open-archived`)** — runs `/niko-archive` first so `memory-bank/active/` is consolidated and wiped, then opens a non-draft PR (ideal when a strong Slot 1 Polish gate already ran, or followed by serial merge/rebase).
     - **Archived + Draft PR (`draft-archived`)** — runs `/niko-archive` first, then opens a Draft PR (for users who want a draft PR without having to remember to archive before merging).

---

## Critical Technical Discovery: How Slot 1 ("Polish") Interacts with `/niko` Step 3 (`Rework`)

Inspecting `rulesets/niko/skills/niko/SKILL.md` lines 142–182 alongside `level1-workflow.md` and `level{2,3}-archive.md` reveals a crucial mechanical interaction between stopping *before* Reflect vs. stopping *at* Reflect when using `/niko rework`:

```mermaid
flowchart TD
    classDef pass fill:#e8f5e9,stroke:#2e7d32;
    classDef block fill:#ffebee,stroke:#c62828;
    classDef slot fill:#fff3e0,stroke:#ef6c00;

    subgraph M1["Mechanism M1: Let Worker Reach Natural Terminal Stop (REFLECT COMPLETE / L1 QA PASS)"]
        M1_QA["/niko-qa PASS"] -->|"Solid edge in L2/L3"| M1_Ref["/niko-reflect<br>(activeContext = REFLECT COMPLETE)"]:::pass
        M1_Ref --> M1_Gate[["🔌 Slot 1: Polish Gate<br>(/code-review, /slobac-audit, etc.)"]]:::slot
        M1_Gate -->|"Findings"| M1_Rework["Spawn fresh window:<br>/niko rework to fix ..."]:::pass
        M1_Rework -->|"niko Step 3 sees Complete!<br>Runs Step 3b -> Step 7"| M1_Cycle["Full Niko Rework Cycle<br>(updates progress.md, projectbrief.md,<br>TDD, QA, Reflect)"]:::pass
        M1_Cycle --> M1_Gate
        M1_Gate -->|"Clean"| M1_DoD[["🔌 Slot 2: Definition of Done<br>(default: Draft PR in Reflect)"]]:::slot
    end

    subgraph M2["Mechanism M2: Force Worker to Stop Before Reflect (at QA PASS)"]
        M2_QA["/niko-qa PASS<br>(Worker told: stop before Reflect)"] --> M2_Gate[["🔌 Slot 1: Polish Gate"]]:::slot
        M2_Gate -->|"Findings"| M2_Rework["Spawn fresh window:<br>/niko rework to fix ..."]
        M2_Rework -->|"niko Step 3 checks activeContext:<br>NOT REFLECT COMPLETE!"| M2_Crash["⚠️ Step 3c STOP:<br>Work in-progress!<br>(Rejects rework unless niko SKILL.md<br>Step 3 is modified)"]:::block
    end
```

### Why This Matters
In `rulesets/niko/skills/niko/SKILL.md`:
- **Step 3 (Assess Standalone Task)** defines **Complete** as:
  `activeContext.md shows REFLECT COMPLETE, or the task's complexity (from progress.md) is Level 1 and .qa-validation-status shows PASS. → Step 3a (Rework or Archive)`
- If `activeContext.md` does **not** show `REFLECT COMPLETE` on an L2/L3 task, `/niko` Step 3 treats the task as **Incomplete** and routes any input (`rework to fix ...`) to **Step 3c (`⚠️ STOP: Work in-progress`)**!
- Furthermore, if an L2/L3 task skipped its initial Reflect and its rework classified as **Level 1** (which skips Reflect), `memory-bank/active/reflection/reflection-<task-id>.md` would never be created at all — causing `/niko-archive` (`level2-archive.md` / `level3-archive.md` Step 2) to halt with `🛑 STOP - it does not make sense to archive work that hasn't been reflected on`!

Therefore, we have two clean ways to handle this:
- **Path M1 (Pure Natural Breakpoints — Zero edits to `/niko/SKILL.md`):**
  - Let every worker run to its natural terminal stop (`Done` for L1, `REFLECT COMPLETE` for L2/L3 — no "stop before reflect" prompt needed!).
  - Run **Slot 1 (Polish / Quality Gate)** right at that natural stop, before opening the PR.
  - When Slot 1 sends findings to `/niko rework to fix ...`, `/niko` Step 3 sees `REFLECT COMPLETE` (or L1 `QA PASS`) and executes the rework cycle natively!
  - *(One small safeguard in M1: if the original task was L2+ and a subsequent rework cycle classified as L1 — which stops at L1 Wrap-Up without re-running `/niko-reflect` — the coordinator spawns `/niko-reflect` once Polish is clean so `reflection-<task-id>.md` incorporates the L1 rework lessons and `activeContext.md` returns to `REFLECT COMPLETE` before `draft-reflect` opens the PR!)*
- **Path M2 (Pre-Reflect Stop + 1-Line Update to `/niko/SKILL.md` Step 3):**
  - Tell L2/L3 workers to stop after `/niko-qa` passes (`Stop once /niko-qa passes; do not run /niko-reflect`), widen `/niko/SKILL.md` Step 3 so `.qa-validation-status == PASS` at any level permits Step 3a/3b Rework, and then explicitly spawn `/niko-reflect` once Slot 1 passes.

**Recommendation between M1 and M2:** **Path M1** (or M1 + the 1-line `/niko/SKILL.md` Step 3 widening as belt-and-suspenders) because M1 honors your D2 principle (*"trust what we've built and just say that whenever something stops and you're starting a new one it goes to a new context window"*), never fights the solid `QA -> Reflect` edge in `level2-workflow.md` / `level3-workflow.md`, and guarantees `reflection-<task-id>.md` always exists!

---

## Decision

### Choice Pre-Mortem

- **Premise risk 1 — Calling `/niko rework` when `activeContext.md` is not at `REFLECT COMPLETE` hits `/niko` Step 3c (`Work in-progress`):** *Checked.* Exposed and solved above via Path M1 (running Slot 1 at the natural `REFLECT COMPLETE` / L1 `QA PASS` stop, plus optional 1-line Step 3 widening).
- **Premise risk 2 — An L1 rework on an L2/L3 task leaves `reflection-<task-id>.md` stale (from Cycle 1) and leaves `activeContext.md` at L1 completion instead of `REFLECT COMPLETE`:** *Checked.* If the task's high-water complexity in `progress.md` is L2+ and the latest rework cycle ran at L1, running `/niko-reflect` after the L1 rework completes refreshes `reflection-<task-id>.md` and restores `REFLECT COMPLETE`.

**Selected**:
- **D1:** `/nk-operator` in the `nk-*` namespace (see companion creative `creative-naming-and-plugin-packaging.md` for naming & plug-in packaging details).
- **D2:** Trust natural Niko breakpoints (one fresh context window per natural stop; depth-2 ceiling `Coordinator -> Worker phase -> Preflight/QA`; no edits to `level{1,2,3,4}-workflow.md`).
- **D3:** Slot 1 (Pre-PR Quality Gate / "Polish") feeds findings (directly or via a judge filter) into `/niko rework to fix ...` in a fresh worker window.
- **D4:** Pluggable Definition of Done with **Draft PR in Reflect state** as the default, alongside Open PR in Reflect state, Archived + Open PR, Archived + Draft PR, and Serial Merge to Base.
