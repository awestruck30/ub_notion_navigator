# UB 3.0 schema reference (property names and API types)

Confirmed from a stock UB 3.0 copy through the Notion connector on 2026-11-29. Database IDs are per install and live in `context/workspace.md`. If a live fetch disagrees with this file, trust the fetch and add a line to `memory.md`.

## API rules
- **status** type, not select: Tasks `Status` (To Do, Doing, Done) and `Priority` (Low, Medium default, High); Projects `Status`; Goals `Status`; Tags `Type`; People `Pipeline Status`.
- Relations take page UUIDs or URLs, never titles. Relations are two-way.
- Checkbox through the connector: `"__YES__"` / `"__NO__"`. Dates: `date:<Prop>:start` (+ `:is_datetime`).
- Read-only (formulas, rollups, Created/Edited): never write them.
- **Empty values and "not equal" filters:** a `does_not_equal` (or `does_not_contain`) filter on a select/status excludes pages where the property is empty. To keep them (e.g. Notes Inbox: Type not Journal/Meeting/...), use `{or: [ {Type: {select: {is_empty: true}}}, {and: [ ...does_not_equal... ]} ]}`.
- Live copies may add properties (e.g. a `URL` property on Tasks, custom Labels options). A property named URL or id is written as `userDefined:URL` / `userDefined:id`.

## Tasks
| Property | Type | Notes |
|---|---|---|
| Name | title | starts with a verb for next actions |
| Status | status | To Do (default), Doing, Done (group "Complete") |
| Priority | status | Low, Medium (default), High. Used only by Priority View |
| Due | date | real deadlines only. Filters use the end date |
| My Day | checkbox | the "do it today" flag |
| Smart List | select | Do Next, Delegated, Someday |
| Snooze, Wait Date | date | GTD Deferred / Delegated |
| Project | relation (limit 1) | Projects.Tasks |
| Parent Task / Sub-Tasks | relation | one level of sub-tasks; Notion's native sub-items are set to Sub-Tasks |
| People | relation | People.Tasks |
| Notes | relation | Notes.Tasks |
| Energy | select | High, Low |
| Location | select | Home, Office, Errand |
| P/I | select | Process, Immersive |
| Labels | multi_select | board grouping |
| Recur Interval | number | ≥ 1 with Due = recurring |
| Recur Unit | select | Day(s), Week(s), Month(s), Month(s) on the First/Last Weekday, Month(s) on the Last Day, Year(s), Nth Weekday of Month |
| Days | multi_select | Monday–Sunday |
| Enforce Schedule | checkbox | strict recurrence sequence |
| Occurrences | relation | history copies of a recurring task |
| Completed | date | **set by automation; do not write** |
| Shopping List | checkbox | Recipes → Shopping |
| Sessions | relation | Work Sessions |
| Assignee | person | |
| Description | text | Advanced recurring overwrites it on history copies ("Canonical: …") |
| Start / End | button | time-tracking buttons; Start ends all of *your* open sessions first |

Read-only: Next Due, Smart List (Formula), Project Active, Project Area, Meta Labels, Time Tracked, Created, Created By, Edited, Edited By. **There is no Area property on Tasks.**

Page layout: pinned **Status, Project, Due, My Day**. Tabs: Content, Sub-Tasks, **History**, Time. Side panel groups: Recurring Task Properties, Prioritization, Time Tracking, General, Helper.

## Projects
Name (title); Status (status: Planned default, On Hold, Doing, Ongoing, Done); Target Deadline, Completed (date); Archived (checkbox); Tag (relation, limit 1, the Area); Goal (relation, limit 1); Tasks, Notes, People, Pulled Notes, Pulled Tags (relations). Also Review Notes (text), Pulled Tags / Pulled Notes ("pull" existing tags and notes into a research project). Templates: Project (default), Research Project. Progress = Done tasks / all tasks. Pinned: Status, Target Deadline, Progress, Tag. Tag is limited to one page on purpose (one PARA area).

## Notes
Name; Type (select: Journal, Meeting, Web Clip, Lecture, Reference, Book, Idea, Plan, Recipe, Voice Note, Daily); Tag (relation, multi); Project (relation, multi); People; Tasks; Books; Note Date (date, set it on Journal and Meeting); Review Date; Favorite, Archived (checkbox); URL (url). Also Image (file), Duration (Seconds) (number, voice notes), AI Cost (number), Pulls (relation to Projects). Templates: Journal: [Date], Week Journal: [Date], Meeting: [Date], Note with Tasks. Pinned: Tag, URL, Favorite, Type. Tabs: Content, Tasks (tasks whose Notes contains this note).

## Tags (the PARA layer)
Name; Type (status: Area, Resource default, Entity); Parent Tag / Sub-Tags; Notes, Projects, Goals, People, Pulls (relations); Favorite, Archived. Templates: Area, Resource, Entity. **Applying a template sets Type** (Area template → Type Area), but **setting Type never applies the template**: a tag made through the API with Type = Area has an empty body until the Area template is applied. The Area template body holds Projects & Tasks, Notes, Web Clips, Goals and People views.

## Goals and Milestones
Goals: Status (status: Dream default, Active, Achieved); Tag; Projects; Milestones; Goal Set, Target Deadline, Achieved (dates, manual); Archived. Milestones: Goal, Target Deadline, Date Completed (filled = done).

## People
Title property is **Full Name**. Surname; Title, Company, Location (text); Email; Phone; Birthday, Check-In, Last Check-In (dates); Relationship (multi_select: Family, Friend, Colleague, Client, Customer, Business Partner, Vendor, Senpai, Teacher); Interests (multi_select); Website, LinkedIn, Twitter/X, Instagram (url); Pipeline Status (status: Prospect default, Contacted, Negotiating, Closed, Rejected); Tags, Projects, Tasks, Notes (relations). No Archived flag.

## Work Sessions
Name; Tasks (relation, limit 1); Start, End (datetime); Team Member (person); End Session (button).

## Books, Reading Log, Recipes (optional modules)
Books: **Title** (title), Author (text), Status (status: Want to Read default, Reading, On Hold, Read; manual), Rating (select ⭐️–⭐️⭐️⭐️⭐️⭐️), Read Next (checkbox), Date Started / Date Finished, Pages, ISBN-13, Publish Year, Owned Formats, Shelf, Genres, Logs, Notes, Image, Description, Log Button (creates a Reading Log entry dated today). Reading Log: Name, Book, Log Date, Start Page, End Page, Details. Recipes: Name, URL, Chef Name, Servings, Prep Time, Cook Time, Meal Time, Tags, Favorite, Inbox (ticked = only in Recipe Inbox).

Database IDs: match by ID, never by title. Some source databases keep development titles in the API (e.g. Tags = "Areas/Resources [DEV-18]").
