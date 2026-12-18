# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Crystallize the two-dimensional Definition of Done architecture:
  1. **Dimension 1 — Curated DoD Workflows (`nk-operator/references/dod/*-workflow.md`):** A fixed set of state-machine workflows shipped with `/nk-operator` that take a task from `REFLECT COMPLETE` (or L1 `QA PASS`) out into the world, defining the control flow, rework loops, circuit breakers, and **Default Slot Mappings**.
  2. **Dimension 2 — User DoD Skills / Profiles / Loadouts (e.g., `/txrk9-shop-dod`):** A lightweight `disable-model-invocation: true` skill that names which curated **DoD Workflow** to use and supplies **non-strict overrides for any subset of its slots**.
- **Why it matters**:
  - In Niko's build phase (`level1..4-workflow.md`), the workflow and its phase actions are an inextricable unit because TDD/Preflight/QA is invariant.
  - After code complete (`REFLECT COMPLETE`), teams vary along **two independent axes**: (a) the **state machine** (Draft & stop vs. Archive & open PR vs. Open PR + wait for checks + triage feedback + rework loop + archive vs. Serial auto-merge) and (b) the **business-end skills** slotted into that state machine (`LocalCodeReview: /code-review` or `/slobac-audit`, `OpenPR: /github-open-a-pull-request-gh`, `PRReviewTriage: /pr-feedback-judge`, etc.).

---

## Locked Decisions

1. **Role Hierarchy Locked:** **`Director` → `Operator` (`/nk-operator`) → `Worker` (`/niko`)**.
2. **Entrypoint Locked:** `/nk-operator` (`rulesets/niko/skills/nk-operator/SKILL.md`).
3. **Timing Locked (Path M1):** Workers run standard Niko to their natural terminal stop (`REFLECT COMPLETE` for L2/L3, `QA PASS` for L1), where the DoD workflow begins.

---

## The Two-Dimensional DoD Architecture: `DoD Workflow` × `Slot Overrides`

```mermaid
flowchart TD
    classDef dir fill:#fce4ec,stroke:#c2185b;
    classDef op fill:#e1f5fe,stroke:#01579b;
    classDef wf fill:#f3e5f5,stroke:#7b1fa2;
    classDef slot fill:#fff3e0,stroke:#ef6c00;

    UserSkill["Director's DoD Skill (e.g. /txrk9-shop-dod)<br>or inline /nk-operator args<br>(or omitted → Default DoD)"]:::dir --> Resolve

    Resolve["/nk-operator Resolves DoD:<br>1. Lookup canonical Workflow slug in routing table<br>2. Load references/dod/<slug>-workflow.md<br>3. Merge Slot Overrides over Default Slot Mappings"]:::op

    Resolve --> WF1["draft-workflow.md<br>(Default when nothing specified)"]:::wf
    Resolve --> WF2["bare-bones-workflow.md<br>(Archive → Open Ready PR)"]:::wf
    Resolve --> WF3["software-factory-workflow.md<br>(Open PR in Reflect → Checks → Triage → Rework/Archive)"]:::wf
    Resolve --> WF4["autoland-workflow.md<br>(Software-Factory + Serial Squash-Merge & Rebase)"]:::wf

    WF3 --> Slots["Active Slot Bindings for This Wave:<br>• LocalCodeReview: /code-review (overridden)<br>• OpenPR: /github-open-a-pull-request-gh (default)<br>• RequiredChecks: CodeRabbit, test (overridden)<br>• PRReviewTriage: /pr-feedback-judge (default)"]:::slot
```

### 1. How a User's DoD Skill References a Curated DoD Workflow

A user's custom DoD skill (e.g., `~/.cursor/skills/txrk9-shop-dod/SKILL.md`) must work across Cursor (`shared/` vs. `local/`) and Claude Code (`.claude/skills/`) without fragile hardcoded filesystem paths or `find` searches.

Because the Operator agent **already has `nk-operator/SKILL.md` loaded in context** (including its own skill directory path), `nk-operator/SKILL.md` owns a deterministic **DoD Workflow Routing Table**:

| Canonical Workflow Slug | File Path (relative to `nk-operator/SKILL.md`) | Summary |
|---|---|---|
| `draft` *(Default)* | `references/dod/draft-workflow.md` | Optional `LocalCodeReview` → keep `active/` in Reflect → open Draft PR → stop |
| `bare-bones` | `references/dod/bare-bones-workflow.md` | Optional `LocalCodeReview` → `/niko-archive` → open Ready PR → stop |
| `software-factory` | `references/dod/software-factory-workflow.md` | Optional `LocalCodeReview` → open Ready PR in Reflect → await `RequiredChecks` → run `PRReviewTriage` skill → LLM judgment (`/niko rework` loop vs. `/niko-archive` & push) → stop |
| `autoland` | `references/dod/autoland-workflow.md` | Runs `software-factory` through clean `/niko-archive` & push, then serially squash-merges one PR at a time into base and rebases remaining sibling worktrees |

Because `nk-operator/SKILL.md` resolves those canonical slugs relative to itself, a user's `~/.cursor/skills/txrk9-shop-dod/SKILL.md` is ~10 lines and 100% harness-portable:

~~~markdown
---
name: txrk9-shop-dod
description: Invoke with /txrk9-shop-dod
disable-model-invocation: true
---

# Definition of Done: TXRK9 Shop

- **Workflow**: `software-factory`

## Slot Overrides

- **LocalCodeReview**: `/code-review`
- **RequiredChecks**: `CodeRabbit`, `test`
~~~

Any slot not listed under `## Slot Overrides` (`OpenPR`, `PRReviewTriage`, etc.) automatically retains the `Default Slot Mapping` declared in `software-factory-workflow.md`.

### 2. Every Curated DoD Workflow and Its Slots + Defaults

| Slot Name | Used In Workflows | Default Mapping | Example Overrides (3rd-Party or Custom Skills) |
|---|---|---|---|
| **`LocalCodeReview`** *(or list of pre-PR quality skills)* | `draft`, `bare-bones`, `software-factory`, `autoland` | `none` | `/code-review` (Claude/Cursor built-in), `/superpowers:code-review`, `/ponytail-review`, `/slobac-audit` |
| **`OpenPR`** | `draft` (`--draft` mode), `bare-bones`, `software-factory`, `autoland` (ready mode) | `/github-open-a-pull-request-gh` *(or rename to `/gh-open-pr` — see below)* | Any custom PR-opening skill (e.g., `/open-pr-with-screenshots`, `/gitlab-open-mr`) |
| **`RequiredChecks`** | `software-factory`, `autoland` | All registered PR status checks (`gh pr checks`) + 60–180s review-bot registration window | Specific check/bot names, e.g. `CodeRabbit`, `cursor[bot]`, `build-and-test` |
| **`PRReviewTriage`** | `software-factory`, `autoland` | `/pr-feedback-judge` *(bundled in `rulesets/niko/skills/`)* | `/wiggum-niko-coderabbit-pr`, `/code-review`, or any custom PR feedback skill |

### 3. Naming Choices to Finalize

1. **What to call the `Workflow + Slot Overrides` artifact (or section):**
   - **Option T1 — `DoD Profile` (or simply `Definition of Done` with `Workflow` + `Slot Overrides`):** Plain, immediately understood (`"Pass a DoD skill or inline Slot Overrides"`).
   - **Option T2 — `DoD Loadout`:** Vivid hardware/ops metaphor (`"chassis = Workflow; hardpoints = Slots; Loadout = Workflow + mounted skills"`).
   - **Option T3 — `DoD Playbook`:** Operations metaphor (`"the play + who runs each position"`).
2. **Renaming `rules/github-open-a-pull-request-gh`?**
   - Nothing in `rulesets/` currently links to `rules/github-open-a-pull-request-gh` (we verified via `Grep` — only historical archive prose mentions it).
   - If you dislike the name `github-open-a-pull-request-gh`, we can either keep it or rename it cleanly (e.g. `gh-open-pr` or `open-pull-request` or `github-open-pr`) and symlink it into `rulesets/niko/skills/`, adding a 1-line parameter note so callers can request **non-draft (ready)** mode as well as its default **`--draft`** mode!
