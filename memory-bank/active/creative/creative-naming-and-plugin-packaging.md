# Decision: Naming, Role Vocabulary, and Plug-In Packaging (`naming-and-plugin-packaging`)

## Context

- **What**: Finalize:
  1. The name for the `Workflow + Slot Overrides` artifact (`Playbill` vs. `Playbook`).
  2. The four canonical DoD workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`) and their exact slot maps.
  3. Whether making **Landing / Auto-Merge** a plug-in slot at the end of the PR workflows lets us punt on baking serial-merge into the core DoD workflows.
  4. Leaving `rules/github-open-a-pull-request-gh/SKILL.md` completely untouched and symlinking it as-is into `rulesets/niko/skills/`.

---

## 1. `Playbill` vs. `Playbook`: Why `Playbill` Is Exact

| Term | Literal Meaning | Mapping to `/nk-operator` | Collision Risk |
|---|---|---|---|
| **`Playbill`** | The theater program that names **which Play** is being performed tonight and **the Cast List** (`Role → Actor`), including any *"At this performance, the role of X will be played by Y"* overrides | **Play** = DoD Workflow (`draft`, `bare-bones`, `review-loop`, `software-factory`)<br>**Role** = Plug-In Slot (`LocalReview`, `OpenPR`, `PRReviewTriage`, `Landing`)<br>**Actor** = Agent Skill (`/code-review`, `/pr-feedback-judge`, etc.) | **Zero:** Never confused with a step-by-step workflow or runbook |
| **`Playbook`** | A book of plays / standard operating procedures | Good general ops word, though in engineering "playbook" often means the step-by-step workflow itself | Mild overlap with "Workflow" |

Both work well; **`Playbill`** has the advantage that its literal English meaning is *"a workflow name + a mapping of roles/slots to the actors/skills playing them for this run"*.

---

## 2. The Four Curated DoD Workflows (`draft`, `bare-bones`, `review-loop`, `software-factory`)

Separating **`review-loop`** (remote PR checks/bots driving `/niko rework` before archive) from **`software-factory`** (local adversarial QA skills driving `/niko rework` before archive and PR creation) makes every workflow's state machine clean and single-purpose:

```mermaid
flowchart LR
    classDef start fill:#e1f5fe,stroke:#01579b;
    classDef slot fill:#fff3e0,stroke:#ef6c00;
    classDef niko fill:#e8f5e9,stroke:#2e7d32;
    classDef done fill:#f3e5f5,stroke:#7b1fa2;

    subgraph WF1["1. draft (Default)"]
        D0(["REFLECT COMPLETE"]) --> D1[["🔌 OpenPR<br>(draft)"]]:::slot --> D2(["Done"])
    end

    subgraph WF2["2. bare-bones"]
        B0(["REFLECT COMPLETE"]) --> B1["/niko-archive"]:::niko --> B2[["🔌 OpenPR<br>(non-draft)"]]:::slot --> B3[["🔌 Landing<br>(default: none)"]]:::slot --> B4(["Done"])
    end

    subgraph WF3["3. review-loop (Remote PR Checks Drive Rework)"]
        R0(["REFLECT COMPLETE"]) --> R1[["🔌 OpenPR<br>(non-draft, in Reflect)"]]:::slot
        R1 --> R2["Wait RequiredChecks"]:::slot
        R2 --> R3[["🔌 PRReviewTriage<br>(default: /pr-feedback-judge)"]]:::slot
        R3 -->|"Issues"| R4["/niko rework + push"]:::niko --> R2
        R3 -->|"Clean"| R5["/niko-archive + push"]:::niko --> R6[["🔌 Landing<br>(default: none)"]]:::slot --> R7(["Done"])
    end

    subgraph WF4["4. software-factory (Local Adversarial QA Drives Rework)"]
        S0(["REFLECT COMPLETE"]) --> S1[["🔌 LocalReview<br>(e.g. /code-review, /slobac-audit)"]]:::slot
        S1 --> S2[["🔌 LocalReviewJudge<br>(default: Operator judgment)"]]:::slot
        S2 -->|"Issues"| S3["/niko rework"]:::niko --> S1
        S2 -->|"Clean"| S4["/niko-archive"]:::niko --> S5[["🔌 OpenPR<br>(non-draft)"]]:::slot --> S6[["🔌 Landing<br>(default: none)"]]:::slot --> S7(["Done"])
    end
```

---

## 3. Analysis: Does a Pluggable `Landing` / Auto-Merge Slot Let Us Punt on Serial Merge?

### When `gh pr merge --auto` Works by Itself
If a repository has branch protection with at least one required check and GitHub Auto-Merge enabled:
- For a **single-worker run**, or **parallel workers that touch completely disjoint files** (and where the repo does not enforce *"Require branches to be up to date before merging"* without a Merge Queue), a `Landing` skill that runs `gh pr merge --auto --squash` works hands-free: GitHub waits for the green check and merges each PR automatically.

### Where `gh pr merge --auto` Alone Falls Short in Parallel Waves
1. **Shared-file conflicts after the first PR lands (`DIRTY` state):**
   In Niko waves, parallel workers frequently touch `memory-bank/techContext.md`, `memory-bank/systemPatterns.md`, lockfiles, or shared test fixtures. As soon as PR #1 auto-merges into `main`, PR #2's GitHub merge state flips to `CONFLICTING` (`DIRTY`). **GitHub Auto-Merge halts on a `DIRTY` PR** — it will sit open forever until something rebases PR #2's branch onto the new `main` tip and resolves the conflict.
2. **Strict "Require branches to be up to date" branch protection (`BEHIND` state):**
   Without GitHub Merge Queue enabled, PR #1 merging makes PR #2 `BEHIND`, stalling auto-merge until the branch is updated.
3. **Sequenced DAG milestones (Milestone B depends on Milestone A):**
   Milestone B cannot branch its worktree from `main` until Milestone A is actually `MERGED`, not merely `--auto` queued.

### Why Making `Landing` a Plug-In Slot *Still* Lets the DoD Workflows Punt on Serial Merge!
Even though `gh pr merge --auto` doesn't handle rebase conflicts by itself, **turning `Landing` into a plug-in slot at the end of `bare-bones`, `review-loop`, and `software-factory` DOES let the DoD workflows punt on serial-merge complexity**:

1. **Default `Landing: none` (Leave PR Open):**
   When `Landing` is `none`, no PR merges while siblings are in flight, so sibling PRs never go `DIRTY` mid-wave. The Director merges them (or asks the Operator to rebase one if needed).
2. **Pluggable `Landing` Skills:**
   - A lightweight **`auto-merge`** skill simply enables `gh pr merge --auto --squash` (or merges once checks pass).
   - A heavier **`serial-merge`** skill (now or later!) can encapsulate the `"merge PR → check if any open sibling PR went DIRTY/BEHIND → rebase"` logic inside that slot without polluting `bare-bones`, `review-loop`, or `software-factory`!
3. **For Sequenced Milestones in the Coordinator's DAG (`Milestone B` depends on `Milestone A`):**
   `/nk-operator` only needs one simple rule in its coordinator loop: *"Do not start a dependent milestone until its predecessor milestone's DoD has completed AND its changes are present on the base branch (either merged by the Landing slot or confirmed merged by the Director)."*

---

## 4. `github-open-a-pull-request-gh` Stays Untouched

- We will **not** edit `rules/github-open-a-pull-request-gh/SKILL.md`.
- We will symlink `../../../rules/github-open-a-pull-request-gh` and `../../../rules/pr-feedback-judge` into `rulesets/niko/skills/`.
- In `bare-bones`, `review-loop`, and `software-factory`, the default `OpenPR` mapping simply invokes `/github-open-a-pull-request-gh` with `"open a non-draft pull request (do not pass --draft)"`, which already works in production runs.
