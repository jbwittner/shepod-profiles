# shepod-profiles

Profiles and skills for the agents run by [Shepod](https://github.com/jbwittner/shepod).

This repository holds configuration: YAML and Markdown, and the Docker image of an agent that needs its own tools. There is no application code.

## Agents

| Agent | Role | Skills |
| --- | --- | --- |
| `tyr` | Keeper of `homelab_gitops`: reads the clusters, and changes them only through pull requests, as the bot of a GitHub App. | `cluster-diagnosis`, `commit-messages`, `gitops-app`, `gitops-audit`, `renovate-review`, `shepod-report` |
| `mimiron` | Developer of `shepod`: works in its own virtual machine, tests its changes there, and delivers them through pull requests. | `commit-messages`, `shepod-report` |

Every agent uses `high` effort. The provider and the model are variables of each agent, not settings of this repository.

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
images/
  agent-<role>/
    Dockerfile               # Shepod's agent image + the tools of this agent, optional
```

### `shepod.yaml`

Each key under `agents:` is the agent's name in Shepod. It points to one profile directory and a list of skill directories, with paths relative to the repository root.

```yaml
version: 2

agents:
  tyr:
    profile: profiles/agent-tyr
    skills:
      - skills/cluster-diagnosis
      - skills/gitops-app
```

### Profiles

A profile defines who an agent is.

- `profile.yaml` sets `description` and `effort`, and may limit the steps of one message with `maxTurns`.
- `SOUL.md` describes the persona and its rules, addressed to the agent as "you", in three sections: `# Who you are`, `# How you work`, `# What you don't do`.
- `agents/<name>.md` describes a sub-agent: a frontmatter (`name`, `description`), then its instructions. For an agent run by Codex, only `name`, `description`, `model` and `effort` are allowed.

### Skills

A skill is a reusable set of instructions in `skills/<name>/SKILL.md`. Its YAML frontmatter has a `name` and a `description`. The `description` says when the skill should be used, so it decides when the skill triggers.

### Images

An agent runs on Shepod's image, `ghcr.io/jbwittner/shepod-agent`. One that needs more tools has its own, in `images/agent-<role>/Dockerfile`. Shepod does not read this folder.

| Image | Adds |
| --- | --- |
| `ghcr.io/jbwittner/shepod-agent-tyr` | `kubectl`, and `helm` in the version of ArgoCD |

`.github/workflows/images.yml` builds the image on each pull request that changes it, and publishes it from `main` with the tag `main-<date>-<sha>`. A profile applies as soon as it is on `main`, but an image must also be deployed: deploy a tool before the profile or skill that uses it.

## Add an agent

1. Create a profile in `profiles/agent-<role>/` with a `profile.yaml` and a `SOUL.md`, or reuse an existing one.
2. Create the skills it needs in `skills/<name>/SKILL.md`, or reuse existing ones.
3. Add an entry under `agents:` in `shepod.yaml` that references the profile and the skills.

A profile or a skill has no effect until an agent in `shepod.yaml` references it.

## Writing conventions

- Write in English, with short, plain sentences.
- Address the agent as "you".
- Name profile directories `agent-<role>`, for example `profiles/agent-tyr`.
