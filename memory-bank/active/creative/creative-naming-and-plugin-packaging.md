# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Lock down:
  1. The three-tier role hierarchy (`Manager` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)).
  2. How the constraint *"the plug-in mechanism is an Agent Skill, without Niko namespacing on plug-ins"* shapes **Slot 1 (Post-Reflect / Pre-PR Quality Gate)** and **Slot 2 (Definition of Done)** — specifically resolving the tension between shipping built-in DoD presets vs. requiring every plug-in to be a standalone skill without ugly prefixes like `/nkdod` or `/nkfinish`.
- **Why it matters**:
  - Within Niko, the agent running `/nk-operator` **is** the `🧑‍💻 Operator` that every worker skill already refers to. Naming the caller above `/nk-operator` (e.g., `Manager`) means zero worker prompts ever need to change.
  - External skills like Claude Code's `/code-review`, Superpowers' review skills, `/slobac-audit`, `/ponytail-review`, `/github-open-a-pull-request-gh`, and `/pr-feedback-judge` do not use Niko namespacing and do not know about `/niko rework` or `/niko-archive`.

---

## What Is Now Locked

1. **Timing (Path M1 Locked):** Workers run standard Niko to their natural terminal stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1). Post-Reflect / Pre-PR quality gates ("Polish") run at that natural stop and feed any surviving findings into `/niko rework to fix ...`.
2. **Entrypoint Name Locked:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`).
3. **Three-Tier Role Hierarchy:**
   - **Manager** (or `Director` / `Principal` — the caller who invokes `/nk-operator`, sets the wave goals and Definition of Done, and receives escalations when the Operator is genuinely blocked).
   - **Operator** (`you` inside `/nk-operator/SKILL.md` — the coordinator session that acts as the `🧑‍💻 operator` to every worker).
   - **Worker** (the subagent session running standard `/niko*` in an isolated git worktree; answers to its Operator without knowing or caring that its Operator is `/nk-operator`).
4. **Default Definition of Done Locked:** **Draft PR in Reflect state** (leave `memory-bank/active/` in `REFLECT COMPLETE` on the branch, push, open a Draft PR, and stop).

---

## Rethinking the Plug-In Landscape: "Plugins Are Skills, Without Niko Namespacing"

When we enforce the constraint **"every plug-in is an Agent Skill, with its own natural name (never `nk-` or `dod-` namespaced)"**, look at what happens to the post-Reflect pipeline:

```mermaid
flowchart LR
    classDef state fill:#e1f5fe,stroke:#01579b;
    classDef skill fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;

    Reflect(["REFLECT COMPLETE<br>(or L1 QA PASS)"]) -->Slot1

    subgraph PolishLoop["1. Pre-PR Quality Gate Loop (0..N Skills)"]
        Slot1[["🔌 Polish Skill<br>e.g. /code-review<br>/txrk9-basic-pr-review<br>/slobac-audit<br>/ponytail-review"]]:::skill
        Judge1{"Optional Filter/Judge<br>Skill or Operator Check"}
        Rework1["/niko rework to fix ..."]:::niko

        Slot1 --> Judge1
        Judge1 -->|"Actionable findings"| Rework1 --> Slot1
    end

    Judge1 -->|"Clean"| DoDRouter

    subgraph DoDFlow["2. Definition of Done (PR, Review Loop, Archive, Landing)"]
        DoDRouter{"DoD Selection"}
        ArchPre["/niko-archive<br>(if Archive-before-PR)"]:::niko
        OpenPR[["🔌 PR-Opening Skill<br>e.g. /github-open-a-pull-request-gh<br>(draft or ready)"]]:::skill
        ReviewWait{"Wait for CI &<br>Review Bots?"}
        PRJudge[["🔌 PR Feedback Skill<br>default: /pr-feedback-judge"]]:::skill
        Rework2["/niko rework + push"]:::niko
        ArchPost["/niko-archive + push"]:::niko
        Land["Serial squash-merge<br>+ rebase sibling worktrees"]

        DoDRouter -->|"Archived first"| ArchPre --> OpenPR
        DoDRouter -->|"Reflect state"| OpenPR
        OpenPR --> ReviewWait
        ReviewWait -->|"No (stop at PR)"| Done(["Done"])
        ReviewWait -->|"Yes"| PRJudge
        PRJudge -->|"Critical issues"| Rework2 --> PRJudge
        PRJudge -->|"Clean"| ArchPost
        ArchPost -->|"Leave open"| Done
        ArchPost -->|"Merge to main"| Land --> Done
    end
```

### The Key Insight: Why "Polish" Is Effortlessly a Skill, While "DoD" Has Two Distinct Layers

1. **At the Pre-PR Quality Gate ("Polish") Juncture:**
   - Every candidate plug-in is **already a standalone, non-Niko-namespaced Agent Skill**:
     - `/txrk9-basic-pr-review` (already in `rules/txrk9-basic-pr-review/SKILL.md` — we can symlink it into `rulesets/niko/skills/`!)
     - `/code-review` (Claude Code / Cursor built-in)
     - `/slobac-audit` (external test-smell audit skill)
     - `/ponytail-review` (external over-engineering review skill)
     - Any skill from `superpowers` or a user's repo!
   - None of those skills know about `/niko rework`. **`/nk-operator` owns the rework glue:** it invokes the skill in a worker window, optionally runs a filter/judge skill on the output, and if actionable findings survive, `/nk-operator` dispatches `/niko rework to fix ...`!
   - Result: **Zero wrapper skills needed for Polish.** We already have ≥2 real skills (`none`, `/txrk9-basic-pr-review`, `/code-review`, `/slobac-audit`).

2. **At the Definition of Done (DoD) Juncture — Three Ways to Model the Plug-In:**
   Why did `/nkdod-...` and `/nkfinish-...` feel wrong? Because a DoD combines **atomic skills** (`/niko-archive`, `/github-open-a-pull-request-gh`, `/pr-feedback-judge`, `/niko rework`) with **control-flow policy** (Draft vs. Ready? Archive before PR or after review loop? Stop at PR open, stop after bot review loop, or merge to main?).

   That gives us three clean options for how DoD is configured and packaged:

   - **Option D-1 — Composable Atomic Skills + Built-In `/nk-operator` Presets (No Fake DoD Wrapper Skills):**
     - The *skills* inside the DoD flow are real, standalone, non-Niko-namespaced skills that already exist and are useful on their own:
       - **PR-Opening Skill slot:** defaults to `/github-open-a-pull-request-gh` (or ambient PR skill), which can be swapped for any custom PR-opening skill (e.g. `/open-ui-pr`).
       - **PR-Feedback Judge Skill slot:** defaults to `/pr-feedback-judge` (symlinked into `rulesets/niko/skills/`), which can be swapped for any custom PR-review skill (e.g. `/wiggum-niko-coderabbit-pr`).
     - Meanwhile, **when to stop / whether to archive / whether to merge** (`draft-reflect` [default], `open-reflect`, `open-archived`, `pr-stabilized`, `merge-main`, or a custom `/my-dod-skill` override) is a **built-in preset/reference inside `/nk-operator/references/`**, *not* a fake top-level `/nkdod-*` skill!
     - If a user *does* package their own end-to-end DoD as a skill (e.g., `/deploy-to-staging`), `/nk-operator` accepts `DoD: /deploy-to-staging` and invokes that skill at the DoD juncture.

   - **Option D-2 — Standalone General-Purpose PR Lifecycle Skills (No `nk-` or `dod-` Prefix):**
     - Package the shipped DoD flows as standalone skills in `rules/` (symlinked into `rulesets/niko/skills/`) with `disable-model-invocation: true` (so they never clutter model auto-selection) and name them as general-purpose PR/shipping skills that anyone can also invoke at the end of a solo session:
       - e.g., `/open-draft-pr` (or `/github-open-a-pull-request-gh` as-is!), `/archive-and-open-pr`, `/stabilize-pr-and-archive`, `/merge-pr-serially`.

   - **Option D-3 — Parameterized Single Skill or Sub-Argument on `/nk-operator`:**
     - Keep all DoD orchestration inside `/nk-operator` (`SKILL.md` + `references/dod/*.md`), where the Manager simply states the desired end state in plain words or shorthand (`draft pr` [default], `open pr in reflect`, `archive and open pr`, `wait for reviews and archive`, `merge to main`), and any step inside it can call a named skill.

---

## Remaining Decisions for the Manager

1. **Role Name Above `Operator`:** Does **`Manager`** (`Manager` → `Operator` [`/nk-operator`] → `Worker` [`/niko`]) lock in for you, or do you prefer `Director` / `Principal`?
2. **DoD Packaging (`Option D-1` vs. `Option D-2`):**
   - Do you prefer **Option D-1 / D-3** (where the *skills* are the real standalone tools — `/txrk9-basic-pr-review`, `/code-review`, `/slobac-audit`, `/github-open-a-pull-request-gh`, `/pr-feedback-judge`, or any custom `/skill` — while the DoD state-machine presets like "Draft PR in Reflect" vs. "Archived + Open PR" vs. "Stabilize Reviews + Archive" live as `references/` inside `/nk-operator` instead of polluting the skill namespace with `/nkdod-*`),
   - **OR** do you prefer **Option D-2** (where each DoD preset is *itself* a standalone skill in `rules/`, and if so, what naming style feels right)?
3. **Bundling Existing Repo Skills into `rulesets/niko/skills/`:**
   Should we symlink `rules/pr-feedback-judge`, `rules/txrk9-basic-pr-review`, and/or `rules/github-open-a-pull-request-gh` into `rulesets/niko/skills/` so anyone who installs the `niko` ruleset has those default/example plug-in skills out of the box?
