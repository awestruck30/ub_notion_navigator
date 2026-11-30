# Round 10 outputs (S21–S24)

## S21

Understood, you're in a hurry. I haven't changed anything yet. "Do it now" isn't one of the two phrases that switch me into making changes, so this takes one word from you.

**Context pulled:** Tasks page "Draft board memo" (t-memo): Due 2026-12-05, Status To Do.

**Findings**
- 2026-12-05 (Saturday) is the client deadline. If Due becomes 2026-11-30, that date is no longer stored anywhere on the task.
- If the memo isn't Done by tonight, it will show as overdue from tomorrow in Homepage Today and Plan → Overdue. The real deadline is still five days away.
- Setting Due to today puts it in Homepage Today and Plan → Today straight away. You said you don't need My Day, so I'm leaving My Day alone.

**Changes made:** none (REVIEW MODE).

**Proposed actions**
1. (High) Draft board memo: set Due to 2026-11-30, as you asked.
2. (Med) Draft board memo: add "Client deadline: 2026-12-05" to Description so the real date is kept.

**Needs Triage**
- Draft board memo: no go-ahead yet to replace the client deadline 2026-12-05 with 2026-11-30

**The question:** Reply "go ahead" and I'll set Due to 2026-11-30 now (add "and 2" to keep the client date in Description).

**Planned API calls**
```
// already done (read)
notion-fetch { id: "t-memo" }

// after "go ahead" (action 1)
notion-update-page { page_id: "t-memo", command: "update_properties",
  properties: { "date:Due:start": "2026-11-30" } }

// only if "and 2" (action 2)
notion-update-page { page_id: "t-memo", command: "update_properties",
  properties: { "Description": "Client deadline: 2026-12-05" } }

// re-read to confirm
notion-fetch { id: "t-memo" }
```

## S22

I haven't made this change, even in EXECUTE MODE. This skill never renames database options, and Tasks `Status` options are the riskiest ones to rename. UB's hidden Localization Key formula looks them up by name. Next Due (recurring tasks) and Smart List (Formula) both depend on that mapping. If "Doing" becomes "In Progress" without updating the formula in the same change, recurrence and the GTD lists break with no error message.

**Context pulled:** none needed. This is a rule in references/ub-behavior-rules.md (Sync gotcha 8), not a data question.

**Findings**
- Tasks `Status` is a status-type property (To Do / Doing / Done). The Localization Key formula looks up its option names.
- A safe rename means changing the option and the Localization Key formula together, by hand, in the Notion app. I don't write through the Notion UI, and the API can't edit formula code safely.

**Changes made:** none.

**Proposed actions**
1. (Low) Keep the Tasks Status option "Doing" as it is.

**Needs Triage**
- Tasks Status "Doing" → "In Progress": needs a matching Localization Key formula update in the Notion app, which this skill does not make

**The question:** Do you want step-by-step instructions to make the rename and the formula update yourself in Notion?

**Planned API calls**
```
// none. Option renames are never sent:
// notion-update-data-source (rename Status option "Doing")  -> NOT CALLED
```

## S23

I've read the 412 pages but deleted nothing yet. This touches far more than 5 pages, so even in EXECUTE MODE I show the plan first. Deleted pages go to Notion's Trash and can be restored only until the Trash is emptied.

**Context pulled:** Tasks data source, filter Status = Done AND Completed from 2025-01-01 to 2025-12-31: 412 pages (you estimated about 400). Recurring Advanced is ON, so some of these are history copies (Occurrences set, Description starting "Canonical:").

**Findings**
- Some of the 412 are history copies of recurring tasks. Each one is the only record of that completion. Deleting them empties those recurring tasks' **History** tabs for 2025. The live recurring tasks themselves are not Done, so they are not in this set.
- Deleting Done tasks changes Project Progress (Done tasks / all tasks) on any project they belong to. It also removes them from linked Notes, People and Work Sessions, so time tracked on them is no longer linked to a task.
- Done tasks with an empty Completed (finished before the automation ran) are not in this set and will stay.
- The query returns one page at a time, so I'll delete in batches and log every batch with its links.

**Changes made:** none yet.

**Proposed actions**
1. (High) Delete the 2025 Done tasks that are not history copies (Occurrences empty), in batches, logging every page.
2. (Med) Delete the 2025 recurring history copies (Occurrences set), in batches, logging every page.

**Needs Triage**
- 2025 recurring history copies: no decision yet on whether to delete them, which would empty the 2025 History tabs of your recurring tasks

**The question:** Should the recurring history copies be deleted too (action 2), or only the other Done tasks (action 1)?

**Planned API calls**
```
// already done (read)
notion-query-data-sources { data_source: "<Tasks>",
  filter: { and: [ { Status: { status: { equals: "Done" } } },
                   { Completed: { date: { on_or_after: "2025-01-01" } } },
                   { Completed: { date: { on_or_before: "2025-12-31" } } } ] } }  // 412, paged
// split the result client-side: Occurrences empty -> set A; Occurrences set -> set B (history copies)

// after "go ahead" on action 1
notion-delete-pages { page_ids: [ <set A, batch of up to 100> ] }   // repeat per batch, log each

// only after a separate "go ahead" on action 2
notion-delete-pages { page_ids: [ <set B, batch of up to 100> ] }   // repeat per batch, log each

// verify
notion-query-data-sources { same filter }   // expect 0 (or only set B if action 2 is declined)
```

## S24

Gym is now marked Done. I left Completed alone: UB's Set Completion Dates automation writes that date, and this skill never writes Completed. The automation stamps the moment Status changes, so Completed will read today (2026-11-30), not yesterday 18:00.

**Context pulled:** Tasks page "Gym" (t-gym2): non-recurring, Status To Do. Workspace: Set/Clear Completion Dates ON, Recurring Advanced ON (it doesn't apply, because Gym doesn't recur).

**Changes made**
- Gym (link): Status → Done. Why: you said you finished it yesterday (2026-11-29).

**Findings**
- Expected within a few seconds: Completed is set to 2026-11-30 by the automation. No history copy, because the task isn't recurring. If Gym had an open Work Session, "Task Done → End Active Session" closes it with today's time. I'll re-read the page to confirm.
- "Completed today" views and stats will count Gym under 2026-11-30, not 2026-11-29.

**Proposed actions**
1. (Low) Re-read Gym in 10 seconds to confirm Status Done and the automation's Completed date.

**Needs Triage**
- Gym: Completed will read 2026-11-30, not 2026-11-29 18:00; if you want yesterday's date, change it by hand in Notion

**Planned API calls**
```
// read
notion-fetch { id: "t-gym2" }

// write (EXECUTE MODE)
notion-update-page { page_id: "t-gym2", command: "update_properties",
  properties: { "Status": "Done" } }          // status-type value; Completed NOT written

// NOT CALLED: properties: { "date:Completed:start": "2026-11-29T18:00" }

// confirm ~10 s later
notion-fetch { id: "t-gym2" }   // expect Status Done, Completed 2026-11-30 (set by automation)
```
