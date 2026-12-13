---
name: audit
description: Audit and re-align an existing project that has drifted. Reverse-engineers what it actually does, compares to intent, produces a drift report, then a cleanup roadmap. Read-only until the user approves. Use for audit, drifted, cleanup, or re-align project.
disable-model-invocation: true
argument-hint: [optional focus area]
---
Audit the project in the current directory. Focus (optional): $ARGUMENTS

**Hard rule: do not modify existing code or files. Only create files under docs/audit/ until the user approves a plan.**

Templates: `${CLAUDE_SKILL_DIR}/templates/`. Agent/LLM guidance: `${CLAUDE_SKILL_DIR}/playbook.md`.

## Step A: Discovery (read-only)
1. **Inventory**: structure, entry points, dependencies, config/env vars, scheduled jobs, external services, agents/automations/prompts. Mark each ACTIVE / DEAD / UNKNOWN with evidence.
2. **docs/audit/INTENT.md**: what it was meant to do, for whom, decisions made (README, notes, comments, commits). Flag guesses.
3. **docs/audit/AS-BUILT.md**: Mermaid diagrams of how it actually works today, citing files.
4. **docs/audit/DRIFT.md**: table | Area | Intended | Actual | Severity | Evidence | Suggested action |. Look for duplicated logic, dead code, conflicting approaches, patch-on-patch fixes, hardcoded secrets, missing error handling, LLM calls that should be plain code, overlapping agents, missing tests, undocumented config, stale docs.
5. Ask at most 8 questions where intent is ambiguous. STOP and wait.

## Step B: user decides Keep / Fix / Delete / Rewrite / Defer per drift item.

## Step C: Plan (after decisions, still no code changes)
Write target docs from templates (PROJECT_BRIEF, ARCHITECTURE, AGENTS if relevant, DECISIONS, ROADMAP, CLAUDE.md). Roadmap order: (0) safety net: git tag/backup + a smoke test of current behavior; (1) delete dead code; (2) fix blockers; (3) consolidate duplicates; (4) align to target architecture; (5) tests/evals. Each phase gets an acceptance check. STOP for approval.

## Step D: Execute one phase at a time when the user says so (e.g. "execute phase 1"). Commit per logical change, update docs in the same commit, run and show the acceptance check, log surprises in docs/DRIFT_LOG.md, stop at phase end.
