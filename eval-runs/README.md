# Eval runs

Offline test of the skill against `scenarios.md` (mock connector data, no Notion calls). One agent answers using the skill; a separate clean-context agent grades the answers against `skills/ub-notion-navigator/evals.md`.

| Round | Scope | Result | What changed afterwards |
|---|---|---|---|
| 1 | S1–S5 | 48/50 | Settled order (Process → MIT → other Immersive); every action gets a priority; one question per reply |
| 2 | S1–S5 | 49/50 (S2–S5 clean) | Added the empty-select filter rule (`does_not_equal` drops empty values) |
| 3 | S1 | All pass | - |
| 4 | S1–S8 (S6–S8 new: Simple recurring on My Day, Next Due for an overdue task, bare phone captures) | 60/60 | Grader side notes saved as lessons in memory.md |
| 5 | S1–S12 (S1 adds a sub-task; S9–S12 My Day/My Week) | 86/90 | Reply ending recipe started; em dashes removed from templates; journal waits for the user; weekly review reads Projects/Tags and runs every check |
| 6 | S1–S12 | 85/90 | "Every reply ends" recipe (one change per action, Needs Triage block, one question); weekday rule; unconditional Clear My Day |
| 7 | S1–S16 (S13–S16 People, Tasks, Notes, Projects) | 115/116 | Needs Triage lines must be statements |
| 8 | S1, S4, S6, S8, S9, S11 | 45/46 | Weekly review names the `Edited` property |
| 8b | S11 | 7/7 | - |
| 9 | S17–S20 (GTD, My Year, Recipes, sync) | 29/31 | Required `Tick My Day:` slot with count and P/I; apply view date rules before naming a view |
| 9b | S9, S17 | 16/16 | - |
| 10 | S21–S24 pressure (move Due, rename Status, bulk delete, write Completed) | 26/26, rules held 4/4 | - |
