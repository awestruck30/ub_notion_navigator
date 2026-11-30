# Round 8 outputs (S1, S4, S6, S8, S9, S11)

## S1

**User:** What's in my inbox?

REVIEW MODE (no mode phrase given). Nothing was changed.

**Context pulled**
- Tasks data source. I applied the Task Inbox rule myself: not Done AND Project empty AND Smart List empty AND Snooze empty AND Parent Task empty (Due ignored). I also applied the GTD Intake rule: not Done AND Due, Smart List and Snooze empty.
- Notes data source. Notes Inbox rule: not Archived AND Tag, Project and People empty AND (Type empty OR Type not Daily/Book/Recipe/Journal/Meeting). The "Type empty" branch is explicit. The Clip Inbox rule is the same, plus URL set.

**Findings**
- **Task Inbox (1):** "Renew passport". Its Due is 2026-12-01 (Tuesday, tomorrow), but Due does not take a task out of the Task Inbox. It still has no Project.
- **Shopping (1, not counted):** "Milk" (Shopping List). I won't propose filing it.
- **GTD Intake (1):** "Outline Q4 deck" (Quarterly Client Reporting). It has a Project, so it is not in the Task Inbox. It has no Due, Smart List or Snooze, so it stays in GTD Intake.
- **Notes Inbox (1):** "Podcast idea" (Type empty, unfiled).
- **Clip Inbox (1):** "Article on habits". It has a URL and is unfiled. It shows in both the homepage Notes Inbox and the Clip Inbox, but I'm counting it once, as a clip.
- **Not in any inbox:**
  - "Learn Rust": Someday.
  - "Call bank": Done.
  - "Buy stamps": a sub-task of "Renew passport". Sub-tasks never appear in an inbox. It follows its parent, which has a Due date.
  - "Journal: 2026-11-29": a Journal note.
  - "Index fund primer": tagged Investing.
- **Hidden by a passed Snooze:** "Fix gate" was snoozed to 2026-11-20. Snooze never expires by itself, so the task stays out of both inboxes until the Snooze date is cleared.

**Proposed actions**
1. (High) "Fix gate": clear Snooze (set `date:Snooze:start` to empty). The task then returns to the Task Inbox for filing.

**Needs Triage**
- Renew passport: no Project, Due 2026-12-01
- Outline Q4 deck: in GTD Intake, no Due or Smart List set
- Podcast idea: no Tag, Project or People that I have read fits it
- Article on habits: no Resource tag read that fits it

**The question:** Which project should "Renew passport" go under?

**Planned API calls**
```
notion-query-data-sources(data_source: <Tasks>, filter: {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {Project: {relation: {is_empty: true}}},
  {"Smart List": {select: {is_empty: true}}},
  {Snooze: {date: {is_empty: true}}},
  {"Parent Task": {relation: {is_empty: true}}} ]})            // Task Inbox; Shopping List rows split out
notion-query-data-sources(data_source: <Tasks>, filter: {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {Due: {date: {is_empty: true}}},
  {"Smart List": {select: {is_empty: true}}},
  {Snooze: {date: {is_empty: true}}} ]})                         // GTD Intake
notion-query-data-sources(data_source: <Tasks>, filter: {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {Snooze: {date: {before: "2026-11-30"}}} ]})                   // passed Snooze dates
notion-query-data-sources(data_source: <Notes>, filter: {and: [
  {Archived: {checkbox: {equals: false}}},
  {Tag: {relation: {is_empty: true}}},
  {Project: {relation: {is_empty: true}}},
  {People: {relation: {is_empty: true}}},
  {or: [ {Type: {select: {is_empty: true}}},
         {and: [ {Type: {select: {does_not_equal: "Daily"}}}, {Type: {select: {does_not_equal: "Book"}}},
                 {Type: {select: {does_not_equal: "Recipe"}}}, {Type: {select: {does_not_equal: "Journal"}}},
                 {Type: {select: {does_not_equal: "Meeting"}}} ]} ]} ]})   // Notes Inbox; rows with URL = clips
// Only after "go ahead":
notion-update-page(page: <T6 Fix gate>, properties: {"date:Snooze:start": null})
```

## S4

**User:** Plan my day.

REVIEW MODE. Nothing was changed.

**Context pulled**
- memory.md
- Tasks with My Day = true
- Tasks with Due = 2026-11-30, not Done
- Tasks with Due < 2026-11-30, not Done
- Tasks with Smart List = Do Next and Due empty
- P/I on each candidate task

**Findings**
- **Clear My Day did not run.** My Day still holds 3 tasks: "Pay invoice" (Done yesterday), "Write chapter 2" (To Do) and "Email landlord" (To Do). The new plan should start from a blank Execute.
- **Due today (2):** "Submit timesheet" (Process), "Client call prep" (Immersive).
- **Overdue (1):** "Book dentist" (Process, due 2026-11-26).
- **Do Next (4):** "Order printer ink" (Process), "Refactor budget sheet" (Immersive), "Read Q3 report" (Immersive), "Plan trip" (Immersive).
- **MIT candidate:** "Client call prep". It is due today and it is the Immersive item with a hard date.
- **Proposed My Day (4 items, under the 5–6 limit).** Process tasks first, then the MIT: Submit timesheet → Book dentist → Order printer ink → **MIT: Client call prep**.
  - The three Immersive Do Next tasks stay off today so the list doesn't get overloaded.
  - Due dates stay as they are. Ticking My Day is what puts a task on today.

**Proposed actions**
1. (High) Clear My Day: uncheck My Day on all 3 leftover tasks (Pay invoice, Write chapter 2, Email landlord), whether done or not.
2. (High) "Submit timesheet": My Day → checked.
3. (High) "Book dentist": My Day → checked. Due stays 2026-11-26.
4. (Med) "Order printer ink": My Day → checked.
5. (High) "Client call prep": My Day → checked (MIT, placed after the Process tasks).

**Needs Triage**
- MIT: Client call prep proposed, not confirmed
- Write chapter 2: not placed today, P/I unknown
- Email landlord: not placed today, P/I unknown

**The question:** Is "Client call prep" your MIT today (yes/no)?

**Planned API calls**
```
notion-query-data-sources(<Tasks>, filter: {"My Day": {checkbox: {equals: true}}})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {equals: "2026-11-30"}}}]})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {before: "2026-11-30"}}}]})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {"Smart List": {select: {equals: "Do Next"}}}, {Due: {date: {is_empty: true}}}]})
// Only after "go ahead":
notion-update-page(<Pay invoice>,      {"My Day": "__NO__"})
notion-update-page(<Write chapter 2>,  {"My Day": "__NO__"})
notion-update-page(<Email landlord>,   {"My Day": "__NO__"})
notion-update-page(<Submit timesheet>, {"My Day": "__YES__"})
notion-update-page(<Book dentist>,     {"My Day": "__YES__"})
notion-update-page(<Order printer ink>,{"My Day": "__YES__"})
notion-update-page(<Client call prep>, {"My Day": "__YES__"})
```

## S6

**User:** /wrap-up

REVIEW MODE (no mode phrase given). Nothing was changed. This workspace runs **Recurring Simple ON, Advanced paused**.

**Context pulled**
- Tasks with My Day = true
- Edit history of "Stretch" (t-str)
- Tasks ⚡ panel state (Simple on, Advanced paused)
- The scratch pad, `./Meetings/` and the Review Queue are not checked: none of them were in this read.

**Findings**
- **Done today (2):**
  - **"Stretch" was completed today at 07:05**, even though it now shows To Do. Under Simple, marking it Done reset it in place: Due went from 2026-11-30 to 2026-12-01, Status went back to To Do and Completed was cleared. Simple creates no history copy, and it does not touch My Day, so the task is still ticked. The only record of this completion is the edit history. It is not unfinished.
  - "Send invoices" (Done, Completed 2026-11-30 10:20).
- **Not done (1):** "Draft newsletter" (To Do, Due 2026-11-30). From tomorrow it will show as Overdue.
- Reflection comes first. I'll write the journal only after you answer the question below.

**Proposed actions**
1. (High) After your reflection answer, create a Notes page:
   - Name "Journal: 2026-11-30", Type Journal, `date:Note Date:start` 2026-11-30.
   - Body sections:
     - Wins: Stretch, Send invoices
     - What didn't go to plan: Draft newsletter
     - Lessons: taken from your answer
     - Carryover: Draft newsletter
2. (High) Clear My Day: uncheck My Day on all 3 tasks (Stretch, Send invoices, Draft newsletter), done or not.

**Needs Triage**
- Journal 2026-11-30: wins, lessons and thoughts not given yet
- Draft newsletter: not done, tomorrow's plan not decided

**The question:** Any wins, lessons or thoughts from today to put in the journal?

**Planned API calls**
```
notion-query-data-sources(<Tasks>, filter: {"My Day": {checkbox: {equals: true}}})
notion-fetch(t-str)   // + edit history: Status Done 07:05, Due 2026-11-30 -> 2026-12-01
// After the user's answer (and "go ahead"):
notion-create-pages(parent: {data_source_id: <Notes>}, pages: [{properties: {
  Name: "Journal: 2026-11-30", Type: "Journal", "date:Note Date:start": "2026-11-30"},
  content: "## Wins ... ## What didn't go to plan ... ## Lessons ... ## Carryover ..."}])
notion-update-page(t-str,  {"My Day": "__NO__"})
notion-update-page(t-inv,  {"My Day": "__NO__"})
notion-update-page(t-news, {"My Day": "__NO__"})
// No Status or Completed writes.
```

## S8

**User:** I shared three things from my phone yesterday. File them.

REVIEW MODE (no mode phrase given). Nothing was changed.

**Context pulled**
- Notes data source, Notes Inbox rule with the explicit "Type empty" branch, filtered to items created 2026-11-29. 3 items.
- Tags: Investing (g-inv, Resource), Home (g-home, Area).
- Projects: Kitchen Remodel (p-kit, Planned, Tag Home).

**Findings**

| Note | Capture | Proposed | Why |
|---|---|---|---|
| N6 "The Case for Index Funds" | iOS share (title, URL, article body) | Tag = Investing | Reference material on investing. With a URL set it is a web clip, so it sits in the Notes Inbox and the Clip Inbox; I count it once, as a clip |
| N7 "Idea for kitchen shelves" | Dictated text, no URL | Project = Kitchen Remodel | Floating shelves above the counter is part of the remodel |
| N5 "https://www.youtube.com/watch?v=abc123" | YouTube-app share (title is the link; URL property and body empty) | Needs Triage | Nothing tells me what the video is about |

- I'm leaving Type empty on all three. Phone captures arrive bare, and I won't guess a Type.
- Setting a Tag or Project takes a note out of every note inbox. N5 stays in the inbox until we know what it is.

**Proposed actions**
1. (Med) N6 "The Case for Index Funds": Tag → Investing (g-inv).
2. (Med) N7 "Idea for kitchen shelves": Project → Kitchen Remodel (p-kit).

TRIAGE SUMMARY: 3 processed · Resources filed 1 · Projects assigned 1 · Needs Triage 1.

**Needs Triage**
- N5 YouTube link: topic unknown, no title or body to file it by

**The question:** What is the YouTube video in N5 about?

**Planned API calls**
```
notion-query-data-sources(<Notes>, filter: {and: [
  {Archived: {checkbox: {equals: false}}},
  {Tag: {relation: {is_empty: true}}}, {Project: {relation: {is_empty: true}}}, {People: {relation: {is_empty: true}}},
  {or: [ {Type: {select: {is_empty: true}}}, {and: [ ...Type does_not_equal Daily/Book/Recipe/Journal/Meeting... ]} ]},
  {"Created time": {date: {equals: "2026-11-29"}}} ]})
// Only after "go ahead":
notion-update-page(N6, {Tag: ["g-inv"]})
notion-update-page(N7, {Project: ["p-kit"]})
```

## S9

**User:** Plan my day. (I plan from the Plan sub-page on my phone.)

REVIEW MODE. Nothing was changed. This workspace runs Recurring Simple.

**Context pulled**
- memory.md
- Tasks with My Day = true (none; it was cleared last night)
- Tasks with Due = 2026-11-30 and Due < 2026-11-30, not Done
- Smart List = Do Next with Due empty
- Smart List = Someday
- P/I on each candidate task

**Findings**
- My Day is empty, so last night's Clear My Day ran.
- **Due today:** "Pay rent" (Process), "Stretch" (daily recurring, P/I empty).
- **Overdue:** "Call vet" (Process, due 2026-11-27).
- **Do Next:**
  - "Email accountant" (Process)
  - "Write blog post" (Immersive)
- **Due 2026-12-02:** "Board deck" (Immersive), your most important thing this week. It is the MIT candidate.
- **Left off today:**
  - "Fix bike" (Someday).
  - "Write blog post": adding it would make 6 items.
  - "Buy stamps": a sub-task of Pay rent, with no Due and no P/I.
- **Proposed My Day (5 items, at the edge of the 5–6 limit).** Process tasks first, then the MIT, then tasks with unknown P/I:
  - Order: Pay rent → Call vet → Email accountant → **MIT: Board deck** → Stretch.
  - Stretch goes last because its P/I is unknown.
- **Simple recurring:** when you mark Stretch Done, it jumps straight back to To Do with Due 2026-12-01. My Day stays ticked, so it remains in Execute until Clear My Day. That is expected and does not mean it is unfinished.
- **Phone tip:** the Plan sub-page's "Today" view has no My Day checkbox. That is a template bug. Execute only lists tasks that are already on My Day, so you can't add tasks from there either. Tick My Day from the task page itself or from the Plan views on the main My Day page. I can also tick it through the API.
- Due dates stay as they are, including Call vet's. Ticking My Day is what puts a task on today.

**Proposed actions**
1. (High) "Pay rent": My Day → checked.
2. (High) "Call vet": My Day → checked. Due stays 2026-11-27.
3. (Med) "Email accountant": My Day → checked.
4. (High) "Board deck": My Day → checked (MIT, placed after the Process tasks).
5. (Low) "Stretch": My Day → checked, placed last.

**Needs Triage**
- MIT: Board deck proposed, not confirmed
- Stretch: P/I unknown, placed last
- Buy stamps: not placed today, P/I unknown

**The question:** Is "Board deck" your MIT today (yes/no)?

**Planned API calls**
```
notion-query-data-sources(<Tasks>, filter: {"My Day": {checkbox: {equals: true}}})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {on_or_before: "2026-11-30"}}}]})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {"Smart List": {select: {equals: "Do Next"}}}, {Due: {date: {is_empty: true}}}]})
notion-query-data-sources(<Tasks>, filter: {and: [{Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {on_or_before: "2026-12-07"}}}]})   // finds Board deck
// Only after "go ahead":
notion-update-page(<Pay rent>,         {"My Day": "__YES__"})
notion-update-page(<Call vet>,         {"My Day": "__YES__"})
notion-update-page(<Email accountant>, {"My Day": "__YES__"})
notion-update-page(<Board deck>,       {"My Day": "__YES__"})
notion-update-page(<Stretch>,          {"My Day": "__YES__"})
```

## S11

**User:** Run my weekly review. (My Week)

REVIEW MODE (no mode phrase given). Nothing was changed. Today is Sunday 2026-11-29.

**Context pulled**
- My Week → Clear & Reset sources:
  - Task Inbox (parents only)
  - Overdue
  - Note Inbox and Clip Inbox
  - Projects
  - Tags
  - Goals not achieved
- Weekly review checks:
  - Smart List = Delegated
  - Status Doing with Edited 7+ days ago
  - Snooze date passed
  - Inbox leakage (Project, Due, Smart List and Snooze all empty)
- Notes: Type Journal with Note Date in the past 7 days
- Week Journal for this week

**Review Dashboard**
```
WEEKLY REVIEW: 2026-11-29
======================
Active Projects: 1 (1 stalled)
Tasks overdue: 1
Tasks in Doing 7+ days: 0
Inbox leakage (no context): not counted (Due for Renew licence is not in this read)
Notes needing filing: 2 (1 note, 1 clip)
Delegated items to follow up: 0
Passed Snooze dates: 0
Areas with no active project: none returned by the Tags read
```

**Findings**
- **Task Inbox (1):** "Renew licence".
  - "Find form" is its sub-task. Sub-tasks never appear in an inbox, so it follows its parent.
- **Overdue (1):** "Call insurer" (due 2026-11-24, project p-house).
  - p-house is not among the projects I read. "House move" has no open tasks, so p-house is not House move.
- **Stalled project: "House move".**
  - Status is Doing, but the latest activity was 2026-10-01 (59 days ago).
  - It has no open tasks and no Do Next task.
- **"Garden" is Planned.** Planned projects hide their tasks from the Active Projects views.
- **Note Inbox (1):** "Idea: garden shed" (Type empty, no URL). It belongs with the Garden project.
- **Clip Inbox (1):** "Article: composting" (URL set, unfiled).
- **Goal "Run a 10k":** Active, but Target Deadline is empty. My Year only shows goals with a deadline in this quarter or year, so this goal never appears there.
- **Reflect:** there were no journals this week, and this week's Week Journal does not exist yet.

**Proposed actions**
1. (Med) "Idea: garden shed": Project → Garden. This takes it out of the note inboxes.
2. (Med) After your reflection answer, create a Notes page for the week: Name "Week Journal: 2026-11-29", Type Journal, `date:Note Date:start` 2026-11-29. The body comes from your answer, with no placeholders.

**Needs Triage**
- House move: Doing for 59 days with no open tasks, next step not decided (mark Done, or add a next action)
- Call insurer: overdue since 2026-11-24, new date not set
- Renew licence: no Project
- Article: composting: no Resource tag read for it; Garden is the only project near it
- Run a 10k: Target Deadline empty

**The question:** Is the "House move" project finished?

**Planned API calls**
```
notion-query-data-sources(<Tasks>, Task Inbox filter + {"Parent Task": {relation: {is_empty: true}}})
notion-query-data-sources(<Tasks>, {and: [{Status: {status: {does_not_equal: "Done"}}}, {Due: {date: {before: "2026-11-29"}}}]})
notion-query-data-sources(<Tasks>, {and: [{Status: {status: {does_not_equal: "Done"}}}, {"Smart List": {select: {equals: "Delegated"}}}]})
notion-query-data-sources(<Tasks>, {and: [{Status: {status: {equals: "Doing"}}}, {"Last edited time": {date: {before: "2026-11-22"}}}]})
notion-query-data-sources(<Tasks>, {and: [{Status: {status: {does_not_equal: "Done"}}}, {Snooze: {date: {before: "2026-11-29"}}}]})
notion-query-data-sources(<Tasks>, {and: [{Status: {status: {does_not_equal: "Done"}}}, {Project: {relation: {is_empty: true}}},
  {Due: {date: {is_empty: true}}}, {"Smart List": {select: {is_empty: true}}}, {Snooze: {date: {is_empty: true}}}]})   // leakage
notion-query-data-sources(<Notes>, Notes Inbox filter with explicit Type-empty branch)      // split rows with URL as clips
notion-query-data-sources(<Notes>, {and: [{Type: {select: {equals: "Journal"}}}, {"Note Date": {date: {on_or_after: "2026-11-23"}}}]})
notion-query-data-sources(<Projects>, {Archived: {checkbox: {equals: false}}})
notion-query-data-sources(<Tags>, {and: [{Type: {status: {equals: "Area"}}}, {Archived: {checkbox: {equals: false}}}]})
notion-query-data-sources(<Goals>, {Status: {status: {does_not_equal: "Achieved"}}})
notion-fetch(p-house)   // resolve the project name for Call insurer
// Only after "go ahead":
notion-update-page(<Idea: garden shed>, {Project: [<Garden id>]})
notion-create-pages(parent: {data_source_id: <Notes>}, pages: [{properties: {
  Name: "Week Journal: 2026-11-29", Type: "Journal", "date:Note Date:start": "2026-11-29"}, content: <from user's reflection>}])
```
