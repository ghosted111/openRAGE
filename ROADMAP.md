# Roadmap

Priorities are ordered from highest to lowest. Update a task’s status as its evidence changes.

| Status | Meaning |
| --- | --- |
| Not started | Work has yet to begin |
| In progress | An agent has claimed the task and started work |
| Blocked | A named dependency prevents progress |
| Implemented but untested | Implementation is complete and verification is pending |
| Tested | Relevant checks passed and the results are recorded |
| Verified in-game | Behavior was exercised in the game and the results are recorded |

| Priority | Task | Status | Owner | Evidence or dependency |
| --- | --- | --- | --- | --- |
| 1 | Review and adopt the shared collaboration files on `develop` | Not started | Unassigned | Review `docs/ai-collaboration` |
| 2 | Reconcile fork priorities with current issues and upstream changes | Not started | Unassigned | Check recent GTA VI and RDR2 work before claiming tasks |
| 3 | Verify RDR2 LML replacement and undo in-game | Implemented but untested | Unassigned | README reports implementation and explicitly calls out pending in-game verification |
| 4 | Integrate and validate the five collaboration documents | Tested | Codex | Markdown and staged diff checks passed |
