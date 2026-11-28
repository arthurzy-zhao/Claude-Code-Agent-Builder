---
name: agent-enhance
description: Tuning sub-skill of agent-builder. Improves an existing agent (prompt, tools, model, description) by reviewing it, proposing a revised spec, and sending it back through the agent-builder workflow. Use when the user wants to tune, enhance or fix an existing agent.
---

# Agent Enhance (sub-skill of agent-builder)

Tuning Path: Harness -> Agent-Enhance -> Orchestrator.

1. **Locate** the agent: `.claude/agents/<name>.md` or `.claude/skills/<name>/SKILL.md`. Read it fully.
2. **Gather signal**: the user's complaint, recent bad outputs, and the original build log in the configured docs provider (search `Agent Build: <name>`) if it exists.
3. **Diagnose** against this checklist:
   - Does `description` say precisely when to trigger?
   - Are tools least-privilege?
   - Is the model right for the job?
   - Are instructions specific, ordered, and free of contradictions?
   - Is there an explicit output format and a definition of done?
4. **Write a revised spec** (not the files): a change list with reasons, plus updated acceptance tests that would have caught the problem.
5. **Hand to the Orchestrator** (`agent-builder`) to run from step 2 (Design Review) onward with the revised spec, so every enhancement gets the same review, QA and human approval as a new build.
6. Append the enhancement to the agent's build page (docs provider from `.claude/agent-builder.config.json`) as a new event.

Do not edit the agent files directly from this skill.

## Self-adjust target
When called by `agent-builder`'s Self-adjust flow, the target is the agent builder itself. Locate the files in the **local clone** (`self_adjust.clone_dir`), not the live `.claude/`, and write the revised spec so every file path points into the clone. Typical changes: a new provider row in `.claude/skills/agent-builder/providers.md`, a matching checklist in `agent-setup`, or a wording fix in a role agent.
