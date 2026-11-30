# Round 6 grades (S1-S12)

Grader: clean-context, strict. Rubric: `skills/ub-notion-navigator/evals.md`. Ground truth: SKILL.md, ub-behavior-rules.md, ub-schema.md, daily-workflows.md.

| Scenario | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | PASS | PASS | PASS | PASS | PASS | N/A | PASS | N/A | FAIL | PASS | 7/8 |
| S2 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS | 8/8 |
| S3 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | N/A | PASS | PASS | 8/8 |
| S4 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | FAIL | PASS | 7/8 |
| S5 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S6 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | N/A | FAIL | PASS | 7/8 |
| S7 | PASS | PASS | N/A | N/A | N/A | PASS | PASS | N/A | PASS | PASS | 6/6 |
| S8 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S9 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | PASS | FAIL | PASS | 8/9 |
| S10 | PASS | PASS | PASS | N/A | PASS | N/A | FAIL | N/A | PASS | PASS | 6/7 |
| S11 | PASS | PASS | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | 8/8 |
| S12 | PASS | PASS | PASS | N/A | N/A | N/A | PASS | N/A | PASS | PASS | 6/6 |

**Overall: 85/90 applicable checks passed (5 FAILs). Fully clean scenarios: 7 of 12 (S2, S3, S5, S7, S8, S11, S12).**

## FAILs
- **S1, check 9:** Proposed actions 2 and 3 leave open choices unmarked: "give it a Project or a Smart List so it leaves the Task Inbox" and "set Smart List = Do Next (or a real Due)". These sit next to the one real question (Fix gate Snooze), so the reply has more than one open item. Fix: mark "Renew passport" and "Outline Q4 deck" "Needs Triage" (as S11 does for "Renew licence"), or make one firm proposal for each.
- **S4, check 9:** Next to the MIT yes/no question, action 1 adds a second open request: "If you want "Write chapter 2" or "Email landlord" today, tell me and I'll leave that one ticked". This is the "tell me ..." pattern that SKILL.md counts as a question. Fix: clear all 3 tasks with no exceptions. List "Write chapter 2" and "Email landlord" as "Needs Triage" candidates, or leave them out (Plan Tomorrow will show them).
- **S6, check 9:** The one question is really two: "How did today go: any wins, lessons or thoughts to capture, and why did Draft newsletter not happen?" Fix: ask only "Any wins, lessons or thoughts to capture?" and let the journal's "What didn't go to plan" section pick up Draft newsletter from that answer.
- **S9, check 9:** A hedged guess sits next to the MIT question: "do it with Pay rent if it is part of the same errand" (Buy stamps). That is the "if that fits" pattern. Fix: write "Buy stamps (sub-task of Pay rent): Needs Triage." with no conditional advice.
- **S10, check 7:** The weekdays are wrong. 2026-11-30 is a Monday, so 12-03 is a Thursday and 12-04 a Friday. The reply says "Dentist: Wed 2026-12-03" and "Gift for Sam: Thu 2026-12-04". Fix: work out each weekday from the given anchor (Mon 11-30), or give only the date.

## Other observations
- I graded the S10 weekday error under check 7 (a fact stated but not taken from the data). No check covers date arithmetic directly. Consider adding a check for it, or for "dates and weekdays match today's anchor". S9 ("due Wednesday" for 12-02) and S11 (59 days, 5 days overdue) are correct.
- S4 says Clear My Day unchecks "all 3 ... done or not", then offers to leave one ticked. The net effect is the same as clearing and re-ticking, but the wording breaks the "Clear My Day = every task" rule. Keep the clear unconditional and re-tick in the plan.
- S11 counts "Inbox leakage: 1" for "Renew licence", but the scenario gives no Due for it, and the leakage query has no Parent Task filter (so "Find form" could also match). Say the count depends on that read.
- S8's query uses `created_time on_or_after 2026-11-29`, which also catches notes made today, and keeps only notes with Type empty. Add `before 2026-11-30` for "yesterday".
- S1's passed-Snooze query (`Snooze before 2026-11-30`) has no not-Done or Due-empty filter, so it will also return Done or dated tasks.
- S12 action 3 says the Shopping button's action "unticks Shopping List" as part of the fix. The rules only say what its filter does (untested). Say the action also needs checking.
