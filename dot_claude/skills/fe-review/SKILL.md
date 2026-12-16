---
name: fe-review
description: Run a local front-end review of a pull request, branch or working tree with a team of parallel specialist reviewers, and publish one merged review as an artifact. A fresh organizer session reads the diff, chooses which of ten specialists the change needs, and opens them in their own panes (performance, accessibility, visual design, software architecture, React best practices, domain, senior generalist, an observability checker, a customer gate checker for feature flags, and a QA planner that runs 3 or 4 parallel QA agents on one local server and one dedicated Chrome window to walk the feature in both themes and on mobile), merges their findings, and keeps each finding's severity (important, question, nit, pre-existing). Use whenever the user asks for a "front-end review", "frontend review", "front end PR review", "FE PR", "FE review", "FE PR review", "specialist review", "UI review of this PR", "review this front-end change with the specialists", or asks to hand that review's findings to the implementer. Not for a plain "review this PR" or "code review", which belong to /code-review. Not for opening a pull request, which belongs to open-pr.
---

# Front-end review

This skill runs a review of a front-end change with up to ten specialist reviewers that work in parallel. The organizer reads the diff first and opens only the reviewers that the change needs. The result is one private artifact that holds every finding with its severity and its specialist.

You are the launcher. You do not review the code, and you do not organize the reviewers. A fresh organizer session does that, so that the review does not inherit your opinion of the change.

## 1. Establish what is under review

Find these facts. Ask the user only if you cannot infer one.

- The worktree and the branch.
- The commit range. For a pull request, use `gh pr view <n> --json baseRefOid,headRefOid,url`. For a branch, use the merge base with main. Record both commit ids. The reviewers review this fixed range, because a branch can move during the review.
- The pull request URL, if one exists.
- The ticket, and the plan or design document that gives the intent.
- One sentence on what the change does for a user, and the feature flag, if one exists.
- What the feature plan says about the gate and about observability: the flag that each change sits behind, and the analytics events, logs or metrics that the plan names. If the plan puts analytics in a separate ticket, record that ticket.
- The changed files (`git diff --stat <base>..<head>`).
- The repository's rule files: `CLAUDE.md`, the architecture and glossary documents, and each nested `CLAUDE.md` near the changed files.
- How to run the application locally for the QA planner. Read the repository's instructions. If a mode with mock data exists, prefer it. The planner starts one server for all of its QA agents.
- Decisions that the reviewers must not report as findings. Take them from the user's standing rules and from the pull request body.

If the working tree has uncommitted changes, tell the user that the reviewers see only the commit range. Ask if the user wants to commit first.

## 2. Write the organizer brief

Copy `<skill>/assets/organizer-brief.md` to your scratchpad and replace each `{{PLACEHOLDER}}`. Do not add your opinion of the code. Do not list problems that you already know. A reviewer that receives a hypothesis confirms it.

Keep the hard rules in the template. The rule against the type check, the linter and the tests matters most: ten panes that run them at one time use all of the machine's memory.

## 3. Open the organizer

If this session runs on the nodeterm canvas, load the `manage-nodeterm-canvas` skill and open one new Claude pane:

```sh
sh "<nodeterm shim>" open-claude --cwd <worktree> --prompt-file <brief path> --request-id fe-review-<random> --run-now
```

Put `--run-now` last. Use the worktree as the working directory, so that the organizer and its reviewers are in one project.

Then confirm that the pane started. Read its terminal with the `get-linked-context` shim (`terminal --node <id>`). A status of AGENT STATUS UNCONFIRMED is normal for a new pane.

If this session does not run on the canvas, do the organizer's work in this session. Choose the reviewers as the template's section "Choose the reviewers" says, then start them as parallel subagents with the Agent tool, one message with one call for each, and give each one its brief from the template. Then follow the template's sections "After the reviewers finish" and "The artifact".

## 4. Tell the user what runs

Report the pane id, the commit range, that the organizer chooses which of the ten specialists to open, and the limits (read only, no checks, no posts). Say that this session gets no notice when the review ends. The artifact link appears in the organizer pane.

If the user wants the result here, read the organizer's last message with the `get-linked-context` shim (`summary --node <id>`), or start a background wait on the organizer pane's state.

## 5. Hand the findings to the implementer, when the user asks

This step is a separate request. Do it only if the user asks to feed the review to the author's session.

1. Find the artifact link and the `findings.json` path in the organizer's final message.
2. Find the implementer pane with `list`. It is the pane that wrote the change.
3. Send it a task. It reads the artifact and `findings.json`, judges each point against the code, and fixes the points that it agrees with. Give it these rules:
   - If the branch moved after the reviewed commit, it brings the worktree up to date first and reads the current files.
   - It starts with the `important` findings, and it fixes a shared root one time.
   - It leaves a pre-existing problem alone, and it adds a `TODO (<ticket>)` for follow-up work.
   - It runs no type check, linter or tests, and it makes no commit, push or post.
   - It reports in four parts: fixed, not fixed and why, needs the user's decision (with options and a recommendation), and questions.
4. Deliver the task. `send` works only for a pane that this session opened in the same project. If `send` is refused, use `write --node <id> --text "..."`, which asks the user to confirm in a dialog. Tell the user that the dialog waits for them. Put the whole task in the message text, or in a file that the pane can read.
5. When the implementer pane is idle, read its report. Run the type check, the linter and the changed tests yourself, one at a time. Then give the user the checks, the fixes, and each decision that needs them.
6. Send the user's decisions to the implementer in a second message. If a decision needs a follow-up ticket, create the ticket first and give the implementer its id for the `TODO`.

Do not commit or push the fixes unless the user asks.

## Keep in mind

- Files are the channel between panes. The canvas can refuse a message between two panes as cross-project.
- A test run that fails with many timeouts during high machine load is not evidence. Run the failed files again with two workers before you report a failure.
- The review artifact starts private. If the user shares it, a republish must state the `shared_live` value.
- The reviewers find problems by reading. Only the QA planner's agents see the running application, so a finding from a reader about layout or touch is `plausible` until the browser walk confirms it.
- The review describes one commit range. After the author fixes the findings, the artifact is out of date. Say so, and offer a second run only if the fixes are large.
- The QA agents share one server and one Chrome window that the planner opens for them. They work in their own tabs and never resize the window: they set viewports through device emulation, so they do not fight over the window size or disturb the user's own windows.
