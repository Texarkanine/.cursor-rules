# Wave Execution Loop

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

## Hard Boundaries and Subagent Dispatch

- **Operator boundary:** Act as the `🧑‍💻 operator` to every Worker. **Never edit product code or test files directly, and never delete local or remote git branches.**
- **Subagent dispatch template:** Never compete with a skill's own instructions when launching a Worker window. Open with the worktree boundary and `Run the /<skill-name> skill`, including only what the worker cannot discover for itself:

~~~text
Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
Run the /<skill-name> skill <caller-arguments-if-any>
~~~

## Step 4: Provision Worktrees

1. Read `memory-bank/active/milestones.md` and select all unchecked `- [ ]` milestones whose DAG predecessors are `- [x]`.
   - If a ready milestone requires code from a predecessor whose pull request is not yet merged into `<base>`, either branch from the predecessor's completed branch or pause that DAG branch and notify the Director which pull request must merge first.
2. If all milestones in `memory-bank/active/milestones.md` are `- [x]`, go to **Step 7**.
3. For each ready milestone without a worktree:
   1. Run `git --no-pager fetch origin <base> && git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>`.
   2. Run any environment bootstrap in `memory-bank/techContext.md`.
   3. Record `<worktree-path>` and `<branch-name>` in the coordinator's `memory-bank/active/progress.md` and `memory-bank/active/activeContext.md`.

## Step 5: Drive Worker Windows

1. **Launch Initial Worker Window:** For each provisioned worktree in the current wave, spawn a Worker subagent window (`run_in_background: true` when parallel):
   ~~~text
   Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
   Run the /niko skill for <ticket-or-task-id>. Treat the task definition as approved intent. If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence instead of opening a pull request.
   ~~~
   Because each Worker runs inside its own isolated git worktree with its own `<worktree-path>/memory-bank/active/`, a Worker task may classify and run as **Level 1, Level 2, Level 3, or Level 4** inside its worktree (whereas vanilla `/niko` inside a single checkout forbids nesting L4 sub-milestones as the recursive base-case). Never kick an L4 worker task back to the Director.
2. **Handle Each Natural Stop:** When a Worker window returns, read `<worktree-path>/memory-bank/active/` (`activeContext.md`, `progress.md`, `.preflight-status`, `.qa-validation-status`, and `milestones.md` if present):
   - **`CLOSE_CANDIDATE` or `DEFERRED`:**
     - Verify the worker's evidence. If a ticket targets an unused production symbol that is still referenced by tests, instruct the worker to move the test-only symbol into the test suite and remove it from production code rather than closing without a pull request.
     - Otherwise, log `CLOSE_CANDIDATE` or `DEFERRED` in the coordinator's `progress.md`, write `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout, mark the milestone `- [x]` in `memory-bank/active/milestones.md`, and report to the Director.
   - **Routine in-flight breakpoint:** Spawn a **fresh Worker context window** in `<worktree-path>` with the next command:
     - L2/L3 `PREFLIGHT - COMPLETE` (`PASS` or `PASS WITH ADVISORY`) → `Run the /niko-build skill`
     - Worker L4 `PLAN - COMPLETE` (`PASS` or `PASS WITH ADVISORY`) or completed sub-milestone with unchecked sub-milestones remaining in `<worktree-path>/memory-bank/active/milestones.md` → `Run the /niko skill`
     - Context window exhausted mid-phase → `Run the /nk-save skill` (if uncommitted work exists), then `Run the /niko skill` in a fresh window
   - **Blocking breakpoint (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`):**
     - If the approved brief and codebase conventions resolve the question, pass that resolution in a fresh Worker window (`Run the /niko-plan skill — <guidance>`).
     - Otherwise, escalate to the Director with a one-paragraph diagnosis and your recommendation.
   - **Worker `/niko` Complete:**
     - **Level 1:** `<worktree-path>/memory-bank/active/progress.md` records `Level 1` and `.qa-validation-status` starts with `PASS`.
     - **Level 2 or Level 3:** `<worktree-path>/memory-bank/active/activeContext.md` records `REFLECT COMPLETE`.
     - **Level 4:** Every milestone in `<worktree-path>/memory-bank/active/milestones.md` is `- [x]` and no sub-run is active.
     - Go to **Step 6** for this milestone.

## Step 6: Execute DoD Workflow

1. **Run DoD Workflow:** Read the coordinator's `memory-bank/active/projectbrief.md` to confirm the resolved Playbill (`Workflow` and effective `Slot Mappings`) and `<base>` branch, then load `.cursor/skills/shared/nk-operator/references/dod/<slug>-workflow.md` and execute it.
2. **Confirm Reflection Harvest:** Verify that the milestone's reflection file exists in the coordinator's `memory-bank/active/reflection/`.
3. **Advance Milestone:** Mark the milestone `- [x]` in the coordinator's `memory-bank/active/milestones.md`, update `activeContext.md` and `progress.md`, commit `chore: complete milestone <milestone-id> on <task-id>`, and return to **Step 4**.

## Step 7: Capstone Archive

1. **Remove Worker Worktrees:** For each completed worker worktree, verify `git -C <worktree-path> --no-pager status --porcelain` is empty, then run `git --no-pager worktree remove <worktree-path>`. Never delete local or remote branches.
2. **Run Coordinator Capstone Archive:** Invoke `/niko-archive` in the coordinator checkout.
3. **Open Aggregate Wave PR (only when `Landing` is `wave-branch`):** Invoke the `OpenPR` skill (`Run the /gh-open-pr skill (non-draft)`) on the coordinator's orchestration branch against `<base>`.
4. **Report Wave Summary:** Print a summary table of all milestones, complexity levels, pull request URLs (or dispositions), and landing statuses, and recommend whether to open a pull request for the coordinator branch based on `git --no-pager diff --stat <base>..HEAD`.
