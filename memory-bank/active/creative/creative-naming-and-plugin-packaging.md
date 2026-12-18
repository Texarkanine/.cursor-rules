# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Decide (1) the exact skill name for the wave coordinator in the `/nk-*` namespace, (2) the role vocabulary inside the prompt so "operator" is never ambiguous across the three tiers (human caller, wave coordinator, worker subagent), (3) how plug-ins at Slot 1 (Polish / Quality Gate) and Slot 2 (Definition of Done) are packaged and named, and (4) whether Slot 1 runs at the natural `REFLECT COMPLETE` stop (Path M1) or via a pre-Reflect stop instruction (Path M2).
- **Why it matters**:
  - Skill names and descriptions are the user-facing API and the trigger surface in `<available_skills>`.
  - Overloading the word "operator" across three levels causes agents to confuse whether *they* should make a disposition decision or escalate to the user.
  - Packaging every DoD or Polish option as a separate top-level skill in `rulesets/niko/skills/` would inject 6–8 extra skill descriptions into `<available_skills>` on *every* solo `/niko` session and clutter `/` autocomplete, whereas packaging built-in profiles as on-demand reference files under `nk-operator/references/` while accepting any external skill name preserves zero-overhead context conservation.
- **Constraints**:
  - Must use the `nk-` prefix (outside the `niko-` 4-character core loop prefix).
  - Never use the word "human" in Niko rules (per project convention: Niko is driven by an Operator).
  - Must ship with ≥2 concrete options at every plug-in juncture and support external/unowned skills (like Claude Code's `/code-review` and `/slobac-audit`).

---

## Options Evaluated

### 1. Coordinator Entrypoint Name (`nk-*` namespace)
- **Option E1 — `/nk-operator`**: Names the exact role the agent assumes from the Niko flowchart legend (`🧑‍💻 = Phase initiated by operator with explicit command`).
- **Option E2 — `/nk-wave`**: Names the batch noun ("a wave of tasks"), but obscure when operating a single task hands-free through quality gates and DoD.
- **Option E3 — `/nk-conduct` / `/nk-dispatch`**: Action verbs, but disconnected from Niko's established "operator" terminology.

### 2. Three-Tier Role Vocabulary Inside `/nk-operator`
- **Option V1 — `Operator` (the caller) / `you` or `Coordinator` (the `/nk-operator` session) / `Worker` (the `/niko` subagent in a worktree)**: Matches every other Niko skill (`the operator` = whoever invoked this skill; `you` = the agent executing this skill; `worker` = the subagent running `/niko*` in an isolated worktree).
- **Option V2 — `Skip-Level Operator` / `Wave Operator` / `Niko Subagent`**: Explicit, but "Operator" appears in two tiers and risks misreading under fast token scanning.

### 3. Plug-In Packaging & Naming (Slot 1: Polish Gates & Slot 2: Definition of Done)
- **Option P1 — On-Demand Reference Profiles under `nk-operator/references/` + Open Skill Contract**:
  - Shipped built-in options live in `rulesets/niko/skills/nk-operator/references/` and are loaded **only** when `/nk-operator` runs and **only** for the selected option(s).
  - At the same time, either slot accepts **any skill name** the operator specifies (e.g., `/code-review`, `/slobac-audit`, `/txrk9-basic-pr-review`, `/ponytail-review`, or a custom `/my-dod` skill).
  - **Slot 1 (Polish / Quality Gate) built-in profiles (`references/polish/`):**
    1. `none` (Default when no Polish gate is requested — rely on `/niko-qa` PASS)
    2. `review-rework` (`references/polish/review-rework.md` — runs an adversarial review skill such as `/code-review` or `/txrk9-basic-pr-review` in a fresh worker window, filters findings to actionable defects, and dispatches `/niko rework to fix ...`)
    3. `slobac-rework` (`references/polish/slobac-rework.md` — runs `/slobac-audit` discovery writing `.slobac/<run-id>/audit.md` with explicit model & context-budget pass-through, then dispatches `/niko rework to fix ...` against that report)
  - **Slot 2 (Definition of Done) built-in profiles (`references/dod/`):**
    1. `draft-reflect` (**Default** — `references/dod/draft-reflect.md`: keep `memory-bank/active/` in Reflect state on the branch, push, open a **Draft PR**, and stop)
    2. `open-reflect` (`references/dod/open-reflect.md`: keep `memory-bank/active/` in Reflect state, open a **Ready PR** so shop review bots/CI trigger; supports both "open and stop" and "wait for CI & review bots → `/pr-feedback-judge` → `/niko rework` → `/niko-archive`")
    3. `open-archived` (`references/dod/open-archived.md`: run `/niko-archive` first so `memory-bank/active/` is consolidated and removed, then push and open a **Ready PR**)
    4. `draft-archived` (`references/dod/draft-archived.md`: run `/niko-archive` first, then push and open a **Draft PR**)
    5. `merge-main` (`references/dod/merge-main.md`: stabilize PR, ensure `/niko-archive` is committed on branch, then serially squash-merge one PR at a time into base and rebase remaining sibling worktrees)
- **Option P2 — Separate Top-Level `/nk-dod-*` and `/nk-polish-*` Skills in `rulesets/niko/skills/`**:
  - Every built-in DoD and Polish profile is its own top-level skill directory (`rulesets/niko/skills/nk-dod-draft-reflect/SKILL.md`, etc.).
  - Allows slash-autocompleting DoD names in chat, but adds 7–8 always-listed skill descriptions to `<available_skills>` in every session and clutters `/nk-*` autocomplete.

---

## Analysis

| Criterion | Option P1 (On-Demand `nk-operator/references/` + Open Skill Contract) | Option P2 (Top-Level `/nk-dod-*` & `/nk-polish-*` Skills) |
|---|---|---|
| **Context Conservation (`conserve-context.mdc`)** | **Highest:** Zero extra `<available_skills>` catalog entries during solo `/niko` runs; `/nk-operator` loads only the active profile's `.md` file | **Low:** 7–8 extra skill descriptions injected into every session's `<available_skills>` |
| **Autocomplete Hygiene** | **Clean:** `/nk-*` has only `/nk-chat`, `/nk-operator`, `/nk-refresh`, `/nk-save` | **Cluttered:** `/nk-*` menu expands to 11+ items |
| **Pluggability with Unowned Skills (`/code-review`, `/slobac-audit`)** | **Identical (High):** Any external `/skill-name` can be passed to Slot 1 or Slot 2 | **Identical (High)** |
| **Ergonomics at Invocation** | Natural (`/nk-operator #1 #2 with /code-review, DoD: open-archived`) | Slash-completable (`/nk-operator #1 #2 /nk-dod-open-archived`) |

Key insights:
- **Why `/nk-operator` is the right name (E1):** In every Niko workflow diagram, `🧑‍💻` is "operator". `/nk-operator` literally means "act as the `🧑‍💻` operator for one or more `/niko` runs." And because it starts with `nk-` rather than `niko-`, it never collides with `/niko` autocomplete and never causes a Level 4 worker inside a worktree to recurse into `/nk-operator`.
- **Why `Operator` / `you (Coordinator)` / `Worker` eliminates role confusion (V1):** Every existing file in `rulesets/niko/` uses `the operator` to mean the caller who invoked the skill, and `you` to mean the agent executing the skill. Preserving that exact convention inside `/nk-operator/SKILL.md` (`the operator` = your caller; `you` = the wave coordinator; `the worker` = the `/niko` subagent in a worktree) means zero terminology inversion across files.
- **Why Path M1 (running Slot 1 at the natural `REFLECT COMPLETE` / L1 `Done` stop) is cleaner than stopping before Reflect, AND how one tiny tweak to `/niko` makes both work:**
  - If a worker runs to its natural stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1), we never have to fight `level2-workflow.md` or `level3-workflow.md` with prompt instructions to "stop before reflect", AND `/niko` Step 3 (`Complete -> Step 3a Rework`) works out of the box when Slot 1 invokes `/niko rework to fix ...`!
  - What if an L1 rework runs on an L2/L3 task? As noted in `creative-pluggable-parallel-operator.md`, L1 skips Reflect, so after an L1 rework on an L2+ task finishes QA, spawning `/niko-reflect` updates `reflection-<task-id>.md` with the rework's lessons and puts `activeContext.md` back at `REFLECT COMPLETE`!

---

## Decision

**Low-Confidence Result**: We have strong recommendations for all four items below, surfaced here for operator confirmation before we lock the implementation plan.

### Summary of Recommendations to Confirm
1. **Entrypoint Name:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`).
2. **Role Vocabulary:** `the operator` (your caller), `you` / `the coordinator` (the `/nk-operator` session), and `the worker` (the subagent window in an isolated worktree).
3. **Plug-In Packaging:** **Option P1** — Built-in Polish adapters (`review-rework`, `slobac-rework`) and built-in DoD profiles (`draft-reflect` [Default], `open-reflect`, `open-archived`, `draft-archived`, `merge-main`) live as on-demand reference files under `rulesets/niko/skills/nk-operator/references/`, while both slots also accept any external skill name (such as `/code-review` or `/slobac-audit`). *(Or let us know if you prefer **Option P2** with top-level `/nk-dod-*` skills!)*
4. **Slot 1 ("Polish") Timing vs. `Reflect`:** **Path M1** — Let workers run to their natural Niko stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1) without fighting the solid `QA -> Reflect` transition, then run the Polish gate and feed any findings into `/niko rework to fix ...` (and if a rework on an L2+ task classifies as L1, run `/niko-reflect` afterward so the reflection includes the rework). *(Or let us know if you prefer **Path M2**: instructing workers to stop after QA before Reflect and widening `/niko/SKILL.md` Step 3 so `/niko rework` is allowed at `QA PASS`!)*
