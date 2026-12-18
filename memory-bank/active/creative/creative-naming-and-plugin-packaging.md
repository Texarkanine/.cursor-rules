# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Refine and lock down:
  1. The role name above `Operator` (`Director` vs. `Manager`, evaluated through the decompression-key lens).
  2. Modeling **Definition of Done (DoD) as Curated Workflows** (`nk-operator/references/dod-*.md`) that contain **Skill Plug-In Slots** (rather than forcing users to author fragile end-to-end DoD state machines or inventing ugly `/nkdod-*` skill names).
  3. The exact names of the three curated DoD workflows and the plug-in slots inside them.
- **Why it matters**:
  - In multi-agent pretraining corpora (CrewAI, AutoGen, LangGraph), `"Manager"` is the standard noun for the orchestrator agent itself — meaning an LLM acting as `/nk-operator` can easily confuse `"the Manager"` with *itself*. **`"Director"`** (or `"Principal"`) sits unambiguously above the Operator, matches the verb *"direct"*, and aligns with Niko's existing phrase *"when the operator provides direction"*.
  - Post-Reflect completion (especially waiting on asynchronous CI checks and review bots, running a triage skill, judging whether findings require `/niko rework`, capping rework loops, and running `/niko-archive` on the PR branch before merge) is a **state machine workflow**, not an atomic tool call. Curating those workflows inside `/nk-operator/references/` while exposing **Skill Plug-In Slots** at the action points gives users rock-solid state machines *and* arbitrary skill pluggability without ugly `/nkdod` prefixes.

---

## 1. Decompression Key Analysis: Why `Director` Beats `Manager`

| Term for Caller of `/nk-operator` | Decompression in LLM Weights | Collision Risk with `/nk-operator` | Fit with Existing Niko Prose |
|---|---|---|---|
| **`Director`** | Sets high-level objectives, constraints, and policy; delegates execution to the Operator; receives escalations only when a strategic decision or circuit-breaker is hit (`Director` → `Operator` → `Worker`) | **None:** No major agent framework calls the mid-tier tool loop "Director" | **High:** Existing Niko rules already say *"provides direction"* when escalating |
| **`Manager`** | Often decompresses to line-manager / task-dispatcher; in CrewAI/AutoGen, `Manager` *is* the orchestrator agent | **Moderate:** Model may read "Manager" as its own role | Good, but less distinct from what `/nk-operator` is actually doing |

**Conclusion:** **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)** is both more verb-accurate (*the Director directs; the Operator operates; the Worker works*) and a cleaner decompression key.

---

## 2. Architecture Refinement: Curated DoD Workflows with Skill Plug-In Slots

Instead of pretending a Definition of Done is a single external skill with an `/nkdod` prefix, **Definitions of Done are curated workflows shipped inside `rulesets/niko/skills/nk-operator/references/`**, and **Plug-In Slots are the hooks inside those workflows where arbitrary Agent Skills slot in**.

```mermaid
flowchart LR
    classDef core fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef wf fill:#f3e5f5,stroke:#7b1fa2;

    Build["Worker: /niko<br>through REFLECT COMPLETE<br>(or L1 QA PASS)"]:::core --> J1

    subgraph J1["🔌 Slot 1: Pre-PR Polish Skill (0..N)"]
        P1["Default: none<br>Option A: /txrk9-basic-pr-review<br>Option B: /code-review<br>Option C: /slobac-audit<br>(Actionable findings → /niko rework)"]:::slot
    end

    J1 --> J2

    subgraph J2["Curated DoD Workflows (nk-operator/references/)"]
        W1["1. Draft-in-Reflect (Default)<br>Keep active/ in Reflect,<br>🔌 PR-Opening Skill (--draft),<br>STOP"]:::wf
        W2["2. Archive-and-Open (Bare-Bones)<br>Run /niko-archive,<br>🔌 PR-Opening Skill (ready),<br>STOP"]:::wf
        W3["3. Software-Factory<br>🔌 PR-Opening Skill (ready, in Reflect) →<br>Wait for configured CI / review checks →<br>🔌 Review Triage Skill (default: /pr-feedback-judge) →<br>Operator LLM Judgment →<br>/niko rework loop OR /niko-archive + push"]:::wf
    end

    W1 --> Done1(["STOP: Draft PR Open"])
    W2 --> J3
    W3 --> J3

    subgraph J3["Landing Disposition"]
        L1["Default: Leave Open for Director"]:::slot
        L2["Option: Serial Merge & Rebase<br>(squash-merge 1-by-1, rebase siblings)"]:::slot
    end

    J3 --> Done2(["Milestone Complete"])
```

### Inside Workflow 3: The `Software-Factory` DoD State Machine

```mermaid
flowchart TD
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef judge fill:#e1f5fe,stroke:#01579b;
    classDef halt fill:#ffebee,stroke:#c62828;

    Start(["Worker at REFLECT COMPLETE<br>(Pre-PR Polish clean)"]) --> OpenPR
    OpenPR[["🔌 PR-Opening Skill<br>(Open / Non-Draft PR,<br>active/ remains on branch)"]]:::slot --> WaitChecks

    subgraph Loop["Automated Review & CI Loop (1 initial + up to 2 rework rounds)"]
        WaitChecks["Await Configured Checks / Bots<br>(Parameter: check names, or all PR checks<br>+ 60-180s review-bot registration window)"]:::judge
        WaitChecks --> CheckRed{"CI Checks<br>Failed?"}:::judge
        CheckRed -->|"Yes (<=2 tries)"| FixCI["Worker Window:<br>/niko rework to fix failing CI<br>+ push"]:::niko
        FixCI --> WaitChecks
        CheckRed -->|"Yes (>2 tries)"| EscalateCI(["🚨 BLOCKED:<br>Escalate CI failure + recommendation to Director"]):::halt

        CheckRed -->|"Green"| RunTriage[["🔌 Review Triage Skill<br>(Default: /pr-feedback-judge <pr-url>)"]]:::slot
        RunTriage --> Classify{"Operator LLM Judgment:<br>Did triage find actionable<br>issues for this PR?"}:::judge
        Classify -->|"Yes (<=2 rework rounds)"| ReworkPR["Worker Window:<br>/niko rework to fix surviving items<br>(+ /niko-reflect if L1 rework)<br>+ push"]:::niko
        ReworkPR --> WaitChecks
        Classify -->|"Yes (>2 rework rounds)"| EscalateRev(["🚨 BLOCKED:<br>Escalate unresolved review to Director"]):::halt
    end

    Classify -->|"No (Clean / All addressed)"| Archive["Worker Window:<br>Run /niko-archive<br>+ push clean commit"]:::niko
    Archive --> Done(["✅ Ready for Landing Disposition<br>(Leave Open or Serial Merge)"])
```

### How Operator LLM Judgment Works After the Review Triage Skill

When the Worker window runs the slotted **Review Triage Skill** (default `/pr-feedback-judge <pr-url>`, or an alternate skill like `/txrk9-basic-pr-review` or `/wiggum-niko-coderabbit-pr`), the Operator reads the skill's output and classifies the outcome into one of two states:

1. **All Clear (Advance to `/niko-archive`):**
   - The triage skill reported no actionable findings requiring code/test/doc changes on this branch (e.g., `/pr-feedback-judge` emitted `0 to fix in this PR`, or all items were `already addressed`, `defer to follow-up`, or `dismiss`).
   - *Standing In-Flight Memory-Bank Rule:* Because the PR is deliberately held in `REFLECT COMPLETE` during the review loop so reworks fold into one final archive, any bot comment whose sole complaint is the presence of `memory-bank/active/` files or unchecked items in `memory-bank/active/` is dismissed by policy (`memory-bank/active/ is in-flight state; /niko-archive removes it once review stabilizes`).
2. **Rework Required (Loop to `/niko rework`):**
   - One or more valid, in-scope items require changes on this branch (`fix in this PR` or Critical/blocking defects), and fewer than 2 rework rounds have run.
   - The Operator spawns a fresh Worker window in that worktree:
     `Run /niko — rework to fix: <concise list of approved items and file/line anchors>`
   - Once the rework reaches `REFLECT COMPLETE` (running `/niko-reflect` if the rework classified as L1 on an L2+ task) and pushes to the PR branch, the loop returns to `Await Configured Checks / Bots`.

---

## 3. Naming the Curated DoD Workflows and the Skill Slots

### Candidate Names for the Three Curated DoD Workflows

| Workflow Archetype | Set A (Descriptive State/Action) | Set B (Archetype Names) | Set C (Short Slug Names) |
|---|---|---|---|
| **1. Reflect → Draft PR → Stop (Default)** | **`Draft-in-Reflect`** (`dod-draft-in-reflect.md`) | **`Handoff`** (`dod-handoff.md`) | **`draft`** (`dod-draft.md`) |
| **2. Reflect → Archive → Open PR → Stop** | **`Archive-and-Open`** (`dod-archive-and-open.md`) | **`Bare-Bones`** / **`Direct`** (`dod-direct.md`) | **`open`** (`dod-open.md`) |
| **3. Reflect → Open PR → Wait Checks → Review Triage Skill Loop → Archive** | **`Review-Loop-and-Archive`** | **`Software-Factory`** (`dod-software-factory.md`) | **`factory`** (`dod-factory.md`) |

*(And **Serial Merge & Rebase** can either be a 4th workflow `dod-serial-merge.md` that extends `Software-Factory` / `Archive-and-Open`, or a composable `Landing: leave-open (default) | serial-merge` section so it works with both `#2` and `#3`!)*

### Candidate Names for the Plug-In Slots

| Slot Location | Recommended Slot Name | Default | Built-In / Supported Options (≥2 per slot) |
|---|---|---|---|
| **Post-Reflect, Pre-PR** | **Pre-PR Polish Skill** (or **Local Review Skill**) | `none` | 1. `none`<br>2. `/txrk9-basic-pr-review` (bundled)<br>3. `/code-review` (external single-window)<br>4. `/slobac-audit` (external 2-window report + rework) |
| **Inside DoD Workflows 1, 2, 3** | **PR-Opening Skill** | `/github-open-a-pull-request-gh` (bundled) | 1. `/github-open-a-pull-request-gh` (`--draft` for WF1; non-draft for WF2/WF3)<br>2. Any custom PR-opening skill (or `gh pr create` with `references/default-pr-template.md`) |
| **Inside DoD Workflow 3 (`Software-Factory`)** | **PR Review Triage Skill** (or **Review Iteration Skill**) | `/pr-feedback-judge` (bundled) | 1. `/pr-feedback-judge` (bundled)<br>2. `/txrk9-basic-pr-review` (bundled)<br>3. `/wiggum-niko-coderabbit-pr` or any custom PR review skill |
| **Inside DoD Workflow 3 (`Software-Factory`)** | **Required PR Checks** *(parameter)* | All registered PR status checks + 60–180s bot registration wait | Any Director-specified check/bot names (e.g. `CodeRabbit`, `cursor[bot]`, `build-and-test`) |
| **Post-Archive (Workflows 2 & 3)** | **Landing Mode** | `Leave Open` | 1. `Leave Open` (Director reviews & merges)<br>2. `Serial Merge to Base` (squash-merge 1-by-1 + rebase sibling worktrees)<br>3. `Merge to Coordinator Branch` (for single-PR L4 epics) |
