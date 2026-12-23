---
name: gh-open-pr
description: Open or promote a GitHub pull request with the gh CLI in draft (default) or non-draft (ready) state, including base-branch rebase hygiene and pull request template resolution. Use when asked to open a pull request, submit a branch for review, or run the OpenPR slot of a Definition of Done workflow. Not for reviewing, triaging, or merging existing pull requests.
---

# Open a GitHub Pull Request

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Run all `git` commands with `git --no-pager` so the terminal does not hang on a pager.

## Pre-flight and Branch Hygiene

1. Verify the current branch is not the repository's default branch (`main` or `master`).
   - 🛑 If on the default branch, stop immediately. Do not create a branch; report the error and ask the caller to switch to a feature branch.
2. Commit any uncommitted changes on the current branch before rebasing:
   - Format the commit message using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0) (`feat`, `fix`, `chore`, etc.) and run `git --no-pager commit --no-gpg-sign ...`.
3. Fetch and rebase onto the latest base branch (`origin/<base>`, where `<base>` defaults to the repository's default branch unless specified by the caller):
   1. Run `git --no-pager fetch origin <base>`.
   2. Check whether the current branch is behind `origin/<base>` (`git --no-pager rev-list --count HEAD..origin/<base>`).
   3. If the count is greater than `0`, run `git --no-pager rebase origin/<base>`. If rebase conflicts arise, resolve them under Test-Driven Development (preserving both sides' intended changes), complete the rebase, and run the project's test suite to confirm all checks pass.

## Information Gathering and Template Resolution

1. Extract the GitHub `<owner>` and `<repo>` from `git --no-pager remote -v`.
2. Identify any ticket or issue reference from the branch name or commit messages (`git --no-pager log --oneline origin/<base>..HEAD`).
3. Resolve the pull request template. Read **only** the first template found so unused templates do not enter context:
   1. Check this repository for `.github/pull_request_template.md` or `.github/PULL_REQUEST_TEMPLATE.md`. If present, read and use it.
   2. Otherwise, query the repository owner's `.github` community-health default (`gh api "repos/<owner>/.github/contents/.github/pull_request_template.md" --jq .content`, base64-decoded; try uppercase on 404). If present, use it.
   3. Otherwise, read `references/pull_request_template.md` next to this skill and use that.

## Preparation and Pull Request Creation

1. Push the branch to `origin`:
   - Run `git --no-pager push --force-with-lease -u origin HEAD`.
   - 🛑 If the push fails, stop and report the error.
2. Complete the pull request body from the resolved template:
   - Fill every template section accurately against the branch diff (`git --no-pager diff --stat origin/<base>..HEAD`).
   - Check off only completed checklist items; do not delete template sections unless the template instructs you to.
   - Link mentioned project files to their path on the feature branch (`[path/to/file](https://github.com/<owner>/<repo>/blob/<branch>/path/to/file)`).
3. Write the completed body to a temporary file (`TEMPFILE=$(mktemp)`).
4. Determine the pull request title:
   - If a single commit exists on the branch and its subject follows Conventional Commits, use that subject.
   - Otherwise, compose a Conventional Commit title summarizing the branch's change (`type(scope): summary`).
5. Create or update the pull request according to the caller's spec (`draft` vs. `non-draft`):
   - **Draft spec (default when unspecified or when the caller passes `draft`):**
     ```bash
     gh pr create --draft --base "<base>" --title "<conventional-title>" --body-file "${TEMPFILE}"
     ```
   - **Non-draft spec (when the caller or invoking workflow passes `non-draft` or `ready`):**
     - If no pull request exists yet for the current branch, omit `--draft`:
       ```bash
       gh pr create --base "<base>" --title "<conventional-title>" --body-file "${TEMPFILE}"
       ```
     - If a draft pull request already exists for the current branch, update its title/body if needed and mark it ready for review:
       ```bash
       gh pr edit --title "<conventional-title>" --body-file "${TEMPFILE}" && gh pr ready
       ```
6. Report the result with this exact line:
   ~~~markdown
   PR Opened: [<conventional-title>](https://github.com/<owner>/<repo>/pull/<pr_number>)
   ~~~
