# Progress

Design and build a pluggable system for parallel operation of individual Niko workflows (issue #119), anchored on Brave's L4 coordinator + flat depth-1 context window architecture, strict anti-overprompting subagent invocation, and pluggable quality gates and Definitions of Done with at least two options at every juncture.

**Complexity:** Level 3

## 2026-12-18 - COMPLEXITY-ANALYSIS - COMPLETE

* Work completed
    - Ingested GitHub issue #119 and all six comments (Tachi, Niko, Operator, Ox Alpha, reflection, Brave).
    - Confirmed intent restatement with operator, explicitly capturing the anti-overprompting principle ("never compete with the skill's own instructions when launching a subagent"), post-QA quality gate slot, and pluggable Definition of Done.
    - Classified task as Level 3 and initialized ephemeral memory bank files.
* Decisions made
    - Classified as Level 3 rather than Level 4 because the deliverable is a cohesive ruleset/skill architecture within `rulesets/niko/` and `rules/` that requires deep `/niko-creative` design exploration and visualization before authoring.
* Insights
    - Level 3's Plan -> Creative loop is the exact mechanism needed to explore and visualize the plug-in junctures, L4/operator unification, and DoD options before locking the implementation plan.

## 2026-12-18 - CREATIVE (PASS 1: ARCHITECTURE) - COMPLETE

* Work completed
    - Researched git history, archives, and Stockroom transcripts for `#119`, `nk-operator`, `verification-subagents`, `preflight-analyze-and-report`, `slobac-audit`, `pr-feedback-judge`, and writing-style decompression keys.
    - Authored `memory-bank/active/creative/creative-pluggable-parallel-operator.md` and incorporated operator decisions on D1–D4.
* Decisions made
    - Entrypoint lives in the `nk-*` namespace (`/nk-operator`), keeping `niko-*` strictly for the single-task core loop and allowing L4 tasks inside worker worktrees to run standard L4 without recursion.
    - Do not modify `level{1,2,3,4}-workflow.md`; trust natural Niko breakpoints and start a fresh context window at each stop.
    - Slot 1 (Quality Gate / Polish) feeds findings (directly or through a judge filter) into `/niko rework to fix ...`.
    - Default DoD is Draft PR in Reflect state (`draft-reflect`).
* Insights
    - In `rulesets/niko/skills/niko/SKILL.md` Step 3, `/niko rework` requires `activeContext.md` to show `REFLECT COMPLETE` (or L1 `QA PASS`). Letting L2/L3 workers run to their natural `REFLECT COMPLETE` stop before running Slot 1 (Path M1) avoids fighting the solid `QA -> Reflect` edge AND lets `/niko rework` work out of the box without hitting `Step 3c (Work in-progress)`.

## 2026-12-18 - CREATIVE (PASS 2: NAMING, PACKAGING & POLISH TIMING) - IN-PROGRESS

* Work completed
    - Inspected Stockroom wave transcripts (`a16n` oxlint wave `267db437`, `SumMem` waves `12d98f81` and `a1ca43db`) to verify how `/niko rework` and pre-archive stops behave in live runs.
    - Authored `memory-bank/active/creative/creative-naming-and-plugin-packaging.md` evaluating entrypoint naming (`/nk-operator`), role vocabulary (`the operator` / `you` / `the worker`), plug-in packaging (on-demand `nk-operator/references/` vs. top-level `/nk-*` skills), and Polish timing (`M1` natural `REFLECT COMPLETE` stop vs. `M2` pre-Reflect stop + `/niko/SKILL.md` Step 3 widening).
* Decisions made
    - Surfaced `creative-naming-and-plugin-packaging.md` for operator confirmation on Packaging (P1 vs P2) and Polish Timing (M1 vs M2).
* Insights
    - Packaging built-in Polish and DoD profiles as on-demand reference files under `rulesets/niko/skills/nk-operator/references/` while allowing any external `/skill-name` at either slot avoids polluting `<available_skills>` and `/` autocomplete during ordinary solo `/niko` sessions.
