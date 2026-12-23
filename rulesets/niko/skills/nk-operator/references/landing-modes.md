# Landing Slot Modes

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

The `Landing` slot governs how a completed, archived worker pull request is landed onto `<base>` at the end of a Definition of Done workflow. Across all modes, git branches are permanent: never pass `--delete-branch` without `=false`, and never delete local or remote branches.

## Mode Catalog

| Mode | Default | Summary |
|---|---|---|
| `none` | Yes | Leave the verified, archived pull request open for the Director to review and merge. |
| `auto-merge` | No | Enable GitHub auto-merge (`gh pr merge <pr> --auto --squash --delete-branch=false`) and rebase the worker branch if a sibling merge makes it `DIRTY` or `BEHIND`. |
| `serial-merge` | No | Serially squash-merge one ready pull request at a time into `<base>`, rebasing the next ready worktree onto `origin/<base>` before landing it. |
| `wave-branch` | No | Merge each completed, archived worker branch into the coordinator's orchestration branch and open a single aggregate pull request after the coordinator's capstone archive. |
| `/<skill-name>` | No | Spawn a worker window in the milestone's worktree to invoke the named custom landing skill. |

## Mode Procedures

### Mode: none

Leave the verified, archived pull request open for the Director to review and merge.

- Record the open pull request URL in the coordinator's `memory-bank/active/progress.md`.
- If a downstream milestone in `memory-bank/active/milestones.md` (`Execution Order` DAG) depends on this milestone's code changes being present on `<base>`, pause that dependent DAG branch and inform the Director which pull request must be merged into `<base>` before the dependent milestone's worktree can be branched.

### Mode: auto-merge

Enable GitHub's native auto-merge queue on the pull request so GitHub merges it once required status checks pass.

1. **Prerequisites:** Verify that GitHub Auto-Merge is enabled on the repository and at least one required status check is configured on `<base>`. If either prerequisite is missing, halt and ask the Director whether to fall back to `none` or `serial-merge`.
2. **Enable Auto-Merge:** Run `gh pr merge <pr> --auto --squash --delete-branch=false` (or invoke the custom auto-merge skill bound to `Landing`).
3. **Sibling Rebase Reconciliation:** While other milestones in the wave are still completing or landing, monitor `gh pr view <pr> --json state,mergeStateStatus`. If a sibling pull request merges into `<base>` first and causes this pull request's `mergeStateStatus` to become `DIRTY` (`CONFLICTING`) or `BEHIND`:
   1. Spawn a fresh worker window in this milestone's worktree to run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`.
   2. Have the worker resolve any shared-file conflicts (`memory-bank/techContext.md`, `memory-bank/systemPatterns.md`, lockfiles, or shared registries) under Test-Driven Development, run the full test suite to confirm all checks pass, and push with `git --no-pager push --force-with-lease`.

### Mode: serial-merge

Serially squash-merge ready pull requests into `<base>` one at a time, rebasing remaining active worktrees after each merge so shared files never collide in bulk.

1. **Prerequisites:** Confirm that the Director explicitly selected `serial-merge` in the Playbill and that `gh` has merge permissions on `<base>`.
2. **Verify Mergeability and Checks:** Inspect the candidate pull request with `gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`. Wait until `mergeable` is `"MERGEABLE"` and all status checks in `statusCheckRollup` have succeeded. If checks fail, route the failure logs back into the worker worktree via `/niko` rework (`rework` disposition).
3. **Squash-Merge Single Pull Request:** Merge one pull request at a time — never merge multiple pull requests in parallel:
   ```bash
   gh pr merge <pr> --squash --delete-branch=false
   ```
4. **Confirm Merge and Rebase Next Sibling:** Verify `gh pr view <pr> --json state --jq .state` returns `"MERGED"`. Before landing the next ready sibling pull request, spawn a worker window in that sibling's worktree to run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`, resolve any conflicts under Test-Driven Development, verify the full test suite passes, push with `git --no-pager push --force-with-lease`, and wait for green status checks.

### Mode: wave-branch

Combine all completed, archived worker branches into the coordinator's orchestration branch and open one aggregate pull request against `<base>` after the wave's capstone archive.

1. **Prerequisites:** Before merging a worker branch into the coordinator's orchestration branch, verify that:
   - The worker's reflection file(s) (`memory-bank/active/reflection/reflection-*.md`) have been copied into the coordinator's `memory-bank/active/reflection/`.
   - The worker branch has completed `/niko-archive` (or standalone Level 1 `memory-bank/active/` cleanup) so no `memory-bank/active/` files exist on the worker branch.
2. **Merge Worker Branch into Coordinator Branch:** From the coordinator checkout on the orchestration branch, merge the completed worker branch (`git --no-pager merge --no-ff --no-gpg-sign <worker-branch>`), resolving any shared-file conflicts and verifying the test suite passes.
3. **Open Aggregate Pull Request After Capstone Archive:** Once every milestone in `memory-bank/active/milestones.md` is marked `- [x]` and the coordinator's capstone `/niko-archive` (Step 6 of `/nk-operator`) has archived the wave and deleted the coordinator's `memory-bank/active/`, invoke the `OpenPR` slot skill on the coordinator's orchestration branch against `<base>` with spec `non-draft`.

### Custom Skill Override

If the Playbill sets `Landing` to a skill name (`/<skill-name>`):

1. Verify that `<skill-name>` is installed in the harness environment. 🛑 If the skill is not installed, halt immediately and ask the Director how to proceed — never silently skip `Landing`.
2. Spawn a fresh worker window in the milestone's worktree whose prompt opens with `Run /<skill-name>` along with the worktree boundary and pull request URL.
