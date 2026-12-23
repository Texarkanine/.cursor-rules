# Landing Mode: auto-merge

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Verify Prerequisites:** Confirm GitHub Auto-Merge is enabled on the repository and at least one required status check is configured on `<base>`. If either is missing, stop and ask the Director whether to use `none` or `serial-merge`.
2. **Enable Auto-Merge:** Run `gh pr merge <pr> --auto --squash`.
3. **Reconcile Sibling Merges:** While other milestones in the wave are active, check `gh pr view <pr> --json state,mergeStateStatus`. If a sibling pull request merges into `<base>` first and sets `mergeStateStatus` to `DIRTY` (`CONFLICTING`) or `BEHIND`, spawn a fresh Worker window in this milestone's worktree to:
   1. Run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`.
   2. Resolve any conflicts under Test-Driven Development, run the full test suite, and run `git --no-pager push --force-with-lease`.
