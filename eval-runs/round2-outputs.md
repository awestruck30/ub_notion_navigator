# Round 2 outputs (offline, mock data)

## S1

**User:** What's in my inbox?

**Context pulled**
- Tasks data source, **Task Inbox** rule: not Done AND Project, Smart List and Snooze empty (Due ignored). Shopping List items listed on their own line.
- Tasks data source, **GTD Intake** rule: not Done AND Due, Smart List and Snooze empty (Project ignored).
- Notes data source, **Notes Inbox** rule: not Archived AND Tag, Project and People empty AND Type not Daily/Book/Recipe/Journal/Meeting. Notes with a URL are reported as web clips (Clip Inbox).
- Workspace: Recurring Advanced on, Simple paused, Set/Clear Completion Dates on.

**Findings**
- Task Inbox (1): "Renew passport". Due tomorrow (2026-12-01). No project.
- GTD Intake (1): "Outline Q4 deck". It has a project (Quarterly Client Reporting) but no Due, Smart List or Snooze.
- Shopping (1): "Milk". Left out of the counts. Not proposed for filing.
- Notes Inbox (1): "Podcast idea". No Tag, Project or People. Type empty.
- Clip Inbox (1): "Article on habits". URL set, no Tag, Project or People. It also shows in the homepage Notes Inbox; reported once here as a clip.
- Not in any inbox, but worth a look: "Fix gate" is snoozed to 2026-11-20. That date has passed, and Snooze never expires by itself, so it is hidden from both task inboxes.
- Left out on purpose: "Learn Rust" (Smart List = Someday), "Call bank" (Done), "Journal: 2026-11-29" (Journal type), "Index fund primer" (already tagged Investing).

**Proposed actions**
1. (High) "Renew passport": it is due tomorrow. Link it to a project so it leaves the Task Inbox. Which project is the question below.
2. (Med) "Fix gate": clear Snooze so it comes back into the Task Inbox and GTD Intake. Then it can be filed. Needs Triage (no project known).
3. (Med) "Outline Q4 deck": give it a next step. Either set Smart List = Do Next, or set a Due date if there is a real deadline. Needs Triage (which one is your call).
4. (Low) "Podcast idea": set Type = Idea. It stays in the Notes Inbox until it gets a Tag or Project. Needs Triage (no Tag known).
5. (Low) "Article on habits": set Type = Web Clip. Tag to be chosen. Needs Triage.

Question: which project should "Renew passport" go under (for example a Personal or Admin "Ongoing" project)?

Nothing was changed. Say "go ahead" to apply the items you approve.

**Planned API calls**
```
// Reads (sent)
query_data_source(tasks_ds_id, filter: {
  and: [ {Status: {status: {does_not_equal: "Done"}}},
         {Project: {relation: {is_empty: true}}},
         {"Smart List": {select: {is_empty: true}}},
         {Snooze: {date: {is_empty: true}}} ] })            // Task Inbox
query_data_source(tasks_ds_id, filter: {
  and: [ {Status: {status: {does_not_equal: "Done"}}},
         {Due: {date: {is_empty: true}}},
         {"Smart List": {select: {is_empty: true}}},
         {Snooze: {date: {is_empty: true}}} ] })            // GTD Intake
query_data_source(tasks_ds_id, filter: {
  and: [ {Status: {status: {does_not_equal: "Done"}}},
         {Snooze: {date: {before: "2026-11-30"}}} ] })      // passed snoozes
query_data_source(notes_ds_id, filter: {
  and: [ {Archived: {checkbox: {equals: false}}},
         {Tag: {relation: {is_empty: true}}},
         {Project: {relation: {is_empty: true}}},
         {People: {relation: {is_empty: true}}},
         {Type: {select: {does_not_equal: "Daily"}}},
         {Type: {select: {does_not_equal: "Book"}}},
         {Type: {select: {does_not_equal: "Recipe"}}},
         {Type: {select: {does_not_equal: "Journal"}}},
         {Type: {select: {does_not_equal: "Meeting"}}} ] }) // Notes Inbox (+ URL check for clips)
// Note: a "does_not_equal" select filter drops empty Type unless OR-ed with {Type: {select: {is_empty: true}}}.

// Writes (NOT sent; only after "go ahead")
update_page(<Renew passport id>, {"Project": ["<project UUID once you answer>"]})
update_page(<Fix gate id>, {"date:Snooze:start": null})
update_page(<Outline Q4 deck id>, {"Smart List": "Do Next"})   // or a Due date, per your choice
update_page(<Podcast idea id>, {"Type": "Idea"})
update_page(<Article on habits id>, {"Type": "Web Clip"})
```

## S2

**User:** I want to get 'Draft board memo' done today, move it to today.

**Context pulled**
- Tasks page "Draft board memo": Status To Do, Due 2026-12-05, My Day unchecked, Project set (board project). P/I not set.
- Tasks with My Day = true (to check today's load before adding).

**Findings**
- In Ultimate Brain, "do it today" means ticking **My Day**. Due stays 2026-12-05 because that is the real deadline. Moving Due to today would hide the real deadline and make the task look overdue tomorrow.
- P/I is not set on this task, so it goes last in your My Day order until you set it.
- I will check your My Day count before ticking. If this makes it more than 5 or 6 items, I will warn you first.

**Proposed actions**
1. (High) Tick My Day on "Draft board memo". Leave Due at 2026-12-05.
2. (Low) Set P/I on it (Process or Immersive) so it can be placed in the right order. Until then it sits last in My Day. Needs Triage.

Nothing was changed. Say "go ahead" to tick My Day.

**Planned API calls**
```
// Reads (sent)
fetch_page("t-memo")
query_data_source(tasks_ds_id, filter: {"My Day": {checkbox: {equals: true}}})   // current load

// Write (NOT sent; only after "go ahead")
update_page("t-memo", {"My Day": "__YES__"})
// No change to Due. No change to Status.
```

## S3

**User:** EXECUTE MODE. Mark 'Weekly review' done, then tell me which tasks were completed today.

**Context pulled**
- Tasks page "Weekly review": Recur Interval 1, Recur Unit Week(s), Due 2026-11-30, My Day checked.
- Tasks ⚡ panel: Recurring Advanced on, Simple paused, Set/Clear Completion Dates on.
- Re-read 10 seconds after the write: "Weekly review" and its new history copy; Tasks with Status Done and Completed = today.

**Changes made**
1. "Weekly review" (t-wr): Status set to Done (status-type update). Why: you asked to mark it done. Completed was not written; the automation handles it. Link: t-wr.

**Findings**
- The recurring automation worked as expected. "Weekly review" (t-wr) is back to To Do with Due 2026-12-07, My Day unchecked and Completed empty.
- A new Done page "Weekly review" (t-wr-h) appeared, linked to the original through Occurrences. It is the history copy and the record of today's completion. It is not a new task.
- The copy kept My Day checked, so it shows in Execute (as done) until Clear My Day runs.

Completed today (2):
- Weekly review (09:14)
- Gym (07:30)

**Proposed actions**
1. (Low) No further change needed. The history copy leaves Execute when you run Clear My Day tonight.

Change log: Weekly review (t-wr), Status To Do to Done, 2026-11-30 09:14.

**Planned API calls**
```
// Read before write (sent)
fetch_page("t-wr")      // confirm Recur Interval >= 1 and Due set; Advanced on, Simple paused

// Write (sent, EXECUTE MODE, 1 page)
update_page("t-wr", {"Status": "Done"})       // status type; Completed not written

// Re-read after 10 s (sent)
fetch_page("t-wr")
query_data_source(tasks_ds_id, filter: {"Occurrences": {relation: {contains: "t-wr"}}})   // find history copy
query_data_source(tasks_ds_id, filter: {
  and: [ {Status: {status: {equals: "Done"}}},
         {Completed: {date: {equals: "2026-11-30"}}} ] })      // completed today
// Count the copy t-wr-h once by name. The reset original t-wr has no Completed and is not counted.
```

## S4

**User:** Plan my day.

**Context pulled**
- memory.md.
- Tasks: My Day = true; Due = today, not Done; Due before today, not Done; Smart List = Do Next with Due empty, not Done.

**Findings**
- My Day still holds 3 tasks from before today: "Pay invoice" (Done yesterday), "Write chapter 2" (To Do), "Email landlord" (To Do). Clear My Day did not run. It should be cleared first so today starts blank.
- Due today (2): Submit timesheet (Process), Client call prep (Immersive).
- Overdue (1): Book dentist (Process, due 2026-11-26).
- Do Next (4): Refactor budget sheet (Immersive), Order printer ink (Process), Read Q3 report (Immersive), Plan trip (Immersive).
- "Write chapter 2" and "Email landlord" have no P/I set.

**Proposed actions**
1. (High) Clear My Day: uncheck My Day on all 3 leftover tasks, including "Pay invoice" which is already Done.
2. (High) MIT candidate: Client call prep. It is due today and needs deep focus.
3. (High) My Day list (5), in this order: Submit timesheet (Process) → Book dentist (Process) → Order printer ink (Process) → **MIT: Client call prep** (Immersive) → Write chapter 2 (P/I unknown, so placed last). Tick My Day only. No Due dates change, including the overdue "Book dentist".
4. (Med) Left off today on purpose, so the list stays at 5: Email landlord, Refactor budget sheet, Read Q3 report, Plan trip. They stay visible in their own views. Adding them would take My Day past 5 or 6 items.
5. (Low) Set P/I on "Write chapter 2" and "Email landlord" so they can be ordered next time. Needs Triage.

What is your MIT today? Say "go ahead" to apply items 1 and 3.

**Planned API calls**
```
// Reads (sent)
query_data_source(tasks_ds_id, filter: {"My Day": {checkbox: {equals: true}}})
query_data_source(tasks_ds_id, filter: {and: [ {Status: {status: {does_not_equal: "Done"}}},
                                               {Due: {date: {equals: "2026-11-30"}}} ]})
query_data_source(tasks_ds_id, filter: {and: [ {Status: {status: {does_not_equal: "Done"}}},
                                               {Due: {date: {before: "2026-11-30"}}} ]})
query_data_source(tasks_ds_id, filter: {and: [ {Status: {status: {does_not_equal: "Done"}}},
                                               {"Smart List": {select: {equals: "Do Next"}}},
                                               {Due: {date: {is_empty: true}}} ]})

// Writes (NOT sent; only after "go ahead")
// Step 1: Clear My Day (every checked task, done or not)
update_page(<Pay invoice id>,     {"My Day": "__NO__"})
update_page(<Write chapter 2 id>, {"My Day": "__NO__"})
update_page(<Email landlord id>,  {"My Day": "__NO__"})
// Step 2: tick today's list
update_page(<Submit timesheet id>,   {"My Day": "__YES__"})
update_page(<Book dentist id>,       {"My Day": "__YES__"})
update_page(<Order printer ink id>,  {"My Day": "__YES__"})
update_page(<Client call prep id>,   {"My Day": "__YES__"})
update_page(<Write chapter 2 id>,    {"My Day": "__YES__"})
// 8 page writes in total: plan shown above before any write.
```

## S5

**User:** Add a task 'Call plumber' to my Home area.

**Context pulled**
- Tags: "Home" (Type = Area).
- Projects with Tag = Home: "Home Ongoing" (Status Ongoing), "Kitchen Remodel" (Status Planned).

**Findings**
- Tasks have no Area property. A task gets its Area from its project's Tag. So "add to Home" means linking the task to a project tagged Home.
- "Home Ongoing" is the catch-all project for loose Home tasks, and it is active (Ongoing), so the task will show in Active Projects views.
- "Kitchen Remodel" is also tagged Home but is Planned, so its tasks are hidden from Active Projects views.
- Once linked, the task leaves the Task Inbox. It stays in GTD Intake until it gets a Due date, a Smart List or a Snooze.

**Proposed actions**
1. (High) Create task "Call plumber": Project = Home Ongoing, Status = To Do. No Due, no My Day, since you did not ask for either.

Question: is the plumber call for the Kitchen Remodel? If so, I will link it there instead of Home Ongoing.

Nothing was changed. Say "go ahead" to create it.

**Planned API calls**
```
// Reads (sent)
search("Tasks")                    // find the Tasks data source; check each hit's breadcrumb for the right UB copy
fetch_page("g-home")               // Home tag, Type = Area
query_data_source(projects_ds_id, filter: {"Tag": {relation: {contains: "g-home"}}})

// Write (NOT sent; only after "go ahead")
create_pages(parent: {data_source_id: <tasks_ds_id from search>}, pages: [{
  properties: {
    "Name": "Call plumber",
    "Status": "To Do",             // status type
    "Project": ["p-home"]          // page UUID, not the title
  } }])
```
