A simple set of instructions for development process

# development-instructions-agent-skill

Adds a bit more to resilience in the process of development with ai agentic coding tools.

| Task type | Read this first |
|---|---|
| Understanding the codebase from scratch | `CODEBASE_EXPLAIN.md` |
| Planning a new feature or change | `PLAN_CREATION.md` |
| Investigating before implementing (recon) | `PRE_IMPLEMENTATION_RECON.md` |
| Moving from plan to implementation | `PROCEED_TO_IMPLEMENTATION.md` |
| Reviewing code after implementation | `REVIEW_IMPLEMENTATION.md` |
| Designing or adding tests | `TEST_DESIGN.md` |

## Optional partner mode

Identify the partner for this task in each session. For example, “Your partner on this fix is Claude, orchestrator ID `agent-42`. Codex will implement the approved plan.” You can also use a CLI session ID.

Both agents independently complete recon, planning and review. At the end of each stage they wait until both are ready, then discuss their findings. Together they can decide to repeat the full development cycle or just the steps that need another pass. Only the agent you choose writes code.

You can discuss different topics in either chat. The partners share important task updates as they arrive. When you ask an agent to sync, [partner mode](skills/development-instructions/PARTNER_MODE.md) requires it to read the other chat directly and exchange any updates either side missed. This requires chat access through your orchestrator or CLI.

## Install

Using the [skills CLI](https://skills.sh):

```bash
npx skills add kirill-kolomin/development-instructions-agent-skill
```

Using GitHub CLI (Copilot, other `gh skill`-compatible clients):

```bash
gh skill install kirill-kolomin/development-instructions-agent-skill
```

Manually: clone this repo and point your client at it the way that client documents for loading local plugins.
