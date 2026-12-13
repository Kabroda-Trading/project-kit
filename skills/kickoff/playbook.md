# Multi-Agent Playbook: How to Build It So It Doesn't Burn Energy

The failure mode isn't "too few agents." It's too many LLM calls doing work that code, rules, or a lookup could do for free, with no contracts between them.

## 1. Decide: LLM or not? (do this for every step)
Walk top to bottom; stop at the first "yes":
1. Can a **rule / regex / SQL / formula** do it? -> **Code.** (routing by a known field, dedupe, scoring with a formula, formatting, validation)
2. Is it **scheduled or event-triggered** with fixed steps? -> **Workflow/automation node** (n8n, cron, queue).
3. Does it need **language understanding or judgment** over messy input (classify intent, summarize, extract fields from free text, draft copy)? -> **LLM step.**
4. Does it need to **choose its own next actions** across tools and uncertain paths? -> **True agent** (rare; use sparingly).

Rule of thumb: most "agents" are really *workflow + one LLM step*. The n8n real-estate flow is a good example: the webhook router, Sheets saves, "is hot lead?" IF-check, and posting are deterministic. Only lead qualification, chat reply, call script, and caption writing need an LLM.

## 2. Model tiers (cost control)
| Tier | Use for | Example |
|---|---|---|
| None | deterministic work | routing, validation, dedupe |
| Small/fast model | classify, extract, route, short rewrite | intent tag, JSON field extraction |
| Mid model | most drafting and reasoning | replies, summaries, briefs |
| Top model | planning, hard analysis, review | architecture, audits, forecast sanity checks |

Start at the smallest tier that passes your eval; move up only on evidence.

## 3. Agent design rules
- **One agent, one job.** If you can't describe it in one sentence without "and," split it.
- **Contracts, not chat.** Agents pass **structured JSON** (schema-validated), not prose. Validate at every handoff; on failure retry once, then escalate to a human or fallback.
- **Least privilege.** Each agent gets only the tools and data it needs; write access is explicit.
- **Stateless by default.** Memory only where the job requires it, and say where it lives.
- **Orchestrator is thin.** It routes and tracks state; it doesn't do the work.
- **Human-in-the-loop on irreversible actions** (sending email, posting publicly, spending money, deleting).
- **Budgets:** max tokens, max tool calls, max retries, and a timeout per agent; global cost cap per run.
- **Every agent has an eval:** 5-20 example inputs with expected outputs/criteria. No eval, no deploy.
- **Log every run:** input, output, model, tokens, cost, latency, validation result.

## 4. Orchestration patterns (pick the simplest that works)
| Pattern | Shape | Use when |
|---|---|---|
| Prompt chain | A -> B -> C | fixed sequence of steps |
| Router | classifier -> one of N handlers | different input types (chat / call / lead) |
| Parallel | fan-out -> merge | independent subtasks (research 5 accounts) |
| Orchestrator-workers | planner assigns subtasks | task breakdown unknown in advance |
| Evaluator-optimizer | writer <-> reviewer loop (max N rounds) | quality-critical output |

```mermaid
flowchart LR
  T[Trigger: webhook / schedule] --> R{Router: deterministic}
  R -->|type=lead| A1[Lead Agent: LLM small]
  R -->|type=chat| A2[Chat Agent: LLM mid]
  A1 --> V1[Validate JSON schema]
  A2 --> V2[Validate JSON schema]
  V1 -->|ok| S[(Store: Sheet/DB)]
  V2 -->|ok| H{Hot lead? rule}
  V1 -->|fail x2| HR[Human review]
  V2 -->|fail x2| HR
  H -->|yes| S
  H -->|no| O[Respond]
  S --> O
```

## 5. Map a GTM-style "team" (like the B2B skills tower) to agents
Don't build 24 agents. Group by job, one skill-file/prompt per task, and one agent per *floor* at most:
- Floor = agent role (ICP, Positioning, Research, Signals, Outbound, Calls, Pricing, Pipeline).
- Each task (e.g. "Signal Scorer") = a **skill**: a prompt file with input schema, output schema, examples.
- Signal scoring, ranking, and forecast math = code. Writing and judgment = LLM.
- A weekly **Pipeline Brief** is a scheduled workflow that calls 2-3 skills and posts one summary.

## 6. Build order
1. Build the **deterministic skeleton** end-to-end with stubbed LLM outputs.
2. Add LLM steps one at a time, each with schema + eval.
3. Add the orchestrator/router only after two or more steps exist.
4. Add logging and cost tracking before scaling.
5. Add human gates, then remove them one by one as evals prove reliability.

## 7. Anti-patterns (what causes "AI keeps fixing problems forever")
- Agents talking to each other in free text.
- An LLM deciding something a `if` could decide.
- No schema -> downstream breakage -> patch prompts forever.
- Shared mutable context with no owner.
- Building all agents before one works end to end.
- Prompts living only inside a UI node with no copy in the repo: keep prompt files in `prompts/` and reference them in `docs/AGENTS.md`.
