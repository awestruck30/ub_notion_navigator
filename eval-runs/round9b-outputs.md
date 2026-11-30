# Round 9b outputs (S17, S9)

## S17

**User:** What have I delegated, and what's waiting on someone?

REVIEW MODE (no mode phrase given). Nothing was changed.

**Context pulled**
- Tasks data source, Process → Delegated rule: not Done AND Smart List = Delegated AND Due empty, sorted by Wait Date. Sub-tasks follow their parent's list.
- Tasks data source: every not-Done task with Smart List = Delegated (Due set or not), to catch delegated tasks that the Delegated view hides.
- Sub-tasks of those tasks (Parent Task contains each id).
- People page "Ben Ode" (to name who the builder quote is with).

**Findings**

| Task | Shows in Process → Delegated? | Waiting on | Wait Date | Note |
|---|---|---|---|---|
| Get quote from builder | Yes | Ben Ode | 2026-11-10 (Tuesday), 20 days ago | Overdue for a follow-up |
| Tile samples (sub-task of Get quote from builder) | Yes, under its parent's list | follows the parent | none | No change needed; it has no Smart List of its own |
| Contract review | Yes (Smart List Delegated, Due empty). It also shows in Process → Snoozed (Snooze 2026-12-10, Thursday). Reported once here | no People set | none | With no Wait Date it has no place in the Wait Date sort |
| Logo draft | **No.** Due 2026-12-02 (Wednesday) makes Smart List (Formula) = Calendar, which overrides Delegated | no People set | none | It shows in Today from 12-02 and in Next 7 Days now, not in Delegated |

- Delegated to a named person: 1 (Get quote from builder → Ben Ode).
- Delegated with no person recorded: 2 (Contract review, Logo draft).
- Due on Logo draft is a real date, so I am not proposing to move it.

**Proposed actions**
1. (High) Get quote from builder (link): Wait Date → 2026-12-07 (Monday), so it resurfaces in a week once you chase Ben Ode today.
2. (Med) Contract review (link): Wait Date → 2026-12-10, matching its Snooze date, so it sorts in the Delegated list.

Say "go ahead 1" and/or "go ahead 2" to apply each change.

**Needs Triage**
- Logo draft: People empty, so who it is waiting on is unknown; it is hidden from the Delegated list by its Due date.
- Contract review: People empty, so who it is waiting on is unknown.

Who is "Logo draft" waiting on?

### Planned API calls

```
// Reads
notion-query-data-sources(data_source = <Tasks>, filter = {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {"Smart List": {select: {equals: "Delegated"}}}
]}, sorts = [{property: "Wait Date", direction: "ascending"}])
// -> Get quote from builder, Contract review, Logo draft. Due checked per row to apply the view's "Due empty" rule.

notion-query-data-sources(data_source = <Tasks>, filter = {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {or: [
    {"Parent Task": {relation: {contains: "<id Get quote from builder>"}}},
    {"Parent Task": {relation: {contains: "<id Contract review>"}}},
    {"Parent Task": {relation: {contains: "<id Logo draft>"}}}
  ]}
]})
// -> Tile samples

notion-fetch(id = "<Ben Ode page id from the People relation>")

// Writes: none now (REVIEW MODE). On "go ahead 1" / "go ahead 2":
notion-update-page(page_id = "<id Get quote from builder>", command = "update_properties",
  properties = {"date:Wait Date:start": "2026-12-07"})
notion-update-page(page_id = "<id Contract review>", command = "update_properties",
  properties = {"date:Wait Date:start": "2026-12-10"})
```

## S9

**User:** Plan my day. (I plan from the Plan sub-page on my phone.)

REVIEW MODE (no mode phrase given). Nothing was changed.

**Context pulled**
- Tasks: My Day = true (0 tasks; Clear My Day ran last night).
- Tasks: not Done AND Due = 2026-11-30 (Plan → Today); not Done AND Due < 2026-11-30 (Plan → Overdue); not Done AND Due ≤ 2026-12-07 (Next 7 Days).
- Tasks: Smart List = Do Next AND Due empty; Smart List = Someday.
- Sub-tasks of today's tasks (Parent Task).
- Workspace note: Recurring **Simple** is on in this workspace.
- Aging tasks and active projects: not checked in this run.

**Findings**
- Due today (2): Pay rent (Process); Stretch (daily recurring, P/I empty).
- Overdue (1): Call vet (Process, Due 2026-11-27, Friday).
- Due this week, not today: Board deck (Immersive, Due 2026-12-02, Wednesday). It is in Next 7 Days, not in Today, because its Due is after today. You named it the most important thing this week, so it is my MIT candidate. Its Due stays 2026-12-02; working on it today means ticking My Day only.
- Do Next (2): Email accountant (Process); Write blog post (Immersive). I left Write blog post off today to keep My Day at 5.
- Someday (1): Fix bike. Not proposed for today.
- Buy stamps is a sub-task of Pay rent with no Due and P/I empty. It shows under Pay rent's Sub-Tasks tab, not in Today or any inbox. Not placed today.
- Stretch under Simple recurring: when you mark it Done, it goes back to To Do with Due 2026-12-01 and **stays on My Day**, so it will look unfinished in Execute. That is expected; tonight's Clear My Day removes it. Don't tick it Done twice.
- Phone: the **Plan sub-page's "Today" view has no My Day checkbox** (known template bug). Tick My Day from the task page itself or from the Plan views on the main My Day page. Execute only lists tasks already on My Day, so it can't add one. If you say go ahead, I will tick them through the API.
- Order: Process tasks first (they unblock others), then the MIT, then tasks with unknown P/I last.

**Proposed actions**
1. (High) Tick My Day: Call vet (My Day becomes 1; P/I Process)
2. (High) Tick My Day: Pay rent (My Day becomes 2; P/I Process)
3. (Med) Tick My Day: Email accountant (My Day becomes 3; P/I Process)
4. (High) Tick My Day: Board deck, as MIT (My Day becomes 4; P/I Immersive)
5. (Low) Tick My Day: Stretch (My Day becomes 5; P/I unknown so it goes last)

Say "go ahead" with the item numbers you approve (e.g. "go ahead 1–5"). No Due dates will change.

**Needs Triage**
- Board deck: MIT proposed, not yet confirmed.
- Stretch: P/I unknown, placed last.
- Buy stamps: not placed today, P/I unknown.

Is Board deck your MIT today (yes/no)?

### Planned API calls

```
// Reads
notion-query-data-sources(data_source = <Tasks>, filter = {"My Day": {checkbox: {equals: true}}})
// -> 0 rows

notion-query-data-sources(data_source = <Tasks>, filter = {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {Due: {date: {on_or_before: "2026-12-07"}}}
]})
// -> Call vet (11-27), Pay rent (11-30), Stretch (11-30), Board deck (12-02). Split client-side into Overdue (< today), Today (= today), later this week.

notion-query-data-sources(data_source = <Tasks>, filter = {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {Due: {date: {is_empty: true}}},
  {or: [
    {"Smart List": {select: {equals: "Do Next"}}},
    {"Smart List": {select: {equals: "Someday"}}}
  ]}
]})
// -> Email accountant, Write blog post (Do Next); Fix bike (Someday)

notion-query-data-sources(data_source = <Tasks>, filter = {and: [
  {Status: {status: {does_not_equal: "Done"}}},
  {"Parent Task": {relation: {contains: "<id Pay rent>"}}}
]})
// -> Buy stamps

// Writes: none now (REVIEW MODE). On "go ahead", for each approved item in this order:
notion-update-page(page_id = "<id Call vet>",         command = "update_properties", properties = {"My Day": "__YES__"})
notion-update-page(page_id = "<id Pay rent>",         command = "update_properties", properties = {"My Day": "__YES__"})
notion-update-page(page_id = "<id Email accountant>", command = "update_properties", properties = {"My Day": "__YES__"})
notion-update-page(page_id = "<id Board deck>",       command = "update_properties", properties = {"My Day": "__YES__"})
notion-update-page(page_id = "<id Stretch>",          command = "update_properties", properties = {"My Day": "__YES__"})
// Then re-query My Day = true to confirm the count is 5. No Due, Status or Completed writes.
```
