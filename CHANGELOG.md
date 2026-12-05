# Changelog

## 1.0.8

- No change to what the skills say. Their scripts are reformatted by Ruff and their Markdown by oxfmt, which the
  repository's git hooks now run.

## 1.0.7

- The strict CSP rule in `principles/untrusted-input.md` and `templates/nested/ui.md` now says "never turns strings
  into code": Anthropic's plugin directory read its old wording as a download-and-run command.

## 1.0.6

- `claude-directory/` leaves out second-opinion-review: Anthropic's plugin directory refuses a plugin that starts
  another agent with its approval prompts off. The README there says to install from GitHub to get it.

## 1.0.5

- ui-qa-pass points to Playwright's own installation guide instead of showing install commands, no longer shows
  how to read a secret from a file, and names the test user's sign-in by placeholder.
- `claude-directory/` has the listing's icon, and the Claude manifest links DocSpring's privacy
  policy.

## 1.0.4

- `claude-directory/`: the copy of the plugin that Anthropic's plugin directory reviews, built by
  `scripts/build_directory_plugin`. It carries each skill script as a Markdown page the agent writes out before its
  first use, since the directory accepts no scripts or AGENTS.md files from unverified organizations.

## 1.0.3

- ui-qa-pass: the example step is now `references/example-step.md`, and it no longer reads the test user's password
  file itself; the reference says how to sign in as a test user in a step of your own.

## 1.0.2

- The skills read "What the agent may do without asking" from the base branch's AGENTS.md, not the checkout, so a
  branch or someone else's pull request can't change what it's allowed to do; pr-review reports such a change as a
  finding.
- ui-qa-pass pins Playwright to an exact version and asks before installing it.

## 1.0.1

- story-kickoff: its description lost everything after "work on #42", which YAML read as a comment; the example is now "work on issue 42".
- The Claude plugin manifest sets a display name and a support link.

## 1.0.0

- First release: principles (with optional sections for particular product models, and an optional Rails and Postgres
  appendix), a root AGENTS.md template, ten nested templates, a settings block for the skills (`CONFIGURE.md`), guides
  for writing AGENTS.md files and skills, and six skills (story-kickoff, pr-review, second-opinion-review, fix-ci,
  ui-qa-pass, session-wrap-up) with worked adapters for GitHub, GitHub Actions and the Codex CLI.
