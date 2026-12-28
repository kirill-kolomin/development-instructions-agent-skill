# Working with another primary agent

When the user supplies a partner ID, use it to locate the correct agent or session in the orchestrator or CLI. If the destination is ambiguous, ask for the missing detail before accessing a chat. Use the pair's existing channel for messages. If necessary, the user can relay readiness signals and discussion messages.

## Keep task context in sync

The user may talk to either partner or to both at once about different topics. Share important changes as they arrive, including scope, constraints, decisions, corrections, blockers and who will implement. Check for updates before changing stages or acting on a decision. Keep unrelated topics out of the exchange.

During independent work, sync task inputs immediately. Keep the current stage's findings private until both partners are ready. If reading the chat would reveal those findings, filter for user messages and coordination updates or defer the unfiltered read until both are ready. A sync never counts as a readiness signal.

When the user asks you to sync with your partner, perform a two-way exchange.

1. **Read the partner's chat directly.** Use the orchestrator or CLI to read the actual conversation with the user since the last confirmed sync for this task. On the first sync, read enough earlier context to understand the current decisions. A diff, work report or forwarded summary cannot replace reading the chat.
2. **Compare both conversations by topic.** Incorporate new information from the partner's chat and send only useful updates the partner still lacks. Distinguish user decisions from agent proposals. Apply clear corrections and ask the user about conflicting instructions that affect the next action.
3. **Confirm both sides are current.** Acknowledge what you received and ask the partner to do the same, returning any updates you missed. If you have nothing new to send, say so. Check for messages that arrived during the exchange and share any remaining updates before marking the sync complete. Remember the last confirmed point in each chat for this task.

If you cannot read the chat directly or complete the exchange, tell the user what is missing and request the necessary ID, access or channel. Keep the sync pending and pause work that depends on it.

## Recon, planning and review

Run the following steps separately for each requested stage, even when the user requests just one stage.

1. **Work independently.** Both partners complete the entire stage using the same task, code revision and relevant inputs. Keep drafts and findings private, including in shared files and progress updates.

   | Stage | Each partner prepares independently |
   |---|---|
   | Recon | Findings from [PRE_IMPLEMENTATION_RECON.md](PRE_IMPLEMENTATION_RECON.md), including evidence and open questions |
   | Planning | A complete [implementation plan](PLAN_CREATION.md) using the agreed recon results when available |
   | Review | A [review and verdict](REVIEW_IMPLEMENTATION.md) on the same diff against the same plan, including a full review by the implementer |

2. **Signal readiness and wait.** Once your own work is complete, send only a readiness signal identifying the task, stage and round, e.g. `READY search-fix review 2`. Send it even if your partner signalled first. Wait until both have explicitly signalled readiness for this round before sharing, reading or discussing findings. Silence and earlier signals do not count. If the inputs change, repeat the affected stage with fresh signals.

3. **Discuss and conclude.** Exchange both results. Each partner responds to the other's findings, checks differences against the code or tests and identifies anything the other missed. Before moving on, produce one joint result in the stage's usual format. Report unresolved disagreements with evidence for both positions and ask the user to decide if they block progress.

## Implementation

Only the user chooses which partner writes code. If implementation is requested and the user has not already selected one, ask who should implement and wait for the answer before any edits. Plan approval alone does not select an implementer.

Only the selected partner follows [PROCEED_TO_IMPLEMENTATION.md](PROCEED_TO_IMPLEMENTATION.md) to implement the approved plan, including test changes and subsequent fixes. The other partner stays read-only. During review both stay read-only through the discussion.

## Repeating work after discussion

After any joint discussion, the partners may agree to repeat the full development cycle or any individual steps within the user's requested scope. Agree on what needs another pass and why. Keep results that still hold and revisit any later steps that depend on changed results.

For example, if review uncovers a missed case covered by the approved plan, the implementer can fix it and both partners can review the updated diff. If the discussion overturns the root cause, the partners can restart from recon and revise the plan before coding.

Each repeated recon, planning or review starts a new round with independent work, fresh readiness signals from both partners and a new discussion. Keep the user's choice of implementer unless the user changes it. Implement only an approved plan. Continue while a concrete issue warrants another pass, then report the outcome and any remaining disagreements.
