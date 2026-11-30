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
