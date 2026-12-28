# Working with another primary agent

Use the existing communication channel for the pair. If the sessions cannot communicate directly, ask the user to relay readiness signals and, once both are ready, the discussion. Never assume the other agent's response or silently continue alone.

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

Only the selected partner follows [PROCEED_TO_IMPLEMENTATION.md](PROCEED_TO_IMPLEMENTATION.md) to implement the approved plan, including test changes and subsequent fixes. The other partner stays read-only. During review both stay read-only through the discussion. For a new review after fixes, both review the updated diff independently and signal readiness again.
