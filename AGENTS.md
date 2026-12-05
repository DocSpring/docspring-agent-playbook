# DocSpring Agent Playbook

Engineering principles, AGENTS.md templates and workflow skills that other teams copy and adapt. Everything here is
public and meant to work for any stack, tracker and CI provider.

## Writing rules

- Plain, direct English, US spelling. Address the agent as "you" and the person as "the user". Imperative, present
  tense, standing instructions rather than history.
- Each rule states the rule first and the reason in the same bullet. Explain the failure mode (what goes wrong and
  why); don't describe incidents from any company's history, and no company names, ticket numbers, dates, hostnames
  or figures from a business.
- Rules are opinionated. Where a rule is a policy choice that won't fit every team, add one line starting "**When this
  doesn't fit:**" with the condition and what to do instead. Rules for one kind of product go under a heading that
  starts with "If" ("If you generate client libraries").
- No em dashes or en dashes. Avoid the usual AI tells: "not X but Y" reveals, forced lists of three, one-line closers
  that restate the paragraph, marketing adjectives.
- Name a tool, tracker or CI provider only as a labeled example ("for example, GitHub Actions"). Skills read those
  details from the adopting repository's `## Agent workflow settings` section (`CONFIGURE.md`).
- Rules too specific to one product don't belong here. Neither does anything that describes how to get past a
  particular system's defences.

## Skills

- Each skill is `skills/<name>/SKILL.md` with `name` (matching the folder), `description` (under 1,024 characters:
  what it does, "Use when ..." in the user's words, "Not for ..." when there's a likely mix-up) and
  `metadata.version`.
- Keep SKILL.md short with the most important rules first. Put long checklists in `references/` and say exactly when
  to read each one.
- Subagent definitions live in the skill's `agents/` folder.
- Bump the skill's `metadata.version` and the plugin `version` in `.claude-plugin/` and `.codex-plugin/` in the PR that
  changes a skill, and add a line to `CHANGELOG.md`.

## Files

- Keep one copy of the rules, in this file. If a tool needs a `CLAUDE.md`, make it a symlink to AGENTS.md or a
  one-line `@AGENTS.md` import, never a second copy
  ([guides/writing-agents-md.md](guides/writing-agents-md.md#keep-one-copy-of-the-rules)).
- `templates/` and `principles/` must stay consistent: a rule changed in one changes in the other in the same PR. The
  reason for a rule lives once, in `principles/`; templates state the rule and link there.

## Anthropic's plugin directory

- The directory reviews `claude-directory/`, not the repository root: from an organization it hasn't verified it
  accepts only Markdown, text, JSON, YAML and images, and no AGENTS.md or CLAUDE.md files. Everything else keeps
  working from the root.
- Never edit `claude-directory/` by hand. Run `scripts/build_directory_plugin` in every PR that changes a skill, the
  manifests, `CONFIGURE.md`, `principles/`, `templates/` or `guides/`, and commit the result;
  `scripts/build_directory_plugin --check` says whether it's up to date.

## Checks

- `mise install` installs the pinned tools (`mise.toml`), and `lefthook install` the git hooks. The pre-commit hook
  runs the same checks as CI, and the formatters fix and stage what they change: Ruff formats the Python scripts and
  oxfmt the Markdown, JSON, YAML and JavaScript. CI never checks formatting, only what a formatter can't fix.
- CI (`.github/workflows/ci.yml`) runs `scripts/build_directory_plugin --check`, `scripts/check_skills` (each skill's
  frontmatter and scripts, and one name and version in every manifest and the changelog), Ruff, oxlint, typos,
  Betterleaks over the whole history, actionlint and zizmor on the workflows, and lychee on every link.
- Dependabot updates the workflows' actions, each a week after its release. The scripts use only Python's standard
  library and Node's built-ins, so there are no dependencies to audit, license-check or update.
- Left out on purpose, because this repository is Markdown and a few short helper scripts: type checking, coverage,
  copy-paste and dead-code detection, file length limits and rationed lint suppressions. Add them if a script grows
  into a program.
