# Landing Mode: serial-merge

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Verify Prerequisites:** Confirm the Director selected `serial-merge` in the Playbill and `gh` has merge permissions on `<base>`.
2. **Verify Mergeability and Checks:** Run `gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`. Wait until `mergeable` is `"MERGEABLE"` and all checks in `statusCheckRollup` pass. If a check fails, spawn a fresh Worker window in the worktree to run `Run the /niko skill` with `rework` disposition and the failure output.
3. **Merge Single Pull Request:** Merge one pull request at a time:
   ```bash
   gh pr merge <pr> --squash
   ```
4. **Verify Merge and Rebase Next Sibling:** Confirm `gh pr view <pr> --json state --jq .state` is `"MERGED"`. Before landing the next ready pull request, spawn a fresh Worker window in that sibling's worktree to run `git --no-pager fetch origin <base> && git --no-pager rebase origin/<base>`, resolve any conflicts under Test-Driven Development, verify the test suite passes, run `git --no-pager push --force-with-lease`, and wait for green checks.
