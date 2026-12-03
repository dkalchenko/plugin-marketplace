---
name: dkalchenko-github-pull-request-comments-resolve
description: Address GitHub pull request feedback when the user asks to resolve comments on a specific PR or the latest PR in the repository.
---

# Resolve GitHub pull request comments

Use the GitHub CLI (`gh`) for all GitHub PR and review operations. Use `gh pr` for PR lookup and conversation comments. Use `gh api graphql` to read inline review threads, reply in a thread, and resolve it. Use Git for commits and pushes.

Use the PR the user specifies. Otherwise, select the most recently **created** PR in the current repository by creation time. Read all pages of conversation comments, review summaries, inline threads, and replies. Use existing replies and resolution state to identify outstanding feedback.

Prefix every GitHub comment or reply you post with `[Codex]` when running in Codex or `[Claude]` when running in Claude Code. Reply in the original thread when available. For conversation comments or review summaries without a reply thread, link the original comment in your PR reply.

- **Actionable feedback.** Work locally on the PR head branch. Related fixes may share a commit. Verify the changes, commit them, push to the PR head, and confirm the fix is present on GitHub. Then reply to each addressed comment with what changed and the commit SHA. Resolve a review thread only after replying and addressing every outstanding point in it.
- **Non-actionable feedback.** Answer the question, explain why a change is unnecessary, or ask for the missing detail. Leave the thread open.

If a fix is already on the PR, cite the existing change. If a push fails, keep affected threads open. On retry, check the remote head, existing replies, and thread state before repeating any action. Report the PR link, what was resolved, and what still needs input.
