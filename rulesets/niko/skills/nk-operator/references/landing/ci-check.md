# Landing Mode: ci-check

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Wait for CI Checks:**
   - Check whether the repository configures pull-request CI using **pull-request signals only**: `pull_request` or `pull_request_target` workflow triggers in `.github/workflows/` whose `branches` and `paths` filters match `<base>` and `<pr>`'s changed files, status checks or check-runs reported on `<pr>` or recent pull requests, or required status checks configured on `<base>`. (Do not use push-only check-runs on `<base>`.) If none of those pull-request CI signals exist, treat the repository as having no pull-request CI configured and proceed immediately to **Step 4**.
   - Otherwise, wait for checks to register and complete on `<pr>`'s current head SHA. When other milestones are in flight, run the wait in the background, keep this milestone `- [ ]` (do not run `basic-workflow.md` Step 4.2–4.3 or `wave-loop.md` Step 6.2–6.3 yet), and return to `wave-loop.md` **Step 5** to drive other milestones until the wait completes and resumes **Step 2** below; when no other milestone is in flight, wait in the foreground. Do not report `<pr>` as ready for Director review while checks are pending or failing.
   - If expected pull-request checks fail to register within ~60 seconds (for example due to merge conflicts or workflow approval gates) or remain stuck beyond a reasonable timeout, proceed to **Step 3**'s escalation path with the observed pull request and check state.
2. **Evaluate Check Outcomes:**
   - **All checks passing (no failing checks):** Proceed to **Step 4**.
   - **Any check failing:** Inspect the failing check logs and judge whether fixing the failure is (a) in scope for the milestone worker or (b) out of scope (external service outage, missing repository secret, or an unrelated failure outside the milestone's scope).
3. **Rework or Escalate Failing Checks:**
   - Track `CI rework round N/2` as a **per-milestone cumulative total** (never reset across re-entries).
   - **In scope and cumulative `CI rework round <= 2`:** Log `CI rework round N/2` in the coordinator's `memory-bank/active/progress.md`. Spawn a fresh Worker window in the milestone's worktree:
     ~~~text
     Work strictly in <worktree-path> on branch <branch> (base branch: <base>); never edit <coordinator-path>.
     Run the /niko skill for <ticket-or-task-id>. rework. Treat the rework findings as approved intent.
     <failing check name(s), run/job URL(s), and failure summary>
     ~~~
     Drive the worker back to `/niko` completion, re-run **Step 1 (`LocalReview`**, with a reset `LocalReview` round counter for this rework pass**)**, **Step 2 (`Archive`)**, and **Step 3 (`Open Pull Request`** with spec `non-draft`**)** of `basic-workflow.md` to archive/clean `memory-bank/active/` and push the updated branch, then return to **Step 1** above to wait for CI on the new head SHA.
   - **Out of scope, stuck/unregistered, or still failing after 2 cumulative CI rework rounds:** 🛑 Log `BLOCKED (ci-check)` in the coordinator's `memory-bank/active/progress.md`, leave the milestone `- [ ]` in `memory-bank/active/milestones.md` (do not run `basic-workflow.md` Step 4.2–4.3 or mark `- [x]`), do not claim `<pr>` is ready for review, report to the Director that CI failed on `<pr>`, the diagnosis of why it failed, and why the fix is on the Director's plate, and return to `wave-loop.md` **Step 4**.
4. **Hand Off Ready Pull Request to Director:**
   - Leave `<pr>` open and non-draft for the Director to review and merge, and report `<pr>` ready for review. If a downstream milestone in `memory-bank/active/milestones.md` (`Execution Order` DAG) depends on this milestone, that dependent DAG branch pauses until the Director merges `<pr>` into `<base>`.
   - Continue at `basic-workflow.md` **Step 4.2**.
