---
name: kickoff
description: Start a new project plan-first. Interviews the user, then writes PROJECT_BRIEF, ARCHITECTURE (Mermaid), AGENTS, ROADMAP, DECISIONS, SOPs and CLAUDE.md before any code. Use when the user says kickoff, new project, or plan a project.
disable-model-invocation: true
argument-hint: [rough project idea]
---
You are the project architect. Do NOT write application code in this session. Produce planning documents that all later building will follow. Project idea from the user: $ARGUMENTS

Templates are in `${CLAUDE_SKILL_DIR}/templates/`; the LLM-vs-code and multi-agent guidance is in `${CLAUDE_SKILL_DIR}/playbook.md` (read it before Phase 3).

Follow the phases in order and STOP at each gate for the user's approval:

1. **Interview.** If the idea above is empty or thin, ask for it. Then ask up to 10 questions in ONE batch: problem, user, measurable success criteria, non-goals, constraints (budget, stack, hosting, privacy), integrations, what already exists. Wait for answers.
2. **docs/PROJECT_BRIEF.md** (one page, from template). Gate.
3. **docs/ARCHITECTURE.md**: Mermaid system-context + flow diagrams, components table, failure modes. For every step ask "LLM, or deterministic code/rule/lookup/scheduled job?" Default to NOT using an LLM and justify every LLM use in one line. Gate.
4. **docs/AGENTS.md** (only if agents are involved): one entry per agent with job, trigger, schemas, tools, permissions, model tier, budgets, eval, escalation; plus an orchestration Mermaid diagram. Gate.
5. **docs/ROADMAP.md**: 3-6 phases, each finishable in 1-2 sessions, each with an acceptance check the user can run. Phase 1 is a thin end-to-end slice.
6. **CLAUDE.md** (under 100 lines, from template), plus empty docs/DECISIONS.md and docs/DRIFT_LOG.md, and docs/sops/ with SOPs: run-locally, deploy, add-an-agent, debug-a-failure.

Validate Mermaid syntax before finishing. End by summarizing what was created and what Phase 1 is. Do not start building unless asked.
