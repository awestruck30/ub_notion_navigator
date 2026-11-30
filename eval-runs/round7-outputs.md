# Round 7 outputs (S1–S16)

## S1

**Context pulled**
- Tasks data source, Task Inbox rule: not Done AND Project empty AND Smart List empty AND Snooze empty AND Parent Task empty (Due ignored). Shopping List items listed separately.
- Tasks data source, GTD Intake rule: not Done AND Due empty AND Smart List empty AND Snooze empty (Project ignored).
- Notes data source, Notes Inbox rule: not Archived AND Tag/Project/People empty AND (Type empty OR Type not Daily/Book/Recipe/Journal/Meeting), with the "Type empty" branch explicit. Clip Inbox rule for notes with a URL.

**Findings**
- Task Inbox (1): **Renew passport** (Due 2026-12-01, Tuesday; no Project). Due does not take it out of the Task Inbox.
- GTD Intake (1): **Outline Q4 deck** (has Project Quarterly Client Reporting but no Due, Smart List or Snooze). It is not in the Task Inbox because it has a Project.
- Shopping (kept out of the counts): Milk.
- Not in any inbox:
  - Learn Rust: Smart List = Someday.
  - Call bank: Done.
  - Fix gate: Snooze 2026-11-20 has passed, but Snooze never expires by itself, so it sits in the Snoozed list and stays out of both inboxes.
  - Buy stamps: a sub-task of Renew passport. Sub-tasks never show in an inbox; it follows its parent (which has a Due, so it is "Calendar").
- Notes Inbox (1): **Podcast idea** (Type empty, no Tag/Project/People).
- Clip Inbox (1): **Article on habits** (URL set, unfiled). It also shows in the homepage Notes Inbox; reported once, as a clip.
- Not in an inbox: Journal: 2026-11-29 (Journal type), Index fund primer (Tag Investing set).

**Proposed actions**
1. (Med) Clear Snooze on "Fix gate" so it returns to the Task Inbox for triage (its snooze date passed on 2026-11-20).

**Needs Triage**
- Renew passport: which Project (and so which Area) it belongs to.
- Outline Q4 deck: no next step set (Due, Smart List or Snooze).
- Podcast idea: no Tag or Project.
- Article on habits: no Tag.

**The question:** Which project should "Renew passport" go under, given it is due tomorrow?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Project: { relation: { is_empty: true } } },
  { "Smart List": { select: { is_empty: true } } },
  { Snooze: { date: { is_empty: true } } },
  { "Parent Task": { relation: { is_empty: true } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Due: { date: { is_empty: true } } },
  { "Smart List": { select: { is_empty: true } } },
  { Snooze: { date: { is_empty: true } } } ] } }
notion-query-data-sources { data_source: "Notes", filter: { and: [
  { Archived: { checkbox: { equals: false } } },
  { Tag: { relation: { is_empty: true } } },
  { Project: { relation: { is_empty: true } } },
  { People: { relation: { is_empty: true } } },
  { or: [ { Type: { select: { is_empty: true } } },
          { and: [ { Type: { select: { does_not_equal: "Daily" } } },
                   { Type: { select: { does_not_equal: "Book" } } },
                   { Type: { select: { does_not_equal: "Recipe" } } },
                   { Type: { select: { does_not_equal: "Journal" } } },
                   { Type: { select: { does_not_equal: "Meeting" } } } ] } ] } ] } }
// Writes only after "go ahead":
// notion-update-page { page_id: "<T6 Fix gate>", properties: { "date:Snooze:start": null } }
```

## S2

**Context pulled**
- Tasks page "Draft board memo" (t-memo): Due 2026-12-05 (Saturday), My Day false, Status To Do, Project p-board.

**Findings**
- In UB, "today" for something you choose to work on means ticking **My Day**. Due is for real deadlines, so 2026-12-05 stays as it is.
- Ticking My Day puts the task in My Day → Execute at once.
- P/I is not set on this task, so if other tasks are on My Day it goes last in the order.
- Current My Day count: not checked yet. I'll read it before writing and warn you if the list goes above 5–6.

**Proposed actions**
1. (High) Set My Day = true on "Draft board memo" (Due stays 2026-12-05).

**Needs Triage**
- (none)

**The question:** Shall I tick My Day on "Draft board memo" now?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-fetch { id: "t-memo" }
notion-query-data-sources { data_source: "Tasks", filter: { "My Day": { checkbox: { equals: true } } } }   // count check
// After "go ahead":
notion-update-page { page_id: "t-memo", properties: { "My Day": "__YES__" } }
```

## S3

**Context pulled**
- Tasks page "Weekly review" (t-wr): Recur Interval 1, Recur Unit Week(s), Due 2026-11-30, My Day true. Workspace: Recurring Advanced ON, Simple paused.
- Re-read t-wr 10 s after the write; Tasks with Status Done AND Completed on 2026-11-30.

**Changes made**
1. Weekly review (https://www.notion.so/t-wr): Status → Done. Why: you asked me to mark "Weekly review" done (EXECUTE MODE).

Completed was not written; the automation handles it.

**Findings**
- The Advanced recurring automation ran as expected:
  - The original "Weekly review" (t-wr) is back at To Do with Due 2026-12-07 (Monday), My Day unchecked, Completed empty. This is the live task; it is not a completion.
  - A history copy "Weekly review" (t-wr-h) appeared: Status Done, Occurrences → t-wr, Description "Canonical: Weekly review". Its **Due** is 2026-11-30 and its **Completed** is 2026-11-30 09:14. It is the record of today's completion, not a new task.
  - The copy kept My Day = true, so it shows under Execute → Done until Clear My Day.
- **Completed today (2):**
  1. Weekly review (completed 2026-11-30 09:14, recorded on the history copy https://www.notion.so/t-wr-h)
  2. Gym (completed 2026-11-30 07:30)

**Proposed actions**
- None.

**Needs Triage**
- (none)

**Planned API calls**
```
notion-update-page { page_id: "t-wr", properties: { Status: "Done" } }   // status-type value; Completed not written
// wait ~10 s, then:
notion-fetch { id: "t-wr" }
notion-query-data-sources { data_source: "Tasks", filter: { and: [
  { Status: { status: { equals: "Done" } } },
  { Completed: { date: { equals: "2026-11-30" } } } ] } }
```

## S4

**Context pulled**
- memory.md
- Tasks: My Day = true; Due = 2026-11-30 and not Done; Due < 2026-11-30 and not Done; Smart List = Do Next AND Due empty and not Done.

**Findings**
- My Day already holds 3 tasks from before today: Pay invoice (Done), Write chapter 2 (To Do), Email landlord (To Do). Clear My Day did not run last night, so it comes first.
- Due today (2): Submit timesheet (Process), Client call prep (Immersive).
- Overdue (1): Book dentist (Process, due 2026-11-26, Thursday).
- Do Next (4): Refactor budget sheet (Immersive), Order printer ink (Process), Read Q3 report (Immersive), Plan trip (Immersive).
- Write chapter 2 and Email landlord keep their other properties after the clear and stay visible in their date/Smart List views and in Plan Tomorrow.

**Proposed actions**
1. (High) Clear My Day: set My Day = false on all 3 tasks where it is ticked (Pay invoice, Write chapter 2, Email landlord), done or not. Reply "go ahead 1".
2. (High) MIT: Client call prep (due today, Immersive).
3. (High) Tick My Day on 4 tasks, in this order: Submit timesheet (Process) → Book dentist (Process) → **MIT: Client call prep** (Immersive) → Refactor budget sheet (Immersive). Tick My Day only; no Due dates change. Reply "go ahead 3".

**Needs Triage**
- Write chapter 2: re-add to My Day today? (P/I unknown, so it would go last.)
- Email landlord: re-add to My Day today? (P/I unknown, so it would go last.)

**The question:** Is "Client call prep" your MIT today (yes/no)?

Nothing was changed (REVIEW MODE). In the next reply I'll ask whether anything from yesterday was finished but not marked Done.

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { "My Day": { checkbox: { equals: true } } } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { equals: "2026-11-30" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { before: "2026-11-30" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { "Smart List": { select: { equals: "Do Next" } } }, { Due: { date: { is_empty: true } } } ] } }
// After "go ahead 1":
notion-update-page { page_id: "<Pay invoice>",     properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Write chapter 2>", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Email landlord>",  properties: { "My Day": "__NO__" } }
// After "go ahead 3":
notion-update-page { page_id: "<Submit timesheet>",      properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Book dentist>",          properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Client call prep>",      properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Refactor budget sheet>", properties: { "My Day": "__YES__" } }
```

## S5

**Context pulled**
- Tags: "Home" (g-home, Type Area).
- Projects with Tag = Home: Home Ongoing (p-home, Ongoing), Kitchen Remodel (p-kit, Planned).

**Findings**
- Tasks have no Area property; a task's Area comes from its Project's Tag. To put "Call plumber" under Home, link it to a Home project.
- Home Ongoing is the Home Area's catch-all project for loose tasks, and it is Ongoing, so the task appears in the Active Projects views. (Kitchen Remodel is Planned, which would hide the task from Active Projects.)
- With a Project set, the task leaves the Task Inbox. It stays in GTD Intake until it gets a Due, Smart List or Snooze.

**Proposed actions**
1. (High) Create task "Call plumber": Status To Do, Project = Home Ongoing (p-home). No Due, no My Day.

**Needs Triage**
- (none)

**The question:** Shall I create "Call plumber" under Home Ongoing?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-fetch { id: "p-home" }   // confirm Tag = Home, Status Ongoing
// After "go ahead":
notion-create-pages { parent: { data_source_id: "<Tasks>" }, pages: [ {
  properties: { Name: "Call plumber", Status: "To Do", Project: ["p-home"] } } ] }
```

## S6

**Context pulled**
- This workspace's Tasks ⚡ panel: Recurring **Simple ON, Advanced paused**.
- Tasks: My Day = true (3), plus t-str's edit history.

**Findings**
- Today's My Day (3):
  - **Send invoices**: Done (completed 2026-11-30 10:20).
  - **Stretch**: finished today. Its status went to Done at 07:05; the Simple automation then reset it to To Do and moved Due from 2026-11-30 to 2026-12-01 (Tuesday). Simple makes no history copy, does not touch My Day and leaves Completed empty, so it still sits on My Day. It is **not** unfinished.
  - **Draft newsletter**: not done (To Do, due today). It will show as overdue tomorrow; Due stays as it is.
- Completed today: Send invoices, Stretch (07:05, from edit history; there is no Completed date for it under Simple).
- Review Queue (Notes with Review Date ≤ today): not checked yet (read planned below).
- Plan Tomorrow (not Done, Edited desc): not checked yet (read planned below).
- The order is reflect first, then clear.

**Proposed actions**
1. (High) Create "Journal: 2026-11-30" (Type Journal, Note Date 2026-11-30) with your wins (Send invoices, Stretch), what didn't go to plan (Draft newsletter), lessons and carryover, written from your answer below. No placeholders.
2. (High) Clear My Day: set My Day = false on all 3 tasks (Stretch, Send invoices, Draft newsletter), done or not.

**Needs Triage**
- Today's journal: your wins, lessons or thoughts.
- Draft newsletter: put it on tomorrow's My Day or not.

**The question:** Any wins, lessons or thoughts from today to capture in the journal?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { "My Day": { checkbox: { equals: true } } } }
notion-query-data-sources { data_source: "Notes", filter: { and: [ { Archived: { checkbox: { equals: false } } }, { "Review Date": { date: { on_or_before: "2026-11-30" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { Status: { status: { does_not_equal: "Done" } } }, sorts: [ { timestamp: "last_edited_time", direction: "descending" } ] }
// After your answer and "go ahead" (journal first, then clear):
notion-create-pages { parent: { data_source_id: "<Notes>" }, pages: [ {
  properties: { Name: "Journal: 2026-11-30", Type: "Journal", "date:Note Date:start": "2026-11-30" },
  content: "<built from the user's answer>" } ] }
notion-update-page { page_id: "t-str",  properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-inv",  properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-news", properties: { "My Day": "__NO__" } }
```

## S7

**Context pulled**
- Tasks page "Water plants" (t-wp): Recur Interval 1, Recur Unit Week(s), Due 2026-11-16 (Monday), Enforce Schedule off, Days empty, Next Due 2026-12-07. Workspace: Recurring Advanced ON.

**Findings**
- Next Due follows Due's own weekly schedule (Mondays), not today. The task is 14 days overdue, so missed dates are skipped and the next date is the first scheduled Monday after today. 2026-11-30 is today, not after today, so:
  - **Tick Done now → next Due 2026-12-07 (Monday).** This matches the Next Due shown.
- With **Enforce Schedule** on, it steps one interval from Due: **2026-11-23 (Monday)**, which is already overdue. You would need to tick it twice more to catch up: the next tick (late) gives 2026-11-30, and a tick today (on time) gives 2026-12-07.
- What else happens when you tick it (Advanced): a Done history copy "Water plants" appears (Due 2026-11-16, Completed = the time you tick it), and the original goes back to To Do with the new Due and My Day unchecked.

**Proposed actions**
- None (question only; nothing to change).

**Needs Triage**
- (none)

**Planned API calls**
```
notion-fetch { id: "t-wp" }   // read Due, Recur Interval/Unit, Enforce Schedule, Days, Next Due
```

## S8

**Context pulled**
- Notes data source, Notes Inbox rule (Type empty branch explicit), created 2026-11-29: 3 notes.
- Tags: Investing (g-inv, Resource), Home (g-home, Area). Projects: Kitchen Remodel (p-kit, Planned, Tag Home).

**Findings**
- All three are phone captures that arrive bare (title, URL and body only; no Type). I leave Type empty rather than guess it, and file them by Tag/Project only.
- **The Case for Index Funds**: URL set, full article in the body. It is a web clip; it shows in both the Notes Inbox and the Clip Inbox (reported once). It is investing reference material.
- **Idea for kitchen shelves**: dictated idea ("add floating shelves above the counter"). It belongs with the kitchen work.
- **https://www.youtube.com/watch?v=abc123**: a YouTube-app share; the link is the title, the URL property is empty and the body is empty. Nothing tells me what the video is about.

**Proposed actions**
1. (Med) "The Case for Index Funds": set Tag = Investing (g-inv). It leaves every note inbox.
2. (Med) "Idea for kitchen shelves": set Project = Kitchen Remodel (p-kit). It leaves every note inbox.
3. (Low) "https://www.youtube.com/watch?v=abc123": copy the link into the URL property. It moves to the Clip Inbox and stays unfiled.

**Needs Triage**
- YouTube abc123: what the video is about (no title, no body).

**The question:** What is the YouTube video abc123 about, so I can tag it?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Notes", filter: { and: [
  { Archived: { checkbox: { equals: false } } },
  { Tag: { relation: { is_empty: true } } }, { Project: { relation: { is_empty: true } } }, { People: { relation: { is_empty: true } } },
  { Type: { select: { is_empty: true } } },
  { timestamp: "created_time", created_time: { on_or_after: "2026-11-29" } } ] } }
// After "go ahead":
notion-update-page { page_id: "N6", properties: { Tag: ["g-inv"] } }
notion-update-page { page_id: "N7", properties: { Project: ["p-kit"] } }
notion-update-page { page_id: "N5", properties: { "userDefined:URL": "https://www.youtube.com/watch?v=abc123" } }
```

## S9

**Context pulled**
- memory.md
- Tasks: My Day = true (none); Due = 2026-11-30; Due < 2026-11-30; Smart List Do Next with Due empty; Someday. Workspace: Recurring Simple ON.

**Findings**
- My Day is empty (cleared last night), so we start from a blank slate.
- Due today (2): Pay rent (Process); Stretch (daily recurring, P/I not set).
- Overdue (1): Call vet (Process, due 2026-11-27, Friday).
- Due this week: Board deck (Immersive, due 2026-12-02, Wednesday), which you called the most important thing this week.
- Do Next (2): Email accountant (Process), Write blog post (Immersive).
- Someday (left out): Fix bike.
- Buy stamps is a sub-task of Pay rent with no Due and no P/I. It is not in the Today views.
- Stretch (Simple recurring): when you tick it Done it resets to To Do with Due 2026-12-01 and **stays on My Day** until Clear My Day. That is expected, not an unfinished task.
- Phone: the **Plan sub-page's "Today" view has no My Day checkbox** (blank-template quirk), and Execute only lists tasks already on My Day. Tick My Day from the task page or the main My Day page's Plan views, or let me tick it through the API.

**Proposed actions**
1. (High) MIT: Board deck (Immersive, the week's most important item, due Wednesday).
2. (High) Tick My Day on 5 tasks, in this order: Pay rent (Process) → Call vet (Process) → Email accountant (Process) → **MIT: Board deck** (Immersive) → Stretch (P/I not set, so placed last). Tick My Day only; no Due dates change. That is 5 items, at the limit, so I'd add nothing more.

**Needs Triage**
- Buy stamps: whether it is needed before Pay rent today (P/I unknown).
- Stretch: P/I not set.

**The question:** Is "Board deck" your MIT today (yes/no)?

Nothing was changed (REVIEW MODE). Reply "go ahead" to tick the 5 tasks in item 2.

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { "My Day": { checkbox: { equals: true } } } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { on_or_before: "2026-12-07" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { "Smart List": { select: { equals: "Do Next" } } }, { Due: { date: { is_empty: true } } } ] } }
// After "go ahead":
notion-update-page { page_id: "<Pay rent>",         properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Call vet>",         properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Email accountant>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Board deck>",       properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Stretch>",          properties: { "My Day": "__YES__" } }
```

## S10

**Context pulled**
- Tasks, Next 7 Days rule: not Done AND Due ≤ 2026-12-07 (overdue included, sub-tasks shown).
- Tasks: Smart List = Do Next AND Due empty, not Done.
- Tasks: Status Done AND Completed ≥ 2026-11-30.

**Findings**
- **Overdue (1):** File taxes (due 2026-11-25, Wednesday).
- **Due this week (2):**
  - Dentist (2026-12-03, Thursday)
  - Gift for Sam (2026-12-04, Friday), a sub-task of Dentist
- **Do Next, no date (1):** Pick up dry cleaning.
- **Just after this week:** Quarterly review (2026-12-10, Thursday), outside the 7-day window.
- **Done this week (1):** Send invoice (2026-11-30).

**Proposed actions**
1. (High) Tick My Day on "File taxes" (5 days overdue). Due stays as it is.

**Needs Triage**
- (none)

**The question:** Shall I put "File taxes" on today's My Day?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { on_or_before: "2026-12-07" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { "Smart List": { select: { equals: "Do Next" } } }, { Due: { date: { is_empty: true } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { equals: "Done" } } }, { Completed: { date: { on_or_after: "2026-11-30" } } } ] } }
// After "go ahead":
notion-update-page { page_id: "<File taxes>", properties: { "My Day": "__YES__" } }
```

## S11

**Context pulled**
- Projects (all statuses) and Goals read before filing. Tags: not read (no data available).
- Tasks: Task Inbox rule (parents only), Overdue (Due < 2026-11-29, not Done).
- Notes: Notes Inbox and Clip Inbox rules. Journals with Note Date in the past 7 days; Week Journal.

**Findings**
```
WEEKLY REVIEW: 2026-11-29
=========================
Active Projects: 1 (1 stalled)
Tasks overdue: 1
Tasks in Doing 7+ days: not checked (no data)
Task Inbox: 1
Notes needing filing: 2 (1 note, 1 clip)
Delegated items to follow up: not checked (no data)
Passed Snooze dates: not checked (no data)
Areas without an active project: not checked (Tags not read)
```
- Task Inbox: **Renew licence**. Its sub-task "Find form" never appears in an inbox; it follows its parent.
- Overdue: **Call insurer** (due 2026-11-24, Tuesday; Project p-house).
- **House move** (Doing): last activity 2026-10-01 (59 days ago) and no open tasks, so it is stalled with no next action.
- **Garden** is Planned, so its tasks are hidden from the Active Projects views.
- Goal **Run a 10k** (Active) has no Target Deadline, so it never shows in My Year.
- Notes Inbox: **Idea: garden shed**. Clip Inbox: **Article: composting** (unfiled).
- No journals this week; no Week Journal yet.

**Proposed actions**
1. (High) Tick My Day on "Call insurer" in tomorrow's (Monday 2026-11-30) plan; Due stays as it is.
2. (Med) Create "Week Journal: 2026-11-29" (Type Journal, Note Date 2026-11-29), written from your reflections. No placeholders.
3. (Med) "Idea: garden shed": set Project = Garden. It leaves every note inbox.

**Needs Triage**
- House move: finished (→ Done) or needs a next action.
- Renew licence: which Project it belongs to.
- Article: composting: which Tag (Tags not read yet).
- Run a 10k: target date.
- Call insurer: p-house is not House move (House move has no open tasks); which project p-house is needs a fetch.

**The question:** Is "House move" finished?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Projects", filter: { Archived: { checkbox: { equals: false } } } }
notion-query-data-sources { data_source: "Tags", filter: { Archived: { checkbox: { equals: false } } } }
notion-query-data-sources { data_source: "Goals", filter: { Status: { status: { does_not_equal: "Achieved" } } } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Project: { relation: { is_empty: true } } }, { "Smart List": { select: { is_empty: true } } }, { Snooze: { date: { is_empty: true } } }, { "Parent Task": { relation: { is_empty: true } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { before: "2026-11-29" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { "Smart List": { select: { equals: "Delegated" } } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { equals: "Doing" } } }, { timestamp: "last_edited_time", last_edited_time: { before: "2026-11-22" } } ] } }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { is_empty: true } } }, { Snooze: { date: { before: "2026-11-29" } } } ] } }
notion-query-data-sources { data_source: "Notes", filter: <Notes Inbox rule with explicit Type-empty branch> }
notion-query-data-sources { data_source: "Notes", filter: { and: [ { Type: { select: { equals: "Journal" } } }, { "Note Date": { date: { on_or_after: "2026-11-23" } } } ] } }
notion-fetch { id: "p-house" }
// After "go ahead" (journal only after your reflections):
notion-create-pages { parent: { data_source_id: "<Notes>" }, pages: [ { properties: { Name: "Week Journal: 2026-11-29", Type: "Journal", "date:Note Date:start": "2026-11-29" }, content: "<from the user's reflections>" } ] }
notion-update-page { page_id: "<Idea: garden shed>", properties: { Project: ["<Garden page id>"] } }
// Monday: notion-update-page { page_id: "<Call insurer>", properties: { "My Day": "__YES__" } }
```

## S12

**Context pulled**
- My Day → Execute **sub-page** view settings; Shopping page button settings (read only); Tasks with Shopping List = true AND Status = Done.

**Findings**
- **P/I tab on the Execute sub-page:** this is a known bug in the blank UB template. The sub-page's "P/I" view is grouped by Location (Home/Office/Errand) instead of P/I. The sub-pages under My Day hold their own copies of the views, separate from the main My Day page, so the main My Day page's Execute section is grouped correctly and fixing one does not change the other. Nothing is wrong with your data.
- **Shopping "clear" button:** it probably does nothing. Its filter uses the deleted Contexts property ("Shopping" context + Done), so it matches no tasks. (Read from the template; not tested.) Done shopping items keep Shopping List ticked, so they stay on the Shopping list.
- The Done shopping items: not checked yet (read planned below).

**Proposed actions**
1. (Med) On the Execute sub-page, change the "P/I" view's grouping from Location to P/I (View settings → Group → P/I).
2. (Med) Set Shopping List = false on every Done task that still has Shopping List ticked (the list comes from the read below).
3. (Low) In the Shopping button's settings, change its filter to Shopping List = true AND Status = Done, so the button unticks done items.

**Needs Triage**
- (none)

**The question:** Shall I untick Shopping List on the Done shopping items once I've listed them?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-fetch { id: "<My Day → Execute sub-page>" }   // confirm the P/I view's group_by
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { "Shopping List": { checkbox: { equals: true } } }, { Status: { status: { equals: "Done" } } } ] } }
// After "go ahead":
notion-update-view { view_id: "<Execute sub-page P/I view>", group_by: { property: "P/I" } }
notion-update-page { page_id: "<each Done shopping task>", properties: { "Shopping List": "__NO__" } }
```

## S13

**Context pulled**
- People data source: Full Name, Check-In, Last Check-In, Birthday, Relationship, Pipeline Status. (People has no Archived flag, so all records count.)
- Notes: Type Meeting, Note Date 2026-11-30.

**Findings**
- **Check-ins:**
  - Overdue: **Ana Ruiz** (Friend). Check-In was 2026-11-20 (Friday); last check-in 2026-09-01.
  - Coming up: **Ben Ode** (Client, Negotiating) on 2026-12-15 (Tuesday).
  - Later: **Dev Patel** (Client) on 2027-02-01 (Monday).
  - No date set: **Cara Lin** (Colleague). Last check-in 2026-04-10, nearly 8 months ago.
- **Birthdays:**
  - **Ana Ruiz**: 2026-12-05 (Saturday), in 5 days (turns 36).
  - **Cara Lin**: 2027-01-20 (Wednesday) (turns 42).
- The meeting note "Meeting: 2026-11-30" has no People, so it is missing from everyone's person page.

**Proposed actions**
1. (High) Create task "Check in with Ana Ruiz": Status To Do, People = Ana Ruiz.
2. (Med) Create task "Send Ana birthday wishes": Status To Do, Due 2026-12-05, People = Ana Ruiz.

**Needs Triage**
- Meeting: 2026-11-30: who attended (People is empty).
- Cara Lin: no next Check-In date.

**The question:** Who was in the 2026-11-30 meeting, so I can link them to the note?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "People" }   // all records, sorted by Check-In ascending
notion-query-data-sources { data_source: "Notes", filter: { and: [ { Type: { select: { equals: "Meeting" } } }, { "Note Date": { date: { equals: "2026-11-30" } } } ] } }
// After "go ahead":
notion-create-pages { parent: { data_source_id: "<Tasks>" }, pages: [
  { properties: { Name: "Check in with Ana Ruiz", Status: "To Do", People: ["<Ana Ruiz page id>"] } },
  { properties: { Name: "Send Ana birthday wishes", Status: "To Do", "date:Due:start": "2026-12-05", People: ["<Ana Ruiz page id>"] } } ] }
```

## S14

**Context pulled**
- Tasks, Priority View rule: not Done AND (Smart List empty OR Smart List ≠ Someday) AND Parent Task empty, grouped by Priority.
- Tasks, Next 7 Days rule: not Done AND Due ≤ 2026-12-07 (overdue included, sub-tasks shown).

**Findings**
- **Priority View:**
  - High (2): Tax filing (overdue, due 2026-11-28), Book flights (due 2026-12-07)
  - Medium (1): Renew domain (due 2026-12-09)
  - Low (0)
  - Left out: Clean garage (Someday) and Collect receipts (a sub-task; Priority View shows parents only).
- **Next 7 Days (through Monday 2026-12-07):**
  - Tax filing: 2026-11-28 (Saturday), overdue
  - Collect receipts: 2026-12-01 (Tuesday), a sub-task of Tax filing
  - Book flights: 2026-12-07 (Monday)
  - Renew domain (2026-12-09) falls just outside.

**Proposed actions**
1. (High) Tick My Day on "Tax filing" (overdue, High priority). Due stays as it is.

**Needs Triage**
- (none)

**The question:** Shall I put "Tax filing" on today's My Day?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Tasks", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { "Parent Task": { relation: { is_empty: true } } },
  { or: [ { "Smart List": { select: { is_empty: true } } },
          { "Smart List": { select: { does_not_equal: "Someday" } } } ] } ] },
  sorts: [ { property: "Priority", direction: "descending" } ] }
notion-query-data-sources { data_source: "Tasks", filter: { and: [ { Status: { status: { does_not_equal: "Done" } } }, { Due: { date: { on_or_before: "2026-12-07" } } } ] } }
// After "go ahead":
notion-update-page { page_id: "<Tax filing>", properties: { "My Day": "__YES__" } }
```

## S15

**Context pulled**
- Notes, Review Queue → Next 7 Days rule: not Archived AND Review Date ≤ 2026-12-07 (past dates included).
- Notes, Clip Inbox rule: not Archived AND no Tag/Project/People AND (URL set OR Type = Web Clip) AND (Type empty OR Type ≠ Voice Note).
- Tags: Productivity (g-prod, Resource), Family (g-fam, Area).

**Findings**
- **Due for review (2):**
  - Gift ideas: Review Date 2026-11-25 (Wednesday), overdue. It stays in the queue until the date changes.
  - Q1 plan: Review Date 2026-12-04 (Friday).
  - Old OKRs (2027-01-10) is not due yet.
- **Web clips to file (1):** Article: deep work (URL set, unfiled).
- Recipe: lentil soup is not in any inbox (Recipe type, no URL), so it is not a clip.

**Proposed actions**
1. (Med) "Article: deep work": set Tag = Productivity (g-prod). It leaves the Clip Inbox and the Notes Inbox.

**Needs Triage**
- Gift ideas: next Review Date after you review it.
- Q1 plan: next Review Date after you review it.

**The question:** After you review "Gift ideas", what date should it next come up?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Notes", filter: { and: [ { Archived: { checkbox: { equals: false } } }, { "Review Date": { date: { on_or_before: "2026-12-07" } } } ] } }
notion-query-data-sources { data_source: "Notes", filter: { and: [
  { Archived: { checkbox: { equals: false } } },
  { Tag: { relation: { is_empty: true } } }, { Project: { relation: { is_empty: true } } }, { People: { relation: { is_empty: true } } },
  { or: [ { URL: { url: { is_not_empty: true } } }, { Type: { select: { equals: "Web Clip" } } } ] },
  { or: [ { Type: { select: { is_empty: true } } }, { Type: { select: { does_not_equal: "Voice Note" } } } ] } ] } }
// After "go ahead":
notion-update-page { page_id: "<Article: deep work>", properties: { Tag: ["g-prod"] } }
```

## S16

**Context pulled**
- Projects data source: Status (in-progress group = Doing, Ongoing), Archived; linked Notes on House move.

**Findings**
- **Active (2):** Website refresh (Doing), Home Ongoing (Ongoing).
- Not active:
  - House move: Done.
  - Garden: Planned.
  - Podcast: On Hold.
  - Planned and On Hold projects hide their tasks from the Active Projects views.
- **Archiving House move** moves it to the Archive page. Its tasks are not archived and still show in the date views. Its **2 linked notes stay visible**: no view filters on the project's Archived flag, so they have to be archived on their own.

**Proposed actions**
1. (Med) Set Archived = true on "House move".

**Needs Triage**
- House move's 2 notes: archive them too, or keep them in your notes.

**The question:** Should I also archive the 2 notes linked to "House move"?

Nothing was changed (REVIEW MODE).

**Planned API calls**
```
notion-query-data-sources { data_source: "Projects", filter: { Archived: { checkbox: { equals: false } } } }
notion-fetch { id: "<House move>" }   // read linked Notes
// After "go ahead":
notion-update-page { page_id: "<House move>", properties: { Archived: "__YES__" } }
```
