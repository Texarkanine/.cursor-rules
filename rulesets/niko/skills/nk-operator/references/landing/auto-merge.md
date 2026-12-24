# Landing Mode: auto-merge

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Verify Prerequisites:** Confirm GitHub Auto-Merge is enabled on the repository and at least one required status check is configured on `<base>`. If either is missing, stop and ask the Director whether to use `none` or `serial-merge`.
2. **Enable Auto-Merge:** Run `gh pr merge <pr> --auto --squash`.
3. **Reconcile Sibling Merges:** Ensure all auto-merge pull requests in the wave finish landing before Step 7 removes their worktrees. If a sibling merge leaves an open pull request behind or conflicting with `<base>`, spawn a fresh Worker window in its worktree to update the branch onto `origin/<base>` under Test-Driven Development, pass the full test suite, and push (or escalate to the Director if blocked by failing checks).
