# Landing Mode: serial-merge

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Verify Prerequisites:** Confirm the Director selected `serial-merge` in the Playbill and `gh` has merge permissions on `<base>`.
2. **Ensure Ready to Merge:** Before merging `<pr>`, ensure it is up-to-date with `<base>`, mergeable, and passing all checks. If `<pr>` is behind or conflicting with `<base>` (for example after an earlier sibling merged), spawn a fresh Worker window in the worktree to update the branch onto `origin/<base>` under Test-Driven Development, pass the full test suite, and push. If checks fail or merge is blocked after archive, escalate to the Director.
3. **Merge Single Pull Request:** Merge `<pr>` (`gh pr merge <pr> --squash`) and confirm it is merged before landing the next ready pull request.
