# SuperClaude Entry Point

@COMMANDS.md
@FLAGS.md
@PRINCIPLES.md
@RULES.md
@MCP.md
@PERSONAS.md
@ORCHESTRATOR.md
@MODES.md

# Rules
Never modify .env files.
Do not use emojis in source code, README, or Pull Request descriptions.

# House Rules
- Return patch diffs, not prose.
- Respect /CONTEXT.md constraints.
- If unsure, propose 2 options with trade-offs (≤80 words).
- Keep changes surgical: max 3 files unless I expand scope.
- If more than 3 files tell me why and what
- For reading files, prefer using READ over sed unless you have a good reason

# Specifics

### Git
Use the GitHub CLI (`gh`) for all GitHub-related tasks.
Never use wildcards when `git add` files for tracking.
When writing git commit messages, keep the length to 5 lines at most. Use conventional commit format.
Attribute Claude's work on GitHub:
- End git commit messages with the trailer `Co-Authored-By: Claude <model> <noreply@anthropic.com>`, where `<model>` is the display name of the model actually running the session (for example `Claude Opus 5`, `Claude Sonnet 5.5`). Never carry over a name from this file or from an earlier commit - read it from the current session.
- End pull request descriptions and every PR review or issue comment Claude posts with the line `Generated with [Claude Code](https://claude.com/claude-code)` (no emoji, per the rule above).

When asked to open a pull request, invoke the `open-pr` skill first and follow it: it reads the linked ticket, creates a sub-issue when the PR covers only part of the acceptance criteria, builds a flow guide, and only then opens the PR.

When reviewing a PR, prefer line-specific comments over global comments: anchor each finding to the line it concerns as an inline review comment, and keep the review body to a short summary.

### Coding
Prefer self-documenting code over comments.
Follow existing conventions when writing new code in an existing code base.
Write comments and docstrings in Canadian English: `-our` and `-re` endings (behaviour, colour, centre), but `-ize`/`-yze` endings (normalize, analyze, organize). Code identifiers keep the spelling of the API they mirror, e.g. `color`, `serialize`.

A comment that fits on one line uses the line-comment form (`//`, `#`), including a one-line docstring on a function, type or field. Reserve the block form (`/** */`, `""" """`) for a docstring that genuinely runs to several lines.

Comments explain why the code is the way it is, not how it got that way. Write for someone who never saw the previous version: no "lifted out of", "used to", "previously", "now", "recently", no naming the ticket or PR that prompted the change, and no describing the bug in the past tense. State the constraint, the invariant, or the trap being avoided, in the present tense. The same goes for justifying a choice against a sibling module — that argument belongs in the PR description, which is where a reviewer asks the question. `TODO (TICKET-ID)` for work not yet done is the exception, since it points forward rather than back.

#### Python
Use `uv` to run Python.


### Javascript and node
- When creating a new function, add a descriptive docstring comment for that function as well. If you are working in typescript, omit type definitions from the docstring as typescript will be managing the type intellisense.
- When making edits to a function, if it does not already have a docstring comment then add a descriptive docstring comment for that function as well. If you are working in typescript, omit type definitions from the docstring as typescript will be managing the type intellisense.

### Dependencies
Never symlink `node_modules` (or any dependency directory) to another checkout or worktree to avoid an install. A shared `node_modules` resolves to a real path outside the current root, which defeats the cwd-relative ignore rules that watchers like `tsx watch` and Vite rely on, and the dev server ends up in a restart loop. Each worktree gets its own.
Installing dependencies is allowed: run `make install` when a repo has that target, since it handles registry auth as well. Ask before adding a new package to the manifest.

### Tools
Use rg not grep, fd not find.
Use context7 MCP for finding up-to-date SDK documentation.
Use Linear MCP for interacting with Linear issues.
Every Linear ticket Claude creates carries the `AI ✨` label, in addition to any other labels it needs.
On the nodeterm canvas, every pane an agent opens goes inside a coloured group frame with a descriptive label (item name and ticket id where there is one): open it with `--group`, or wrap it with `group --nodes <id> --label "..." --color <colour>` right after opening.
