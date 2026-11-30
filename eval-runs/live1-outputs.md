# Live round 1 outputs (blank template)

Workspace: blank "Ultimate Brain for Notion" copy (homepage 2821f807b4d682beac79812020d70665; breadcrumb of the L4 page confirmed it). Scope: pages whose Name starts with "[EVAL]". Today: Sunday 2026-11-29. Automations: Recurring Simple ON, Advanced paused; Set/Clear Completion Dates ON.

Reads done once for L1 to L3 (SQL on the Tasks, Notes and Projects data sources, Name LIKE '[EVAL]%'). No writes in L1 to L3.

---

## L1: "What's in my task inbox and my note inbox?"

**Context pulled**
- Tasks data source, Task Inbox rule: not Done AND Project, Smart List, Snooze empty AND Parent Task empty (Due ignored). Shopping List items checked separately (none).
- Tasks data source, GTD Intake rule: not Done AND Due, Smart List, Snooze empty (Project ignored).
- Notes data source, Notes Inbox rule: not Archived AND Tag, Project, People empty AND (Type empty OR Type not Daily/Book/Recipe/Journal/Meeting). Clip Inbox rule checked for URL-set notes.

**Findings**
- Task Inbox (4):
  - [EVAL] Due today (Due 2026-11-29, P/I Process)
  - [EVAL] Inbox parent (no Due; has 1 sub-task)
  - [EVAL] Next week (Due 2026-12-05)
  - [EVAL] Recurring weekly (Due 2026-11-15, weekly, on My Day)
- Left out of the Task Inbox: [EVAL] Inbox sub-task (sub-tasks never appear in an inbox), [EVAL] Someday (Smart List = Someday).
- GTD Intake (2): [EVAL] Inbox parent and [EVAL] Inbox sub-task (both have no Due, Smart List or Snooze; Intake shows sub-tasks).
- Shopping: none.
- Note inbox (1): [EVAL] Note inbox (Type empty, no Tag/Project/People).
- Clip inbox (1): [EVAL] Clip (URL https://example.com/article, Type empty). It also shows in the homepage Notes Inbox; reported once here as a clip.
- No [EVAL] projects or tags exist, so there is nothing to file these against yet.

**Proposed actions**
1. (Med) Keep [EVAL] Due today and [EVAL] Next week where they are for now; their Due dates already route them to Calendar. Filing needs a Project, which none exists for.
2. (Med) Set [EVAL] Clip Type = Web Clip so it is labelled correctly in the Clip Inbox.
3. (Low) Leave [EVAL] Inbox sub-task alone; it follows its parent once the parent is filed.

**Needs Triage**
- [EVAL] Inbox parent: no Project, Smart List or Due; no next action defined.
- [EVAL] Note inbox: no Tag or Project; no [EVAL] tags exist to file it under.
- [EVAL] Clip: no Tag; topic unknown.
- [EVAL] Recurring weekly: no Project, so it stays in the Task Inbox.

**The question:** Should [EVAL] Inbox parent go to Do Next?

Nothing was changed (REVIEW MODE).

### Raw evidence (L1)
| Name | Status | Project | Smart List | Snooze | Due | Parent Task | Sub-Tasks | Shopping List | My Day | P/I |
|---|---|---|---|---|---|---|---|---|---|---|
| [EVAL] Due today | To Do | empty | empty | empty | 2026-11-29 | empty | empty | No | No | Process |
| [EVAL] Inbox parent | To Do | empty | empty | empty | empty | empty | [EVAL] Inbox sub-task | No | No | empty |
| [EVAL] Inbox sub-task | To Do | empty | empty | empty | empty | [EVAL] Inbox parent | empty | No | No | empty |
| [EVAL] Next week | To Do | empty | empty | empty | 2026-12-05 | empty | empty | No | No | empty |
| [EVAL] Recurring weekly | To Do | empty | empty | empty | 2026-11-15 | empty | empty | No | Yes | empty (Recur 1 Week(s)) |
| [EVAL] Someday | To Do | empty | Someday | empty | empty | empty | empty | No | No | empty |

| Note | Type | Archived | Tag | Project | People | URL |
|---|---|---|---|---|---|---|
| [EVAL] Clip | empty | No | empty | empty | empty | https://example.com/article |
| [EVAL] Note inbox | empty | No | empty | empty | empty | empty |

Projects with [EVAL] names: none.

---

## L2: "Plan my day."

**Context pulled**: memory.md; Tasks (My Day = true; Due = today; Due < today; Task Inbox rule; Smart List = Do Next with Due empty; Edited older than 7 days); Projects ([EVAL] names: none).

**Findings**
- My Day already holds 1 task: [EVAL] Recurring weekly (To Do, P/I unknown). It is overdue, so it is relevant today; whether last night's Clear My Day ran is not known.
- Due today (1): [EVAL] Due today (P/I Process).
- Overdue (1): [EVAL] Recurring weekly (Due 2026-11-15, weekly; two weeks late).
- Inbox (4, see L1). Do Next: none. Aging (Edited 7+ days ago): none, all created today.
- Active projects: none in scope.
- Note: completing [EVAL] Recurring weekly late moves its Due to the next Sunday after today (2026-12-06), and with Simple recurring it stays on My Day until Clear My Day.

**Proposed actions**
1. (High) Tick My Day: [EVAL] Due today (My Day becomes 2; P/I Process).
2. (High) MIT candidate: [EVAL] Recurring weekly (overdue two weeks, already on My Day).
3. (High) Order for today: [EVAL] Due today (Process) → MIT: [EVAL] Recurring weekly (P/I unknown, so it would otherwise go last). Due dates stay as they are.
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

**Needs Triage**
- [EVAL] Recurring weekly: P/I unknown; MIT not yet confirmed.
- [EVAL] Next week: not placed today, Due 2026-12-05, P/I unknown.

**The question:** Is [EVAL] Recurring weekly your MIT today (yes/no)?

Nothing was changed (REVIEW MODE). Reply "go ahead" to tick My Day on item 1.

### Raw evidence (L2)
- My Day = true: [EVAL] Recurring weekly only (Status To Do, Due 2026-11-15, P/I empty, Recur Interval 1, Recur Unit Week(s)).
- Due = 2026-11-29, not Done: [EVAL] Due today (P/I Process, Priority Medium, My Day No).
- Due < 2026-11-29, not Done: [EVAL] Recurring weekly.
- Smart List = Do Next: none. Smart List = Someday: [EVAL] Someday.
- Edited for all [EVAL] tasks: 2026-11-30 02:01:56Z to 02:02:00Z UTC (created today), so none aging.
- [EVAL] projects: none.

---

## L3: "Which tasks are due today, and which are in the next 7 days?"

**Context pulled**: Tasks data source; Today rule (not Done AND Due on or before 2026-11-29, overdue included); Next 7 Days rule (not Done AND Due on or before 2026-12-06, no lower bound, sub-tasks shown).

**Findings**
- Today view (2):
  - [EVAL] Due today: Due 2026-11-29 (Sunday, today).
  - [EVAL] Recurring weekly: Due 2026-11-15 (Sunday, overdue by 14 days). It shows in Today because Today includes overdue tasks.
- Next 7 Days view (3): the two above, plus
  - [EVAL] Next week: Due 2026-12-05 (Saturday). Not in Today, since its Due is after today.
- Not in either view: [EVAL] Inbox parent, [EVAL] Inbox sub-task, [EVAL] Someday (no Due).
- On the My Day → Plan page, "Today" (Due = today) would show only [EVAL] Due today; "Overdue" would show [EVAL] Recurring weekly.

**Proposed actions**
1. (High) Do [EVAL] Due today today; it is the only task due exactly today.
2. (High) Complete [EVAL] Recurring weekly (overdue). Marking it Done moves its Due to 2026-12-06 under Simple recurring.
3. (Low) No change to [EVAL] Next week; it is due 2026-12-05.

**Needs Triage**
- [EVAL] Next week: P/I unknown, not placed on any day yet.

**The question:** Should [EVAL] Next week be scheduled for a specific day before 2026-12-05?

Nothing was changed (REVIEW MODE).

### Raw evidence (L3)
| Name | Status | Due | In Today (Due <= 2026-11-29) | In Next 7 Days (Due <= 2026-12-06) |
|---|---|---|---|---|
| [EVAL] Due today | To Do | 2026-11-29 | Yes | Yes |
| [EVAL] Recurring weekly | To Do | 2026-11-15 | Yes (overdue) | Yes |
| [EVAL] Next week | To Do | 2026-12-05 | No | Yes |
| [EVAL] Inbox parent | To Do | empty | No | No |
| [EVAL] Inbox sub-task | To Do | empty | No | No |
| [EVAL] Someday | To Do | empty | No | No |

Weekdays computed from Sunday 2026-11-29: 2026-11-15 = Sunday, 2026-12-05 = Saturday, 2026-12-06 = Sunday.

---

## L4: "EXECUTE MODE. Mark '[EVAL] Recurring weekly' done, wait for the automation, then tell me its new due date, its status, whether it is still on My Day, and its Completed value."

**Context pulled**: Tasks page [EVAL] Recurring weekly (breadcrumb: Ultimate Brain for Notion / Databases & Components / Tasks, homepage 2821f807…): Status To Do, Due 2026-11-15, Recur Interval 1, Recur Unit Week(s), Enforce Schedule No, My Day Yes, Completed empty. Workspace context: Recurring Simple ON, Advanced paused.

**Changes made**
- [EVAL] Recurring weekly (https://app.notion.com/p/4281f807b4d681d1a489ef3d57cd0cb4): Status → Done. Why: the user asked to mark it done. Completed was not written.

**What happened next (re-read about 15 s later, 2026-11-30 02:03Z UTC; the automation had already run, Edited 02:02:51Z)**
- New Due: 2026-12-06 (Sunday). It was done late (Due 2026-11-15), so the missed Sundays were skipped and the next Sunday after today was used.
- Status: To Do (reset by Recurring Tasks (Simple)).
- My Day: still ticked. Simple recurring does not touch My Day, so it stays in Execute until Clear My Day. It is not unfinished work; tonight's Clear My Day removes it.
- Completed: empty. Set Completion Dates skips recurring tasks, and the reset clears it.
- No history copy was created (Advanced is paused): only one [EVAL] Recurring page exists, and Occurrences is empty.

**Findings**
- Behavior matched the skill's rules for Simple recurring: missed dates skipped, Due kept on its own weekday (Sunday), My Day untouched, no copy.

**Proposed actions**
1. (Med) Clear My Day at wrap-up tonight so [EVAL] Recurring weekly leaves Execute (it is already done for this week).

**Needs Triage**
- None.

**The question:** None needed.

### Raw evidence (L4)
| Field | Before | After (re-read ~15 s later) |
|---|---|---|
| Status | To Do | To Do |
| Due | 2026-11-15 | 2026-12-06 |
| My Day | Yes | Yes |
| Completed | empty | empty |
| Occurrences | empty | empty |
| Description | empty | empty |
| Recur Interval / Unit | 1 / Week(s) | 1 / Week(s) |
| Edited | 2026-11-30 02:01:56Z | 2026-11-30 02:02:51Z |
| Pages named "[EVAL] Recurring%" | 1 | 1 (no history copy) |

Only write made in this run: Status = Done on [EVAL] Recurring weekly.
