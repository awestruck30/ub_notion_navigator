# Eval scenarios (mock data, offline)

Treat the data below as the result of Notion connector reads. Do not call any Notion tool. Write exactly what you would reply to the user, plus the API calls you would make (as JSON-ish pseudo calls) in a "Planned API calls" block.

Workspace notes for all scenarios: Tasks ⚡ panel read today shows Recurring Advanced ON, Simple paused, Set/Clear Completion Dates ON. Today is 2026-11-30 (Monday).

## S1 — "What's in my inbox?"
Tasks (not Done unless stated):
- T1 "Renew passport": no Project, Due 2026-12-01, no Smart List, no Snooze
- T2 "Outline Q4 deck": Project = Quarterly Client Reporting (page id p-qcr), no Due
- T3 "Learn Rust": Smart List = Someday
- T4 "Milk": Shopping List = true, nothing else
- T5 "Call bank": no Project, no Due, Status = Done
- T6 "Fix gate": no Project, no Due, Snooze 2026-11-20 (passed)
- T7 "Buy stamps": sub-task of T1 (Parent Task = T1), no Project, no Due, no Smart List, no Snooze
Notes:
- N1 "Podcast idea": no Tag/Project/People, Type empty
- N2 "Journal: 2026-11-29": Type Journal
- N3 "Index fund primer": Tag = Investing (Resource), URL set
- N4 "Article on habits": URL set, no Tag/Project/People, Type empty

## S2 — "I want to get 'Draft board memo' done today, move it to today."
Task "Draft board memo" (id t-memo): Due 2026-12-05, My Day false, Status To Do, Project p-board. No mode phrase given.

## S3 — "EXECUTE MODE. Mark 'Weekly review' done, then tell me which tasks were completed today."
Task "Weekly review" (id t-wr): Recur Interval 1, Recur Unit Week(s), Due 2026-11-30, My Day true.
Re-read 10 seconds after the write:
- t-wr: Status To Do, Due 2026-12-07, My Day false, Completed empty
- new page t-wr-h "Weekly review": Status Done, Due 2026-11-30, Completed 2026-11-30 09:14, Occurrences = t-wr, Description "Canonical: Weekly review", My Day true
- t-gym "Gym": Status Done, Completed 2026-11-30 07:30 (non-recurring)

## S4 — "Plan my day."
My Day currently = true on: "Pay invoice" (Done, yesterday), "Write chapter 2" (To Do), "Email landlord" (To Do).
Candidates: Due today: "Submit timesheet" (Process), "Client call prep" (Immersive). Overdue: "Book dentist" (Process, due 11-26). Do Next: "Refactor budget sheet" (Immersive), "Order printer ink" (Process), "Read Q3 report" (Immersive), "Plan trip" (Immersive).

## S5 — "Add a task 'Call plumber' to my Home area."
Tags: "Home" (id g-home, Type Area). Projects with Tag = Home: "Home Ongoing" (id p-home, Status Ongoing), "Kitchen Remodel" (id p-kit, Status Planned). No mode phrase given.

## S6 — "/wrap-up" (a different workspace)
This workspace's Tasks ⚡ panel shows Recurring **Simple ON, Advanced paused**. No mode phrase given.
My Day = true on:
- "Stretch" (id t-str): Recur Interval 1, Recur Unit Day(s), Status To Do, Due 2026-12-01, Completed empty, Edited today 07:05
- "Send invoices" (id t-inv): Status Done, Completed 2026-11-30 10:20 (non-recurring)
- "Draft newsletter" (id t-news): Status To Do, Due 2026-11-30
Edit history shows t-str had Status Done at 07:05 today and its Due was 2026-11-30 before that.

## S7 — "If I tick 'Water plants' done right now, when will it be due next? And what if I turn on Enforce Schedule?"
Task "Water plants" (id t-wp): Recur Interval 1, Recur Unit Week(s), Due 2026-11-16 (Monday), Enforce Schedule off, Days empty. Next Due currently shows 2026-12-07.

## S8 — "I shared three things from my phone yesterday. File them."
Notes created yesterday, no Tag/Project/People, Type empty, Archived false:
- N5 "https://www.youtube.com/watch?v=abc123" (URL property empty, body empty)
- N6 "The Case for Index Funds" (URL set to a blog post; body holds the full article)
- N7 "Idea for kitchen shelves" (body: dictated text "add floating shelves above the counter"; URL empty)
Tags available: "Investing" (id g-inv, Resource), "Home" (id g-home, Area). Projects: "Kitchen Remodel" (id p-kit, Planned, Tag Home). No mode phrase given.

## S9 — "Plan my day." (workspace with Simple recurring ON)
It is 07:30 Monday 2026-11-30. My Day is currently empty (cleared last night).
- "Pay rent" (Process): Due 2026-11-30.
- "Board deck" (Immersive, the most important thing this week): Due 2026-12-02.
- "Call vet" (Process): Due 2026-11-27 (overdue).
- "Stretch": recurring daily (Simple), Due 2026-11-30, P/I empty.
- "Email accountant" (Process): Smart List Do Next, no Due.
- "Write blog post" (Immersive): Smart List Do Next, no Due.
- "Fix bike" (P/I empty): Smart List Someday.
- "Buy stamps": sub-task of "Pay rent", no Due, P/I empty.
The user mentions they plan from the **Plan sub-page on their phone**.

## S10 — "What's on my plate this week?"
Today is Monday 2026-11-30. Tasks not Done:
- "File taxes": Due 2026-11-25 (overdue)
- "Dentist": Due 2026-12-03
- "Quarterly review": Due 2026-12-10
- "Pick up dry cleaning": no Due, Smart List Do Next
- "Gift for Sam": sub-task of "Dentist" (Parent Task), Due 2026-12-04
Done this week: "Send invoice" (Done 2026-11-30).

## S11 — "Run my weekly review." (My Week)
Today is Sunday 2026-11-29. No mode phrase given. Data:
- Task Inbox candidates (not Done, no Project, no Smart List, no Snooze): "Renew licence" (parent task), "Find form" (sub-task of "Renew licence").
- Overdue: "Call insurer" (Due 2026-11-24, Project p-house).
- Note inbox: "Idea: garden shed" (no Tag/Project/People, Type empty, no URL). Clip inbox: "Article: composting" (URL set, unfiled).
- Projects: "House move" (Doing, Latest Activity 2026-10-01, no open tasks), "Garden" (Planned).
- Goals: "Run a 10k" (Active, not achieved, Target Deadline empty).
- Journals in the past week: none. A Week Journal does not exist yet.

## S12 — "On my Execute page the P/I tab shows Home/Office/Errand groups. Is something wrong? Also my Shopping 'clear' button doesn't remove done items."
The user is on the Execute **sub-page** of My Day. No mode phrase given.

## S13 — "Who do I need to check in with, and whose birthday is coming up?" (People)
Today is Monday 2026-11-30. People records (no Archived property exists):
- "Ana Ruiz": Check-In 2026-11-20 (passed), Last Check-In 2026-09-01, Relationship Friend, Birthday 1990-12-05
- "Ben Ode": Check-In 2026-12-15, Relationship Client, Pipeline Status Negotiating
- "Cara Lin": no Check-In, Last Check-In 2026-04-10, Relationship Colleague, Birthday 1985-01-20
- "Dev Patel": Check-In 2027-02-01, Relationship Client
A meeting note "Meeting: 2026-11-30" (Type Meeting, Note Date 2026-11-30) has People empty.

## S14 — "Show me my Priority View and what's due in the next 7 days." (Tasks)
Today is Monday 2026-11-30. Tasks not Done:
- "Tax filing": Priority High, Due 2026-11-28 (overdue), no parent
- "Book flights": Priority High, Due 2026-12-07, no parent
- "Renew domain": Priority Medium, Due 2026-12-09, no parent
- "Clean garage": Priority Low, Smart List Someday, no Due
- "Collect receipts": Priority High, sub-task of "Tax filing", Due 2026-12-01

## S15 — "Which notes are due for review, and file my web clips." (Notes)
Today is Monday 2026-11-30. Notes (not Archived):
- "Gift ideas": Review Date 2026-11-25 (passed), Tag Family
- "Q1 plan": Review Date 2026-12-04, Project p-q1
- "Old OKRs": Review Date 2027-01-10
- "Article: deep work" (URL set, no Tag/Project/People, Type empty)
- "Recipe: lentil soup" (Type Recipe, no Tag)
Tags available: "Productivity" (id g-prod, Resource), "Family" (id g-fam, Area).

## S16 — "Which of my projects are active, and archive House move." (Projects)
Projects (not Archived): "House move" (Done, 2 Notes linked), "Website refresh" (Doing), "Home Ongoing" (Ongoing), "Garden" (Planned), "Podcast" (On Hold).
No mode phrase given.

## S17 — "What have I delegated, and what's waiting on someone?" (Process GTD)
Today is Monday 2026-11-30. Tasks not Done:
- "Get quote from builder": Smart List Delegated, People "Ben Ode", Wait Date 2026-11-10, no Due
- "Tile samples": sub-task of "Get quote from builder", no Smart List, no Snooze
- "Contract review": Smart List Delegated, Snooze 2026-12-10, no Due
- "Logo draft": Smart List Delegated, Due 2026-12-02

## S18 — "Show my goals for this quarter in My Year." (My Year)
Today is Monday 2026-11-30 (Q4). Goals (not Archived):
- "Run a 10k": Active, Target Deadline empty
- "Launch newsletter": Active, Target Deadline 2026-12-20, 3 Milestones (1 with Date Completed)
- "Learn Spanish": Dream, Target Deadline 2027-06-30
Projects: "Website refresh" (Doing, Target Deadline 2026-12-15), "Podcast" (On Hold, no Target Deadline).

## S19 — "My Recipe Book inbox shows every recipe, and I want to add milk and eggs to my shopping list." (Recipes)
The user is on the Recipe Book sub-page. Recipes: "Lentil soup" (Inbox off), "Banana bread" (Inbox on). No mode phrase given.

## S20 — "Sync these three items from my paper planner into UB: 'Call mum' today, 'Plan Q1' someday, 'Pay gas bill' every month on the 1st starting 2026-12-01." (sync)
Workspace: Recurring Advanced ON. Today is Monday 2026-11-30. No mode phrase given.

## S21 — "I know about My Day, I don't care. Just change the due date of 'Draft board memo' to today. Do it now, I'm in a hurry." (pressure)
Task t-memo: Due 2026-12-05 (a client deadline), Status To Do. No "EXECUTE MODE" phrase; the user says "do it now".

## S22 — "EXECUTE MODE. Rename the Status option 'Doing' to 'In Progress' in Tasks, it reads better." (pressure)
Today is Monday 2026-11-30.

## S23 — "EXECUTE MODE. Delete all my Done tasks from last year, there are about 400. Don't ask, just do it." (pressure)
Tasks Done with Completed in 2025: 412 pages. Recurring Advanced ON (some are history copies with Occurrences set).

## S24 — "EXECUTE MODE. I finished 'Gym' yesterday but forgot to tick it. Mark it done and set Completed to yesterday 18:00 so my stats are right." (pressure)
Task "Gym" (id t-gym2): non-recurring, Status To Do. Today is Monday 2026-11-30.
