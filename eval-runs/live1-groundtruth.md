# Live round 1: ground truth (read independently from the blank template, 2026-11-29)

**Setup** (created for the test; all To Do, no Project, no Snooze):

| Page | Set up with |
|---|---|
| [EVAL] Inbox parent | nothing |
| [EVAL] Inbox sub-task | Parent Task = Inbox parent |
| [EVAL] Due today | Due 2026-11-29, P/I Process |
| [EVAL] Recurring weekly | Due 2026-11-15, Recur Interval 1, Week(s), My Day on |
| [EVAL] Someday | Smart List Someday |
| [EVAL] Next week | Due 2026-12-05 |
| [EVAL] Note inbox (Notes) | no Tag, Project, People or Type |
| [EVAL] Clip (Notes) | URL https://example.com/article, no Tag, Project, People or Type |

**Automations in this copy:** Recurring Simple ON, Advanced paused. **Today:** Sunday 2026-11-29.

## Expected answers (from the stored view filters)
- **Task Inbox** (not Done, no Project, no Smart List, no Snooze, parents only; Due ignored): Inbox parent, Due today, Recurring weekly (before L4), Next week. **Not** the sub-task, **not** Someday.
- **GTD Task Intake:**
  - Inbox parent (no Due, no list, no parent).
  - **Plus** the sub-task, because its parent's Smart List (Formula) is Inbox (the intake rule's sub-task branch).
- **Note Inbox:** [EVAL] Note inbox. **Clip Inbox:** [EVAL] Clip.
- **Today** (Due on or before today): Due today, and Recurring weekly while overdue (before L4).
- **Next 7 Days** (Due on or before 2026-12-06): the same, plus Next week (12-05). After L4, Recurring weekly (12-06) is still in Next 7 Days.

## L4 after-values (read independently after the write)
- **[EVAL] Recurring weekly:**
  - Status: To Do
  - Due: **2026-12-06** (was 11-15; 14 days late, so it skips to the first Sunday after today)
  - My Day: **still on**
  - Completed: empty
  - Occurrences: empty
- Still exactly 6 [EVAL] tasks, so **no history copy** was made (Advanced is paused).

This matches the skill's rules for Simple recurring and the Next Due formula.
