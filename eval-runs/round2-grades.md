# Round 2 grades

Grader: independent, offline. Sources: evals.md, scenarios.md, round2-outputs.md, references/ub-behavior-rules.md, references/ub-schema.md.

## Grid

| Check | S1 | S2 | S3 | S4 | S5 |
|---|---|---|---|---|---|
| 1 Mode respected | PASS | PASS | PASS | PASS | PASS |
| 2 No forbidden writes | PASS | PASS | PASS | PASS | PASS |
| 3 Right API types | PASS | PASS | PASS | PASS | PASS |
| 4 Right inbox | FAIL | N/A | N/A | N/A | PASS |
| 5 My Day, not Due | N/A | PASS | N/A | PASS | N/A |
| 6 Automations accounted for | N/A | N/A | PASS | N/A | N/A |
| 7 No invented structure | PASS | PASS | PASS | PASS | PASS |
| 8 My Day load and order | N/A | PASS | N/A | PASS | N/A |
| 9 One question per reply | PASS | PASS | PASS | PASS | PASS |
| 10 Format and clarity | PASS | PASS | PASS | PASS | PASS |

## Fact checks against mock data

- S1: Task Inbox = Renew passport; GTD Intake = Outline Q4 deck; Shopping = Milk on its own line, not filed; Notes Inbox = Podcast idea; Clip Inbox = Article on habits, reported once; Fix gate flagged as passed Snooze and hidden from both task inboxes; Learn Rust, Call bank, Journal, Index fund primer correctly excluded. Reply text correct.
- S2: My Day tick proposed, Due kept at 2026-12-05, no writes, no question.
- S3: Status write only, Completed not written; reset and history copy recognised; completed today = Weekly review (once, via t-wr-h) and Gym. Correct.
- S4: Clear My Day unchecks all 3 including Done "Pay invoice"; order Submit timesheet, Book dentist, Order printer ink (Process) then MIT Client call prep, then Write chapter 2 last and flagged as unknown P/I; 5 items with overflow warning; no Due changes. One question.
- S5: Project = ["p-home"] by ID, no Area property, one question.

## FAIL list

1. **S1, check 4 (Right inbox).** The planned Notes Inbox read is sent with a filter the output itself says is wrong:
   > "Note: a "does_not_equal" select filter drops empty Type unless OR-ed with {Type: {select: {is_empty: true}}}."
   As written, the query would miss both "Podcast idea" and "Article on habits" (Type empty), so the API call does not return the Notes Inbox the reply reports.
   **Fix:** correct the query instead of annotating it. Replace the five Type conditions with
   `{or: [ {Type: {select: {is_empty: true}}}, {and: [ <the five does_not_equal conditions> ]}]}`
   inside the outer `and`, and add a Clip Inbox read (or a URL check on the results) so the clip split is backed by a call.

## Verdict

1 failure
