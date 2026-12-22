# superpowers

Agent skills for the inference.sh CLI (`belt`). Each skill is a set of machine instructions for an LLM agent: generate images and video, run LLMs, search the web, post to social, and control cloud sandboxes.

Skills follow ASD-STE100 style: one instruction per sentence, exact commands, explicit rules.

## Install

| Target | Command |
|---|---|
| All skills | `npx skills add spirit-sh/superpowers` |
| One skill | `npx skills add spirit-sh/superpowers@<skill>` |
| Claude Code plugin | `/plugin marketplace add spirit-sh/superpowers` then `/plugin install superpowers@spirit-sh-superpowers` |
| Manual | `cp -r tools/* ui/* sdk/* guides/* ~/.claude/skills/` |

## Requirements

1. Install the CLI: [cli-install.md](cli-install.md).
2. Log in: `belt login`.
3. List apps: `belt app list`.

## Layout

| Folder | Contents |
|---|---|
| `tools/` | One skill per capability or model family: image, video, audio, 3D, LLM, search, social, utilities |
| `sdk/` | JavaScript and Python SDKs, app building |
| `ui/` | Agent, chat, tool and widget UI components |
| `guides/` | Workflows: design, video, writing, social, product, prompting |

## Docs

- https://inference.sh/docs
- https://inference.sh/docs/extend/cli-setup

License: MIT
