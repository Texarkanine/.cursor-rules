# Landing Mode: wave-branch

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Git branches are permanent: never pass `--delete-branch`, and never delete local or remote branches.

## Procedure

1. **Verify Prerequisites:** Confirm all milestones in the `wave-branch` wave are independent (no milestone depending on another milestone's changes on `<base>`), the worker's reflection file(s) are copied into the coordinator's `memory-bank/active/reflection/`, and no `memory-bank/active/` files remain on the worker branch.
2. **Merge Worker Branch into Coordinator Branch:** In the coordinator checkout on the orchestration branch, run `git --no-pager merge --no-ff <worker-branch>`, resolve any conflicts, and run the test suite.
3. **Open Aggregate Pull Request After Capstone Archive:** Once all milestones in `memory-bank/active/milestones.md` are `- [x]` and `/nk-operator` Step 7 has completed the coordinator's capstone `/niko-archive`, invoke the resolved `OpenPR` skill (`Run the /<OpenPR-skill> skill (non-draft)`) on the coordinator's orchestration branch against `<base>`. If `/<OpenPR-skill>` halts on a post-rebase check failure on the coordinator branch, stop at `wave-loop.md` Step 7.3 and escalate `BLOCKED (wave-branch OpenPR)` to the Director.
