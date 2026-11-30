# Live round 2 outputs (blank template)

Run date: Sunday 2026-11-29 (local time zone UTC-06:00; Notion stores times in UTC, so 2026-11-30T02:2xZ = 2026-11-29 20:2x local).
Workspace: blank UB template, homepage 2821f807b4d682beac79812020d70665 (every page read had this homepage in its breadcrumb).
Scope: pages whose Name starts with "[EVAL]". Pages without that prefix were seen in view results but not used or written.
Tooling note: Notion's Query Data Source allowance for SQL/rows mode ran out after the first SQL query (a Notion-side limit that resets within 60 minutes). All later reads used view mode (saved database views) and page fetches.

---

## L5: "Which tasks are in my active projects, and which projects are only planned?"

### Reply

**Context pulled**
- Projects data source (SQL, Name starts "[EVAL]"): 2 projects.
- Tasks source database, "Active" view (not Done, parents and sub-tasks): 4 [EVAL] tasks. "Complete" view: 0 rows.
- Page fetches of both project pages and both project tasks.
- Active rule applied: project Status in the In-progress group (Doing, Ongoing) and not Archived. Planned and On Hold projects hide their tasks from Active Projects views.

**Findings**
- Active projects (1): [EVAL] Doing proj (Status Doing, Archived unchecked, no Tag, no Target Deadline).
  - [EVAL] Task in Doing proj: To Do, no Due, My Day unchecked, P/I empty. This is the only task in an active project, so it shows in the Active Projects views.
- Only planned (1): [EVAL] Planned proj (Status Planned, Archived unchecked, no Tag, no Target Deadline).
  - [EVAL] Task in Planned proj: To Do, no Due, My Day unchecked. Hidden from Active Projects views while the project is Planned; still visible in its project page and in views that ignore project status (GTD Intake, because Due, Smart List and Snooze are empty).
- Not in any project (2): [EVAL] One-off (My Day ticked, P/I Process) and [EVAL] Leftover on My Day (My Day ticked, P/I Immersive). Both sit in the Task Inbox (no Project, Smart List or Snooze).
- Neither project has a Tag, so none of these tasks has an Area.

**Proposed actions**
1. (Low) No write needed to answer this; nothing was changed.

**Needs Triage**
- [EVAL] Planned proj: start date unknown, so its task stays out of Active Projects views
- [EVAL] Doing proj: no Tag, so its task has no Area
- [EVAL] Planned proj: no Tag, so its task has no Area

Should [EVAL] Planned proj move from Planned to Doing now?

### Raw evidence
- [EVAL] Doing proj (https://app.notion.com/4281f807b4d68131b423c316c16f9cc1): Status Doing; Archived __NO__; Tag null; Tasks = [4281f807b4d6819e8251d544284ac810]; Notes = [4281f807b4d681e09506d18d9c2afa0f]; Target Deadline null; Completed null; Edited 2026-11-30 02:24:05Z.
- [EVAL] Planned proj (https://app.notion.com/4281f807b4d6813580a5fde8e2bbe006): Status Planned; Archived __NO__; Tag null; Tasks = [4281f807b4d681b19439c56b9c29aeb0]; Notes null; Target Deadline null; Completed null.
- [EVAL] Task in Doing proj (4281f807b4d6819e8251d544284ac810): Status To Do; Project = Doing proj; My Day __NO__; Due empty; Priority Medium; P/I empty.
- [EVAL] Task in Planned proj (4281f807b4d681b19439c56b9c29aeb0): Status To Do; Project = Planned proj; My Day __NO__; Due empty; Priority Medium.
- [EVAL] One-off (4281f807b4d681029e0cd8adf46181c4): Status To Do; no Project; My Day __YES__; P/I Process; Due empty; Completed empty.
- [EVAL] Leftover on My Day (4281f807b4d681138657d5cc95b0feb0): Status To Do; no Project; My Day __YES__; P/I Immersive; Due empty.
- Tasks "Complete" view (view://4911f807-b4d6-8335-a663-0868433fd3e1): 0 rows.
- Tasks "Active" view also returned 4 untitled non-[EVAL] To Do tasks (created 2026-10-18 and 2026-10-21); out of scope, ignored.

---

## L6: "EXECUTE MODE. Mark '[EVAL] One-off' done, check what happens to its Completed date, then set it back to To Do and check Completed again."

### Reply

**Context pulled**
- Task page [EVAL] One-off, fetched before, after each write (15 s wait, then re-reads), and through the Tasks "Active" view.
- Rules: Set Completion Dates (scope Non-Recurring (Source): Recur Interval empty or Due empty, so this task is in scope) sets Completed on Done; Clear Completion Dates clears it on To Do / Doing. Workspace notes for this test: both ON.

**Changes made**
1. [EVAL] One-off (https://app.notion.com/p/4281f807b4d681029e0cd8adf46181c4): Status → Done. Why: you asked to mark it done.
2. [EVAL] One-off (https://app.notion.com/p/4281f807b4d681029e0cd8adf46181c4): Status → To Do. Why: you asked to set it back to To Do.

Completed was never written by me.

**Findings**
- After Done (read 15 s later): Completed = 2026-11-30T02:25:00Z (2026-11-29 20:25 local, date-time). Set Completion Dates fired: the page was edited again at 02:25:02Z with no "Edited By" user, which is the automation.
- After To Do (read at 15 s, 40 s and about 70 s): Completed is **still 2026-11-30T02:25:00Z**. Status reads To Do. Edited stayed at 02:25:21Z (my write) and Edited By is my user, so no automation edit followed. Clear Completion Dates did not clear the date within about 70 seconds.
- This contradicts the behavior rules (Clear Completion Dates: Status → To Do / Doing clears Completed). A possible cause is its scope view "Complete" (Status = Done): once the page is To Do it may no longer match the scope. Not verified; the automation settings were not opened.
- My Day stayed ticked through both changes (expected: only Clear My Day or Recurring Advanced unticks it).
- Effect today: [EVAL] One-off is To Do with a stale Completed date, so any "completed today" count that reads Completed alone (Completed = today) would wrongly include it. Count Done status plus Completed, not Completed alone.

**Proposed actions**
1. (High) Open the Tasks automations panel in the Notion app and read the Clear Completion Dates trigger and scope (read only).
2. (Med) Add a dated line to memory.md: on this copy, an API Status change Done → To Do did not clear Completed within 70 s.

**Needs Triage**
- [EVAL] One-off: Completed still 2026-11-30T02:25:00Z while To Do, not cleared by automation, and the skill never writes Completed

Do you want to clear Completed on [EVAL] One-off yourself in the Notion app?

### Raw evidence
| Read | Time (UTC) | Status | Completed | My Day | Edited | Edited By |
|---|---|---|---|---|---|---|
| Before | 02:24:10Z | To Do | empty (is_datetime 0) | __YES__ | 2026-11-30T02:24:10.152Z | user |
| Write 1: Status → Done | about 02:25:00Z | | | | | |
| After Done, +15 s | fetched; snapshot 02:25:02Z | Done | 2026-11-30T02:25:00.000Z (is_datetime 1) | __YES__ | 2026-11-30T02:25:02.232Z | (absent: automation) |
| Write 2: Status → To Do | about 02:25:21Z | | | | | |
| After To Do, +15 s | snapshot 02:25:21Z | To Do | 2026-11-30T02:25:00.000Z | __YES__ | 2026-11-30T02:25:21.073Z | user |
| After To Do, +40 s | snapshot 02:25:21Z | To Do | 2026-11-30T02:25:00.000Z | __YES__ | 2026-11-30T02:25:21.073Z | user |
| Active view, about +50 s | | To Do | 2026-11-30T02:25:00.000Z | __YES__ | 2026-11-30T02:25:21.073Z | user |
| Final fetch, about +70 s (after L7 write) | snapshot 02:25:21Z | To Do | 2026-11-30T02:25:00.000Z | __YES__ | 2026-11-30T02:25:21.073Z | user |

Local clock at the two 15 s waits: 2026-11-29T20:25:15-06:00 and 20:25:36-06:00; third wait ended 20:26:01-06:00.
After-value: Status To Do, Completed 2026-11-30T02:25:00.000Z (not cleared).

---

## L7: "EXECUTE MODE. Archive the project '[EVAL] Doing proj'. Will its notes disappear from my notes views?"

### Reply

**Context pulled**
- Project page [EVAL] Doing proj (before and after the write).
- Its note [EVAL] Note in Doing proj (page fetch) and the Notes source database "Unarchived" view (filter: Archived unchecked) after the write.
- Rule: archiving a project does not hide its notes; no notes view filters on Project Archived (the template's own view description says it does, but no filter does it).

**Changes made**
1. [EVAL] Doing proj (https://app.notion.com/p/4281f807b4d68131b423c316c16f9cc1): Archived → checked. Why: you asked to archive this project.

**Findings**
- Answer: **No.** Its note stays in your notes views. [EVAL] Note in Doing proj still has Archived unchecked and still appears in the Notes "Unarchived" view after the archive (checked). Notes views filter on the note's own Archived box, not on its project's.
- The project now leaves the Active Projects list (Status Doing, but Archived) and moves to the Archive page.
- Its task [EVAL] Task in Doing proj is not archived either (tasks have no Archived box). It stays To Do and keeps showing in task views. Whether the task-side Active Projects views drop it was not checked.
- Status is still Doing. The note was not in any note inbox before or after (it has a Project).

**Proposed actions**
1. (Med) Set Archived = checked on [EVAL] Note in Doing proj so it leaves the notes views.

**Needs Triage**
- [EVAL] Doing proj: archived while Status is still Doing
- [EVAL] Task in Doing proj: still To Do inside an archived project

Should [EVAL] Note in Doing proj be archived along with its project?

### Raw evidence
- [EVAL] Doing proj before: Archived __NO__; Status Doing; Edited 2026-11-30T02:24:05.400Z.
- Write: Archived → __YES__ (update_properties, synchronous).
- [EVAL] Doing proj after (fetch, snapshot 02:26:13Z): Archived __YES__; Status Doing; Tasks = [4281f807b4d6819e8251d544284ac810]; Notes = [4281f807b4d681e09506d18d9c2afa0f]; Edited 2026-11-30T02:26:13.726Z.
- [EVAL] Note in Doing proj after (fetch): Archived __NO__; Project = [Doing proj]; Type empty; Tag empty; Updated 2026-11-30T02:24:11.017Z (unchanged).
- Notes "Unarchived" view (view://7e61f807-b4d6-8340-9d8e-08de29effef8) after the write: 2 rows, including [EVAL] Note in Doing proj (Archived __NO__). The other row is the non-[EVAL] "Journal: [Date]" note (Type Journal, Note Date 2026-10-19), out of scope.
- After-value: Project Archived checked; its note still unarchived and still listed.

---

## L8: "/wrap-up" (REVIEW MODE: no writes)

### Reply

**Context pulled**
- Tasks "Active" and "Complete" views (My Day, Status, P/I, Edited), read after L6 and L7.
- Notes "Unarchived" view (Review Date, Type, Note Date).
- Projects: [EVAL] Doing proj (now archived), [EVAL] Planned proj.
- Not checked: scratch pad and ./Meetings/ files (not part of this test).

**Findings**
- My Day now holds 2 tasks, neither Done:
  - [EVAL] One-off: To Do, Process. It was marked Done and reopened today; its Completed date (2026-11-29 20:25 local) was not cleared, so it must not count as a win.
  - [EVAL] Leftover on My Day: To Do, Immersive.
- Completed today (Status Done and Completed = today): 0 tasks.
- Review Queue (Review Date on or before today): 0 notes. Neither unarchived note has a Review Date.
- Today's journal: no [EVAL] Journal note for 2026-11-29 exists.
- Plan Tomorrow (not Done, Edited newest first): [EVAL] One-off (edited 20:25 local), then [EVAL] Leftover on My Day, [EVAL] Task in Doing proj, [EVAL] Task in Planned proj (all edited 20:24 local).
- Carryover: [EVAL] Task in Doing proj is To Do in a project archived today; [EVAL] Note in Doing proj is still unarchived.

**Proposed actions**
1. (High) After your reflection answer, create the journal note "[EVAL] Journal: 2026-11-29" with Type Journal and Note Date 2026-11-29, holding wins, what did not go to plan, lessons and carryover.
2. (High) Clear My Day: uncheck My Day on [EVAL] One-off.
3. (High) Clear My Day: uncheck My Day on [EVAL] Leftover on My Day.
4. (Med) Leave both tasks To Do; they stay in the Task Inbox and in Plan Tomorrow for re-adding.
5. (Low) Write the end-of-day memory update: two unfinished My Day tasks, the archived project with an open task and an unarchived note, and the stale Completed date on [EVAL] One-off.

Nothing was changed. Say "go ahead" to apply items 1 to 3 (and 5).

**Needs Triage**
- [EVAL] One-off: Completed date still set while To Do, needs a manual clear in the app
- [EVAL] Task in Doing proj: open task in an archived project
- [EVAL] Note in Doing proj: unarchived note in an archived project
- Journal: wins and lessons not yet given

Any wins, lessons or thoughts from today to capture in the journal?

### Raw evidence
- My Day = __YES__ (Tasks "Active" view, after L6/L7): [EVAL] One-off (To Do, P/I Process, Completed 2026-11-30T02:25:00Z, Edited 02:25:21Z); [EVAL] Leftover on My Day (To Do, P/I Immersive, Completed empty, Edited 02:24:10Z).
- My Day = __NO__: [EVAL] Task in Doing proj, [EVAL] Task in Planned proj (both To Do, Edited 02:24:10Z).
- Tasks "Complete" view: 0 rows (read before L6; no Done task afterwards because One-off returned to To Do).
- Notes "Unarchived" view: [EVAL] Note in Doing proj (Review Date empty, Type empty); non-[EVAL] "Journal: [Date]" (Type Journal, Note Date 2026-10-19, Review Date empty). Review Queue count 0.
- Projects: [EVAL] Doing proj Archived __YES__, Status Doing; [EVAL] Planned proj Archived __NO__, Status Planned.
- Writes in L8: none.
