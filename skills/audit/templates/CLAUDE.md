# CLAUDE.md: [Project Name]
[One sentence: what this is.]

## Read first
- docs/PROJECT_BRIEF.md (why) · docs/ARCHITECTURE.md (how) · docs/ROADMAP.md (current phase)
- docs/AGENTS.md (agents/automations) · docs/DECISIONS.md (why) · docs/sops/ (runbooks)

## Stack & commands
- Stack: [..]
- Run: `[cmd]`   Test: `[cmd]`   Lint: `[cmd]`   Deploy: see docs/sops/deploy.md

## Rules
1. Build only the current ROADMAP phase. No unrequested features/refactors.
2. Docs and code change together (ARCHITECTURE, AGENTS, DECISIONS).
3. Code and docs disagree -> stop, log in docs/DRIFT_LOG.md, ask.
4. 3 failed fix attempts -> stop, restate the wrong assumption, update the plan.
5. Prefer deterministic code to LLM calls. LLM steps need schema + cost cap + eval.
6. Irreversible actions (send, post, spend, delete) require human approval.
7. No secrets in the repo. Env vars documented in docs/sops/run-locally.md.
8. Done = acceptance check passes AND docs updated.
