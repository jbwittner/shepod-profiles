# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Configuration for agents run by Shepod: no application code, no tests. Everything is YAML and Markdown, apart from the Dockerfiles in `images/`, and the content is written in English.

## How the pieces fit together

- `shepod.yaml` is the entry point. Under `agents:`, each key is the agent's name in Shepod, and it points to one `profile` directory and a list of `skills` directories (paths relative to the repository root).
- `profiles/<name>/` defines who an agent is:
  - `profile.yaml`: `description`, `effort`. The provider and the model are not here: they are the `SHEPOD_PROVIDER` and `SHEPOD_MODEL` variables of each agent.
  - `SOUL.md`: the agent's persona and working rules (who you are, how you work, what you don't do), addressed to the agent in the second person ("You…").
- `skills/<name>/SKILL.md`: a reusable skill with YAML frontmatter (`name`, `description`) followed by instructions. The `description` says when the skill should be used, so it decides when the skill triggers.
- `images/agent-<role>/Dockerfile`: the image of an agent that needs more tools than Shepod's own. Shepod does not read it: `.github/workflows/images.yml` publishes it, and `homelab_gitops` deploys it.

A profile and a skill only take effect once an agent in `shepod.yaml` references them. To add an agent, create or reuse a profile and skills, then add an entry under `agents:`.

## Writing conventions

- Write profiles and skills in English, with short, plain sentences, addressing the agent as "you".
- Name profile directories `agent-<role>`, for example `profiles/agent-tyr`.
- Keep `SOUL.md` structured with the same three sections as `profiles/agent-tyr/SOUL.md`: `# Who you are`, `# How you work`, `# What you don't do`.
