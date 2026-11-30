# Skobal

[![CI](https://github.com/GitPersonAli/skobal/actions/workflows/ci.yml/badge.svg)](https://github.com/GitPersonAli/skobal/actions/workflows/ci.yml)

Skobal is a collection of AI agent skills for product design and task delegation. Each skill lives in its own folder under [`skills/`](skills/) with a `SKILL.md` and any supporting files.

## Skills

| Skill | What it does | Where to use it |
| --- | --- | --- |
| [`design-studio`](skills/design-studio) | Run independent design proposals, department reviews, and optional synthetic usability tests. | Claude Code, Codex, and other agents that can delegate work. |
| [`dispatch-or-direct`](skills/dispatch-or-direct) | Decide whether to delegate a task and check that the delegation setup works. | Claude Code. Install alongside `codex-control` to enable the dispatch workflow. |
| [`codex-control`](skills/codex-control) | Delegate execution to Codex and verify each result before continuing. | Claude Code with the Codex plugin and an authenticated Codex CLI. |

[Usage examples and prerequisites](docs/skills.md)

## Install with skills.sh

From your project directory, use the skills CLI to install Design Studio into Claude Code and Codex. [CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```bash
npx skills add GitPersonAli/skobal --skill design-studio -a claude-code -a codex
```

Choose a different agent with `-a <agent>` or use `-a '*'` to target every agent supported by the CLI. Add `-g` to install for your user across projects. For the delegation workflow in Claude Code, install the pair together.

```bash
npx skills add GitPersonAli/skobal --skill dispatch-or-direct --skill codex-control -a claude-code
```

Run `npx skills update` to refresh skills installed by the CLI.

## Install directly in Claude Code

Copy the entire skill folder so Claude Code can load its supporting files. This example installs Design Studio for your user. [Claude Code skill locations](https://code.claude.com/docs/en/skills#skill-locations)

```bash
git clone https://github.com/GitPersonAli/skobal.git
mkdir -p ~/.claude/skills
cp -R skobal/skills/design-studio ~/.claude/skills/
```

For a project-only install, copy the folder into `.claude/skills/` in that project. In Claude Code, type `/design-studio` to use it. Use the same process for the other skill folders.

To update a manual install, pull the latest changes into your Skobal checkout and replace the installed folder with a fresh copy.

## Project archive

[Skill-manager proposal and legacy `skillctl` reference](docs/archive/skill-manager.md)
