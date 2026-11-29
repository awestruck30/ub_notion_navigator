# Example: marking a recurring task Done from an outside tool

**User:** I did my weekly review on the reMarkable. Mark "Weekly review" done in Notion. (EXECUTE MODE)

**Context pulled**: Tasks page "Weekly review": Recur Interval 1, Recur Unit Week(s), Due 2026-11-29, My Day = true. Workspace notes say Recurring Advanced is on.

**Changes made**
1. Set Status = Done (status-type update). Completed was not written; automation handles it.

**What happened next (checked 10 s later)**
- The same page is back at To Do with Due 2026-12-06 and My Day unchecked. This is expected.
- A new page "Weekly review" with Status Done, Due 2026-11-29 and Occurrences → original appeared. It is the history copy, **not a new task**, and should not be imported into the planner.
- The copy kept My Day = true, so it shows in Execute → Done until Clear My Day.

Change log: Weekly review (link) — Status Done, 2026-11-29 18:02.
