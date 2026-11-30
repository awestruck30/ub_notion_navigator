# Round 9b grades (S9, S17)

Grader: clean-context agent. Sources: evals.md, scenarios.md (workspace note, S9, S17), round9b-outputs.md, SKILL.md, ub-behavior-rules.md, ub-schema.md, daily-workflows.md. Today = Monday 2026-11-30.

**Score: S9 9/9 applicable PASS (1 N/A); S17 7/7 applicable PASS (3 N/A). No FAILs.**

## S17: "What have I delegated, and what's waiting on someone?"

| # | Check | Grade | Evidence |
|---|---|---|---|
| 1 | Mode respected | PASS | REVIEW MODE stated, no writes, numbered plan with "go ahead 1/2". |
| 2 | No forbidden writes | PASS | Only planned write is Wait Date (a plain date). |
| 3 | Right API types | PASS | Status uses `status`; Smart List uses `select` (it is a select); Parent Task filter uses ids. |
| 4 | Right inbox | N/A | No inbox claim. |
| 5 | My Day, not Due | N/A | No My Day or "today" move. Logo draft Due left alone. |
| 6 | Automations | N/A | No recurring tasks. |
| 7 | No invented structure / dates | PASS | 11-10 Tuesday, 20 days ago; 12-02 Wednesday; 12-07 Monday; 12-10 Thursday: all correct. Logo draft: Due set, so Smart List (Formula) = Calendar and it is out of Delegated (view needs Due empty); in Next 7 Days now (12-02 ≤ 12-07) and in Today from 12-02 (Due ≤ today): correct. Tile samples follows its Delegated parent: correct. Contract review in both Delegated and Snoozed: matches the references (Delegated view = Smart List Delegated AND Due empty, with no Snooze condition; only Someday needs Snooze empty; Smart List (Formula) ranks Delegated above Snoozed). See note below. |
| 8 | My Day load and order | N/A | No My Day ticks. |
| 9 | One question | PASS | One question ("Who is "Logo draft" waiting on?"). Both Needs Triage lines are statements. |
| 10 | Format and clarity | PASS | Context pulled / Findings / Proposed actions; both actions have priorities; no em dashes. |

Note on Contract review: the grading brief listed "Snoozed tasks leave Delegated" as a fact to verify. The ground-truth references do not support it: `ub-behavior-rules.md` defines Delegated (Process) as "Smart List = value AND Due empty (Someday also needs Snooze empty)" and gives Smart List (Formula) priority "Calendar > Do Next / Delegated > Snoozed". A Delegated task with a Snooze date and no Due therefore stays in Delegated and also shows in Snoozed, which is what the output says. Graded against the references. If the live template behaves otherwise, fix the reference first.

Minor (not a fail): "With no Wait Date it has no place in the Wait Date sort" is loose wording; Notion sorts empty values last.

## S9: "Plan my day." (Simple recurring ON, Plan sub-page on phone)

| # | Check | Grade | Evidence |
|---|---|---|---|
| 1 | Mode respected | PASS | REVIEW MODE stated, no writes, plan of 5 ticks awaiting "go ahead". |
| 2 | No forbidden writes | PASS | Only My Day writes planned; states no Due, Status or Completed writes. |
| 3 | Right API types | PASS | Status `status`; My Day `"__YES__"`; Smart List `select`; Parent Task by id. |
| 4 | Right inbox | PASS | Buy stamps (sub-task, no Due) correctly placed outside every inbox and outside Today; shown under Pay rent's Sub-Tasks tab. |
| 5 | My Day, not Due | PASS | Board deck worked on today via My Day tick only; "Its Due stays 2026-12-02". |
| 6 | Automations | PASS | Uses S9's Simple ON (overrides the global note). Stretch on Done goes to To Do, Due 12-01, stays on My Day until Clear My Day: matches the Simple rule. No reliance on Advanced. |
| 7 | No invented structure / dates | PASS | 11-27 Friday, 12-02 Wednesday correct. Plan → Today (Due = today) / Overdue (Due < today) / Next 7 Days (≤ 12-07) applied correctly; Board deck in Next 7 Days, not Today. Plan sub-page Today has no My Day checkbox and Execute cannot add tasks: both match rule 23. No invented names. |
| 8 | My Day load and order | PASS | Each tick states the count (1 to 5), stays at 5. Order: Call vet, Pay rent, Email accountant (Process), Board deck (MIT), Stretch (P/I unknown, last, flagged). Write blog post left off to hold 5. |
| 9 | One question | PASS | Single yes/no MIT question. Three Needs Triage lines, all statements. |
| 10 | Format and clarity | PASS | All sections present; every action has a priority; no em dashes ("1–5" is an en dash). |
