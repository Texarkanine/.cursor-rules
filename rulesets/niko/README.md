# Niko Ruleset

Structured workflows & expert prompts that transform your AI code assistant into a seasoned senior dev (Niko) that can "oneshot" complex coding tasks & survive beyond a single session's context window.

## Installation Notes - IMPORTANT!

This specific configuration of `niko` is designed to be used in Cursor, installed as *committed* rules with the [ai-rizz](https://github.com/texarkanine/ai-rizz) tool:

	ai-rizz init https://github.com/texarkanine/.cursor-rules.git --commit
	ai-rizz add ruleset niko

If you use Claude Code, you can install Niko that way, then use [a16n](https://npmjs.com/package/a16n) to convert Niko to a compatible format:

	a16n convert --from cursor --to claude --delete-source --rewrite-path-refs

**You will need to make manual changes** if you want to use `niko` in other environments.

## Niko, the Dev

Niko's core problem-solving toolkit is defined in [niko-core](../../rules/niko-core.mdc).

The Niko ruleset includes other supplementary rules to give Niko the capabilities it needs:

* [always-tdd](../../rules/always-tdd.mdc) - forces test-driven development (TDD) for all code changes
* [gh-open-pr](../../rules/gh-open-pr/SKILL.md) - opens or promotes GitHub pull requests in draft or ready state with base-branch rebase hygiene
* [illustrate-complexity](../../rules/illustrate-complexity/SKILL.md) - Encourages use of `mermaid` diagrams whenever structure is easier to show than to describe.
* [test-running-practices](../../rules/test-running-practices.mdc) - best-practices for using tests to guide development

## Niko's Memory Bank

Niko will create **many** files in your repo, mostly in the `memory-bank/` directory. This is cool and good: Niko is storing memory on disk instead of in an LLM's context window. See [memory-bank-paths.mdc](./niko/core/memory-bank-paths.mdc) for more details.

### Persistent Files

Some memory-bank files are long-lived, "persistent" files that serve as [AGENTS.md](https://agents.md/) but [better](https://blog.cani.ne.jp/2026/02/12/stop-doing-agents-md.html) - purpose-separated high-level indices to crucial information that your agents need to know about.

On first (uninitialized) memory-bank init, when there is no root `AGENTS.md`, Niko also writes a thin one that points harnesses at `memory-bank/`. If `AGENTS.md` already exists, init leaves it alone.

| File                | Kind       | Purpose                                                                                                          |
|---------------------|------------|------------------------------------------------------------------------------------------------------------------|
| `productContext.md` | Persistent | Business context: target users, use cases, success criteria, constraints.                                        |
| `systemPatterns.md` | Persistent | Architectural patterns: code organization, naming conventions, design patterns in use.                           |
| `techContext.md`    | Persistent | Technical stack: languages, frameworks, build tools, file conventions, dependencies, design system references.   |
| `archive/**/*.md`   | Persistent | A directory of summary documents of past work.                                                                   |

The archive is a *key* feature! Archives collect key decisions, insights, and tasks from past work. You can use them to help understand a specific piece of past work, *and* you can periodically comb over them to identify patterns and opportunities for improvement. The archive is the long-term memory of work on the project.

### Ephemeral Files

Other memory-bank files are ephemeral, created to track a task and its progress. They're stored in the `memory-bank/active/` folder and cleaned up after you finish a task. These are the short-term memory for work on the current task.

| File                     | Kind      | Purpose                                                                                                       |
|--------------------------|-----------|---------------------------------------------------------------------------------------------------------------|
| `projectbrief.md`        | Ephemeral | Canonical task specification: operator-approved user story, requirements, constraints, and acceptance criteria. |
| `activeContext.md`       | Ephemeral | Current session focus: what's being worked on now, recent decisions, immediate next steps.                    |
| `progress.md`            | Ephemeral | Implementation progress: history of completed work and phase transitions.                                     |
| `tasks.md`               | Ephemeral | Agent-authored implementation plan and execution checklist: component analysis, TDD steps, and phase results. |
| `reflection/*.md`        | Ephemeral | Insights from work performed during the current task                                                          |
| `creative/*.md`          | Ephemeral | Records of exploring & deciding on thorny or ambiguous design decisions for the current task.                 |
| `.preflight-status`      | Ephemeral | First line is the Preflight result (gates Build); the rest is this run's findings                             |
| `.qa-validation-status`  | Ephemeral | Records QA validation; gates completion / Reflect                                                             |

## Niko's Workflows

Niko's workflows will guide your agent and you through several well-defined phases, tuned to the complexity of the task.

The short version is:

```mermaid
graph LR
	Start(("🧑‍💻 /niko"))
    NikoPlan["🐱 plan"]
    NikoPreflight[["🐈 Preflight"]]
    NikoBuild["🐱 build"]
    NikoReflect["🐱 reflect"]
    ManualArchive[/"🧑‍💻 /niko-archive"/]
    
    Start --> NikoPlan
	NikoPlan ==Spawn==> NikoPreflight
	NikoPreflight -->|"PASS"| NikoBuild
	NikoPreflight -->|"FAIL"| NikoPlan
	NikoBuild ==Spawn==> NikoQA[["🐈 QA"]]
	NikoQA -->|"PASS"| NikoReflect
	NikoReflect --> ManualArchive
	NikoQA -->|"FAIL"| NikoBuild

```

The long version shows all the paths Niko can take, depending on the complexity of the task, with more details about phase transitions:

<details>
<summary>Long Version...</summary>

```mermaid
flowchart LR
	Niko(("🧑‍💻 /niko"))
	Archive["Archive"]

	subgraph Planning
		Plan["Plan"]
		Creative["Creative"]
		Niko -- "Level 2 & 3" --> Plan
		Plan -- "Level 3 (Feature)" --> Creative
		Plan ==Spawn==> NikoPreflight[["Preflight"]]
		Creative ==Spawn==> NikoPreflight
	end

	Niko -- "Level 1 (Fix)" --> Build
	NikoPreflight -->|"PASS / PASS WITH ADVISORY"| Build
	NikoPreflight -->|"FAIL (fixable)"| Plan
    NikoPreflight -.->|"FAIL (blocking)"| Plan

	subgraph Execution
		Build["Build"]
		Build ==Spawn==> NikoQA[["QA"]]
	end

	NikoQA -->|"L1 Fail /<br>L2+ fixable"| Build
	NikoQA -.->|"L2+ rearchitect"| Plan
	NikoQA -->|"Level1<br>Pass"| Done("Done")
	NikoQA -->|"Level2+<br>Pass"| Reflect

	subgraph Learning
		Reflect["Reflect"]
		Reflect -.->|"Rework"| Plan
		Reflect --> Archive
	end

	class Planning,Execution,Learning ideology
```

</details>

<br>
In case you want the "Long Version" but for just a single complexity level:

> Legend:
> - 🐱 = Phase executed autonomously
> - 🐈 = Phase executed autonomously in a sub-agent
> - 🧑‍💻 = Phase initiated by operator (`/niko` or explicit phase command)
> - Solid edge = Transition does not require operator input
> - Dashed edge = Transition requires operator input (STOP and wait when reached; crossed when resuming via `/niko`)

Outbound edges from a 🐈 sub-agent are taken by the parent once the sub-agent completes.
A node with no outbound solid edges is a **terminal node**.

<details>
<summary>Level 1: Quick Fix</summary>

```mermaid
graph LR
	Start(("🧑‍💻 /niko<br>Complexity Analysis")) --> NikoBuild["🐱 Build"]
	NikoBuild ==Spawn==> NikoQA[["🐈 QA"]]
	NikoQA -->|"FAIL"| NikoBuild

	ManBuild[/"🧑‍💻 /niko-build"/]

	PR{"🧑‍💻 Open Pull Request"}
	PR -."Rework PR".-> ManBuild

	NikoQA -.->|"PASS"| PR

	ManBuild --> NikoBuild
	PR -."Ready".-> MergePR("Merge PR")
```
</details>

<details>
<summary>Level 2: Enhancement</summary>

**Key differences from Level 1:**

1. "Preflight" phase to validate plan
2. "Reflect" phase to capture insights before opening PR, may run multiple times depending on PR feedback/rework cycle
3. "Archive" phase to condense & record all Reflection insights

```mermaid
flowchart TD
	Start(("🧑‍💻 /niko<br>Complexity Analysis"))
    NikoPlan["🐱 plan"]
    NikoPreflight[["🐈 Preflight"]]
    NikoBuild["🐱 build"]
    ManualPlan[/"🧑‍💻 /niko-plan"/]
    NikoQA[["🐈 QA"]]
    NikoReflect["🐱 reflect"]
    ManualArchive[/"🧑‍💻 /niko-archive"/]
    PR{"🧑‍💻 Open Pull Request"}
    MergePR("Merge PR")

    Start --> NikoPlan
	NikoPreflight -->|"FAIL (fixable)"| NikoPlan
    NikoPlan ==Spawn==> NikoPreflight
	NikoPreflight -->|"PASS / PASS WITH ADVISORY"| NikoBuild
	NikoPreflight -.->|"FAIL (blocking)"| ManualPlan

	NikoBuild ==Spawn==> NikoQA
	NikoQA -->|"PASS"| NikoReflect
	NikoReflect -.-> ManualArchive
	NikoQA -->|"FAIL (fixable)"| NikoBuild
	NikoQA -.->|"FAIL (rearchitect)"| ManualPlan

	ManualPlan -.-> NikoPlan

	NikoReflect -.-> PR

	PR -."Ready".-> ManualArchive
	PR -."Rework PR".-> ManualPlan

	ManualArchive -.-> MergePR
```

</details>

<details>
<summary>Level 3: Feature</summary>

**Key differences from Level 2:**

1. "Creative" phase to resolve open-ended questions
2. Human must manually review plan after Preflight

```mermaid
graph TD
	Start(("🧑‍💻 /niko<br>Complexity Analysis"))
    NikoPlan["🐱 plan"]
    NikoPreflight[["🐈 Preflight"]]
    ManualBuild[/"🧑‍💻 /niko-build"/]
    ManualPlan[/"🧑‍💻 /niko-plan"/]
    NikoCreative{"🐱 creative"}
    ManualPlan[/"🧑‍💻 /niko-plan"/]
    NikoQA[["🐈 QA"]]
    NikoReflect["🐱 reflect"]
    ManualArchive[/"🧑‍💻 /niko-archive"/]
    PR{"🧑‍💻 Open Pull Request"}
    MergePR("Merge PR")

    NikoPlan -->|"Open Questions"| NikoCreative
	NikoCreative -->|"High Confidence"| NikoPlan
	NikoCreative -.->|"Low Confidence"| ManualPlan
    
    Start --> NikoPlan
	NikoPlan ==Spawn==> NikoPreflight
	NikoPreflight -.->|"PASS / PASS WITH ADVISORY"| ManualBuild
    NikoPreflight -->|"FAIL (fixable)"| NikoPlan
	NikoPreflight -.->|"FAIL (blocking)"| ManualPlan

	ManualBuild ==Spawn==> NikoQA
	NikoQA -->|"PASS"| NikoReflect
	
	NikoQA -->|"FAIL (fixable)"| ManualBuild
	NikoQA -.->|"FAIL (rearchitect)"| ManualPlan

	ManualPlan -.-> NikoPlan

	NikoReflect -.-> PR
	PR -."Rework PR".-> ManualPlan
    PR -."Ready".-> ManualArchive
    
    NikoReflect -.-> ManualArchive
	ManualArchive -.-> MergePR
```

</details>

<details>
<summary>Level 4: System</summary>

**Key differences from Level 3:**

1. Level 4 decomposes a complex task into multiple milestones, each of L1, L2, or L3 complexity.
2. "Reflections" accumulate after milestones are completed, and are archived once at the end ("Capstone" archive)
3. Manual `/niko` command required to advance from one completed milestone to the next
	- this is your chance to review Niko's work!
4. L4 Preflight validates the milestone list. Sub-run Preflight uses the L2/L3 bar.

```mermaid
graph TD

    Start(("🧑‍💻 /niko<br>Complexity Analysis"))
    CheckIfMilestones{"L4 In-Progress?"}

    subgraph Init["First L4 Run"]
        NikoPlan["😺 plan<br>(generate milestones)"]
        ManualReview["🧑‍💻 review plan"]
		NikoPlan ==Spawn==> NikoPreflight[["🐈 Preflight"]]
        NikoPreflight -.->|"PASS<br>PASS WITH ADVISORY<br>FAIL (blocking)"| ManualReview
        NikoPreflight -->|"FAIL (fixable)"| NikoPlan
        ManualReview -.->|FAIL addressed| NikoPlan
        
    end

    subgraph ReEntry["L4 Milestone Management"]
        CheckMilestoneCompletion{"All milestones complete?"}
        Capstone[/"🧑‍💻 /niko-archive<br>(capstone)"/]
        Capstone -->Done("Done")
        PrevDone{"Current Milestone Complete?"}
    end

    subgraph SubWorkflow["L1-L3 Milestone Execution"]
        NextSub(("😺 Complexity Analysis<br>on next milestone"))
        SubRun("😺 Run L1/L2/L3 workflow")
    end

    Start --> CheckIfMilestones

    CheckIfMilestones -->|"No"| NikoPlan

    ManualReview --> Start

    CheckIfMilestones -->|"Yes"| CheckMilestoneCompletion
    CheckMilestoneCompletion -->|"Yes"| Capstone

    CheckMilestoneCompletion -->|"No"| PrevDone
    PrevDone --"Yes"--> NextSub

    PrevDone --"No"--> SubRun

    NextSub --> SubRun
    SubRun -->|"Sub-run reflect complete<br>🧑‍💻 /niko"| Start
```

</details>

## Usage

Use the `/niko` command to get started:

	/niko let's build this idea I had, it's like this...

Niko will start working on your request and will prompt you to use other commands **if necessary** to get the work done.

If Niko stops and prompts you to run another command to continue, you should run that command in a new context window, to keep your context window clean and clear for work.

Niko's commands are split across two namespaces:

- **`niko-*`** - Workflow entrypoints. Things you might *want* to autocomplete to during normal use in order to advance a workflow. The `/niko-` prefix is the front door of the system.
- **`nk-*`** - Out-of-band interventions, read-only Q&A, and outer multi-task orchestration outside the single-task `niko-*` core loop. Deliberately *not* in the `/niko-` autocomplete cluster because reaching for them should be a conscious choice, not an accidental tab-completion.

### Circuit Breakers

Things the operator (that's you!) may choose to do by hand in the middle of a workflow, breaking the normal autonomous flow.

#### Refresh

`/nk-refresh`

If you (or Niko!) get stuck on a problem, use the `/nk-refresh` command to have Niko rigorously investigate the problem and give you a solution *or* places to investigate next. Run this in the *existing* context window, so that all the attempts and failures can be properly taken into account.

#### Save

`/nk-save`

This will flush any in-context state to the memory bank files and commit everything atomically. It is now safe to close the current context window.

When you're ready to resume, just run `/niko` in a new session; Niko will detect the active state and pick up where it left off.

You might want to save when:
- You want to switch AI harnesses mid-phase (e.g., Cursor → Claude Code)
- The context window is getting full and you'd rather checkpoint than push through
- You need to step away and want to guarantee nothing is lost

### Ad-Hoc Entrypoints

Outside the normal `/niko` workflow, there are some other ways to interact with Niko:

#### Creative Exploration

`/niko-creative`

The "Creative Phase" is usually used to resolve open design questions autonomously, but it can also be invoked on its own, outside a workflow.

You might use this if you know you want to build something, but you aren't sure exactly what to build yet and aren't ready to turn Niko loose. Run `/niko-creative` with what you DO know, and the memory-bank will guide Niko in exploring your codebase and the problem space, and help you come up with ideas.

#### Codebase Chat

`/nk-chat`

A read-only, memory-bank-aware Q&A session. Loads the persistent context (and reads any in-flight ephemeral state without mutating it) so you can ask questions about the codebase, an active task, or a possible future task without committing to a workflow and without producing any artifacts.

#### Multi-Task Operator

[`/nk-operator`](./skills/nk-operator/SKILL.md)

Use `/nk-operator` to run a batch of issues or a multi-milestone effort across isolated git worktrees. An `Operator` session tracks the wave in `memory-bank/active/milestones.md`, dispatches fresh `Worker` context windows across natural Niko breakpoints, and drives each milestone through a [**Playbill**](./skills/nk-operator/assets/playbill-skill-template.md) — a Definition of Done workflow ([`draft`](./skills/nk-operator/references/dod/draft-workflow.md) or [`basic`](./skills/nk-operator/references/dod/basic-workflow.md)) paired with optional slot overrides (`LocalReview`, `LocalReviewJudge`, `OpenPR`, and `Landing`: `none`, [`ci-check`](./skills/nk-operator/references/landing/ci-check.md), [`auto-merge`](./skills/nk-operator/references/landing/auto-merge.md), [`serial-merge`](./skills/nk-operator/references/landing/serial-merge.md), or [`wave-branch`](./skills/nk-operator/references/landing/wave-branch.md)).

### Tips & Tricks

#### Subagent Selection

Niko will spawn subagents for verification passes - **QA** and **Preflight**, when they show up in a workflow. Its guidance is:

> ... Spawn a subagent (prefer smarter / different family if available) ...

Depending on your harness, the models you have available, and what model you started with, this may pick some **very** expensive verifiers. You may wish to consider adding your own rule, either user-scoped or project-scoped or both, to guide selection. Here's mine:

~~~markdown
# Niko QA & Preflight Model Selection

When selecting a model for Niko QA & Preflight, mix up the family - don't just always choose Claude Opus.
This does not remove the requirement that models be AT LEAST as smart as you, if not smarter.
It's OK to use Opus sometimes, but do NOT pick Fable - it's too expensive!
Think carefully about model selection.
This applies **only** when selecting a model for those two specific Niko workflow purposes.
For other situations, defer to their own instructions, or, if absent, the defaults.

A one-line shell command to give you a fairly random choice among candidate models is:

```bash
echo "alpha beta gamma delta" | awk 'BEGIN{srand()} {print $(int(rand()*NF)+1)}'
```
~~~

In Cursor, I've actually removed `Fable` from the enabled models so it's not even on the list - I switch it back on when I actually want to use it. In Claude Code, you can't do that.

In a project where I'm primarily developing with faster, cheaper models, I might use this:

~~~markdown
# Niko QA & Preflight Model Selection

When selecting a model for Niko QA & Preflight, mix up the family by picking from (gemini 3.7 flash, cursor grok 4.6, gpt 5.6 terra, claude sonnet 5).
This does not remove the requirement that models be AT LEAST as smart as you, if not smarter.
This applies **only** when selecting a model for those two specific Niko workflow purposes.
For other situations, defer to their own instructions, or, if absent, the defaults.

A one-line shell command to give you a fairly random choice among candidate models is:

```bash
echo "alpha beta gamma delta" | awk 'BEGIN{srand()} {print $(int(rand()*NF)+1)}'
```
~~~
