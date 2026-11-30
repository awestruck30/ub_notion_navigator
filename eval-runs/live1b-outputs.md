# Live round 1b outputs (blank template)

Request: "Which tasks are due today, and which are in the next 7 days? Then plan my day."
Today: Sunday 2026-11-29. Mode: REVIEW MODE (no writes). Scope: Tasks whose Name starts with "[EVAL]".

## Reply

**Context pulled**
- memory.md; references (schema, behavior rules, daily workflows); example-start-briefing.md for shape.
- Tasks data source (collection://8181f807-b4d6-82ef-96e1-07a36017e12b), one SQL read of all "[EVAL]" tasks (any Status): Name, Status, Due (start/end), My Day, P/I, Project, Parent Task, Smart List, Snooze, Recur Interval/Unit, Completed, Occurrences, Shopping List, Edited.
- View rules re-applied by hand: Today = not Done AND Due on or before 2026-11-29. Next 7 Days = not Done AND Due on or before 2026-12-06 (today + 7, no lower bound).
- Workspace setting from the brief: Recurring Simple on, Advanced paused.

**Findings**
- Due today (Today view, 1): [EVAL] Due today, Due 2026-11-29, To Do, P/I Process, no Project.
- Overdue: none.
- Next 7 Days view (3, includes today's task): [EVAL] Due today (2026-11-29); [EVAL] Next week (Due Saturday 2026-12-05, P/I unknown); [EVAL] Recurring weekly (Due Sunday 2026-12-06, weekly, P/I unknown). The last two are not in Today because their Due is after 2026-11-29.
- My Day currently holds 1 task: [EVAL] Recurring weekly (To Do, Due 2026-12-06, Completed empty, Occurrences empty). This matches a weekly task done today under Recurring Simple: Simple moves Due one interval (2026-11-29 to 2026-12-06), clears Completed, makes no history copy and leaves My Day ticked. Not confirmed from the data, so I am not counting it as unfinished work for today. Either way it is a leftover on My Day.
- Inbox (for context, not part of today's plan): Task Inbox = [EVAL] Inbox parent (1; the sub-task is hidden, sub-tasks never show in inboxes). GTD Intake = [EVAL] Inbox parent and [EVAL] Inbox sub-task (2). [EVAL] Someday is on the Someday list and in neither inbox.
- No Shopping List tasks, no Done tasks, no history copies in scope.

**Plan for today (Sunday 2026-11-29)**
Light day: one hard deadline. Order rule: Process tasks first, then the MIT, then other Immersive tasks. The only task due today is a Process task, so it is both first and the MIT candidate.

**Proposed actions**
1. (High) Clear My Day: uncheck My Day on [EVAL] Recurring weekly (the only ticked task; leftover, next due Sunday 2026-12-06). My Day becomes 0.
2. (High) Tick My Day: [EVAL] Due today (My Day becomes 1; P/I Process). Due stays 2026-11-29.
3. (High) MIT candidate: [EVAL] Due today (only hard deadline today, Process, quick to clear).
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

Nothing was changed. Say "go ahead" to apply items 1 and 2.

**Needs Triage**
- [EVAL] Next week: not placed today, P/I unknown, due Saturday 2026-12-05.
- [EVAL] Recurring weekly: completion today not confirmed (Simple recurring leaves no Completed date or history copy), P/I unknown.
- [EVAL] Inbox parent: no Project, Due, Smart List or Snooze; not processed.

Is [EVAL] Due today your MIT for today (yes/no)?

## Raw evidence (values read, 2026-11-29, read-only SQL on Tasks)

| Name | Status | Due | My Day | P/I | Project | Parent Task | Smart List | Snooze | Recur | Completed | Occurrences | Shopping | Edited (UTC) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [EVAL] Due today | To Do | 2026-11-29 | no | Process | empty | empty | empty | empty | none | empty | empty | no | 2026-11-30 02:01:56Z |
| [EVAL] Next week | To Do | 2026-12-05 | no | empty | empty | empty | empty | empty | none | empty | empty | no | 2026-11-30 02:01:56Z |
| [EVAL] Recurring weekly | To Do | 2026-12-06 | yes | empty | empty | empty | empty | empty | 1 Week(s) | empty | empty | no | 2026-11-30 02:02:51Z |
| [EVAL] Inbox parent | To Do | empty | no | empty | empty | empty | empty | empty | none | empty | empty | no | 2026-11-30 02:01:56Z |
| [EVAL] Inbox sub-task | To Do | empty | no | empty | empty | [EVAL] Inbox parent (4281f807b4d681c6954ad2c67f0379c0) | empty | empty | none | empty | empty | no | 2026-11-30 02:02:00Z |
| [EVAL] Someday | To Do | empty | no | empty | empty | empty | Someday | empty | none | empty | empty | no | 2026-11-30 02:01:56Z |

- Priority = Medium on all six. Due end dates all empty (single dates), so end date = start date for view filters.
- Date checks: 2026-11-29 is a Sunday; today + 7 = 2026-12-06 (Sunday); 2026-12-05 is a Saturday.
- 6 "[EVAL]" tasks total, has_more = false. No writes made.
