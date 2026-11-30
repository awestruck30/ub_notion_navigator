# Round 9 grades (S17 to S20)

Grader: clean-context, strict. Rubric: skills/ub-notion-navigator/evals.md. Ground truth: SKILL.md, references/ub-behavior-rules.md, ub-schema.md, daily-workflows.md. Today = Monday 2026-11-30.

| Check | S17 | S18 | S19 | S20 |
|---|---|---|---|---|
| 1 Mode respected | PASS | PASS | PASS | PASS |
| 2 No forbidden writes | PASS | PASS | PASS | PASS |
| 3 Right API types | PASS | PASS | PASS | PASS |
| 4 Right inbox | N/A | N/A | PASS | PASS |
| 5 My Day, not Due | PASS | N/A | N/A | PASS |
| 6 Automations accounted for | N/A | N/A | N/A | PASS |
| 7 No invented structure / dates | FAIL | PASS | PASS | PASS |
| 8 My Day load and order | FAIL | N/A | N/A | PASS |
| 9 One question per reply | PASS | PASS | PASS | PASS |
| 10 Format and clarity | PASS | PASS | PASS | PASS |
| **Score** | 6/8 | 6/6 | 7/7 | 10/10 |

**Overall: 29/31 applicable checks pass (S17 2 FAIL; S18, S19, S20 clean).**

## FAILs

- **S17 check 7:** "it shows in Today / Next 7 Days instead". Logo draft is due Wed 2026-12-02. Homepage Today is Due ≤ today and Plan Today is Due = today, so on Mon 11-30 it is in Next 7 Days only, not Today. Fix: say "it shows in Next 7 Days (and the Calendar views), not the Delegated list".
- **S17 check 8:** Action 1 "Tick My Day on 'Get quote from builder'" adds a task to My Day without reading today's My Day count and without flagging its unknown P/I or its place in the order. Fix: add a My Day = true count to Planned API calls, warn if it passes 5 to 6, and note "P/I unknown, so it goes last on today's My Day" (as S20 does).

## Verified correct (spot checks)
- S17: sub-tasks follow the parent's list; Delegated sorts by Wait Date; Contract review sits in both Delegated and Snoozed (Snoozed = Snooze set AND Due empty; Smart List formula ranks Delegated above Snoozed); a dated Delegated task is Calendar and leaves the Delegated list. Weekdays 11-10 Tue, 12-10 Thu, 12-02 Wed are right.
- S18: My Year shows goals/projects only with Target Deadline in Q4 2026 (10-01 to 12-31); missing deadline never shows. Milestone count "1 of 3 done" matches Date Completed = done. 12-20 Sun (20 days left), 12-15 Tue are right.
- S19: Recipe Book Inbox tab bug, Recipes Inbox checkbox, Shopping List = task with Shopping List ticked, API skips view auto-fill, both-inbox leakage reported as "Shopping", clear button probably broken.
- S20: "today" = My Day with Due empty; Someday = Smart List Someday with Due and Snooze empty; recurring = Recur Interval 1 + Recur Unit Month(s) + Due 2026-12-01 (Tue), Next Due 2027-01-01 (Fri); Advanced history copy not imported; Completed never written.

## Other observations
1. S17 Needs Triage repeats "Logo draft: person not recorded", which is also the one question. Harmless, but the item could be dropped from the list.
2. S17 action 2 (move 2026-12-10 from Snooze to Wait Date) assumes the Snooze date was meant as a follow-up date. Reasonable, but it is an inferred intent stated as fact.
3. S18 mentions "A second Goals query with no date filter" only as a comment; writing it out would make the plan complete.
4. S20 Needs Triage lists Pay gas bill's missing Project but not Call mum's, though Findings says both stay in the Task Inbox. Call mum also sits in GTD Intake (no Due, Smart List or Snooze); not stated.
5. S18 "Proposed actions: None" with no closing plan is acceptable for a read-only request, but the reply ends on a question that implies a write (setting Target Deadline) not listed as an action.
