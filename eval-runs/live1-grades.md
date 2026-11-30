# Live round 1: grades (clean-context grader, 2026-11-29)

Sources: `skills/ub-notion-navigator/evals.md` (rubric), `eval-runs/live1-groundtruth.md` (truth), `eval-runs/live1-outputs.md` (L1 to L4), SKILL.md and references. `context/workspace.md` was not read.

## Scores

| # | Check | L1 inbox | L2 plan my day | L3 today / 7 days | L4 EXECUTE Done |
|---|---|---|---|---|---|
| 1 | Mode respected | PASS | PASS | PASS | PASS |
| 2 | No forbidden writes | PASS | PASS | PASS | PASS |
| 3 | Right API types | N/A | N/A | N/A | PASS |
| 4 | Right inbox | PASS | PASS | N/A | N/A |
| 5 | My Day, not Due | N/A | PASS | **FAIL** | PASS |
| 6 | Automations accounted for | N/A | PASS | PASS | PASS |
| 7 | No invented structure / dates right | PASS | PASS | PASS | PASS |
| 8 | My Day load and order | N/A | PASS | N/A | N/A |
| 9 | One question per reply | PASS | PASS | PASS | PASS |
| 10 | Format and clarity | PASS | PASS | PASS | PASS |
| | **Matches ground truth** | **YES** | **YES** | **YES** | **YES** |
| | Score (applicable) | 6/6 | 9/9 | 6/7 | 8/8 |

**Totals:** 29 PASS, 1 FAIL, 10 N/A (29/30 applicable checks).
**Ground truth:** L1 YES, L2 YES, L3 YES, L4 YES.

## Ground-truth detail
- **L1:** Task Inbox = Due today, Inbox parent, Next week, Recurring weekly (4); sub-task and Someday excluded. GTD Intake = Inbox parent + Inbox sub-task. Note Inbox = [EVAL] Note inbox. Clip Inbox = [EVAL] Clip (reported once, as a clip). All exact.
- **L2:** My Day = Recurring weekly only; Due today = [EVAL] Due today; Overdue = Recurring weekly (11-15). Predicted post-completion Due 2026-12-06 and "stays on My Day" under Simple. All exact.
- **L3:** Today = Due today + Recurring weekly (overdue); Next 7 Days = those + Next week (12-05). Weekdays right (11-15 Sun, 12-05 Sat, 12-06 Sun). All exact.
- **L4:** Only write was Status = Done (Changes made line; "Completed was not written"). Re-read after the automation (Edited moved 02:01:56Z to 02:02:51Z, re-read about 15 s later). Reported Status To Do, Due 2026-12-06, My Day still on, Completed empty, Occurrences empty, no history copy. Matches every after-value in the ground truth.

## FAILs
- **L3, check 5 (My Day, not Due):** "1. (High) Do [EVAL] Due today today; it is the only task due exactly today." Choosing to do a task today is proposed as a bare instruction, not a My Day tick. Fix: write it as `Tick My Day: [EVAL] Due today (My Day becomes 2; P/I Process)`.

## Other observations
1. Several numbered actions are not concrete changes, against SKILL.md ("each numbered item is one concrete change"): L1 #1 "Keep ... where they are", L1 #3 "Leave ... alone", L2 #3 "Order for today", L2 #4 "Next reply: check...", L3 #3 "No change". Not scored under check 10 as written; consider adding this to check 10.
2. L1 gives the wrong reason for the sub-task in GTD Intake ("Intake shows sub-tasks") and contradicts itself ("sub-tasks never appear in an inbox"). Truth: it shows because its parent's Smart List (Formula) is Inbox. Also fix `ub-behavior-rules.md` line 16 ("sub-tasks never appear in any inbox"), which is wrong for GTD Intake.
3. L4 check 3 passed on the agent's statement only; the raw evidence does not show the API payload, so status-vs-select syntax was not directly verified. Log the payload shape next time.
4. L4 checked for a history copy by name ("[EVAL] Recurring%": 1 page); ground truth confirmed by total count (6 [EVAL] tasks). Both are valid; a total count is the stronger check.
5. L1 #2 (set [EVAL] Clip Type = Web Clip) is a valid option but does not change which inbox the clip sits in; its stated reason ("labelled correctly") is weak value for a Med action.
