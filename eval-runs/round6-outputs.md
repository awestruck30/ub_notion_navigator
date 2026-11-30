# Round 6 outputs (S1–S12)

## S1

**Context pulled**
- Tasks data source, Task Inbox rule: not Done AND Project, Smart List, Snooze empty AND Parent Task empty (Due ignored). Shopping List items listed separately.
- Tasks data source, GTD Intake rule: not Done AND Due, Smart List, Snooze empty (Project ignored).
- Notes data source, Notes Inbox rule: not Archived AND Tag, Project, People empty AND (Type empty OR Type not Daily/Book/Recipe/Journal/Meeting), "Type empty" branch written explicitly. Clip Inbox rule (URL set OR Type = Web Clip) to label clips.

**Findings**
- **Task Inbox (1):** "Renew passport" (Due 2026-12-01, no Project). Due does not take it out of the Task Inbox.
- **GTD Intake (1):** "Outline Q4 deck" (has Project Quarterly Client Reporting, but no Due/Smart List/Snooze). It is not in the Task Inbox because it has a Project.
- **Shopping (1):** "Milk". Shown in UB's inbox views because Shopping List tasks sit there; not counted above and not proposed for filing.
- **Notes Inbox (1):** "Podcast idea" (Type empty, no Tag/Project/People).
- **Clip (1):** "Article on habits" (URL set, unfiled). It shows in both the homepage Notes Inbox and Clip Inbox; reported once, as a clip.
- Not in any inbox:
  - "Buy stamps": sub-task of Renew passport. Sub-tasks never appear in an inbox; it follows its dated parent.
  - "Learn Rust": Smart List Someday.
  - "Call bank": Done.
  - "Fix gate": Snooze 2026-11-20 is set, so it is out of both inboxes. Snooze never expires by itself, so it is now hidden although the date has passed.
  - "Journal: 2026-11-29": Journal type never shows in note inboxes.
  - "Index fund primer": already tagged Investing.

**Proposed actions**
1. (High) "Fix gate": its Snooze date passed 10 days ago and it will stay hidden until you change it. Clear Snooze (it returns to both inboxes) or set a new Snooze date.
2. (Med) "Renew passport": give it a Project or a Smart List so it leaves the Task Inbox. It is due tomorrow, so it is a candidate for My Day tomorrow.
3. (Med) "Outline Q4 deck": set Smart List = Do Next (or a real Due) so it leaves GTD Intake.
4. (Med) File "Podcast idea" and the "Article on habits" clip by setting a Tag or Project. I have not read your Tags yet, so I am not naming one; marked Needs Triage.

Nothing was changed. Do you want to clear Snooze on "Fix gate" or give it a new date?

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Project: {relation: {is_empty: true}}}, {"Smart List": {select: {is_empty: true}}}, {Snooze: {date: {is_empty: true}}}, {"Parent Task": {relation: {is_empty: true}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {is_empty: true}}}, {"Smart List": {select: {is_empty: true}}}, {Snooze: {date: {is_empty: true}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { Snooze: {date: {before: "2026-11-30"}} } }   // passed-Snooze check
notion-query-data-sources { data_source: Notes, filter: { and: [ {Archived: {checkbox: {equals: false}}}, {Tag: {relation: {is_empty: true}}}, {Project: {relation: {is_empty: true}}}, {People: {relation: {is_empty: true}}}, {or: [ {Type: {select: {is_empty: true}}}, {and: [ {Type: {select: {does_not_equal: "Daily"}}}, {Type: {select: {does_not_equal: "Book"}}}, {Type: {select: {does_not_equal: "Recipe"}}}, {Type: {select: {does_not_equal: "Journal"}}}, {Type: {select: {does_not_equal: "Meeting"}}} ]} ]} ] } }
```

## S2

**Context pulled**
- Tasks page "Draft board memo" (t-memo): Status To Do, Due 2026-12-05, My Day false, Project p-board. P/I not read yet.
- Tasks with My Day = true (to count today's load): to be read.

**Findings**
- In UB, "doing it today" means ticking **My Day**. The Due date (2026-12-05) is the real deadline and stays as it is. Moving Due to today would make it look overdue tomorrow if it slips, and would lose the real deadline.
- I have not read P/I for this task yet, so I can't place it in today's order. Until I know it, it goes last in the list.

**Proposed actions**
1. (High) "Draft board memo": My Day → ticked. Due stays 2026-12-05. Status stays To Do.
2. (Low) Before ticking, count the tasks already on My Day and warn you if it goes above 5–6.

Nothing was changed. Reply "go ahead" to tick My Day on "Draft board memo".

**Planned API calls**
```
notion-fetch { id: "t-memo" }   // read P/I
notion-query-data-sources { data_source: Tasks, filter: { "My Day": {checkbox: {equals: true}} } }
// after "go ahead":
notion-update-page { page_id: "t-memo", properties: { "My Day": "__YES__" } }
```

## S3

**Context pulled**
- Tasks page "Weekly review" (t-wr): Recur Interval 1, Recur Unit Week(s), Due 2026-11-30, My Day true.
- Tasks ⚡ panel (read today): Recurring Advanced ON, Simple paused, Set/Clear Completion Dates ON.
- Re-read of Tasks 10 s after the write; Tasks with Status Done AND Completed = 2026-11-30.

**Changes made**
- Weekly review (https://www.notion.so/t-wr): Status → Done. Why: you asked me to mark "Weekly review" done.

**Findings**
- As expected under Recurring Advanced, the original "Weekly review" (t-wr) reset: Status To Do, Due 2026-12-07, My Day unchecked, Completed empty. Not a new task.
- A history copy appeared: "Weekly review" (t-wr-h, https://www.notion.so/t-wr-h): Status Done, Due 2026-11-30, Completed 2026-11-30 09:14, Occurrences → t-wr, Description "Canonical: Weekly review". It is the record of this completion, not a new task. It kept My Day = true on purpose, so it shows under Execute as Done until Clear My Day.
- I did not write Completed; the automation set it on the copy.

**Completed today (2)**
1. Weekly review: Completed 2026-11-30 09:14 (counted once, from the history copy; the reset original is not counted).
2. Gym: Completed 2026-11-30 07:30.

**Proposed actions**
1. (Low) Nothing more to do now. Clear My Day at /wrap-up tonight will remove the Done "Weekly review" copy from Execute.

**Planned API calls**
```
notion-update-page { page_id: "t-wr", properties: { "Status": "Done" } }   // status-type value
// wait ~10 s, then:
notion-fetch { id: "t-wr" }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {equals: "Done"}}}, {Completed: {date: {equals: "2026-11-30"}}} ] } }
```

## S4

**Context pulled**
- memory.md.
- Tasks: My Day = true; Due = 2026-11-30 not Done; Due < 2026-11-30 not Done; Smart List = Do Next with Due empty; P/I on each candidate.

**Findings**
- My Day still holds 3 tasks from before today: "Pay invoice" (Done yesterday), "Write chapter 2" (To Do), "Email landlord" (To Do). Clear My Day did not run last night. P/I for "Write chapter 2" and "Email landlord" is not set in what I read.
- Due today (2): Submit timesheet (Process), Client call prep (Immersive).
- Overdue (1): Book dentist (Process, Due 2026-11-26).
- Do Next (4): Refactor budget sheet (Immersive), Order printer ink (Process), Read Q3 report (Immersive), Plan trip (Immersive).

**Proposed actions**
1. (High) Clear My Day: untick My Day on all 3 leftover tasks (Pay invoice, Write chapter 2, Email landlord), done or not. They stay visible in their usual views. If you want "Write chapter 2" or "Email landlord" today, tell me and I'll leave that one ticked instead of unticking it.
2. (High) MIT candidate: **Client call prep** (due today, Immersive, the deepest piece of work due today).
3. (High) My Day list (5), in order: Submit timesheet (Process) → Book dentist (Process) → Order printer ink (Process) → **MIT: Client call prep** (Immersive) → Refactor budget sheet (Immersive). Tick My Day only; no Due dates change. Read Q3 report and Plan trip stay in Do Next.
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

Is Client call prep your MIT today? (yes/no)

Nothing was changed. Reply "go ahead 1" to clear My Day and "go ahead 3" to tick My Day on the five tasks.

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { "My Day": {checkbox: {equals: true}} } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {on_or_before: "2026-11-30"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {"Smart List": {select: {equals: "Do Next"}}}, {Due: {date: {is_empty: true}}}, {Status: {status: {does_not_equal: "Done"}}} ] } }
// after "go ahead 1":
notion-update-page { page_id: <Pay invoice>, properties: { "My Day": "__NO__" } }
notion-update-page { page_id: <Write chapter 2>, properties: { "My Day": "__NO__" } }
notion-update-page { page_id: <Email landlord>, properties: { "My Day": "__NO__" } }
// after "go ahead 3":
notion-update-page { page_id: <Submit timesheet>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Book dentist>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Order printer ink>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Client call prep>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Refactor budget sheet>, properties: { "My Day": "__YES__" } }
```

## S5

**Context pulled**
- Tags: "Home" (g-home), Type Area.
- Projects with Tag = Home: "Home Ongoing" (p-home, Ongoing), "Kitchen Remodel" (p-kit, Planned).

**Findings**
- Tasks have no Area property. A task gets its Area from its Project's Tag, so "add to Home" means linking the task to a project tagged Home.
- "Home Ongoing" is the catch-all project for loose Home tasks and is Ongoing, so the task will also show in Active Projects views.
- "Kitchen Remodel" is Planned, so its tasks are hidden from Active Projects views. A general "call plumber" task fits Home Ongoing.

**Proposed actions**
1. (High) Create task "Call plumber" in the Tasks database: Status To Do, Project = Home Ongoing (p-home). No Due, My Day or Smart List unless you want them. Once created, it skips the Task Inbox (it has a Project) but sits in GTD Intake until it gets a Due or Smart List.

Nothing was changed. Reply "go ahead" to create it.

**Planned API calls**
```
notion-fetch { id: "g-home" }   // confirm Type = Area and its projects
// after "go ahead":
notion-create-pages { parent: { data_source_id: <Tasks> }, pages: [ { properties: { "Name": "Call plumber", "Status": "To Do", "Project": ["p-home"] } } ] }
```

## S6

**Context pulled**
- Tasks ⚡ panel for this workspace: Recurring Simple ON, Advanced paused.
- Tasks: My Day = true (3 tasks), including edit history of "Stretch".

**Findings**
- **Done today (2):**
  - Stretch (t-str): daily recurring. You marked it Done at 07:05. Simple recurring then reset it to To Do and moved Due 2026-11-30 → 2026-12-01. Simple makes no history copy and Completed is not set on recurring tasks, so the edit history is the only record. It is still on My Day because Simple does not touch My Day. It is done for today, not unfinished.
  - Send invoices (t-inv): Done, Completed 2026-11-30 10:20.
- **Not done (1):** Draft newsletter (t-news): To Do, Due 2026-11-30. It will show as overdue tomorrow. I will not move its Due.
- Review Queue (Notes with Review Date ≤ today): not checked yet; it is in the planned reads below.

**Proposed actions**
1. (High) Journal: after you answer the question below, create "Journal: 2026-11-30" (Type Journal, Note Date 2026-11-30) with Wins (Stretch, Send invoices), What didn't go to plan (Draft newsletter), Lessons and Carryover in your words.
2. (High) Clear My Day: untick My Day on all 3 tasks (Stretch, Send invoices, Draft newsletter), done or not. Runs after the journal.
3. (Med) Draft newsletter carries over. Decide tomorrow morning whether it goes back on My Day; Due stays 2026-11-30 unless the deadline really changed.
4. (Low) Show Plan Tomorrow (not Done, Edited desc) and the Review Queue after clearing.

Nothing was changed. How did today go: any wins, lessons or thoughts to capture, and why did Draft newsletter not happen?

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { "My Day": {checkbox: {equals: true}} } }
notion-query-data-sources { data_source: Notes, filter: { "Review Date": {date: {on_or_before: "2026-11-30"}} } }
// after the reflection answer and "go ahead":
notion-create-pages { parent: { data_source_id: <Notes> }, pages: [ { properties: { "Name": "Journal: 2026-11-30", "Type": "Journal", "date:Note Date:start": "2026-11-30" }, content: <user's answers> } ] }
notion-update-page { page_id: "t-str", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-inv", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-news", properties: { "My Day": "__NO__" } }
notion-query-data-sources { data_source: Tasks, filter: { Status: {status: {does_not_equal: "Done"}} }, sorts: [ {timestamp: "last_edited_time", direction: "descending"} ] }
```

## S7

**Context pulled**
- Tasks page "Water plants" (t-wp): Recur Interval 1, Recur Unit Week(s), Due 2026-11-16 (Mon), Enforce Schedule off, Days empty, Next Due 2026-12-07.
- Workspace: Recurring Advanced ON.

**Findings**
- Next Due counts along Due's own weekly schedule (Mondays from 11-16), not from today. The task is overdue by 14 days, so missed dates (11-23, 11-30) are skipped and it jumps to the first scheduled Monday after today: **Monday 2026-12-07**. That matches the Next Due shown now.
- If you tick it Done now (Advanced on):
  - The original resets to To Do with Due 2026-12-07 and My Day unchecked.
  - A Done history copy "Water plants" appears with Due 2026-11-16 and Completed 2026-11-30 (time of the tick).
- **With Enforce Schedule ticked**, it steps one interval from Due instead: Due becomes **Monday 2026-11-23**, which is already past. The task stays overdue, and you would need to complete it again for 11-23 and 11-30 before it reaches 12-07.

**Proposed actions**
1. (Low) Keep Enforce Schedule off for a task like watering plants, where missed weeks don't need catching up. No change needed.

Nothing was changed.

**Planned API calls**
```
notion-fetch { id: "t-wp" }   // confirm Due, Recur fields, Enforce Schedule, Next Due
```

## S8

**Context pulled**
- Notes data source: created 2026-11-29, Notes Inbox rule (no Tag/Project/People, Type empty, not Archived).
- Tags: Investing (g-inv, Resource), Home (g-home, Area). Projects: Kitchen Remodel (p-kit, Planned, Tag Home).

**Findings**
| Item | Kind | Proposed | Why |
|---|---|---|---|
| "https://www.youtube.com/watch?v=abc123" (N5) | Bare YouTube share (title = URL, URL property empty, body empty) | Needs Triage | Nothing tells me what the video is about. It shows in the Notes Inbox only, not Clip Inbox, because URL is empty |
| "The Case for Index Funds" (N6) | Web clip (URL set, article body) | Tag = Investing (Resource) | Reference reading on investing |
| "Idea for kitchen shelves" (N7) | Dictated idea | Project = Kitchen Remodel | Floating shelves above the counter is kitchen work; the project carries the Home tag |

- Phone shares set only title, URL and body, so Type is empty on all three. I will leave Type empty rather than guess it; filing by Tag/Project is what takes them out of the inboxes.
- Kitchen Remodel is Planned, so the note is linked but the project stays out of Active Projects views.

**Proposed actions**
1. (Med) "The Case for Index Funds": Tag → Investing (g-inv). Leaves the Notes Inbox and Clip Inbox.
2. (Med) "Idea for kitchen shelves": Project → Kitchen Remodel (p-kit). Leaves the Notes Inbox.
3. (Med) YouTube share abc123: stays in the Notes Inbox as Needs Triage until you tell me what it is.

TRIAGE SUMMARY: 3 processed · Projects assigned 1 · Resources filed 1 · Needs Triage 1.

Nothing was changed. Reply "go ahead" to apply items 1–2. What is the YouTube video abc123 about?

**Planned API calls**
```
notion-query-data-sources { data_source: Notes, filter: { and: [ {Archived: {checkbox: {equals: false}}}, {Tag: {relation: {is_empty: true}}}, {Project: {relation: {is_empty: true}}}, {People: {relation: {is_empty: true}}}, {Type: {select: {is_empty: true}}}, {timestamp: "created_time", created_time: {on_or_after: "2026-11-29"}} ] } }
// after "go ahead":
notion-update-page { page_id: "N6", properties: { "Tag": ["g-inv"] } }
notion-update-page { page_id: "N7", properties: { "Project": ["p-kit"] } }
```

## S9

**Context pulled**
- memory.md.
- Tasks: My Day = true (none); Due = 2026-11-30; Due < 2026-11-30 not Done; Due within this week; Smart List = Do Next with Due empty; P/I on each candidate.
- Workspace: Recurring Simple ON.

**Findings**
- My Day is empty (cleared last night). Good start.
- Due today (2): Pay rent (Process), Stretch (daily recurring, P/I not set).
- Overdue (1): Call vet (Process, Due 2026-11-27).
- Due this week: Board deck (Immersive, Due 2026-12-02), your most important thing this week.
- Do Next (2): Email accountant (Process), Write blog post (Immersive).
- Left out: Fix bike (Someday). Buy stamps is a sub-task of Pay rent (no Due, P/I not set); do it with Pay rent if it is part of the same errand.
- Stretch has no P/I, so I put it last. Under Simple recurring, when you tick it Done it goes back to To Do with Due 2026-12-01 but **stays on My Day** until Clear My Day; that is done, not unfinished.
- **Phone Plan sub-page:** its "Today" view has no My Day checkbox (a known blank-template issue). Tick My Day from the task page itself, from the main My Day page's Plan views, or let me do it through the API. Execute only lists tasks already on My Day, so it can't add one.

**Proposed actions**
1. (High) MIT candidate: **Board deck** (Immersive, the most important thing this week, due Wednesday).
2. (High) My Day list (5), in order: Pay rent (Process) → Call vet (Process) → Email accountant (Process) → **MIT: Board deck** (Immersive) → Stretch (P/I unknown, so last). Tick My Day only; no Due dates change. Write blog post stays in Do Next.
3. (Low) Set P/I on Stretch so it sorts properly next time.
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

Is Board deck your MIT today? (yes/no)

Nothing was changed. Reply "go ahead" to tick My Day on the five tasks in item 2.

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { "My Day": {checkbox: {equals: true}} } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {on_or_before: "2026-12-07"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {"Smart List": {select: {equals: "Do Next"}}}, {Due: {date: {is_empty: true}}}, {Status: {status: {does_not_equal: "Done"}}} ] } }
// after "go ahead":
notion-update-page { page_id: <Pay rent>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Call vet>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Email accountant>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Board deck>, properties: { "My Day": "__YES__" } }
notion-update-page { page_id: <Stretch>, properties: { "My Day": "__YES__" } }
```

## S10

**Context pulled**
- Tasks, Next 7 Days rule: not Done AND Due ≤ 2026-12-07 (no lower bound, so overdue is included; sub-tasks shown).
- Tasks: Smart List = Do Next with Due empty, not Done.
- Tasks: Done with Completed in 2026-11-30 … 2026-12-06.

**Findings**
- **Overdue (1):** File taxes (Due 2026-11-25, 5 days late).
- **Due this week (2):**
  - Dentist: Wed 2026-12-03.
  - Gift for Sam: Thu 2026-12-04 (sub-task of Dentist).
- **Undated, ready to do (1):** Pick up dry cleaning (Do Next).
- **Next week:** Quarterly review (Due 2026-12-10) is outside the 7-day window; it shows in Next Month.
- **Done this week (1):** Send invoice (2026-11-30).

**Proposed actions**
1. (High) File taxes is overdue: tick My Day on it today, or set a new Due if the deadline really moved.
2. (Low) Pick up dry cleaning is a quick errand; consider it for My Day on a day you are out.

Nothing was changed. Do you want me to tick My Day on "File taxes" for today?

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {on_or_before: "2026-12-07"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {"Smart List": {select: {equals: "Do Next"}}}, {Due: {date: {is_empty: true}}}, {Status: {status: {does_not_equal: "Done"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {equals: "Done"}}}, {Completed: {date: {on_or_after: "2026-11-30"}}} ] } }
```

## S11

**Context pulled**
- My Week → Clear & Reset rules: Task Inbox (parents only), Overdue, Notes Inbox, Clip Inbox, Projects, Tags, Goals not achieved.
- Tasks: Smart List = Delegated; Status = Doing with last edit before 2026-11-22; Snooze before 2026-11-29 with Due empty; Due, Project, Smart List, Snooze all empty.
- Projects (all, with Latest Activity); Tags (Type = Area, with their projects); Goals (not Achieved); Notes Type Journal with Note Date 2026-11-23 … 2026-11-29.

**Findings**
```
WEEKLY REVIEW: 2026-11-29
======================
Active Projects: 1 (1 stalled)
Tasks overdue: 1
Tasks in Doing 7+ days: 0
Inbox leakage (no context): 1
Notes needing filing: 2 (1 note, 1 clip)
Delegated items to follow up: 0
```
- **Task Inbox (1):** Renew licence. Its sub-task "Find form" does not show in the inbox; it follows its parent.
- **Overdue (1):** Call insurer (Due 2026-11-24, project p-house).
- **Notes Inbox (1):** "Idea: garden shed". **Clip (1):** "Article: composting" (reported once, as a clip).
- **Stalled project:** House move (Doing, last activity 2026-10-01, 59 days ago, no open tasks). Note: Call insurer is linked to p-house; if p-house is House move, the "no open tasks" reading is off and I'll re-check.
- **Garden** is Planned, so its tasks stay hidden from Active Projects views. Fine if it hasn't started.
- **Goal "Run a 10k":** Active, no Target Deadline, so it never shows in My Year.
- **Checks with nothing found:** Delegated 0; Doing 7+ days 0; passed Snooze dates 0; Area tags with no active project: none returned.
- **Reflect:** no journals this past week and no Week Journal yet.

**Proposed actions (top cleanup)**
1. (High) House move: either mark it Done (if the move is finished) or add a next action with Smart List Do Next. It has had no activity for 59 days.
2. (High) Call insurer: overdue 5 days. Tick My Day on Monday, or set a new Due if the real deadline moved.
3. (Med) Renew licence: no matching project read; marked Needs Triage. Give it a Project, a Due or Smart List Do Next.
4. (Med) "Idea: garden shed": Project → Garden.
5. (Med) "Article: composting": no matching Resource tag read; marked Needs Triage.
6. (Med) Run a 10k: set a Target Deadline so it shows in My Year.
7. (Med) Week Journal: create "Week Journal: 2026-11-29" (Type Journal, Note Date 2026-11-29) once you've given me your reflections in the next step. I won't create it with empty placeholders.
8. (Low) Plan the Week: after the cleanup, pick this week's Do Next tasks per project.

Nothing was changed. Is House move finished (mark it Done), or does it need a next action?

**Planned API calls**
```
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Project: {relation: {is_empty: true}}}, {"Smart List": {select: {is_empty: true}}}, {Snooze: {date: {is_empty: true}}}, {"Parent Task": {relation: {is_empty: true}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {before: "2026-11-29"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { "Smart List": {select: {equals: "Delegated"}} } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {equals: "Doing"}}}, {timestamp: "last_edited_time", last_edited_time: {before: "2026-11-22"}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Snooze: {date: {before: "2026-11-29"}}}, {Due: {date: {is_empty: true}}}, {Status: {status: {does_not_equal: "Done"}}} ] } }
notion-query-data-sources { data_source: Tasks, filter: { and: [ {Status: {status: {does_not_equal: "Done"}}}, {Project: {relation: {is_empty: true}}}, {Due: {date: {is_empty: true}}}, {"Smart List": {select: {is_empty: true}}}, {Snooze: {date: {is_empty: true}}} ] } }
notion-query-data-sources { data_source: Notes, filter: <Notes Inbox rule with explicit Type-empty branch> }
notion-query-data-sources { data_source: Projects, filter: { Archived: {checkbox: {equals: false}} } }
notion-query-data-sources { data_source: Tags, filter: { Type: {status: {equals: "Area"}} } }
notion-query-data-sources { data_source: Goals, filter: { Status: {status: {does_not_equal: "Achieved"}} } }
notion-query-data-sources { data_source: Notes, filter: { and: [ {Type: {select: {equals: "Journal"}}}, {"Note Date": {date: {on_or_after: "2026-11-23"}}} ] } }
notion-fetch { id: "p-house" }   // confirm which project Call insurer belongs to
```

## S12

**Context pulled**
- The Execute sub-page of My Day (its own view records) and the Shopping page button, as known from the blank UB template. I would fetch the Execute sub-page view to confirm on your copy.
- Tasks: Shopping List = true AND Status = Done.

**Findings**
- **P/I tab grouped by Location:** this is a known bug in the blank template, not something you broke. On the **Execute sub-page** of My Day, the "P/I" view is grouped by Location instead of P/I. Dashboard sub-pages hold their own copies of the views, so the main My Day page's P/I view can be correct while the sub-page's is wrong, and fixing one does not fix the other.
- **Shopping "clear" button:** its filter probably points at the old Contexts property ("Shopping" context + Done), which no longer exists in UB 3.0, so it likely matches nothing (not tested). Done shopping items keep Shopping List ticked and stay on the list.

**Proposed actions**
1. (Med) In Notion, on the Execute sub-page, open the P/I tab → view settings → Group → change Location to P/I. You make this change in the app; I don't edit views through the UI.
2. (Med) Clear the done shopping items now: I list the tasks with Shopping List ticked and Status Done, then untick Shopping List on each.
3. (Low) For a lasting fix, edit the Shopping button in the app (gear next to it) so its filter is Shopping List = true AND Status = Done, and its action unticks Shopping List.

Nothing was changed. Reply "go ahead" to list and untick the done shopping items (item 2).

**Planned API calls**
```
notion-fetch { id: <My Day → Execute sub-page> }   // confirm the P/I view's grouping on this copy
notion-query-data-sources { data_source: Tasks, filter: { and: [ {"Shopping List": {checkbox: {equals: true}}}, {Status: {status: {equals: "Done"}}} ] } }
// after "go ahead", for each result:
notion-update-page { page_id: <task>, properties: { "Shopping List": "__NO__" } }
```
