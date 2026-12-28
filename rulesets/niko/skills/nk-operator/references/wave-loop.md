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

1. Read `memory-bank/active/milestones.md` and `memory-bank/active/progress.md`:
   - If all milestones in `memory-bank/active/milestones.md` are `- [x]`, go to **Step 7**.
   - Select all unchecked `- [ ]` milestones whose latest disposition in `progress.md` is not an unresolved `BLOCKED (<site>)` or `DEFERRED`, that do not already have a pending background `ci-check` wait in flight, and whose DAG predecessors are `- [x]` and either merged into `<base>` or completed as `CLOSE_CANDIDATE`.
   - Never branch a milestone worktree from an unmerged predecessor branch. If a predecessor's `auto-merge` pull request or a milestone's background `ci-check` wait is still pending checks, let it finish (reconciling if needed) before launching dependents or reporting the wave blocked. Otherwise, when an unchecked milestone's predecessor has an open pull request not yet merged into `<base>` or a milestone's latest disposition in `progress.md` is an unresolved `BLOCKED (<site>)` or `DEFERRED`, keep that milestone and its downstream DAG branch paused; when no unblocked milestones remain to provision or drive and no background `ci-check` waits are pending, report to the Director which pull request(s) must merge into `<base>` or which `BLOCKED (<site>)` / `DEFERRED` milestone needs disposition, and stop and wait.
   - When the Director resolves a `BLOCKED (<site>)` or `DEFERRED` milestone:
     - **Dropped/closed:** Log the resolution in `progress.md`, write or append `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout, mark the milestone `- [x]` in `milestones.md`, and per the Director's instruction either drop its dependent milestones the same way or remove the dependency from `## Execution Order` in `milestones.md`.
     - **Resumed with guidance:** Log the resolution in `progress.md` so the milestone is no longer `BLOCKED` or `DEFERRED`, and resume from `<site>`:
       - `DEFERRED` (stopped before building) or `BLOCKED (mid-niko)` (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`) → pass the Director's guidance in a fresh Worker window (`Run the /niko skill for <ticket-or-task-id>` with `"Treat the task definition and Director guidance as approved intent"` and the guidance) in **Step 5**.
       - `BLOCKED (LocalReview)`, `BLOCKED (OpenPR)`, or `BLOCKED (ci-check)` → if the Director's guidance requires code changes in the worktree, dispatch a fresh Worker window (`Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent.` with the guidance) in **Step 5**, drive the worker to `/niko` completion via **Step 5.2**, and re-enter **Step 6** from Step 1 of the DoD workflow (with a reset `LocalReview` round counter); if the Director's resolution requires no code changes (for example accepting remaining findings or re-checking after an external fix), resume directly at that DoD step (when re-running `OpenPR` after a post-rebase check failure, note that in the Worker prompt so it re-runs the test suite) or advance past it per the Director's instruction.
2. For each selected ready milestone without a worktree:
   1. Run `git --no-pager fetch origin <base> && git --no-pager worktree add -b <branch-name> <worktree-path> origin/<base>`, and remove any inherited `<worktree-path>/memory-bank/active/` from `<base>`.
   2. Run any environment bootstrap in `memory-bank/techContext.md`.
   3. Record `<worktree-path>` and `<branch-name>` in the coordinator's `memory-bank/active/progress.md` and `memory-bank/active/activeContext.md`.

## Step 5: Drive Worker Windows

1. **Launch Initial Worker Window:** For each provisioned milestone in the current wave that has no initial Worker launch recorded in `progress.md` / `activeContext.md`, record the launch in `progress.md` and `activeContext.md` and spawn a Worker subagent window (`run_in_background: true` when parallel):
   ~~~text
   Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
   Run the /niko skill for <ticket-or-task-id>. Treat the task definition as approved intent. If investigation shows the issue is already resolved on <base> or invalid, stop before building and report CLOSE_CANDIDATE or DEFERRED with evidence. Do not open a pull request during /niko.
   ~~~
   Because each Worker runs inside its own isolated git worktree with its own `<worktree-path>/memory-bank/active/`, a Worker task may classify and run as **Level 1, Level 2, Level 3, or Level 4** inside its worktree (whereas vanilla `/niko` inside a single checkout forbids nesting L4 sub-milestones as the recursive base-case). Never kick an L4 worker task back to the Director. Milestones already launched continue under `2. Handle Each Natural Stop`.
2. **Handle Each Natural Stop:** When a notification arrives for an intermediate background shell command started inside a still-running Worker subagent (not a background wait the Operator itself is awaiting, such as `ci-check`), acknowledge it and end the turn without narrating to the Director. When an Operator-awaited background `ci-check` wait completes, re-read `.cursor/skills/shared/nk-operator/references/landing/ci-check.md` and continue at **Step 2** for that milestone. When a Worker window returns, inspect its output and `<worktree-path>/memory-bank/active/` (`activeContext.md`, `progress.md`, `.preflight-status`, `.qa-validation-status`, and `milestones.md` if present):
   - **Intent clarification (Worker stopped at `/niko` Step 5):** Resume the **same** Worker subagent (falling back to a fresh Worker window if it cannot be resumed) to confirm or refine the restatement against the approved ticket or rework intent so it proceeds to complexity analysis without a cold start.
   - **`CLOSE_CANDIDATE` or `DEFERRED`:**
     - Verify the worker's evidence. If a ticket targets an unused production symbol that is still referenced by tests, instruct the worker to move the test-only symbol into the test suite and remove it from production code rather than closing without a pull request.
     - For `CLOSE_CANDIDATE` (already resolved on `<base>` or invalid with no downstream milestone depending on unbuilt changes): log `CLOSE_CANDIDATE` in the coordinator's `progress.md`, write or append `memory-bank/active/reflection/reflection-<milestone-id>.md` in the coordinator checkout, mark the milestone `- [x]` in `memory-bank/active/milestones.md`, report to the Director, and return to **Step 4**.
     - For `DEFERRED` (or when a downstream milestone depends on unbuilt prerequisite work): log `DEFERRED` in the coordinator's `progress.md`, leave the milestone `- [ ]` in `memory-bank/active/milestones.md` (which excludes it and its dependents in Step 4.1 until the Director resolves the disposition), report to the Director for disposition, and return to **Step 4**.
   - **Routine in-flight breakpoint:** Spawn a **fresh Worker context window** in `<worktree-path>` with the next command:
     - Worker L4 `PLAN - COMPLETE` (`PASS` or `PASS WITH ADVISORY`) or completed sub-milestone with unchecked sub-milestones remaining in `<worktree-path>/memory-bank/active/milestones.md` → `Run the /niko skill`
     - Any other incomplete mid-workflow stop (excluding the blocking breakpoints below) or context window exhausted mid-phase → `Run the /nk-save skill` (if uncommitted work exists), then `Run the /niko skill` in a fresh window
   - **Blocking breakpoint (`Preflight FAIL (blocking)`, `QA FAIL (rearchitect)`, or `Creative (Low Confidence)`):**
     - If the approved brief and codebase conventions resolve the question, pass that resolution in a fresh Worker window (`Run the /niko skill` with the resolution).
     - Otherwise, log `BLOCKED (mid-niko)` in the coordinator's `progress.md`, leave the milestone `- [ ]` in `milestones.md`, escalate to the Director with a one-paragraph diagnosis and your recommendation, and return to **Step 4**.
   - **Worker `/niko` Complete:**
     - If `<worktree-path>/memory-bank/active/milestones.md` exists: every milestone in `<worktree-path>/memory-bank/active/milestones.md` is `- [x]` and no sub-run is active.
     - Otherwise: `<worktree-path>/memory-bank/active/activeContext.md` records `REFLECT COMPLETE`, or `<worktree-path>/memory-bank/active/progress.md` records `Level 1` and `.qa-validation-status` starts with `PASS`.
     - Go to **Step 6** for this milestone.

## Step 6: Execute DoD Workflow

1. **Run DoD Workflow:** Read the coordinator's `memory-bank/active/projectbrief.md` to confirm the resolved DoD `<workflow-path>`, effective `Slot Mappings`, and `<base>` branch, then load `<workflow-path>` and execute it.
2. **Confirm Reflection Harvest:** Verify that the milestone's reflection file exists in the coordinator's `memory-bank/active/reflection/`.
3. **Advance Milestone:** Mark the milestone `- [x]` in the coordinator's `memory-bank/active/milestones.md`, update `activeContext.md` and `progress.md`, commit `chore: complete milestone <milestone-id> on <task-id>`, and return to **Step 4**.

## Step 7: Capstone Archive

1. **Remove Worker Worktrees:** Ensure any pending `auto-merge` pull requests in the wave have finished landing before removing their worktrees. Then, for each completed worker worktree, verify `git -C <worktree-path> --no-pager status --porcelain` is empty and run `git --no-pager worktree remove <worktree-path>`. Never delete local or remote branches.
2. **Run Coordinator Capstone Archive:** Invoke `/niko-archive` in the coordinator checkout.
3. **Open Aggregate Wave PR (only when `Landing` is `wave-branch`):** Invoke the resolved `OpenPR` skill (`Run the /<OpenPR-skill> skill (non-draft)`) on the coordinator's orchestration branch against `<base>`. If `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch, stop at Step 7.3 and escalate `BLOCKED (wave-branch OpenPR)` to the Director.
4. **Report Wave Summary:** Print a summary table of all milestones, complexity levels, pull request URLs (or dispositions), and landing statuses, and recommend whether to open a pull request for the coordinator branch based on `git --no-pager diff --stat <base>..HEAD`.
