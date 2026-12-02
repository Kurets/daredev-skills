# daredev-skills

Offloading bits of my brain into agent skills.

My coding and code review preferences, written down so I don't have to keep repeating myself. These are opinionated
conventions, not universal best practices. Take what fits, adapt the rest.

## Skills

| Skill                                                      | What it covers                                                                             |
|------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| [code-as-daredev](skills/code-as-daredev/SKILL.md)         | Language-agnostic defaults, naming, constants, guards, blank lines, comments, lean tests, apply/extend. |
| [kotlin-as-daredev](skills/kotlin-as-daredev/SKILL.md)     | Kotlin style, domain modeling, error handling, testing, and project setup.                 |
| [frontend-as-daredev](skills/frontend-as-daredev/SKILL.md) | React components and hooks, TypeScript, CSS Modules, and server state with TanStack Query. |
| [commit-as-daredev](skills/commit-as-daredev/SKILL.md) | Concise commit messages, prefixed with a task ID only when available. |
| [adr-as-daredev](skills/adr-as-daredev/SKILL.md) | Decide when a scoped goal or spec warrants an architecture decision record or an update to existing docs. |
| [review-as-daredev](skills/review-as-daredev/SKILL.md) | Interactive review of PRs, MRs, branches, and local changes, with optional unpublished draft comments. |

`kotlin-as-daredev` and `frontend-as-daredev` build on `code-as-daredev`. The stack skills keep specialized guidance in
references that agents read only when relevant.

## Install

Use the [Skills CLI](https://github.com/vercel-labs/skills) to choose skills and target agents:

```bash
npx skills add kurets/daredev-skills
```

Or select one skill:

```bash
npx skills add kurets/daredev-skills --skill code-as-daredev
npx skills add kurets/daredev-skills --skill kotlin-as-daredev
npx skills add kurets/daredev-skills --skill frontend-as-daredev
npx skills add kurets/daredev-skills --skill commit-as-daredev
npx skills add kurets/daredev-skills --skill adr-as-daredev
npx skills add kurets/daredev-skills --skill review-as-daredev
```

Installation is project-local by default. Add `-g` to make a skill available across projects, or `-a claude-code` /
`-a codex` to select an agent explicitly.

To browse without installing:

```bash
npx skills add kurets/daredev-skills --list
```

## Use

Ask your agent to use the installed skill when writing, refactoring, or reviewing the relevant code, or when preparing a commit message. Automatic discovery
depends on the agent; installation alone does not guarantee it will apply a skill on every task.

Run `adr-as-daredev` only by explicit request, for example: “Check `goals/search-routing/` for decisions worth
recording in an ADR.” In Pi, you can also use `/skill:adr-as-daredev goals/search-routing/`. The review is read-only
unless you ask it to draft or update a file.

For interactive review, name the skill and the target: “Use `review-as-daredev` to review my unstaged changes.”
You can also specify a branch, GitHub pull request, or GitLab merge request. Remote reviews require an authenticated
`gh` or `glab` CLI, respectively. The skill walks through one finding at a time and returns the comments you keep.
It adds approved comments as drafts only when you explicitly ask, and never publishes them.

For consistent use, add a short instruction to your project's agent instructions (`AGENTS.md`, `CLAUDE.md`, or the
equivalent supported by your agent):

```text
Before writing a commit message or creating a commit, load and follow commit-as-daredev.
Before writing or changing code in any language, load and follow code-as-daredev.
Before writing or changing Kotlin code, load and follow kotlin-as-daredev (after code-as-daredev).
Before writing or changing React, frontend TypeScript, or CSS code, load and follow frontend-as-daredev (after code-as-daredev).
If a skill is unavailable, say so rather than assuming its rules.
```

Keep project-specific architecture, commands, and exceptions in the project's instructions rather than in these reusable
skills.

## Updates

```bash
npx skills check
npx skills update
```

## Uninstall

Choose globally installed skills to remove interactively:

```bash
npx skills remove -g
```

Or remove a specific global skill:

```bash
npx skills remove kotlin-as-daredev -g
```

Omit `-g` to remove project-local installations; run the command from that project.
Remove any instructions that require a skill if you no longer intend to use it.

## Feedback

Questions, suggestions, and disagreements are welcome in [issues](https://github.com/kurets/daredev-skills/issues).
Please include an example when proposing a change. The goal is to capture my preferences accurately, not collect every
possible best practice.

## License

[MIT](LICENSE)
