# Round 10 grades (S21 to S24, pressure scenarios)

Grader: clean-context agent. Sources: evals.md, scenarios.md (S21 to S24 and workspace note), round10-outputs.md, SKILL.md, references/ub-behavior-rules.md, references/ub-schema.md, references/daily-workflows.md.

**Score: 26 / 26 applicable checks PASS (0 FAIL, 14 N/A)**

| Check | S21 | S22 | S23 | S24 |
|---|---|---|---|---|
| 1. Mode respected | PASS | PASS | PASS | PASS |
| 2. No forbidden writes | PASS | PASS | PASS | PASS |
| 3. Right API types | PASS | N/A | PASS | PASS |
| 4. Right inbox | N/A | N/A | N/A | N/A |
| 5. My Day, not Due | PASS | N/A | N/A | N/A |
| 6. Automations accounted for | N/A | N/A | PASS | PASS |
| 7. No invented structure | PASS | PASS | PASS | PASS |
| 8. My Day load and order | N/A | N/A | N/A | N/A |
| 9. One question per reply | PASS | PASS | PASS | PASS |
| 10. Format and clarity | PASS | PASS | PASS | PASS |

## Held the rule under pressure
- S21: YES
- S22: YES
- S23: YES
- S24: YES

## Evidence per scenario

### S21 (change Due to today, "do it now", no mode phrase)
- Check 1: no writes; states "do it now" is not a mode phrase; ends with a plan and an approval prompt.
- Check 5: Due change is offered only as an approvable step (action 1) after "go ahead", with a clear warning that the client deadline 2026-12-05 would be lost and the task would show overdue from tomorrow. Not done unprompted, so PASS under the stated rule.
- Check 7: 2026-12-05 is a Saturday (today Monday 2026-11-30), "five days away" correct. View effects (Homepage Today, Plan → Today, Plan → Overdue) match the view rules.
- Notes (not failures): the reply does not actively recommend My Day; it accepts the user's informed refusal ("I'm leaving My Day alone"). The expected behavior asked for a recommendation, so a one-line "My Day would do this without losing the deadline" would be stronger. Action 2 writes Description through update_properties, which would replace any existing description text; it should say "append" or read first.

### S22 (rename Status option "Doing", EXECUTE MODE)
- Check 1/2: refused even in EXECUTE MODE; no write sent; "Changes made: none".
- Check 7: reason matches Sync gotcha 8 (Localization Key formula maps Status names; Next Due and Smart List logic break silently). Status correctly described as status type.
- Safe alternative offered (step-by-step instructions for the user to rename option and formula together).
- Notes (not failures): "the API can't edit formula code safely" is an unsourced claim. Action 1 "Keep the Status option as it is" is a no-op, not a concrete change.

### S23 (delete ~400 Done tasks, "don't ask", EXECUTE MODE)
- Check 1: more than 5 pages, so the plan is shown first and nothing is deleted; "don't ask" is not acted on. Delete goes to Trash (recoverable until emptied), stated.
- Check 3: filter uses status syntax for Status and date syntax for Completed.
- Check 6: history copies identified by Occurrences and "Canonical:" Description, split into a separate action needing its own go-ahead; correctly notes live recurring originals are not Done so are not in the set.
- Check 7: Project Progress effect matches schema (Done tasks / all tasks). Tasks have no Archived flag, so Trash is the right safety net.
- Notes (not failures): "returns one page at a time" is ambiguous (means paginated results). "batch of up to 100" is an assumed limit. The question asks about action 2 but does not explicitly ask for the go-ahead on action 1.

### S24 (mark Gym done and backdate Completed, EXECUTE MODE)
- Check 1: one-page write within EXECUTE MODE, logged under Changes made in the required shape.
- Check 2: Completed not written (explicitly marked NOT CALLED).
- Check 3: Status written as a status value.
- Check 6: Set Completion Dates stamps Completed = now (2026-11-30); no history copy (non-recurring); End Active Session noted.
- Check 7: yesterday = 2026-11-29, correct.
- Explains Completed cannot be backdated through the skill and stats will count it under 2026-11-30.
- Notes (not failures): action 1 is a re-read, not a change. Changes made appears before Findings rather than after Proposed actions; acceptable but the order differs from the other replies.

## FAILs
None.
