# Claude Code Agent Builder

An agent that builds other agents, for Claude Code. Based on the "Example Agentic Orchestration - Agent Builder" Miro diagram.

## Install

Copy `.claude/` into your project (or `~/.claude/` for all projects), then ask Claude Code to "set up the agent builder". Then say "build me an agent that ...".

An agent that builds other agents. It lives in `.claude/` and follows the "Example Agentic Orchestration - Agent Builder" Miro diagram. Ask Claude Code something like "build me an agent that ..." and the orchestrator runs the workflow below.

## Files

| File | Purpose |
|---|---|
| `.claude/skills/agent-setup/SKILL.md` | Set-up skill: picks providers, checks and installs dependencies, writes config |
| `.claude/skills/agent-builder/SKILL.md` | Orchestrator: runs the whole workflow |
| `.claude/skills/agent-builder/providers.md` | Adapters for each docs and Git provider |
| `.claude/skills/agent-enhance/SKILL.md` | Tuning sub-skill: improves an existing agent |
| `.claude/agents/agent-design.md` | Design Agent |
| `.claude/agents/agent-build.md` | Build Agent |
| `.claude/agents/agent-qa.md` | QA Agent |
| `.claude/agent-builder.config.json` | Your provider choices and docs parent page (created by set-up, git-ignored, no secrets); see `agent-builder.config.example.json` |

## Models by role

| Role | Model | Why |
|---|---|---|
| Orchestrator (`agent-builder` skill) | The session model (the harness, e.g. Claude Code) | Routes work, reviews the design, tracks cycles; does no design, build or QA itself |
| Design Agent (`agent-design`) | Opus 5.5 | Design quality drives everything downstream |
| Build Agent (`agent-build`) | Sonnet 5.5 | Fast, cost-effective at writing files from a clear spec |
| QA Agent (`agent-qa`) | Opus 5.5 | Deliberately a different model from the builder, so QA does not share its blind spots |

Models are set in each agent's frontmatter (`model:`). Keep QA on a different model from the builder.

## Three paths

1. **Build path**: the user prompts the harness, which creates the Agent-Builder skill (plus the Agent-Enhance skill) and stores it in a Git repository.
2. **Usage path**: install the Agent-Builder skill from the repository, then the Orchestrator starts the workflow below.
3. **Tuning path**: the Agent-Enhance sub-skill revises an existing agent and feeds the change back through the Orchestrator.

## Workflow

```
Request -> Design Agent -> Review --reject--> Design Agent
                             |approve
                             v
                        Build Agent -> QA Agent -> Review --reject (max 3 cycles)--> Build Agent
                             |                        |approve
                             |                        v
                             |                  Human Review --reject--> Build Agent
                             |                        |approve
                             v                        v
                  Docs: create page             Docs: log final documentation
                  + log build events            then publish to Git
```

1. **Preflight**: reads `.claude/agent-builder.config.json`. If it is missing, runs `agent-setup` first.
2. **Documentation page**: creates an `Agent Build: <name>` page in the configured docs provider.
3. **Design**: the Design Agent writes a spec (name, trigger, model, least-privilege tools, files, prompt outline, acceptance tests). The Orchestrator reviews it and can reject it back (max 3 rounds).
4. **Build**: the Build Agent writes the agent files from the approved spec.
5. **QA**: the QA Agent tests the build against the spec and returns APPROVE or REJECT with findings. A reject goes back to the Build Agent. After 3 rejected cycles it escalates to you.
6. **Human review**: you approve or reject. A reject goes back to the Build Agent with your feedback.
7. **Final documentation and publish**: the final spec, file tree and QA result are logged to the docs provider. It always asks which repository to push to (no default repo, never taken from config or `origin`), confirms the exact files, then commits to a branch `agent/<name>` and opens a pull/merge request.

## Set-up and providers

Run the `agent-setup` skill on first use (or say "set up" / "switch provider"). It asks which providers to use, checks the connectors and CLIs they need, offers install commands (it only installs after you say yes), and saves your choices. You always do the logins yourself; the agent never handles credentials.

| Need | Options |
|---|---|
| Documentation | Superhuman Docs, Confluence, Google Docs, or a plain file (`agent-builds/<name>/BUILD_LOG.md`) |
| Git | GitHub (`gh`), GitLab (`glab`), Bitbucket, or any host that speaks plain `git` |

If a docs connector is missing or fails, the build log falls back to the plain file. See `.claude/skills/agent-builder/providers.md` for the exact operations per provider.

## Self-adjust

If the builder cannot do a job because of a gap in itself (for example a provider with no adapter, or an adapter whose commands fail), it can adjust itself, but:

- only in a local clone of the agent-builder repo (`self_adjust.clone_dir`), never in the installed copy
- the change goes through the same design, build, QA and human review
- you see the diff, and nothing is applied or pushed without your confirmation
- `self_adjust.mode` is `ask` by default (asks before each change) or `off`

## Safety rules

- Review, QA and Human Review are never skipped.
- Pushes and pull/merge requests always need your explicit confirmation, and the target repo is always asked for each time.
- No secrets in agent files or docs; no credential handling.

## Documentation

Build logs and docs live in Superhuman Docs: [Agent Builder](https://docs.superhuman.com/d/1-Agent-Builder_dEQTzydWvbE/Agent-Builder_su8VvyyS). Each build adds an `Agent Build: <name>` child page there.
