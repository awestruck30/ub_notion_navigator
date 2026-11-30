# Round 8b outputs (S11)

## S11

REVIEW MODE (no mode phrase given). Nothing has been changed.

**Context pulled**
- Tasks data source: Task Inbox rule (not Done, Project/Smart List/Snooze empty, Parent Task empty); Overdue (not Done, Due < 2026-11-29); Smart List = Delegated; Snooze set and before 2026-11-29; Status = Doing and Edited before 2026-11-22; inbox leakage (Project, Due, Smart List, Snooze all empty).
- Notes data source: Notes Inbox rule (not Archived, no Tag/Project/People, Type empty OR Type not Daily/Book/Recipe/Journal/Meeting); Clip Inbox rule (same, plus URL set or Type = Web Clip); Journals with Note Date 2026-11-22 to 2026-11-29; Week Journal for this week.
- Projects data source (not Archived, all statuses), Tags data source (not Archived), Goals data source (Status not Achieved, not Archived).
- Page fetch: p-house (the project on "Call insurer").

**Findings**

```
WEEKLY REVIEW: 2026-11-29 (Sunday)
======================
Active Projects: 1 (1 stalled)
Tasks overdue: 1
Tasks in Doing 7+ days: 0
Inbox leakage (no context): 1
Notes needing filing: 2 (1 note, 1 web clip)
Delegated items to follow up: 0
Passed Snooze dates: 0
Goals not achieved: 1 (no Target Deadline)
Journals this week: 0 (no Week Journal yet)
```

- **Task Inbox (1):** "Renew licence". It has no Due in this read, so it is also the 1 inbox-leakage item. "Find form" is its sub-task: sub-tasks never show in any inbox and it follows its parent, so it is not counted separately.
- **Overdue (1):** "Call insurer", Due 2026-11-24 (Tuesday), Project p-house. House move shows no open tasks, so p-house is probably a different project; the p-house fetch in the plan confirms its name before anything is filed against it.
- **Note Inbox (1):** "Idea: garden shed" (no Tag/Project/People, Type empty, no URL).
- **Clip Inbox (1):** "Article: composting" (URL set, unfiled). It also shows in the homepage Notes Inbox; reported once, as a clip.
- **Projects:** "House move" is Doing but has no open tasks, no Do Next task and no activity since 2026-10-01 (59 days): stalled. "Garden" is Planned, so it is not active and its tasks stay hidden from Active Projects views.
- **Tags / Areas:** the Tags query returned no Area tags in this read, so the Area upkeep check has nothing to flag, and there is no Resource tag to file the clip under.
- **Delegated, passed Snooze, Doing 7+ days:** each query returned 0 tasks.
- **Goals:** "Run a 10k" is Active, not achieved, Target Deadline empty, so My Year never shows it.
- **Reflect:** no journals in the past week; "Week Journal: 2026-11-29" does not exist. I will write it only after you give me your reflection, never with placeholders.

**Planned API calls**
```
// Reads (run now, REVIEW MODE)
notion-fetch { id: "<Tasks data source id>" }        // confirm property names first
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Project: { relation: { is_empty: true } } },
  { "Smart List": { select: { is_empty: true } } },
  { Snooze: { date: { is_empty: true } } },
  { "Parent Task": { relation: { is_empty: true } } } ] } }          // Task Inbox
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Due: { date: { before: "2026-11-29" } } } ] } }                  // Overdue
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Project: { relation: { is_empty: true } } },
  { Due: { date: { is_empty: true } } },
  { "Smart List": { select: { is_empty: true } } },
  { Snooze: { date: { is_empty: true } } } ] } }                     // Inbox leakage
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { "Smart List": { select: { equals: "Delegated" } } } ] } }        // Delegated
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { does_not_equal: "Done" } } },
  { Snooze: { date: { before: "2026-11-29" } } } ] } }               // Passed Snooze
notion-query-data-sources { data_source: "<Tasks>", filter: { and: [
  { Status: { status: { equals: "Doing" } } },
  { Edited: { last_edited_time: { before: "2026-11-22" } } } ] } }   // Doing 7+ days
notion-query-data-sources { data_source: "<Notes>", filter: { and: [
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
                                                                     // Notes + Clip Inbox (split by URL / Web Clip)
notion-query-data-sources { data_source: "<Notes>", filter: { and: [
  { Type: { select: { equals: "Journal" } } },
  { "Note Date": { date: { on_or_after: "2026-11-22" } } } ] } }     // Journals this week + Week Journal
notion-query-data-sources { data_source: "<Projects>", filter: { Archived: { checkbox: { equals: false } } } }
notion-query-data-sources { data_source: "<Tags>",     filter: { Archived: { checkbox: { equals: false } } } }
notion-query-data-sources { data_source: "<Goals>", filter: { and: [
  { Status: { status: { does_not_equal: "Achieved" } } },
  { Archived: { checkbox: { equals: false } } } ] } }
notion-fetch { id: "p-house" }                                       // name of Call insurer's project

// Writes (NOT run; each waits for its own "go ahead")
// 1: notion-update-page { page_id: "<Idea: garden shed id>", properties: { Project: ["<Garden page id>"] } }
// 2: notion-update-page { page_id: "<Idea: garden shed id>", properties: { Type: "Idea" } }
```

**Proposed actions**
1. (Med) "Idea: garden shed" (link): set Project = Garden (relation by page ID). Why: the idea belongs to the Garden project; it leaves every note inbox once set.
2. (Low) "Idea: garden shed" (link): set Type = Idea. Why: the title marks it as an idea; Type is empty now.

Approve each action by number ("go ahead 1", "go ahead 2").

**Needs Triage**
- House move: Doing with no open tasks and no activity since 2026-10-01, finished or missing a next task not known
- Call insurer: overdue since 2026-11-24, new Due or Done not known, project p-house name not yet confirmed
- Renew licence: no Project and no Due, where it belongs not known (its sub-task Find form follows it)
- Article: composting: no Resource tag in the workspace read, filing place not known
- Run a 10k: Active with no Target Deadline, hidden from My Year until a date is set
- Week Journal: 2026-11-29: not created, your reflection on the week is missing

Is the House move project finished?
