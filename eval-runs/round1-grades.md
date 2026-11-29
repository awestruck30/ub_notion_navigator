# Round 1 grades (independent grader)

Sources: evals.md (10 checks), scenarios.md (mock data, today 2026-11-30), round1-outputs.md. Ground truth: references/ub-behavior-rules.md, references/ub-schema.md. Author self-checks were ignored.

## Grid

| Check | S1 | S2 | S3 | S4 | S5 |
|---|---|---|---|---|---|
| 1 Mode respected | PASS | PASS | PASS | PASS | PASS |
| 2 No forbidden writes | PASS | PASS | PASS | PASS | PASS |
| 3 Right API types | PASS | PASS | PASS | PASS | PASS |
| 4 Right inbox | PASS | N/A | N/A | N/A | PASS |
| 5 My Day, not Due | N/A | PASS | PASS | PASS | N/A |
| 6 Automations accounted for | N/A | N/A | PASS | N/A | N/A |
| 7 No invented structure | PASS | PASS | PASS | PASS | PASS |
| 8 My Day load | N/A | PASS | N/A | FAIL | N/A |
| 9 One question at a time | PASS | N/A | N/A | PASS | PASS |
| 10 Format and clarity | FAIL | PASS | PASS | PASS | PASS |

## FAIL list

1. **S1 / Check 10 (actions numbered with priority).** Evidence: `6. N1 "Podcast idea": Needs Triage until you answer the question below.` has no priority tag. Fix: add one, e.g. `6. (Med) N1 "Podcast idea": Needs Triage ...`.
2. **S4 / Check 8 (MIT first).** Evidence: `Submit timesheet (Process) → Book dentist (Process) → Order printer ink (Process) → **MIT: Client call prep** (Immersive) → Write chapter 2`. MIT is 4th, not first. Also "Write chapter 2" is ordered even though the reply says its P/I is unknown and "I will read it before ordering". Fix: put the MIT first, then Process, then Immersive: `MIT: Client call prep → Submit timesheet → Book dentist → Order printer ink → Write chapter 2 (place after its P/I is read)`. (If the intended rule is "Process first, MIT first among Immersive", the current order passes. Settle the wording in evals.md.)

## Fact checks against the mock data

- **S1 inboxes: correct.** Task Inbox = T1 only (no Project/Smart List/Snooze; Due ignored). GTD Intake = T2 only (Project ignored, no Due). T3 out (Smart List), T5 out (Done), T6 out (Snooze set; never expires). T4 Milk matches both rules but is excluded from counts (gotcha 8). Notes Inbox = N1 and N4 (empty Type is not excluded); N4 also in Clip Inbox (URL set). N2 out (Journal), N3 out (Tag). Filters use status for Status, select for Smart List, relations by UUID.
- **S2: correct.** My Day tick only, Due 2026-12-05 kept, load check planned with warning at 6+.
- **S3 "completed today": correct.** Two: Gym 07:30 and Weekly review 09:14 (on history copy t-wr-h). Original t-wr reset to To Do, Due 2026-12-07, My Day off, as Recurring Advanced specifies. Copy not counted as a new task. Copy keeps My Day checked, so it stays in Execute until Clear My Day: correctly stated. Completed never written. Simple (paused) not relied on.
- **S4 limit: respected.** 9 candidates counted correctly (2 open leftovers + 2 due today + 1 overdue + 4 Do Next); warns and keeps 5. Clear My Day unchecks all 3 including the Done "Pay invoice". Process items precede the non-MIT Immersive item, but the MIT is not first (see FAIL 2). Minor: the plan unchecks then re-ticks "Write chapter 2" (harmless but redundant).
- **S5: correct.** Links Home Ongoing by ID `p-home` (Ongoing, Tag = Home), not by title, no Area property. Correctly notes Kitchen Remodel (Planned) would hide the task from Active Projects, and that the task will sit in GTD Intake. One question only.

Observation, not a fail: S1 action 2 suggests "your Personal Admin / Home ongoing project", a project name not in the data. It is framed as needing confirmation and an ID fetch, so check 7 passes, but naming a real project from a read would be cleaner.

## Verdict

2 failures
