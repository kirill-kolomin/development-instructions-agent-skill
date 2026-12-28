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

Tell both agents they are partners for the task. For example, “Claude and Codex, you’re partners on this fix. Codex will implement the approved plan.”

Both agents independently complete recon, planning and review. At the end of each stage they wait until both are ready, then discuss their findings. Only the agent you choose writes code. [Partner mode](skills/development-instructions/PARTNER_MODE.md) uses an existing communication channel or messages you relay between sessions.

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
