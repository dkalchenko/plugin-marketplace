---
name: dkalchenko-github-pull-request-creation
description: Push the requested changes and open a GitHub pull request when the user asks to create a PR.
---

# Create a GitHub pull request

Use the GitHub CLI (`gh`) for all GitHub PR operations. Find existing PRs with `gh pr list`, and create or update them with `gh pr create` or `gh pr edit`. Pass the Markdown description with `--body-file`. Use Git for commits and pushes.

Identify the repository, base branch, and PR head branch. Review the outgoing commits and local changes, commit any requested edits still pending, and push the head branch. Keep unrelated local work out of the PR. If an open PR already targets the same base from the same head, reuse it.

Read the full PR diff from the merge base through the pushed head, including added, deleted, and renamed files. Use it to write the title and description.

- **Title.** Use `Feature: Small Changes Summary`, `Bugfix: Small Changes Summary`, or `Major: Small Changes Summary`. Replace the summary with a short description of the actual change. Choose `Feature` for an addition, `Bugfix` for a correction, or `Major` for a major change.
- **Description.** Include the headings `High`, `Medium`, and `Low` in that order. Under each heading, give one bullet per file with its repository-relative path and what changed. Place each file once, at its highest applicable review priority. Write `No changes` under an empty heading.

| Review priority | File changes |
| --- | --- |
| High | Adds, changes, or removes business logic. Describe the behavior a reviewer should check. |
| Medium | Adds, changes, or removes a flat, data-only class, such as a DTO gaining a field. |
| Low | Changes outside business logic or data structure, including naming-only edits and behavior-preserving refactors. |

Create the PR with the prepared title and description, or update the matching open PR while preserving relevant existing context. If creation returns an uncertain result, look up the base and head before retrying. Return the PR link.
