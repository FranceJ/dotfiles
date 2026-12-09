---
name: open-pr
description: The required routine for opening a pull request. Use whenever the user asks to open, create, raise or put up a PR or pull request, however they phrase it ("open a PR", "PR this", "put this up for review", "this is going into PR, open it"), and before any `gh pr create`. It reads the linked ticket, creates a Linear sub-issue when the PR delivers only part of the ticket's acceptance criteria, builds a flow map artifact for the work, and then opens the PR with both linked in the body. Not for reviewing, updating or merging an existing PR.
---

# Open a pull request

A request to open a PR authorizes every step here: the commit and push of that
change, the Linear sub-issue, the artifact and the PR. Do the steps in order.
Do not open the PR first and fill the body in afterwards.

## 1. Read the ticket and compare its acceptance criteria

Find the ticket ID from the branch name, the commits or the conversation. Read
it with the Linear tools: `get_issue`, then `list_comments`, because criteria
and QA notes are often added in comments.

List the acceptance criteria (AC). For each one, decide from the diff whether
this PR delivers it. Judge from the code, not from the PR's intent.

- The PR delivers every AC: no sub-issue. The body opens with
  `### Resolves: [TICKET-ID](url)`.
- The PR delivers some of the AC, or none (groundwork): first look at the
  ticket's existing sub-issues and reuse one that already matches this PR's
  scope. Otherwise create one with `save_issue`:
  - parent: the ticket. Same team, project and cycle. Assignee `me`. Status In
    Progress.
  - title: the scope of this PR in plain words, not the branch name.
  - description: one or two sentences of scope, then only the AC this PR
    delivers, quoted from the parent. Groundwork with no AC lists the technical
    checks that show it works instead. Do not list AC that the PR leaves out.
  - The body opens with
    `### Resolves: [SUB-ID](url), part of [TICKET-ID](url)`.
- No ticket can be found: skip this step and say so in the final report.

## 2. Build the flow guide

Invoke the `flow-map` skill for the branch and publish its artifact.

The artifact is published private. The user shares it with all of CrowdRiff
by hand from its Share menu, so do not try to change who can see it and do not
claim that it is shared. Remind the user in the final report.

Add the link to the PR body on its own line: `Flow guide: <url>`.

## 3. Open the PR

- Commit and push only this change. Follow the user's git rules (no wildcards
  with `git add`, conventional commits, the attribution trailer).
- Use the repository's pull request template when it has one.
- Body order: the Resolves line, the flow guide line, then the template
  sections. No emojis. State which checks ran and which manual steps did not.
- End the body with `Generated with [Claude Code](https://claude.com/claude-code)`.
- Create it with `gh pr create`. Never merge it.

## Report

One short reply: the PR link, the sub-issue (created, reused, or not needed
and why), the flow guide link and whether it is shared, and anything skipped.
