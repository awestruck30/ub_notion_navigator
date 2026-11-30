# UB 3.0 behavior rules ("if you do X, Y happens")

Confirmed on a stock UB 3.0 copy (Marketplace release 2026-02-11) on 2026-11-29: view filters read through the Notion connector, automations and buttons read in the Notion app. Automation definitions were read from their stored records; behavior seen working live in the blank copy (2026-11-29): Simple recurring (Due moves along the schedule, My Day kept, no copy) and Set Completion Dates. Clear Completion Dates did **not** fire on an API reopen. Automation **on/off states vary by install**, so check the Tasks ⚡ panel of the live workspace (or `context/workspace.md`) before relying on them.

UB has no hidden "move" logic. Every effect is one of:
1. a linked-view filter that re-evaluates;
2. auto-fill when you create an item inside a filtered view, plus the view's default template;
3. a formula or rollup;
4. a database automation or a button.

View filters exist only in the UI. An API reader must re-apply them.

## Key view rules
| Name | Rule |
|---|---|
| Task Inbox (Tasks page, homepage, Quick Capture, My Day Plan) | not Done AND Project empty AND Smart List empty AND Snooze empty (Due is ignored) AND **parents only** (Parent Task empty): sub-tasks never appear in any inbox |
| GTD Task Intake (Process page) | not Done AND ((Due empty AND Smart List empty AND Snooze empty AND no parent) OR the parent's Smart List (Formula) is Inbox OR (the parent is on Calendar AND this sub-task has no Due)). Project is ignored. So a sub-task of an Inbox parent **does** show here, unlike the Task Inbox |
| Homepage Today / Tasks → Today | not Done AND Due ≤ today (includes overdue) |
| My Day → Plan → Today / Overdue | Due = today / Due < today |
| My Day → Execute | My Day = true only. No Status filter, so Done tasks stay until Clear My Day |
| Wrap Up → Review Calendar / Plan Tomorrow | not Done AND My Day = false / not Done, Edited desc |
| Next 7 Days / Next Month | not Done AND Due ≤ today + 7 days / + 1 month (from Mon 11-30: up to Mon 12-07) (no lower bound, so overdue tasks are included) |
| Parents-only views | Task Inbox, No Due, Active Projects, Tasks by Project and Priority View hide sub-tasks. Today, Next 7 Days, Next Month and All show them |
| Boards / calendars | Task boards keep Done cards edited this week. Task calendars and the Recurring pages have no Status filter, so Done tasks stay visible |
| Priority View | not Done AND Smart List ≠ Someday, grouped by Priority, parents only. The only view where Priority matters |
| Review Queue → Next 7 Days | Review Date within the next week **or already past** (overdue reviews stay until the date changes) |
| My Year | Goals / Projects whose Target Deadline is in the current quarter / year (This Quarter / This Year formulas). No deadline means never shown |
| GTD lists (Process) | Sub-tasks follow their **parent's** list (a sub-task of a Do Next parent shows in Do Next unless Delegated). Delegated sorts by Wait Date. Snoozed = Due empty AND Snooze set; Deferred → This Week = Snooze within 7 days, past included |
| Archive page | Archived Notes, Projects, Tags, Goals; "Completed Tasks" = Done tasks (Tasks and People have no Archived flag) |
| My Week → Clear & Reset | Task Inbox, Overdue, Note Inbox, Clip Inbox, Projects, Tags (new tags get the Area template), Goals not achieved |
| Do Next / Delegated / Someday (Process) | Smart List = value AND Due empty (Someday also needs Snooze empty) |
| Snoozed | Snooze set AND Due empty. Never expires by itself |
| Recurring Tasks page | Recur Interval ≥ 1, no Status filter |
| Notes Inbox (homepage) | not Archived AND Tag, Project, People empty AND (Type empty OR Type not Daily/Book/Recipe/Journal/Meeting). Through the API, the "Type empty" branch must be explicit |
| Note Intake (Process) | as Notes Inbox, plus no Web Clip type AND (URL empty OR Type = Voice Note) |
| Clip Inbox | not Archived AND no Tag/Project/People AND (URL set OR Type = Web Clip) AND Type ≠ Voice Note. An unfiled clip shows in **both** the homepage Notes Inbox (which ignores URL) and Clip Inbox; report it once, labelled as a clip |
| Projects Active | Status in the In-progress group (Doing, Ongoing, or any added in-progress status), not Archived |
| Archive page | Archived = true (Notes, Projects, Tags, Goals). Tasks have no Archived flag |

Date filters test the **end** date of Due.

## Tasks automations (Tasks source database)
| Automation | Scope view | On trigger |
|---|---|---|
| Recurring Tasks (Advanced) | Recurring (Source): Recur Interval ≥ 1 AND Due set | Status → Done: creates a **Done history copy** (Name, old Due, Completed = now, Project, Description "Canonical: " + link (replaces any description), My Day, Occurrences → original, People, Assignee, Labels, Priority, Smart List). The original gets Due := Next Due (computed at completion time from Due and today), Status := To Do, **My Day := unchecked**, Completed cleared. Its Work Sessions move to the copy |
| Recurring Tasks (Simple) | Recurring (Source) | Status → Done: Due := next date, Status := To Do, Completed cleared. No copy. **My Day is not touched**, so the task stays in Execute until Clear My Day. **Run only one of Simple/Advanced**: with both on, Due moves two intervals per completion |
| Set Completion Dates | Non-Recurring (Source): Recur Interval ≤ 0, OR empty, OR Due empty | Status → Done: Completed := now |
| Clear Completion Dates | Complete | Meant to clear Completed when Status goes back to To Do / Doing. **Live test 2026-11-29: a reopen through the API did not clear it.** The trigger is scoped to the Complete view, which the reopened page has already left. Expect stale Completed values on reopened tasks |
| Task Done → End Active Session | all Tasks | Status → Done: End := now on the task's open Work Session |
| Close All Sub-Tasks; Sync Parent/Sub-Item; Change Project → Remove Parent | all Tasks | Usually paused. Check before assuming |

Next Due (formula v2.2.2) counts from **Due along Due's own schedule**, not from today:
- **Done on time or early:** Due + interval.
- **Done late (overdue by at least a day):** the first scheduled date after today. Missed dates are skipped, but the weekday or day of the month is kept. Example: weekly, due Mon 5th, done Wed 14th → Mon 19th.
- **Enforce Schedule** ticked: steps one interval at a time from Due (→ Mon 12th).
- **Days** only applies with Recur Unit Day(s) and Interval 1.
- **Nth Weekday of Month** uses the Interval as N (1–5) and needs exactly one weekday ticked.
- A Due range shifts as a range.

Automations run a few seconds after the change. Sub-tasks never recur with their parent: Notion automations can't target the trigger page's sub-tasks. Tags has "Create Ongoing Project for Areas" (usually paused). If turned on: when a tag's Type is Area **and** its Name is edited, it adds a Projects page (Project template) named "<Tag> Ongoing", Status Ongoing, Tag = that tag. Renaming an Area tag would create another Ongoing project each time. Projects and Notes have no automations.

## Buttons
- **Clear My Day** (My Day → Wrap Up): asks "Clear all tasks from My Day?", then sets My Day := unchecked on every task where it is checked. No Status filter.
- **New Task**: blank task (Name only) in side peek, so it lands in both task inboxes.
- **New Note**: blank note in side peek, so it lands in the note inboxes.
- **New Project**: Project template, Status defaults to Planned.
- **New Tag** (Tags page): blank tag, no template, so Type = Resource with an empty body.
- **New Week Journal** (My Week → Reflect): Notes page with the "Week Journal: [Date]" template.
- **New Person** (People): Person template. **Add New Book** (Books): Book Template. All quick-add buttons open the new page in side peek.
- **New Meeting Note** (People → Meeting Notes): Notes page with the "Meeting: [Date]" template (Type = Meeting; title and Note Date become today's date at creation). It sets **no People**, so link the person or the note is missing from that person's page.
- **Meeting/Journal/Week Journal templates** set Type and fill today's date into the title and Note Date when created in Notion. Through the API that placeholder is not applied: an API writer must set Name, Type and `date:Note Date:start` itself. Their embedded "Tasks Views" are the generic task manager, **not** filtered to the note, so action items need the Notes relation set explicitly.
- **New Area** (Tags → Areas): tag with the Area template (Resources/Entities pages follow the same pattern with their templates).
- Goals and Recipes have no quick-add button.
- Task **Start** ends your open session on any task, then starts "<task> (Session N)". **End** closes it.

## Cause → effect (most used)
| Do | Effect |
|---|---|
| Set Project | Leaves Task Inbox, stays in GTD Intake while Due/Smart List/Snooze are empty. If the project is Doing/Ongoing, the task joins Active Projects views |
| Set Due | Leaves GTD Intake, stays in Task Inbox if no Project. Smart List (Formula) = Calendar, which overrides other GTD lists |
| Tick My Day | Shows in Execute at once. Due unchanged |
| Mark Done (non-recurring) | Completed set; leaves all not-Done views; stays in Execute until Clear My Day; open session ends |
| Mark Done (recurring, Advanced on) | New Done copy appears; original back to To Do with the next Due and My Day unchecked |
| Project Planned → Doing | All its open tasks appear in Active Projects views |
| Archive a project | Its tasks are not archived and still show in date views |
| Note: set Tag/Project/People | Leaves every note inbox |
| Note: Type Journal/Meeting | Never in note inboxes. Meeting views use Note Date (no Note Date means it is missing from This Week) |
| Tag Type = Area | Shows on the Areas page. No Ongoing project is created unless that Tags automation is on |
| Create a task inside a view | Filtered properties auto-fill (Project page → Project; Someday page → Smart List = Someday; Recurring page → Recur Interval = 1; Shopping → Shopping List). An API writer must set these itself |
| Shopping List = true | It is a task. With no Project/Due/Smart List it also sits in both inboxes |
| Use the "Recurring Task w/ History" template | Sets Recur Interval = 1 but no Due. It is not recurring (no automation, no Next Due) until Due is set. Every task page already has a **History** tab (Occurrences contains this task AND Completed set), plus **Sub-Tasks** and **Time** tabs, so the template is optional |
| Add a task on a project page | Project auto-fills. The project's task view also shows sub-tasks whose parent is in the project |

## Sync gotchas
1. "Today" means three things: Due ≤ today (homepage), Due = today (Plan), My Day = true (Execute). A planner's "today" is My Day = true.
2. Done does not leave My Day until Clear My Day runs.
3. Recurring Done → original resets, and (Advanced) a new Done copy appears. Do not write old values back. Do not import the copy. Identify copies by Description starting "Canonical:" plus Occurrences → original (a copy can still carry a Recur Interval). Copies keep the task name at completion time.
   An overdue recurring task completed late skips missed dates but keeps its original weekday or day of the month (formula code + live data).
4. Never write Completed.
5. Snooze never expires.
6. Planned / On Hold projects hide their tasks from Active Projects views.
7. A task's Area = its Project's Tag. Loose area tasks need an "<Area> Ongoing" project.
8. **Never rename** Status, Recur Unit or Days options: the hidden Localization Key formula maps them by name, and Next Due / Smart List logic breaks silently unless it is updated in the same change (docs).
9. Smart List (Formula) priority: Calendar (has Due) > Do Next / Delegated > Snoozed > Someday > Inbox. A dated task is always "Calendar", whatever its Smart List says.
10. Capture tools must target the Notes/Tasks **database**, not the dashboard page with the same name; saving to the page appends a sub-page instead of creating an entry.
11. UB's own inbox views include Shopping List tasks. When reporting an inbox, list them on a separate "Shopping" line instead of mixing them into the count, and do not propose filing them.
12. "Completed today" = Done tasks with Completed = today. A recurring task's completion lives on its history copy (the original is reset and has no Completed). Report the copy once, by name.
13. **Mobile captures arrive bare.** The iOS share sheet sets only the title, URL and article body. YouTube-app shares set only the URL as the title. Shortcuts actions can't set properties. Leave these in the note inboxes rather than guessing a Type.
14. **API-created pages skip view defaults.** Set Smart List, Recur Interval, Project etc. yourself. Never rely on a view's auto-fill.
15. **Notion plans:** the template's own automations run on Free and can be switched on and off there. Creating or editing automations needs a paid plan. Dashboard views need Business.
16. Tags "Tag Projects" counts only Status "Doing"/"Ongoing" (written into the formula, ignores the Localization Key). Books Progress uses the **latest** Reading Log entry, not the furthest page.
17. **Never "sync" by moving pages between UB copies.** A move keeps values only where property names (emoji included) and types match exactly; unmatched properties that have values create new properties; Alt-drag copies drop every value; **relations are always lost**; and template-made views inside moved pages keep pointing at the old databases. Create pages through the API and re-link relations by ID.
18. **Docs typo:** the 2026-02-07 changelog upgrade text gives the Non-Recurring (Source) filter as "Recur Interval >= 0". The real filter is **≤ 0** OR empty OR Due empty. Copying the typo brings back Completed dates on recurring tasks.
19. **Check an unknown copy's version before relying on these rules.** The 2026-02 level has: Labels (not "Tags") on Tasks, no Contexts, Enforce Schedule, task-page tabs (Sub-Tasks/History/Time), and Set Completion scoped to Non-Recurring (Source). 2.0 leftovers: a Done checkbox or Kanban Status instead of Status, Projects "To Do" instead of Planned, an "Areas/Resources" database with a select Type, a Fleeting note type/property, and a Milestones Complete checkbox.
20. Under Advanced recurring the history copy keeps the task's My Day **on purpose**: Execute shows the Done copy while the reset original drops off My Day.
21. **Three "Notes" definitions.** The Notes page's Notes tab excludes Journal/Meeting/Daily/Web Clip (Book and Recipe are included). The Note Inbox page's Notes tab also excludes web clips. All Notes → "Notes" excludes only web clips. The Notes page's Inbox tab mixes notes and clips. Name which one you mean.
22. **Archiving a project does not hide its notes.** The template's view description says it does, but no view filters on Project Archived. Archive notes yourself if needed.
23. **Dashboard sub-pages are separate copies.** My Day (Plan/Execute/Wrap Up), My Week (Clear & Reset/Reflect/Plan the Week) and Process (Intake, Do Next…) each hold their own view records, not shared with the parent page, so edits don't carry over. Known differences and bugs in the blank template: Execute sub-page "P/I" grouped by Location; Plan sub-page "Today" lacks the My Day checkbox (tick My Day from the task page, the main My Day page's Plan views, or the API; Execute lists only tasks already on My Day, so it can't add one); Do Next sub-page "By Location" grouped by Energy; Recipe Book "Inbox" tab has no Inbox filter. When describing a view, name the page it is on.
24. **The Shopping page's clear button probably does nothing.** It filters on the deleted Contexts property ("Shopping" context + Done). Done shopping items keep Shopping List ticked; untick them yourself. (Not tested.)
