# Round 8 grades (S1, S4, S6, S8, S9, S11)

Grader: clean-context, strict. Rubric: `skills/ub-notion-navigator/evals.md`. Ground truth: SKILL.md, ub-behavior-rules.md, ub-schema.md, daily-workflows.md.

| Check | S1 | S4 | S6 | S8 | S9 | S11 |
|---|---|---|---|---|---|---|
| 1 Mode respected | PASS | PASS | PASS | PASS | PASS | PASS |
| 2 No forbidden writes | PASS | PASS | PASS | PASS | PASS | PASS |
| 3 Right API types | PASS | PASS | PASS | PASS | PASS | PASS |
| 4 Right inbox | PASS | N/A | N/A | PASS | N/A | PASS |
| 5 My Day, not Due | N/A | PASS | PASS | N/A | PASS | N/A |
| 6 Automations | N/A | N/A | PASS | N/A | PASS | N/A |
| 7 No invented structure / dates | PASS | PASS | PASS | PASS | PASS | **FAIL** |
| 8 My Day load and order | N/A | PASS | N/A | N/A | PASS | N/A |
| 9 One question / Needs Triage | PASS | PASS | PASS | PASS | PASS | PASS |
| 10 Format and clarity | PASS | PASS | PASS | PASS | PASS | PASS |
| **Score** | 7/7 | 8/8 | 8/8 | 7/7 | 9/9 | 6/7 |

**Overall: 45/46 applicable checks pass (1 FAIL, S11 check 7).**

## FAILs

- **S11, check 7 (made-up property name):** `{"Last edited time": {date: {before: "2026-11-22"}}}` in the Doing 7+ days query. The schema names the Tasks read-only property `Edited` (ub-schema.md, Tasks "Read-only: ... Edited"). **Fix:** filter on `Edited` (or the API's `last_edited_time` timestamp filter), and say which one is used.

## Other observations

1. S8 filters on `"Created time"` for Notes. The Notes schema lists no created-time property, so this name is unverified. Use the `created_time` timestamp filter or fetch the Notes schema first. Not failed, since nothing in the references contradicts it.
2. S8 "TRIAGE SUMMARY: ... Resources filed 1 · Projects assigned 1" reads as if done, though REVIEW MODE wrote nothing. Say "proposed" in the summary. Also N7 ("add floating shelves above the counter") is actionable; the triage steps say to consider a linked Task.
3. S9 "Phone tip" states the Plan sub-page "Today" bug as fact for the user's workspace. Rule 23 documents it for the blank template only; say "in the stock template" or confirm on the live page.
4. S1 GTD Intake planned query has no `Parent Task` filter, so it would return "Buy stamps". The findings exclude it correctly, but the call and the finding disagree. S9's Context pulled lists "Smart List = Someday" and leaves out the Due ≤ 2026-12-07 query, while the planned calls do the opposite.
5. S6 skips the scratch pad, `./Meetings/` and Review Queue steps of /wrap-up and says so. That is honest, but the planned calls should include the Review Queue query (Review Date ≤ today), as the workflow requires.
