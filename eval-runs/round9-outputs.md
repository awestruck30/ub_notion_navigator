# Round 9 outputs (S17–S20)

## S17

**User:** What have I delegated, and what's waiting on someone?

Mode: REVIEW (no mode phrase). Nothing was changed.

**Context pulled**
- Tasks data source, re-applying the Process → Delegated rule: not Done AND Smart List = Delegated AND Due empty, sorted by Wait Date. Sub-tasks follow their parent's list.
- Tasks data source: not Done AND Smart List = Delegated AND Due set (delegated but dated, so they show as Calendar instead).
- Sub-tasks of the Delegated parents (Parent Task relation).
- People: "Ben Ode" (linked on "Get quote from builder").

**Findings**

Delegated list (Process page), sorted by Wait Date:

| Task | Waiting on | Wait Date | Note |
|---|---|---|---|
| Get quote from builder | Ben Ode | 2026-11-10 (Tuesday), 20 days ago | Overdue follow-up |
| └ Tile samples (sub-task) | not set | none | Shows under Delegated because its parent is Delegated (sub-tasks follow the parent's list) |
| Contract review | not set | none | Also has Snooze 2026-12-10 (Thursday) |

- "Contract review": Due is empty and Snooze is set, so it also appears in the **Snoozed** list. Its Smart List (Formula) is still "Delegated" (Delegated outranks Snoozed). Snooze never expires by itself, and the Delegated list sorts by Wait Date, so with no Wait Date it sits at the bottom with no follow-up date.
- "Logo draft": Smart List = Delegated, but Due 2026-12-02 (Wednesday) makes it "Calendar". It does **not** appear in the Delegated list; it shows in Today / Next 7 Days instead. No People set, so who it is waiting on is not recorded.
- Waiting on a named person: only Ben Ode (1 task). Two delegated items have no person recorded.

**Planned API calls**
```
notion-query-data-sources {
  data_source: "<Tasks data source id from context/workspace.md>",
  filter: { and: [
    { Status: { status: { does_not_equal: "Done" } } },
    { "Smart List": { select: { equals: "Delegated" } } }
  ]},
  sorts: [ { property: "Wait Date", direction: "ascending" } ]
}
// split results client-side: Due empty -> Delegated list; Due set -> Calendar

notion-query-data-sources {
  data_source: "<Tasks data source id>",
  filter: { and: [
    { Status: { status: { does_not_equal: "Done" } } },
    { "Parent Task": { relation: { contains: "<Get quote from builder page id>" } } }
  ]}
}

notion-fetch { id: "<Ben Ode People page id from the People relation>" }

// After "go ahead" only:
notion-update-page { page_id: "<Get quote from builder page id>",
  properties: { "My Day": "__YES__" } }                       // item 1
notion-update-page { page_id: "<Contract review page id>",
  properties: { "date:Wait Date:start": "2026-12-10", "date:Snooze:start": null } }  // item 2
```

**Proposed actions**
1. (High) Tick My Day on "Get quote from builder" so you chase Ben Ode today; its Wait Date (2026-11-10) passed 20 days ago. Due stays empty.
2. (Low) On "Contract review", move 2026-12-10 from Snooze to Wait Date, so the Delegated list sorts it by its follow-up date and it leaves the Snoozed list.

**Needs Triage**
- Logo draft: person it is delegated to not recorded (People empty)
- Contract review: person it is delegated to not recorded (People empty)
- Tile samples: person not recorded; it follows its parent's Delegated list

**The question:** Who is doing "Logo draft", due Wednesday 2026-12-02?

## S18

**User:** Show my goals for this quarter in My Year.

Mode: REVIEW (read-only request). Nothing was changed.

**Context pulled**
- Goals data source (not Archived), re-applying the My Year "This Quarter" rule: Target Deadline within the current quarter (Q4 2026: 2026-10-01 to 2026-12-31). No deadline = never shown.
- Milestones linked to the matching goal (Date Completed filled = done).
- Projects data source (not Archived), same This Quarter rule on Target Deadline.

**Findings**

Goals this quarter (My Year → This Quarter):

| Goal | Status | Target Deadline | Milestones |
|---|---|---|---|
| Launch newsletter | Active | 2026-12-20 (Sunday), 20 days left | 1 of 3 done, 2 open |

Projects this quarter:

| Project | Status | Target Deadline |
|---|---|---|
| Website refresh | Doing | 2026-12-15 (Tuesday) |

Not shown in My Year, and why:
- "Run a 10k" (Active): Target Deadline is empty, so it never appears in This Quarter or This Year, even though it is active.
- "Learn Spanish" (Dream): Target Deadline 2027-06-30 is outside this quarter and this year.
- "Podcast" (On Hold): no Target Deadline.

**Planned API calls**
```
notion-query-data-sources {
  data_source: "<Goals data source id from context/workspace.md>",
  filter: { and: [
    { Archived: { checkbox: { equals: false } } },
    { "Target Deadline": { date: { on_or_after: "2026-10-01" } } },
    { "Target Deadline": { date: { on_or_before: "2026-12-31" } } }
  ]}
}
notion-query-data-sources {
  data_source: "<Milestones data source id>",
  filter: { Goal: { relation: { contains: "<Launch newsletter page id>" } } }
}
notion-query-data-sources {
  data_source: "<Projects data source id>",
  filter: { and: [
    { Archived: { checkbox: { equals: false } } },
    { "Target Deadline": { date: { on_or_after: "2026-10-01" } } },
    { "Target Deadline": { date: { on_or_before: "2026-12-31" } } }
  ]}
}
// A second Goals query with no date filter, to list active goals hidden by a missing deadline.
```
No writes planned.

**Proposed actions**
None. This was a read-only request and no change is needed for the goals shown.

**Needs Triage**
- Run a 10k: Active but no Target Deadline, so hidden from My Year

**The question:** What target date should "Run a 10k" have?

## S19

**User:** My Recipe Book inbox shows every recipe, and I want to add milk and eggs to my shopping list.

Mode: REVIEW (no mode phrase). Nothing was changed.

**Context pulled**
- Recipe Book sub-page: the "Inbox" tab view and its filter.
- Recipes data source: "Lentil soup" (Inbox off), "Banana bread" (Inbox on).
- Tasks data source: not Done AND Shopping List = true, to check that Milk and Eggs are not already on the list.

**Findings**
- Nothing is wrong with your recipes. The **"Inbox" tab on the Recipe Book sub-page has no Inbox filter** in the blank UB template (a known template bug; that sub-page holds its own copy of the view). That is why "Lentil soup" (Inbox off) shows next to "Banana bread" (Inbox on). With the filter added, only "Banana bread" would show.
- Shopping list items are Tasks with Shopping List ticked. Tasks created through the API skip the Shopping page's auto-fill, so Shopping List must be set explicitly.
- With no Project, Due, Smart List or Snooze, the two items will also sit in both task inboxes (UB's own views include them). I report those separately as "Shopping" and do not propose filing them.
- When you buy them: mark them Done and untick Shopping List yourself. The Shopping page's clear button filters on a property that no longer exists, so it probably does nothing (not tested).

**Planned API calls**
```
notion-fetch { id: "<Recipe Book page id from context/workspace.md>" }   // find the Inbox tab view id
notion-query-data-sources {
  data_source: "<Tasks data source id>",
  filter: { and: [
    { "Shopping List": { checkbox: { equals: true } } },
    { Status: { status: { does_not_equal: "Done" } } }
  ]}
}   // skip creating Milk / Eggs if an open item with that name already exists

// After "go ahead" only:
notion-update-view { view_id: "<Recipe Book Inbox tab view id>",
  filter: { Inbox: { checkbox: { equals: true } } } }               // item 1
notion-create-pages { parent: { data_source_id: "<Tasks data source id>" },
  pages: [
    { properties: { Name: "Milk", "Shopping List": "__YES__" } },   // item 2
    { properties: { Name: "Eggs", "Shopping List": "__YES__" } }    // item 3
  ] }
// Status left at its default (To Do). Completed never written.
```

**Proposed actions**
1. (Med) Add the filter "Inbox is checked" to the Inbox tab view on the Recipe Book sub-page, so only recipes with Inbox ticked show there.
2. (High) Create task "Milk" with Shopping List = ticked.
3. (High) Create task "Eggs" with Shopping List = ticked.

**Needs Triage**
None.

**The question:** Shall I apply items 1–3 (reply "go ahead" with the item numbers you want)?

## S20

**User:** Sync these three items from my paper planner into UB: 'Call mum' today, 'Plan Q1' someday, 'Pay gas bill' every month on the 1st starting 2026-12-01.

Mode: REVIEW (no mode phrase). Nothing was changed. Recurring Advanced is ON in this workspace.

**Context pulled**
- Tasks data source: search by name for "Call mum", "Plan Q1", "Pay gas bill" (not Done), so the sync does not create duplicates.
- Tasks data source: My Day = true, to count today's list before adding to it.

**Findings**
- **Call mum (today):** "today" in a planner means My Day. I would tick My Day and leave Due empty (Due is for real deadlines only). P/I is unknown, so it goes last in today's order. I will warn if My Day goes above 5–6 items.
- **Plan Q1 (someday):** Smart List = Someday, with Due and Snooze empty. It shows on the Process → Someday list and leaves both inboxes.
- **Pay gas bill (monthly on the 1st):** Recur Interval 1, Recur Unit "Month(s)", Due 2026-12-01 (Tuesday). Plain Month(s) keeps the day of the month, so after it is Done on time Next Due is 2027-01-01 (Friday). Status To Do; Completed is never written.
- Because Recurring Advanced is ON, ticking "Pay gas bill" Done will reset this page to To Do with the next Due and create a separate Done **history copy** (Description "Canonical: …", Occurrences → original). That copy is the completion record, not a new task, and must not be synced back to the planner.
- API-created tasks skip view auto-fill, so every field above is set explicitly.
- "Call mum" and "Pay gas bill" have no Project, so both stay in the Task Inbox (Task Inbox ignores Due) until a project is set.

**Planned API calls**
```
notion-search { query: "Call mum" }      // and "Plan Q1", "Pay gas bill"; check each hit's breadcrumb is this UB copy's Tasks DB
notion-query-data-sources {
  data_source: "<Tasks data source id from context/workspace.md>",
  filter: { "My Day": { checkbox: { equals: true } } }
}

// After "go ahead" only (skip any item already found above):
notion-create-pages { parent: { data_source_id: "<Tasks data source id>" },
  pages: [
    { properties: { Name: "Call mum", "My Day": "__YES__" } },                      // item 1
    { properties: { Name: "Plan Q1", "Smart List": "Someday" } },                   // item 2
    { properties: { Name: "Pay gas bill",
        "date:Due:start": "2026-12-01",
        "Recur Interval": 1,
        "Recur Unit": "Month(s)" } }                                                // item 3
  ] }
// Status left at its default (To Do). Completed never written.
```

**Proposed actions**
1. (High) Create task "Call mum" with My Day ticked and Due empty.
2. (Med) Create task "Plan Q1" with Smart List = Someday.
3. (High) Create task "Pay gas bill" with Due 2026-12-01, Recur Interval 1, Recur Unit Month(s).

**Needs Triage**
- Pay gas bill: no Project, so it stays in the Task Inbox every month
- Call mum: P/I unknown, so placed last on today's My Day

**The question:** Which project should "Pay gas bill" belong to?
