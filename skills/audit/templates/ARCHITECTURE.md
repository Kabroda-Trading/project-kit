# Architecture: [Name]
**Last verified against code:** [date]

## System context
```mermaid
flowchart LR
  User --> App[Main system]
  App --> Ext1[(External service)]
```

## Data / control flow
```mermaid
sequenceDiagram
  participant U as User
  participant S as System
  U->>S: request
  S-->>U: response
```

## Components
| Component | Purpose | Inputs | Outputs | LLM? (why) | Owner/path |
|---|---|---|---|---|---|

## Data model / schemas
[link to schema files]

## Failure modes
| Failure | Detection | Response (retry/fallback/human) |
|---|---|---|

## Config & secrets
[names only, no values]

## Known debt
