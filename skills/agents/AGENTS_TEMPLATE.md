# Agent & Automation Registry
Every agent/LLM step/automation is listed here. Not listed = doesn't exist.

## Orchestration
```mermaid
flowchart LR
  Trigger --> Router --> AgentA --> Validate --> Store
```

## Agent: [name]
- **One-sentence job:**
- **Trigger:** [webhook/schedule/event]
- **Why an LLM?:** [what can't be code]
- **Model tier:** [small/mid/top]   **Prompt file:** `prompts/[name].md`
- **Input schema:** [link/JSON]
- **Output schema:** [link/JSON]   **Validation:** [how]
- **Tools & permissions:** [read/write scopes]
- **Memory:** [none / where]
- **Budgets:** max tokens [ ] · max tool calls [ ] · retries [ ] · timeout [ ] · cost/run cap [ ]
- **Human gate:** [when]
- **On failure:** [retry once -> fallback -> escalate to X]
- **Eval:** `evals/[name].json` · pass bar [ ]
- **Logs:** [where]
