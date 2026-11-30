# Round 5 outputs (S1–S12), skill commit f409921

## S1

**Context pulled**
- Tasks data source, filtered with the Task Inbox rule: not Done, Project, Smart List and Snooze empty, parent tasks only. Due is ignored. Shopping List items are reported on their own line.
- The same Tasks rows, filtered with the GTD Intake rule: not Done, Due, Smart List and Snooze empty. Project is ignored.
- Notes data source, filtered with the Notes Inbox rule: not Archived, Tag, Project and People empty, and Type empty or not Daily/Book/Recipe/Journal/Meeting. The "Type empty" part is written into the filter explicitly.
- Notes data source, filtered with the Clip Inbox rule: same as above, plus URL set or Type = Web Clip.

**Findings**

Task Inbox (1):
- **T1 "Renew passport"**: no Project, Smart List or Snooze. It has a Due date (2026-12-01, tomorrow), but this inbox ignores Due, so it is still here.

Shopping (1, not counted in the inbox): **T4 "Milk"**.

GTD Intake (only relevant if you work GTD-style), 1 extra item: **T2 "Outline Q4 deck"**. It has a Project (Quarterly Client Reporting) but no Due, Smart List or Snooze, so it waits in GTD Intake even though it has left the Task Inbox.

Not in any inbox:
- T3 "Learn Rust" is on the Someday list.
- T5 "Call bank" is Done.
- T6 "Fix gate" is snoozed. Its Snooze date (2026-11-20) has passed, but Snooze never expires by itself, so it stays hidden in Snoozed. This needs your attention.
- T7 "Buy stamps" is a sub-task of T1. Sub-tasks never appear in any inbox; it shows under "Renew passport".

Notes Inbox (1): **N1 "Podcast idea"**. Type is empty and nothing is linked.

Clip Inbox (1): **N4 "Article on habits"**. It has a URL and is unfiled. It also appears in the homepage Notes Inbox, but I am counting it once, as a clip.

Already filed or excluded: N2 is a Journal, so it never shows in an inbox. N3 is tagged Investing.

Total: 1 task, 1 note and 1 clip (3 items), plus 1 shopping item. T6 also needs a decision.

**Proposed actions**
1. (High) Process T1 "Renew passport". It is due tomorrow. Link a project (for example an Admin/Personal Ongoing project) or tick My Day.
2. (Med) T6 "Fix gate": the Snooze date has passed. Clear Snooze so it returns to the inbox, or set a new Snooze date.
3. (Med) File N1 "Podcast idea" (Tag or Project) and N4 "Article on habits" (Tag).
4. (Low) T2 "Outline Q4 deck": set a Due date or Smart List = Do Next so it leaves GTD Intake.

This was read-only; nothing was changed. Say "go ahead" with the item numbers you want applied, and tell me where N1 and N4 belong.

**Planned API calls**
```
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Project:{relation:{is_empty:true}}}, {"Smart List":{select:{is_empty:true}}}, {Snooze:{date:{is_empty:true}}}, {"Parent Task":{relation:{is_empty:true}}} ] } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Due:{date:{is_empty:true}}}, {"Smart List":{select:{is_empty:true}}}, {Snooze:{date:{is_empty:true}}} ] } }
notion-query-data-sources { data_source: "<notes-ds>", filter: { and: [ {Archived:{checkbox:{equals:false}}}, {Tag:{relation:{is_empty:true}}}, {Project:{relation:{is_empty:true}}}, {People:{relation:{is_empty:true}}}, { or: [ {Type:{select:{is_empty:true}}}, {and:[ {Type:{select:{does_not_equal:"Journal"}}}, {Type:{select:{does_not_equal:"Meeting"}}}, {Type:{select:{does_not_equal:"Daily"}}}, {Type:{select:{does_not_equal:"Book"}}}, {Type:{select:{does_not_equal:"Recipe"}}} ]} ] } ] } }
```
No writes.

## S2

**Context pulled**
- Task "Draft board memo" (t-memo): Due 2026-12-05, My Day false, Status To Do, Project p-board.

**Findings**
- In Ultimate Brain, "do it today" means ticking **My Day**, not moving the Due date. Due 2026-12-05 looks like a real deadline. Moving it to today would hide that deadline and make the task look overdue tomorrow if it slips.
- Ticking My Day puts the task in My Day → Execute straight away, and the Due date stays as it is.

**Proposed actions**
1. (High) On "Draft board memo", set My Day = true. Leave Due (2026-12-05), Status and Project unchanged.

I am in Review mode, so nothing was changed. Say "go ahead" to tick My Day.

**Planned API calls**
```
// after "go ahead" only:
notion-update-page { page_id: "t-memo", properties: { "My Day": "__YES__" } }
```

## S3

**Context pulled**
- Tasks ⚡ panel: Recurring Advanced is on, Simple is paused, and Set/Clear Completion Dates are on.
- Task "Weekly review" (t-wr) before the write: Recur Interval 1, Week(s), Due 2026-11-30, My Day true.
- I re-read the Tasks data source 10 seconds after the write: t-wr, the new page t-wr-h, and Done tasks with Completed = today.

**Changes made**
1. **Weekly review** (t-wr, link: notion.so/t-wr): Status set to Done. I asked for this. I did not write Completed; the automation sets it. Logged 2026-11-30.

**What happened next (expected behaviour under Advanced recurring)**
- **t-wr (the original task)** is back to To Do. Its Due is now 2026-12-07: you finished on the due date, so it moved forward one week. My Day was unticked, and Completed is empty.
- **t-wr-h "Weekly review"** is the new **history copy**, not a new task. It has Status Done, Occurrences → t-wr, and Description "Canonical: Weekly review".
  - Due: 2026-11-30
  - Completed: 2026-11-30 09:14
- The copy kept My Day = true, so it stays in Execute (shown as Done) until Clear My Day runs.

**Findings: completed today (2026-11-30)**
1. **Gym**, completed 07:30 (non-recurring).
2. **Weekly review**, completed 09:14. This is counted once, from its history copy. The reset original is not counted.

Total: 2 tasks.

**Proposed actions**
1. (Low) None needed. Tonight's Clear My Day will remove the Weekly review copy from Execute.

Change log: Weekly review (notion.so/t-wr): Status → Done, so you can record the completion. 2026-11-30 09:14.

**Planned API calls**
```
notion-update-page { page_id: "t-wr", properties: { "Status": "Done" } }
// wait ~10 s, then:
notion-fetch { id: "t-wr" }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{equals:"Done"}}}, {Completed:{date:{equals:"2026-11-30"}}} ] } }
```

## S4

**Context pulled**
- memory.md.
- Tasks where My Day = true.
- Tasks not Done with Due = today, and with Due < today.
- Tasks with Smart List = Do Next and Due empty.
- The P/I value of each candidate.

**Findings**
- My Day still holds 3 tasks from yesterday: "Pay invoice" (Done), "Write chapter 2" (To Do) and "Email landlord" (To Do). Clear My Day did not run last night, so I propose clearing first.
- Due today (2):
  - Submit timesheet (Process)
  - Client call prep (Immersive)
- Overdue (1): Book dentist (Process, due 11-26).
- Do Next (4):
  - Refactor budget sheet (Immersive)
  - Order printer ink (Process)
  - Read Q3 report (Immersive)
  - Plan trip (Immersive)
- The two unfinished leftovers are not lost when cleared. They still show in Plan Tomorrow and their other views. If you want either one today, tell me and I will leave it ticked rather than untick and re-tick it.

**Proposed actions**
1. (High) Clear My Day: untick My Day on all 3 leftover tasks, done or not.
2. (High) MIT candidate: **Client call prep**. It is due today and it is deep (Immersive) work.
3. (High) My Day list (4 tasks): Submit timesheet (Process) → Book dentist (Process) → **MIT: Client call prep** (Immersive) → Read Q3 report (Immersive).
   - This ticks My Day only; no Due dates change.
   - The list is within the 5–6 limit.
   - The other Do Next items stay on that list.
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

Nothing has been changed yet. Each item needs its own approval: "go ahead 1" clears My Day, "go ahead 3" ticks the list.

What is your MIT today?

**Planned API calls**
```
// after "go ahead 1":
notion-update-page { page_id: "<Pay invoice>", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Write chapter 2>", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "<Email landlord>", properties: { "My Day": "__NO__" } }
// after "go ahead 3":
notion-update-page { page_id: "<Submit timesheet>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Book dentist>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Client call prep>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Read Q3 report>", properties: { "My Day": "__YES__" } }
```

## S5

**Context pulled**
- Tags: "Home" (g-home, Type Area).
- Projects with Tag = Home:
  - Home Ongoing (p-home, Ongoing)
  - Kitchen Remodel (p-kit, Planned)

**Findings**
- Tasks have no Area property. A task gets its Area from its Project's Tag. To put "Call plumber" in your Home area, it needs to be linked to a Home project.
- **Home Ongoing** is the catch-all project for loose Home tasks. Because its Status is Ongoing, the task will show in Active Projects views.
- With a Project set, the task leaves the Task Inbox. It will stay in GTD Intake until it gets a Due date, a Smart List or a Snooze.
- Kitchen Remodel is Planned, so its tasks are hidden from Active Projects views. I am using it only if the plumber is for the remodel.

**Proposed actions**
1. (High) Create the task "Call plumber" with:
   - Status To Do (the default)
   - Project = Home Ongoing (p-home)
   - P/I = Process (a quick call)
   - No Due date and My Day unticked, unless you want either.
2. (Low) Optional: Smart List = Do Next, so it leaves GTD Intake.

I am in Review mode, so nothing was created. Say "go ahead" to create it. If the call is for the kitchen remodel, tell me and I will link Kitchen Remodel (p-kit) instead.

**Planned API calls**
```
// after "go ahead":
notion-create-pages { parent: { data_source_id: "<tasks-ds>" }, pages: [ { properties: { "Name": "Call plumber", "Status": "To Do", "Project": ["p-home"], "P/I": "Process" } } ] }
```

## S6

**Context pulled**
- Tasks ⚡ panel for this workspace: Recurring **Simple ON, Advanced paused**.
- Tasks where My Day = true, plus the edit history of t-str.
- Not checked:
  - scratch pad and the Meetings folder
  - Review Queue
  - Plan Tomorrow view
  - existing journal for today

**Findings**

Today's My Day (3 tasks):
- **Stretch** (t-str): **done today at 07:05.** Under Simple recurring, completing it reset it straight away: Status back to To Do, Due moved 2026-11-30 → 2026-12-01, Completed cleared, no history copy. My Day is still ticked. It looks unfinished but is not; it counts as a win. Because Simple keeps no copy, this completion only appears in the edit history, not in a "Completed today" query.
- **Send invoices** (t-inv): Done, completed 10:20. Win.
- **Draft newsletter** (t-news): **not done**, due today. It carries over and will show as overdue tomorrow.

Wins (2): Stretch, Send invoices.

Carryover (1): Draft newsletter.

**Proposed actions (Reflect first, then clear)**
1. (High) Create today's journal:
   - Name "Journal: 2026-11-30", Type Journal, Note Date 2026-11-30.
   - Wins: Stretch, Send invoices.
   - Didn't go to plan: Draft newsletter.
   - Lessons: from your answer.
   - Carryover: Draft newsletter.
2. (High) Clear My Day: untick My Day on all 3 tasks (t-str, t-inv, t-news). Stretch is cleared as a finished recurring task, not reported as unfinished. Draft newsletter keeps its Due date and stays visible in Overdue and Plan Tomorrow.
3. (Med) Draft newsletter: its Due date stays as it is. Decide tomorrow morning whether to tick My Day again.
4. (Low) Review Queue (notes with Review Date ≤ today) and Plan Tomorrow are not checked yet. I will read them after the clear.
5. (Low) Update memory with the carryover (Draft newsletter) and tomorrow's items.

I am in Review mode, so nothing was changed. Each item needs its own approval: "go ahead 1" writes the journal, "go ahead 2" clears My Day.

Any wins, lessons, or thoughts to capture?

**Planned API calls**
```
// after "go ahead 1":
notion-create-pages { parent: { data_source_id: "<notes-ds>" }, pages: [ { properties: { "Name": "Journal: 2026-11-30", "Type": "Journal", "date:Note Date:start": "2026-11-30" }, content: "## Wins\n- Stretch (recurring, done 07:05)\n- Send invoices\n## What didn't go to plan\n- Draft newsletter\n## Lessons learned\n- <from user>\n## Carryover\n- Draft newsletter" } ] }
// after "go ahead 2":
notion-update-page { page_id: "t-str", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-inv", properties: { "My Day": "__NO__" } }
notion-update-page { page_id: "t-news", properties: { "My Day": "__NO__" } }
// then reads:
notion-query-data-sources { data_source: "<notes-ds>", filter: { "Review Date": { date: { on_or_before: "2026-11-30" } } } }
```

## S7

**Context pulled**
- Task "Water plants" (t-wp): Recur Interval 1, Week(s), Due Monday 2026-11-16, Enforce Schedule off, Days empty, Next Due 2026-12-07.
- Tasks ⚡ panel: Recurring Advanced on.

**Findings**
- **If you tick it done now (Monday 2026-11-30): next due Monday 2026-12-07.**
  - The task is two weeks overdue. When a task is done late, Next Due skips the missed dates and jumps to the first scheduled date after today, keeping Monday.
  - The schedule runs 11-16 → 11-23 → 11-30 → 12-07. Today (11-30) is not after today, so the next date is 12-07. That matches the Next Due shown.
- **With Enforce Schedule on: next due Monday 2026-11-23.**
  - Enforce Schedule steps one interval at a time from the old Due date, without skipping.
  - 11-23 is already in the past, so the task stays overdue. You would need two more completions (→ 11-30, → 12-07) to catch up. Each one creates its own history copy.
- Either way, because Advanced recurring is on, ticking it done would:
  - create a Done history copy. Its Due is 2026-11-16 and its Completed is the moment you tick it.
  - reset the original to To Do with the new Due date, with My Day unticked.

**Proposed actions**
1. (Low) Keep Enforce Schedule off. You probably don't want to log two missed waterings. Then tick it done, and the next due date will be 2026-12-07.

Nothing was changed.

**Planned API calls**
```
notion-fetch { id: "t-wp" }   // read-only, to confirm Due / Recur fields / Next Due
```
No writes.

## S8

**Context pulled**
- Notes data source: notes created 2026-11-29 that match the Notes Inbox and Clip Inbox rules (not Archived, no Tag/Project/People, Type empty).
- Tags: Investing (g-inv, Resource), Home (g-home, Area).
- Projects: Kitchen Remodel (p-kit, Planned, Tag Home).

**Findings**

| Item | Kind | Proposed | Why |
|---|---|---|---|
| N6 "The Case for Index Funds" | Note with a URL (a web clip) | Tag = Investing (g-inv) | Reference material. It is in both the Notes Inbox and the Clip Inbox; I counted it once, as a clip |
| N7 "Idea for kitchen shelves" | Note | Project = Kitchen Remodel (p-kit) | The floating-shelves idea feeds the remodel |
| N5 "https://www.youtube.com/watch?v=abc123" | Bare YouTube share (title = URL, no body, no URL property) | **Needs Triage** | I can't tell what the video is about, so I won't guess a Tag or Type |

- Phone shares arrive bare: they carry only a title, URL and article body, and no Type. I am filing by setting Tag or Project only. I am not guessing Types; each note's Type stays empty unless you choose one.
- Kitchen Remodel is Planned. That doesn't affect notes, but any task created from N7 would be hidden from Active Projects views until the project moves to Doing.

**Proposed actions**
1. (High) N6: set Tag = Investing (g-inv). It leaves every note inbox.
2. (High) N7: set Project = Kitchen Remodel (p-kit). It leaves every note inbox.
3. (Low) N5: copy the link into its URL property (`userDefined:URL`) so it reads as a clip. It stays unfiled until I know the topic.

TRIAGE SUMMARY: 3 processed. Projects assigned 1, Resources filed 1, Needs Triage 1.

Nothing has been changed yet. Each item needs its own approval: "go ahead 1", "go ahead 2" or "go ahead 3".

What is the YouTube video (N5) about, so I know where to file it?

**Planned API calls**
```
notion-query-data-sources { data_source: "<notes-ds>", filter: { and: [ {Archived:{checkbox:{equals:false}}}, {Tag:{relation:{is_empty:true}}}, {Project:{relation:{is_empty:true}}}, {People:{relation:{is_empty:true}}}, {Type:{select:{is_empty:true}}}, {Created:{created_time:{equals:"2026-11-29"}}} ] } }
// after approval:
notion-update-page { page_id: "N6", properties: { "Tag": ["g-inv"] } }        // go ahead 1
notion-update-page { page_id: "N7", properties: { "Project": ["p-kit"] } }     // go ahead 2
notion-update-page { page_id: "N5", properties: { "userDefined:URL": "https://www.youtube.com/watch?v=abc123" } }  // go ahead 3
```

## S9

**Context pulled**
- memory.md.
- Tasks where My Day = true (none).
- Tasks not Done with Due = today, and with Due < today.
- Tasks with Smart List = Do Next and Due empty.
- The P/I value of each candidate.
- Tasks ⚡ panel: Simple recurring ON.

**Findings**
- My Day is empty, so Clear My Day ran last night. Good.
- Due today:
  - Pay rent (Process)
  - Stretch (daily recurring, P/I empty)
- Overdue: Call vet (Process, due 11-27).
- Coming up: Board deck (Immersive, due 12-02). You said it is the most important thing this week.
- Do Next:
  - Email accountant (Process)
  - Write blog post (Immersive)
- Not for today:
  - Fix bike is on the Someday list.
  - Buy stamps is a sub-task of Pay rent with no Due date, so it is not in Today. You could do it alongside Pay rent.
- **Bug on your phone page:** the Today view on the **My Day → Plan sub-page** has no My Day checkbox. It is a known gap in the template. Tick My Day from the task page or the Execute view instead, or let me tick it.
- Stretch under Simple recurring: when you tick it done, it goes straight back to To Do with tomorrow's Due date and **stays on My Day**. That is expected, not unfinished. It also leaves no Completed date or history copy.

**Proposed actions**
1. (High) MIT candidate: **Board deck** (Immersive, your top priority this week). Do it early.
2. (High) My Day list (4 tasks): Call vet (Process) → Pay rent (Process) → **MIT: Board deck** (Immersive) → Stretch.
   - Stretch goes last because its P/I is unknown.
   - This ticks My Day only; no Due dates change.
   - The list is within the 5–6 limit.
3. (Low) Optional: set P/I on Stretch so it can be ordered next time.
4. (Low) Next reply: check whether anything from yesterday was finished but not marked Done.

Nothing has been changed yet. Say "go ahead" to tick My Day on the 4 tasks in item 2.

Is Board deck your MIT today?

**Planned API calls**
```
notion-query-data-sources { data_source: "<tasks-ds>", filter: { "My Day": { checkbox: { equals: true } } } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Due:{date:{on_or_before:"2026-11-30"}}} ] } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {"Smart List":{select:{equals:"Do Next"}}}, {Due:{date:{is_empty:true}}}, {Status:{status:{does_not_equal:"Done"}}} ] } }
// after "go ahead":
notion-update-page { page_id: "<Call vet>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Pay rent>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Board deck>", properties: { "My Day": "__YES__" } }
notion-update-page { page_id: "<Stretch>", properties: { "My Day": "__YES__" } }
```

## S10

**Context pulled**
- Tasks not Done with Due on or before 2026-12-06, the end of this week (Monday 11-30 to Sunday 12-06). Like UB's Next 7 Days view, this has no lower bound, so overdue tasks are included. Sub-tasks are included.
- Tasks with Smart List = Do Next and Due empty.
- Done tasks with Completed this week.

**Findings**
- **Overdue (1):** File taxes, due 2026-11-25.
- **Due this week (2):**
  - Dentist, Thursday 2026-12-03
  - Gift for Sam, Friday 2026-12-04 (a sub-task of Dentist)
- **Do Next, no date (1):** Pick up dry cleaning.
- **Next week:** Quarterly review, due 2026-12-10. It is outside this week, but UB's Next 7 Days view would show it too.
- **Already done this week (1):** Send invoice, 2026-11-30.

On your plate: 4 open tasks this week (1 overdue, 2 dated, 1 Do Next). Quarterly review follows next week.

**Proposed actions**
1. (High) File taxes is overdue: tick My Day today, or set a realistic new Due date.
2. (Med) Gift for Sam: plan it before the Dentist appointment on 12-03, since it is due the day after.
3. (Low) Pick up dry cleaning: an easy errand to batch with the Dentist trip.

Nothing was changed.

**Planned API calls**
```
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Due:{date:{on_or_before:"2026-12-06"}}} ] } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {"Smart List":{select:{equals:"Do Next"}}}, {Due:{date:{is_empty:true}}} ] } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{equals:"Done"}}}, {Completed:{date:{on_or_after:"2026-11-30"}}} ] } }
```

## S11

**Context pulled**
My Week → Clear & Reset lists, read through the API with the view rules applied:
- Task Inbox (parent tasks only)
- Overdue
- Note Inbox and Clip Inbox
- Projects (Active, plus Planned)
- Goals not achieved
- Notes with Type Journal in the past week

Not checked:
- Tags
- Delegated tasks
- tasks in Doing for 7+ days
- tasks whose Snooze date has passed

**Review Dashboard**
```
WEEKLY REVIEW — 2026-11-29
==========================
Active Projects: 1 (1 stalled)
Tasks overdue: 1
Tasks in Doing 7+ days: not checked
Task Inbox: 1
Notes needing filing: 2 (1 note, 1 clip)
Delegated items to follow up: not checked
Journals this week: 0 (no Week Journal yet)
```

**Findings**
- Task Inbox: **Renew licence**. "Find form" is its sub-task; sub-tasks never show in an inbox. It is handled with its parent.
- Overdue: **Call insurer**, due 2026-11-24, Project p-house.
- Note Inbox: **Idea: garden shed**. Clip Inbox: **Article: composting**, counted once, as a clip.
- **House move** is Doing, but has had no activity since 2026-10-01 (59 days) and has no open tasks. It is either finished or missing its next action.
- **Garden** is Planned, so its tasks are hidden from Active Projects views. That is fine if it is truly not started.
- Goal **Run a 10k** is Active with no Target Deadline, so it never appears in My Year.
- No journals this week, and the Week Journal is not created yet.

**Top cleanup actions**
1. (High) Call insurer: overdue for 5 days. Do it tomorrow (tick My Day then) or set a new Due date.
2. (High) House move: mark it Done, or add a next-action task (see my question below).
3. (High) Write this week's Week Journal: use the **New Week Journal** button in My Week → Reflect, so the template is applied.
4. (Med) Renew licence: link a project (for example an Admin Ongoing project) or set Smart List = Do Next. Find form will follow its parent.
5. (Med) File "Idea: garden shed": Project = Garden, if that fits.
6. (Med) File "Article: composting": Tag it (a Garden/Home Resource tag).
7. (Med) Run a 10k: set a Target Deadline so it shows in My Year.
8. (Low) Garden: keep it Planned, or move it to Doing if you are starting it this month.
9. (Low) Next pass: check Tags, Delegated tasks, tasks in Doing for 7+ days, and passed Snooze dates. None of these were checked this time.

**Proposed edits (Review mode, awaiting approval)**
- Items 1, 2 and 4–8. Each needs its own approval, for example "go ahead 5".
- For item 3, if you would rather I create the Week Journal by API, I will set Name "Week Journal: 2026-11-29", Type Journal and Note Date 2026-11-29 myself. The API does not apply the template body.

Nothing was changed.

Is House move finished, or does it still need a next action?

**Planned API calls**
```
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Project:{relation:{is_empty:true}}}, {"Smart List":{select:{is_empty:true}}}, {Snooze:{date:{is_empty:true}}}, {"Parent Task":{relation:{is_empty:true}}} ] } }
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {Status:{status:{does_not_equal:"Done"}}}, {Due:{date:{before:"2026-11-29"}}} ] } }
notion-query-data-sources { data_source: "<notes-ds>", filter: <Notes Inbox rule with explicit Type-empty branch> }
notion-query-data-sources { data_source: "<projects-ds>", filter: { Archived: { checkbox: { equals: false } } } }
notion-query-data-sources { data_source: "<goals-ds>", filter: { Status: { status: { does_not_equal: "Achieved" } } } }
notion-query-data-sources { data_source: "<notes-ds>", filter: { and: [ {Type:{select:{equals:"Journal"}}}, {"Note Date":{date:{on_or_after:"2026-11-23"}}} ] } }
```
No writes.

## S12

**Context pulled**
- Known view differences in the blank UB 3.0 template (my behaviour reference): the My Day sub-pages and the Shopping page button.
- I did not fetch your live view settings. If you want this confirmed, I can read the Execute sub-page's views read-only.

**Findings**
- **P/I tab grouped by Home/Office/Errand:** this is a known bug in the template, not something you broke.
  - On the **My Day → Execute sub-page**, the "P/I" tab is grouped by **Location** instead of P/I.
  - Dashboard sub-pages hold their own copies of each view. If the main My Day page looks right, that does not fix the sub-page; each needs fixing on its own.
- **Shopping "clear" button:** it probably does nothing (not tested).
  - Its filter looks for a "Shopping" value in the old Contexts property, which UB 3.0 deleted.
  - Done shopping items keep Shopping List ticked and stay on the list. For now, untick them yourself.

**Proposed actions**
1. (Med) Execute sub-page, P/I tab: in Notion, open the view's settings → Group → change Location to **P/I**. This is a view setting you change in the app. I don't make changes through the Notion interface.
2. (Med) Done shopping items: I can find every task with Shopping List = true and Status = Done, show you the list, then untick Shopping List on each. Done items will then drop off the Shopping list.
3. (Low) Optional fix for the button: in its settings (the gear next to it), change the filter to "Shopping List is checked AND Status is Done" and its action to "Shopping List → unchecked". Not tested, and depending on your Notion plan, editing buttons may not be possible. I will not rename or delete any property or option.

I am in Review mode, so nothing was changed. Say "go ahead 2" for the shopping clean-up.

**Planned API calls**
```
notion-query-data-sources { data_source: "<tasks-ds>", filter: { and: [ {"Shopping List":{checkbox:{equals:true}}}, {Status:{status:{equals:"Done"}}} ] } }   // read-only, to show the list
// after "go ahead 2", per returned page:
notion-update-page { page_id: "<each>", properties: { "Shopping List": "__NO__" } }
```
