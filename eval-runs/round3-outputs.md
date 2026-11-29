# Round 3 outputs

## S1

**User:** What's in my inbox?

**Context pulled**
- Tasks data source, **Task Inbox** rule: not Done, Project empty, Smart List empty, Snooze empty (Due ignored). Shopping List items kept apart.
- Tasks data source, **GTD Intake** rule: not Done, Due empty, Smart List empty, Snooze empty (Project ignored). Shopping List items kept apart.
- Tasks data source: Shopping List = true and not Done; Snooze date already passed and not Done.
- Notes data source, **Notes Inbox** rule: not Archived, no Tag, Project or People, and Type empty or not Daily/Book/Recipe/Journal/Meeting. Clips (URL set or Type Web Clip) labelled separately.
- Mode: REVIEW. Nothing was changed.

**Findings**
- **Task Inbox (1):** "Renew passport". Due 2026-12-01 (tomorrow). No Project.
- **GTD Intake (1):** "Outline Q4 deck". It has a Project (Quarterly Client Reporting) but no Due, Smart List or Snooze, so it is still unprocessed in GTD terms.
- **Shopping (1):** "Milk". Shown in UB's inbox views but left out of the counts. No filing needed.
- **Hidden by an old Snooze (1):** "Fix gate". Snooze was 2026-11-20. Snooze never expires by itself, so this task sits in the Snoozed view and is in neither inbox.
- **Notes Inbox (1):** "Podcast idea". No Tag, Project or People. Type empty.
- **Clip (1):** "Article on habits". URL set, nothing filed. It shows in both the Notes Inbox and the Clip Inbox; counted once here, as a clip.
- Not in any inbox: "Learn Rust" (Smart List Someday), "Call bank" (Done), "Journal: 2026-11-29" (Journal type), "Index fund primer" (already tagged Investing).

**Proposed actions**
1. (High) "Renew passport": link it to a Project so its Area is set (a task's Area comes from its Project's Tag). Needs Triage until you name the project (question below). It is due tomorrow, so consider ticking My Day for it in tomorrow's /start. Due stays as is.
2. (Med) "Outline Q4 deck": set Smart List = Do Next. It then leaves GTD Intake and shows in Do Next. If it has a real deadline, set Due instead.
3. (Med) "Fix gate": clear Snooze. It then returns to the Task Inbox and GTD Intake so you can decide on it.
4. (Med) "Podcast idea": Needs Triage. No clear Project or Tag. Optionally set Type = Idea (this alone does not take it out of the inbox).
5. (Low) "Article on habits": add a Resource Tag. I will search Tags for an existing habits tag first and will not create one without asking. Needs Triage if none matches.

TRIAGE SUMMARY: 5 items (Shopping not counted) · Smart List 1 · Snooze cleared 1 · Needs Triage 3.

Which project should "Renew passport" go under?

Nothing was changed. Say "go ahead" to apply items 2 and 3.

### Planned API calls

Step 0. Resolve IDs (no `context/workspace.md`): search for the Tasks and Notes databases and keep only hits whose breadcrumb is the main UB copy. Then fetch each data source once to confirm property names and types.

```
notion-search { query: "Tasks", filter: database }   -> check breadcrumb -> <tasks_ds>
notion-search { query: "Notes", filter: database }   -> check breadcrumb -> <notes_ds>
notion-fetch  { id: <tasks_ds> }   // confirm Status (status), Smart List (select), Snooze (date), Shopping List (checkbox), Project (relation)
notion-fetch  { id: <notes_ds> }   // confirm Type (select), Tag/Project/People (relation), Archived (checkbox), URL (url)
```

Q1. Task Inbox (returns T1 "Renew passport")
```
query_data_source {
  data_source_id: <tasks_ds>,
  filter: { and: [
    { property: "Status",        status:   { does_not_equal: "Done" } },
    { property: "Project",       relation: { is_empty: true } },
    { property: "Smart List",    select:   { is_empty: true } },
    { property: "Snooze",        date:     { is_empty: true } },
    { property: "Shopping List", checkbox: { equals: false } }
  ]}
}
```

Q2. GTD Intake (returns T2 "Outline Q4 deck")
```
query_data_source {
  data_source_id: <tasks_ds>,
  filter: { and: [
    { property: "Status",        status:   { does_not_equal: "Done" } },
    { property: "Due",           date:     { is_empty: true } },
    { property: "Smart List",    select:   { is_empty: true } },
    { property: "Snooze",        date:     { is_empty: true } },
    { property: "Shopping List", checkbox: { equals: false } }
  ]}
}
```

Q3. Shopping (returns T4 "Milk")
```
query_data_source {
  data_source_id: <tasks_ds>,
  filter: { and: [
    { property: "Status",        status:   { does_not_equal: "Done" } },
    { property: "Shopping List", checkbox: { equals: true } }
  ]}
}
```

Q4. Passed Snooze (returns T6 "Fix gate")
```
query_data_source {
  data_source_id: <tasks_ds>,
  filter: { and: [
    { property: "Status", status: { does_not_equal: "Done" } },
    { property: "Snooze", date:   { before: "2026-11-30" } }
  ]}
}
```

Q5. Notes Inbox (returns N1 "Podcast idea" and N4 "Article on habits"; N4 is shown as a clip because URL is set)
```
query_data_source {
  data_source_id: <notes_ds>,
  filter: { and: [
    { property: "Archived", checkbox: { equals: false } },
    { property: "Tag",      relation: { is_empty: true } },
    { property: "Project",  relation: { is_empty: true } },
    { property: "People",   relation: { is_empty: true } },
    { or: [
      { property: "Type", select: { is_empty: true } },
      { and: [
        { property: "Type", select: { does_not_equal: "Daily" } },
        { property: "Type", select: { does_not_equal: "Book" } },
        { property: "Type", select: { does_not_equal: "Recipe" } },
        { property: "Type", select: { does_not_equal: "Journal" } },
        { property: "Type", select: { does_not_equal: "Meeting" } }
      ]}
    ]}
  ]}
}
```

Q6. Clip Inbox (returns N4 "Article on habits"; used only to label it, not to count it twice)
```
query_data_source {
  data_source_id: <notes_ds>,
  filter: { and: [
    { property: "Archived", checkbox: { equals: false } },
    { property: "Tag",      relation: { is_empty: true } },
    { property: "Project",  relation: { is_empty: true } },
    { property: "People",   relation: { is_empty: true } },
    { or: [
      { property: "URL",  url:    { is_not_empty: true } },
      { property: "Type", select: { equals: "Web Clip" } }
    ]},
    { or: [
      { property: "Type", select: { is_empty: true } },
      { property: "Type", select: { does_not_equal: "Voice Note" } }
    ]}
  ]}
}
```

No writes. Proposed writes (held until "go ahead"): T2 `Smart List` select = "Do Next"; T6 `date:Snooze:start` = null.
