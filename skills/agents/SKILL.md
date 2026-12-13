---
name: agents
description: Design or review a multi-agent / automation system. Decides what should be LLM vs deterministic code, picks an orchestration pattern, and writes docs/AGENTS.md with contracts, budgets and evals. Use for multi-agent design, agent architecture, n8n workflow planning, or reviewing agent sprawl.
argument-hint: [system or workflow to design/review]
---
Design or review the multi-agent system: $ARGUMENTS

Read `${CLAUDE_SKILL_DIR}/playbook.md` first and apply it. Use `${CLAUDE_SKILL_DIR}/AGENTS_TEMPLATE.md` for the registry format.

1. If a project exists, read its docs/ARCHITECTURE.md and any existing agents/prompts/workflows. Otherwise ask up to 5 questions about the goal, triggers, tools, and irreversible actions.
2. **Step-by-step LLM-or-not table**: for each step, choose Code / Workflow node / LLM step / True agent with a one-line reason. Challenge every LLM use.
3. Choose the simplest orchestration pattern; draw it in Mermaid (validate syntax).
4. Write or update docs/AGENTS.md: one entry per agent with job, trigger, model tier, prompt file path, input/output JSON schemas, tools and permissions, budgets, human gates, failure path, eval.
5. List cost and risk hot spots and the recommended build order (deterministic skeleton first, LLM steps one at a time, logging before scaling).
6. If reviewing existing agents, flag overlap, free-text handoffs, missing schemas, missing evals, prompts not stored in the repo.
