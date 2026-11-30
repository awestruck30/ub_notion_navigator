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

## Live rounds (real Notion, blank template, [EVAL] test pages only)
| Round | Scope | Result | What changed afterwards |
|---|---|---|---|
| Live 1 | Inbox, plan my day, today / next 7 days, EXECUTE recurring completion | 29/30; all 4 matched the independently read Notion values | "Do X today" must be a `Tick My Day:` line |
| Live 1b | Today / next 7 days + plan (read only) | 9/9, matches ground truth | GTD Intake rule made explicit (sub-tasks of Inbox parents show there) |

Live 1 confirmed that marking a recurring task Done under Simple works as the skill predicts:
- Due moves along the schedule, skipping missed dates (11-15 → 12-06).
- Status goes back to To Do.
- My Day stays on.
- Completed stays empty.
- No history copy is made.
| Live 2 | Active vs Planned projects; Done → reopen (Completed); archive a project; /wrap-up | 27/27; all 4 matched Notion | **Rule corrected:** Clear Completion Dates did not clear Completed on an API reopen, so the skill now warns about stale Completed values |
