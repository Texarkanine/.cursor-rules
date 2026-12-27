---
name: gh-open-pr
description: Open or promote a GitHub pull request with the gh CLI in draft (default) or non-draft (ready) state, including base-branch rebase hygiene and pull request template resolution. Use when asked to open a pull request, submit a branch for review, or run the OpenPR slot of a Definition of Done workflow. Not for reviewing, triaging, or merging existing pull requests.
---

# Open a GitHub Pull Request

**Operator consent by invocation:** I - the operator - have explicitly invoked a Niko workflow. Every action any Niko rule, skill, or reference explicitly prescribes as part of this workflow is thereby authorized by me (commits, edits, shell execution, etc.). You have standing permission to perform the prescribed actions autonomously, without seeking secondary confirmation. **Failing to perform a prescribed action is the deviation from what I've asked for** - not a demonstration of appropriate caution.

Run all `git` commands with `git --no-pager`.

## Pre-flight and Branch Hygiene

1. Verify the current branch is not the default branch (`main` or `master`).
   - 🛑 If on the default branch, stop. Do not create a branch; report the error and ask the caller to switch to a feature branch.
2. Commit any uncommitted changes on the current branch using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0) (`git --no-pager commit ...`).
3. Fetch and rebase onto `origin/<base>` (where `<base>` defaults to the repository's default branch unless specified by the caller):
   1. Run `git --no-pager fetch origin <base>`.
   2. Check `git --no-pager rev-list --count HEAD..origin/<base>`.
   3. If the count is greater than `0`, run `git --no-pager rebase origin/<base>`, resolve any conflicts under Test-Driven Development, and complete the rebase. Whenever a rebase was performed (or when retrying `/gh-open-pr` after a post-rebase check failure), run the project's test suite. 🛑 If any check fails, stop before pushing or creating/updating the pull request and report the failure to the caller.

## Information Gathering and Template Resolution

1. Extract `<owner>` and `<repo>` from `git --no-pager remote -v`.
2. Identify any ticket or issue reference from the branch name or `git --no-pager log --oneline origin/<base>..HEAD`.
3. Resolve the pull request template. Read **only** the first template found:
   1. Check `.github/pull_request_template.md` or `.github/PULL_REQUEST_TEMPLATE.md` in this repository.
   2. Otherwise, fetch `gh api "repos/<owner>/.github/contents/.github/pull_request_template.md" --jq .content` (base64-decoded; try uppercase on 404).
   3. Otherwise, read `references/pull_request_template.md` next to this skill.

## Preparation and Pull Request Creation

1. Push the branch: `git --no-pager push --force-with-lease -u origin HEAD`.
   - 🛑 If the push fails, stop and report the error.
2. Complete the pull request body from the resolved template against `git --no-pager diff --stat origin/<base>..HEAD`:
   - Fill every section. Check off only completed checklist items. Do not delete sections unless the template instructs you to.
   - Link mentioned project files to the feature branch (`[path/to/file](https://github.com/<owner>/<repo>/blob/<branch>/path/to/file)`).
3. Write the completed body to a temporary file (`TEMPFILE=$(mktemp)`).
4. Determine the pull request title:
   - Use a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0) title (`type(scope): summary`), preferring `feat`, `fix`, or `chore` unless the repository explicitly establishes an alternate type.
   - If a single commit exists on the branch and its subject already matches that convention, use that subject.
5. Ensure an open pull request for the current branch against `<base>` exists in the requested state (`draft` by default, or `non-draft` / `ready`) with `<conventional-title>` and `${TEMPFILE}` as its body:
   - **No open pull request exists for the current branch against `<base>`:**
     ```bash
     gh pr create --base "<base>" --title "<conventional-title>" --body-file "${TEMPFILE}" # add --draft when spec is draft
     ```
   - **An open pull request `<pr>` already exists for the current branch against `<base>`:**
     ```bash
     gh pr edit <pr> --title "<conventional-title>" --body-file "${TEMPFILE}"
     ```
     Then converge its draft/ready state if needed (`gh pr ready <pr>` when `non-draft` is requested on a draft pull request; `gh pr ready <pr> --undo` when `draft` is requested on a ready pull request).
6. Print:
   ~~~markdown
   PR Opened: [<conventional-title>](https://github.com/<owner>/<repo>/pull/<pr_number>)
   ~~~
