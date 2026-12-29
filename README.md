# shepod-profiles

Profiles and skills for the agents run by [Shepod](https://github.com/jbwittner/shepod).

This repository holds configuration only: YAML and Markdown, no application code, no build and no tests.

## Agents

| Agent | Role | Skills |
| --- | --- | --- |
| `demo` | General-purpose agent, without a persona. | none |
| `agent-codex` | Developer: writes and tests code. Run by Codex, with a ChatGPT account. Its sub-agent `code-reviewer` reviews a change. | `bug-fixing`, `commit-messages` |
| `agent-dev` | Developer on GitHub: clones a repository, changes it and opens a pull request, as the bot of a GitHub App. | `bug-fixing`, `commit-messages` |
| `agent-product-owner` | Product owner: turns a vague idea into a clear need that someone else can build. | `user-stories` |
| `agent-sre` | SRE: analyzes a Kubernetes cluster in read-only mode to explain its state and find the cause of a problem. | none |
| `tyr` | Keeper of `homelab_gitops`: reads the clusters, and changes them only through pull requests, as the bot of a GitHub App. Its profile is `agent-gitops`. | `cluster-diagnosis`, `commit-messages`, `gitops-app`, `gitops-audit`, `renovate-review` |

Every agent uses `high` effort. The provider and the model are variables of each agent, not settings of this repository. For `agent-dev`, `agent-product-owner` and `agent-sre`: `SHEPOD_PROVIDER=claude-code` and `SHEPOD_MODEL=claude-sonnet-5-6`.

## Layout

```text
shepod.yaml                  # entry point: the list of agents
profiles/
  agent-<role>/
    profile.yaml             # description, effort, maxTurns
    SOUL.md                  # persona and working rules
    agents/<name>.md         # its sub-agents, optional
skills/
  <name>/
    SKILL.md                 # frontmatter (name, description) + instructions
```

### `shepod.yaml`

Each key under `agents:` is the agent's name in Shepod. It points to one profile directory and a list of skill directories, with paths relative to the repository root.

```yaml
version: 2

agents:
  agent-product-owner:
    profile: profiles/agent-product-owner
    skills:
      - skills/user-stories
```

### Profiles

A profile defines who an agent is.

- `profile.yaml` sets `description` and `effort`, and may limit the steps of one message with `maxTurns`.
- `SOUL.md` describes the persona and its rules, addressed to the agent as "you", in three sections: `# Who you are`, `# How you work`, `# What you don't do`.
- `agents/<name>.md` describes a sub-agent: a frontmatter (`name`, `description`), then its instructions. For an agent run by Codex, only `name`, `description`, `model` and `effort` are allowed.

### Skills

A skill is a reusable set of instructions in `skills/<name>/SKILL.md`. Its YAML frontmatter has a `name` and a `description`. The `description` says when the skill should be used, so it decides when the skill triggers.

## Add an agent

1. Create a profile in `profiles/agent-<role>/` with a `profile.yaml` and a `SOUL.md`, or reuse an existing one.
2. Create the skills it needs in `skills/<name>/SKILL.md`, or reuse existing ones.
3. Add an entry under `agents:` in `shepod.yaml` that references the profile and the skills.

A profile or a skill has no effect until an agent in `shepod.yaml` references it.

## Writing conventions

- Write in English, with short, plain sentences.
- Address the agent as "you".
- Name profile directories `agent-<role>`, for example `profiles/agent-sre`.
