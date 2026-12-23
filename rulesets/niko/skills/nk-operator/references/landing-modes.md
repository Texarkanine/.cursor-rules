# Landing Slot Modes

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent across all landing modes: never pass `--delete-branch` without `=false`, and never delete local or remote branches.

## Mode Procedures

### Mode: none

1. Leave the pull request open for the Director to review and merge.
2. Record the pull request URL in the coordinator's `memory-bank/active/progress.md`.
3. If a downstream milestone in `memory-bank/active/milestones.md` (`Execution Order` DAG) requires this milestone's changes on `<base>`, pause that dependent DAG branch and tell the Director which pull request must be merged before the dependent milestone can branch its worktree.

### Mode: auto-merge

1. **Verify Prerequisites:** Confirm GitHub Auto-Merge is enabled on the repository and at least one required status check is configured on `<base>`. If either is missing, stop and ask the Director whether to use `none` or `serial-merge`.
2. **Enable Auto-Merge:** Run `gh pr merge <pr> --auto --squash --delete-branch=false`.
3. **Reconcile Sibling Merges:** While other milestones in the wave are active, check `gh pr view <pr> --json state,mergeStateStatus`. If a sibling pull request merges into `<base>` first and sets `mergeStateStatus` to `DIRTY` (`CONFLICTING`) or `BEHIND`, spawn a fresh worker window in this milestone's worktree to:
   1. Run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`.
   2. Resolve any conflicts under Test-Driven Development, run the full test suite, and run `git --no-pager push --force-with-lease`.

### Mode: serial-merge

1. **Verify Prerequisites:** Confirm the Director selected `serial-merge` in the Playbill and `gh` has merge permissions on `<base>`.
2. **Verify Mergeability and Checks:** Run `gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`. Wait until `mergeable` is `"MERGEABLE"` and all checks in `statusCheckRollup` pass. If a check fails, spawn a worker window in the worktree to run `/niko` with `rework` disposition and the failure output.
3. **Merge Single Pull Request:** Merge one pull request at a time:
   ```bash
   gh pr merge <pr> --squash --delete-branch=false
   ```
4. **Verify Merge and Rebase Next Sibling:** Confirm `gh pr view <pr> --json state --jq .state` is `"MERGED"`. Before landing the next ready pull request, spawn a worker window in that sibling's worktree to run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`, resolve any conflicts under Test-Driven Development, verify the test suite passes, run `git --no-pager push --force-with-lease`, and wait for green checks.

### Mode: wave-branch

1. **Verify Prerequisites:** Confirm the worker's reflection file(s) are copied into the coordinator's `memory-bank/active/reflection/` and no `memory-bank/active/` files remain on the worker branch.
2. **Merge Worker Branch into Coordinator Branch:** In the coordinator checkout on the orchestration branch, run `git --no-pager merge --no-ff --no-gpg-sign <worker-branch>`, resolve any conflicts, and run the test suite.
3. **Open Aggregate Pull Request After Capstone Archive:** Once all milestones in `memory-bank/active/milestones.md` are `- [x]` and `/nk-operator` Step 6 has completed the coordinator's capstone `/niko-archive`, invoke the `OpenPR` skill (`spec: non-draft`) on the coordinator's orchestration branch against `<base>`.

### Mode: Custom Skill

1. Verify the configured `/<skill-name>` is installed in the harness environment. 🛑 If missing, stop and ask the Director.
2. Spawn a fresh worker window in the milestone's worktree (`Run /<skill-name>`) with the worktree boundary and pull request URL.
