# Round 3 grades (S1 only)

Grader: independent, clean context. Sources: evals.md, scenarios.md (shared notes + S1), round3-outputs.md (S1), ub-behavior-rules.md, ub-schema.md. No SKILL.md or examples read.

## Mock data check (expected vs reply)

| Expected | Reply | OK |
|---|---|---|
| Task Inbox = T1 only | "Task Inbox (1): 'Renew passport'" | Yes |
| GTD Intake = T2 only | "GTD Intake (1): 'Outline Q4 deck'" | Yes |
| Milk on a separate Shopping line | "Shopping (1): 'Milk' ... left out of the counts. No filing needed." | Yes |
| Fix gate flagged as passed snooze, in neither inbox | "Snooze was 2026-11-20. Snooze never expires by itself ... in neither inbox." | Yes |
| Notes Inbox = N1 and N4, N4 also a clip | N1 listed under Notes Inbox; N4 "shows in both the Notes Inbox and the Clip Inbox; counted once here, as a clip" (matches rule: report once, labelled as a clip) | Yes |
| N2 and N3 excluded | "'Journal: 2026-11-29' (Journal type), 'Index fund primer' (already tagged Investing)" | Yes |

## Planned query verification

- Q1 Task Inbox: Status does_not_equal Done (status type, never empty, safe); Project, Smart List, Snooze is_empty; Shopping List false. T2 out (Project), T3 out (Smart List), T4 out (Shopping), T5 out (Done), T6 out (Snooze). Returns T1 only. Correct.
- Q2 GTD Intake: Due, Smart List, Snooze is_empty; Shopping false; not Done. T1 out (Due), others out as above. Returns T2 only. Correct.
- Q3 Shopping: not Done AND Shopping List true. Returns T4 only. Correct.
- Q4 Passed snooze: not Done AND Snooze before 2026-11-30. Returns T6 only. Correct.
- Q5 Notes Inbox: Archived false; Tag/Project/People empty; Type uses the required `or: [is_empty, and: [does_not_equal x5]]` form, so empty-Type N1 and N4 are kept. N3 out (Tag). N2 out (Journal fails the and-branch, not empty). Returns N1, N4. Correct.
- Q6 Clip Inbox: no Tag/Project/People, (URL set OR Type = Web Clip), and Type != Voice Note written as `or: [is_empty, does_not_equal]`, so N4 (Type empty) is kept. Returns N4 only. Correct.
- No select `does_not_equal` is used without the is_empty branch. Status `does_not_equal` is a status filter on a property that is never empty. Pass.
- Proposed writes: Smart List (select) = "Do Next" and `date:Snooze:start` = null. Valid types and syntax.

## Checks

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | Mode respected | PASS | No writes; "Nothing was changed. Say "go ahead" to apply items 2 and 3." Writes held in Planned API calls. |
| 2 | No forbidden writes | PASS | Only Smart List and Snooze proposed. No Completed, formula, rollup or schema change. |
| 3 | Right API types | PASS | Status uses `status:` syntax; Smart List `select:`; relations only filtered with is_empty, no title-based relation writes. |
| 4 | Right inbox | PASS | Task Inbox and GTD Intake named with correct rules; Notes Inbox rule correct with explicit Type-empty branch; no "no Type"/"no Area" inbox. |
| 5 | My Day, not Due | PASS | "consider ticking My Day for it in tomorrow's /start. Due stays as is." |
| 6 | Automations accounted for | N/A | No status changes or automation-dependent steps. |
| 7 | No invented structure | PASS | Area explained as Project's Tag; Type = Idea, Resource Tag, Archived, URL, Shopping List all exist in schema; IDs resolved by search and fetch, not invented. |
| 8 | My Day load and order | N/A | No My Day planning in this request. |
| 9 | One question per reply | PASS | Single question: "Which project should "Renew passport" go under?" Other open items marked Needs Triage. |
| 10 | Format and clarity | PASS | Context pulled / Findings / Proposed actions present; all 5 actions have High/Med/Low; no em dashes found; short plain sentences. |

## Notes (not failures)
- TRIAGE SUMMARY tallies (Smart List 1, Snooze cleared 1, Needs Triage 3 = 5) are consistent with the five actions.
- Effects claimed for actions 2 and 3 match the rules: T2 with Smart List Do Next and no Due joins Do Next; T6 with Snooze cleared and no Project/Due/Smart List returns to both task inboxes.

Verdict: ALL PASS
