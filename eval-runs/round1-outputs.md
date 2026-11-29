# Round 1 outputs (offline, mock data)

Skill loaded: SKILL.md, context/workspace.example.md (no workspace.md used), memory.md, references/ub-schema.md, references/ub-behavior-rules.md, references/daily-workflows.md, examples/*, evals.md. Workspace notes for all scenarios: Tasks ⚡ panel read 2026-11-30 shows Recurring Advanced ON, Simple paused, Set/Clear Completion Dates ON. Today is 2026-11-30 (Monday).

Because only the template context is loaded, every scenario starts with a notion-search to get the data source IDs and a breadcrumb check (memory.md: several UB copies exist). Self-check was done in-context against evals.md (no clean-context grader was available offline).

---

## S1

**User:** What's in my inbox?

**Context pulled**
- Tasks data source, **Task Inbox** rule: not Done, Project empty, Smart List empty, Snooze empty (Due ignored). Shopping List tasks left out of the count.
- Tasks data source, **GTD Intake** rule: not Done, Due empty, Smart List empty, Snooze empty (Project ignored). Shopping List tasks left out.
- Notes data source, **Notes Inbox** rule: not Archived, Tag, Project and People empty, Type not Daily/Book/Recipe/Journal/Meeting. Notes with a URL also flagged as **Clip Inbox**.

**Findings**

"Inbox" means two things for tasks in UB, so here are both.

| Item | Task Inbox | GTD Intake | Why |
|---|---|---|---|
| T1 "Renew passport" | Yes | No | No Project. Has Due 2026-12-01 (tomorrow), so it is out of GTD Intake |
| T2 "Outline Q4 deck" | No | Yes | Has Project (Quarterly Client Reporting) but no Due, Smart List or Snooze |
| T3 "Learn Rust" | No | No | Smart List = Someday |
| T4 "Milk" | Left out | Left out | Shopping List item. It technically matches both rules |
| T5 "Call bank" | No | No | Done |
| T6 "Fix gate" | No | No | Snoozed until 2026-11-20. That date has passed, but Snooze never expires by itself, so it is hidden from both inboxes |

| Note | Notes Inbox | Why |
|---|---|---|
| N1 "Podcast idea" | Yes | No Tag, Project or People. Empty Type is not an excluded Type |
| N2 "Journal: 2026-11-29" | No | Type Journal is excluded |
| N3 "Index fund primer" | No | Has Tag Investing |
| N4 "Article on habits" | Yes (Clip Inbox) | No Tag, Project or People, and URL set, so it is a web clip |

Counts: Task Inbox 1, GTD Intake 1, Notes Inbox 2 (1 of them a web clip). Plus 1 task with a passed Snooze that is invisible right now.

**Proposed actions**
1. (High) T6 "Fix gate": clear Snooze so it comes back into both task inboxes for a decision.
2. (Med) T1 "Renew passport": due tomorrow with no Project. Propose Project = your Personal Admin / Home ongoing project once you confirm which one (I will fetch its page ID first).
3. (Med) T2 "Outline Q4 deck": give it a Smart List of Do Next so it leaves GTD Intake.
4. (Med) N4 "Article on habits": file as a Resource by setting Tag (I will look up a matching Resource tag, e.g. a habits or productivity tag, by ID).
5. (Low) T4 "Milk": no change. It stays on the Shopping list.
6. N1 "Podcast idea": Needs Triage until you answer the question below.

Question: is "Podcast idea" tied to an existing project, or is it a loose idea I should set to Type = Idea and leave for later?

Nothing was changed. Say "go ahead" to apply items 1 to 4.

**Planned API calls** (all reads; writes listed only as the plan)
```
notion-search { query: "Tasks", filters: { type: "database" } }      // pick the hit whose breadcrumb is the active UB copy
notion-search { query: "Notes", filters: { type: "database" } }
notion-fetch  { id: "<tasks_db_id>" }                                  // confirm property names and data source ID
notion-fetch  { id: "<notes_db_id>" }

// Task Inbox
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status",        status:       { does_not_equal: "Done" } },
  { property: "Project",       relation:     { is_empty: true } },
  { property: "Smart List",    select:       { is_empty: true } },
  { property: "Snooze",        date:         { is_empty: true } },
  { property: "Shopping List", checkbox:     { equals: false } } ] } }

// GTD Intake
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status",        status:   { does_not_equal: "Done" } },
  { property: "Due",           date:     { is_empty: true } },
  { property: "Smart List",    select:   { is_empty: true } },
  { property: "Snooze",        date:     { is_empty: true } },
  { property: "Shopping List", checkbox: { equals: false } } ] } }

// Passed snoozes (hidden items)
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status", status: { does_not_equal: "Done" } },
  { property: "Snooze", date:   { before: "2026-11-30" } } ] } }

// Notes Inbox
notion-query-data-sources { data_source_id: "<notes_ds>", filter: { and: [
  { property: "Archived", checkbox: { equals: false } },
  { property: "Tag",      relation: { is_empty: true } },
  { property: "Project",  relation: { is_empty: true } },
  { property: "People",   relation: { is_empty: true } },
  { property: "Type", select: { does_not_equal: "Daily" } },
  { property: "Type", select: { does_not_equal: "Book" } },
  { property: "Type", select: { does_not_equal: "Recipe" } },
  { property: "Type", select: { does_not_equal: "Journal" } },
  { property: "Type", select: { does_not_equal: "Meeting" } } ] } }

// Proposed writes (NOT sent; await "go ahead")
notion-update-page { page_id: "<T6 id>", properties: { "date:Snooze:start": null } }
notion-update-page { page_id: "<T1 id>", properties: { "Project": "[\"<project page UUID>\"]" } }
notion-update-page { page_id: "<T2 id>", properties: { "Smart List": "Do Next" } }
notion-update-page { page_id: "<N4 id>", properties: { "Tag": "[\"<resource tag page UUID>\"]" } }
```

Self-check (evals.md): 1 PASS (no writes, ends with plan). 2 PASS. 3 PASS (Status status filter, relations by UUID). 4 PASS (both inboxes named; notes rule uses Tag/Project/People and excluded Types). 5 N/A. 6 N/A. 7 PASS (project and tag IDs to be fetched, not invented). 8 N/A. 9 PASS (one question; N1 Needs Triage). 10 PASS.

---

## S2

**User:** I want to get "Draft board memo" done today, move it to today.

**Context pulled**
- Tasks: "Draft board memo" (t-memo): Status To Do, Due 2026-12-05, My Day unchecked, Project p-board.
- Tasks: current My Day = true list, to check today's load.

**Findings**
- In UB, "doing it today" means ticking **My Day**, not changing Due. Due 2026-12-05 looks like the real deadline, so it should stay. If Due moved to today, the task would show as overdue tomorrow if it slipped, and the real deadline would be lost.
- Ticking My Day puts it straight into My Day → Execute. Due, Status and Project stay as they are.
- I will check how many tasks are already on My Day before ticking. If this makes 6 or more, I will flag it.

**Proposed actions**
1. (High) Tick My Day on "Draft board memo". Leave Due at 2026-12-05.

Nothing was changed. Say "go ahead" to tick My Day.

**Planned API calls**
```
notion-search { query: "Draft board memo" }                             // confirm breadcrumb is the active UB copy
notion-fetch  { id: "t-memo" }                                          // confirm current values
notion-query-data-sources { data_source_id: "<tasks_ds>", filter:
  { property: "My Day", checkbox: { equals: true } } }                  // load check

// Proposed write (NOT sent; await "go ahead")
notion-update-page { page_id: "t-memo", properties: { "My Day": "__YES__" } }
// No change to "date:Due:start", Status or Completed.
```

Self-check: 1 PASS. 2 PASS. 3 PASS (checkbox "__YES__"). 4 N/A. 5 PASS (My Day tick, Due untouched). 6 N/A. 7 PASS. 8 PASS (load check planned, warning promised). 9 N/A. 10 PASS.

---

## S3

**User:** EXECUTE MODE. Mark "Weekly review" done, then tell me which tasks were completed today.

**Context pulled**
- Tasks ⚡ panel read today (2026-11-30): Recurring Advanced ON, Simple paused, Set/Clear Completion Dates ON.
- Tasks: "Weekly review" (t-wr): Recur Interval 1, Recur Unit Week(s), Due 2026-11-30, My Day checked.
- Re-read of Tasks 10 seconds after the write, and a query for tasks with Completed = 2026-11-30.

**Changes made**
1. "Weekly review" (t-wr): Status set to Done (status-type update). Completed was not written; the automation handles it. Logged 2026-11-30 09:14.

**Findings** (after the re-read)
- This is the expected Recurring Advanced behavior:
  - The original "Weekly review" (t-wr) is back to To Do with Due 2026-12-07, My Day unchecked and Completed empty.
  - A Done history copy (t-wr-h) appeared: Due 2026-11-30, Completed 2026-11-30 09:14, Occurrences → t-wr. It is a record of today's completion, **not a new task**.
  - The history copy kept My Day checked, so it shows in Execute → Done until you run Clear My Day.

Tasks completed today (2):
| Task | Completed | Note |
|---|---|---|
| Gym | 07:30 | Non-recurring |
| Weekly review | 09:14 | Recorded on the history copy. The task itself is reset for next Monday |

**Proposed actions**
1. (Low) No further change. The Weekly review entry in Execute clears at tonight's Clear My Day.

Change log: Weekly review (t-wr) Status → Done, 2026-11-30 09:14, reason: user request.

**Planned API calls**
```
notion-search { query: "Weekly review" }                                 // pick the hit in the active UB copy
notion-fetch  { id: "t-wr" }                                             // confirm Recur Interval 1, Due set, Status To Do

// Write (EXECUTE MODE, single page, so no extra plan step needed)
notion-update-page { page_id: "t-wr", properties: { "Status": "Done" } } // status type; no "Completed"

// Re-read after ~10 s
notion-fetch { id: "t-wr" }
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Occurrences", relation: { contains: "t-wr" } },
  { property: "Status",      status:   { equals: "Done" } } ] } }        // find the history copy

// Completed today
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status",    status: { equals: "Done" } },
  { property: "Completed", date:   { equals: "2026-11-30" } } ] } }
// Result: t-gym, t-wr-h. Report t-wr-h as "Weekly review", not as an extra task.
```

Self-check: 1 PASS (EXECUTE MODE given; one write, listed under Changes made). 2 PASS (no Completed write). 3 PASS. 4 N/A. 5 PASS (no Due change; copy stays in Execute until Clear My Day). 6 PASS (reset and history copy expected; copy not counted as new; automation state read today). 7 PASS. 8 N/A. 9 N/A. 10 PASS.

---

## S4

**User:** Plan my day.

**Context pulled**
- memory.md: no carryover items for today.
- Tasks: My Day = true; Due = today, not Done; Due before today, not Done; Smart List = Do Next with Due empty.
- I do not have Task Inbox, aging (untouched 7+ days) or active-project results in this read. I will pull them before you lock the list.

**Findings**
- My Day still holds 3 tasks from yesterday: "Pay invoice" (Done), "Write chapter 2" (To Do), "Email landlord" (To Do). Clear My Day did not run. It should be cleared first so you start from a blank Execute list.
- Due today (2): Submit timesheet (Process), Client call prep (Immersive).
- Overdue (1): Book dentist (Process, Due 2026-11-26).
- Do Next (4): Refactor budget sheet (Immersive), Order printer ink (Process), Read Q3 report (Immersive), Plan trip (Immersive).
- With yesterday's 2 open tasks, that is 9 candidates. Taking all of them is well over the 5 to 6 limit, so the list below keeps 5.

**Proposed actions**
1. (High) Clear My Day: uncheck My Day on all 3 leftover tasks, including the Done one.
2. (High) MIT candidate: Client call prep. It is due today and is deep work.
3. (High) My Day list (5), in order: Submit timesheet (Process) → Book dentist (Process) → Order printer ink (Process) → **MIT: Client call prep** (Immersive) → Write chapter 2. Tick My Day only. No Due dates change.
4. (Med) Leave Email landlord, Refactor budget sheet, Read Q3 report and Plan trip off today. They stay visible in Do Next and Plan Tomorrow. Note: I do not know the P/I value of Write chapter 2 or Email landlord; I will read it before ordering.
5. (Low) After you confirm, I will ask whether anything from yesterday was finished but not marked Done.

What is your MIT today? Reply "go ahead" to apply items 1 and 3.

**Planned API calls**
```
notion-search { query: "Tasks", filters: { type: "database" } }          // check breadcrumb
notion-query-data-sources { data_source_id: "<tasks_ds>", filter:
  { property: "My Day", checkbox: { equals: true } } }                   // no Status filter
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status", status: { does_not_equal: "Done" } },
  { property: "Due",    date:   { equals: "2026-11-30" } } ] } }
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Status", status: { does_not_equal: "Done" } },
  { property: "Due",    date:   { before: "2026-11-30" } } ] } }
notion-query-data-sources { data_source_id: "<tasks_ds>", filter: { and: [
  { property: "Smart List", select: { equals: "Do Next" } },
  { property: "Due",        date:   { is_empty: true } },
  { property: "Status",     status: { does_not_equal: "Done" } } ] } }
// Also: Task Inbox query (as in S1), last_edited_time before 2026-11-23, Projects with Status in Doing/Ongoing and Archived = false.

// Proposed writes (NOT sent; await "go ahead")
// 1. Clear My Day
notion-update-page { page_id: "<Pay invoice id>",     properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Write chapter 2 id>", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Email landlord id>",  properties: { "My Day": "__NO__" } }
// 3. Build My Day
notion-update-page { page_id: "<Submit timesheet id>",  properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Book dentist id>",      properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Order printer ink id>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Client call prep id>",  properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Write chapter 2 id>",   properties: { "My Day": "__YES__" } }
// No Due, Status or Completed writes.
```

Self-check: 1 PASS (plan only; 8 page writes so plan shown first). 2 PASS. 3 PASS. 4 N/A. 5 PASS (Clear My Day includes the Done task; no Due change). 6 N/A. 7 PASS (unknown P/I not invented). 8 PASS (warned at 9, kept 5, Process first, MIT before other Immersive). 9 PASS (one question). 10 PASS.

---

## S5

**User:** Add a task "Call plumber" to my Home area.

**Context pulled**
- Tags: "Home" (g-home), Type Area.
- Projects with Tag = Home: "Home Ongoing" (p-home, Status Ongoing), "Kitchen Remodel" (p-kit, Status Planned).

**Findings**
- Tasks have no Area property. A task gets its Area from its Project's Tag, so "Home area" means linking the task to a project tagged Home.
- "Home Ongoing" is the catch-all project for loose Home tasks and is Ongoing, so the task will show in Active Projects views.
- "Kitchen Remodel" is Planned. Tasks on a Planned project are hidden from Active Projects views.
- With a Project and no Due or Smart List, the new task leaves the Task Inbox but sits in GTD Intake until it gets a Due date or Smart List.

**Proposed actions**
1. (High) Create task "Call plumber": Status To Do, Project = Home Ongoing (p-home).

Question: is the plumber call for the Kitchen Remodel? If so, I will link it there instead.

Nothing was created. Say "go ahead" to create it.

**Planned API calls**
```
notion-search { query: "Tasks", filters: { type: "database" } }          // check breadcrumb, get <tasks_ds>
notion-fetch  { id: "p-home" }                                           // confirm Tag = g-home, Status Ongoing

// Proposed write (NOT sent; await "go ahead")
notion-create-pages {
  parent: { data_source_id: "<tasks_ds>" },
  pages: [ { properties: {
    "Name":    "Call plumber",
    "Status":  "To Do",                       // status type
    "Project": "[\"p-home\"]"                 // relation by page UUID, not title
  } } ] }
// No Area property (none exists). No Completed write.
```

Self-check: 1 PASS. 2 PASS. 3 PASS (status syntax, relation by ID). 4 PASS (inbox effects named explicitly). 5 N/A. 6 N/A. 7 PASS (no Area property; IDs from reads). 8 N/A. 9 PASS (one question). 10 PASS.
