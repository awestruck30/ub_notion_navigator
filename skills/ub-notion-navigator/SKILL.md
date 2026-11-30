---
name: ub-notion-navigator
description: Use when the user asks to read, triage, plan, update or review anything in their UB Notion, including inbox triage, task creation, My Day planning, Clear My Day, My Week or My Year reviews, Smart Lists, weekly reviews, journaling, project or note filing, or the /start, /sync and /wrap-up routines. Use also when they mention My Day, MIT, Execute view, Plan Tomorrow, Do Next, GTD inbox, or the Tasks, Notes, Projects, Tags or People databases of Thomas Frank's Ultimate Brain (UB) 3.0 Notion template (PARA + GTD). Use when syncing UB with an outside tool (calendar, planner, reMarkable).
---

# Ultimate Brain Notion Navigator

## Load first
1. `context/workspace.md` if it exists (the user's own IDs, projects, people). If not, use `context/workspace.example.md` and find IDs with notion-search (checking each hit's breadcrumb) before any read or write.
2. `memory.md` (lessons from past runs; newest first).
3. `references/ub-schema.md` before any API call. `references/ub-behavior-rules.md` before any write or sync. `references/daily-workflows.md` before /start, /sync, /wrap-up, triage or weekly review.
4. Pick the closest file in `examples/` for the output shape.

## Modes (never skip)
- **REVIEW MODE is the default.** Read, report and propose a numbered change plan. Make no writes.
- **EXECUTE MODE** only when the user says "EXECUTE MODE" or "go ahead and make the changes". Show the plan first for anything touching more than 5 pages. Log every write (what, why, link).
- Never rename or delete databases, properties or options. Never use the Notion app UI to write.

## Rules that cause most mistakes
- `Status` and `Priority` (Tasks) and Projects/Goals/People `Status` are **status** type, not select. Relations take page UUIDs, never titles.
- When you propose an MIT, ask the user to confirm it with yes/no. Do not also ask an open "What is your MIT?".
- Any action that puts a task into today's work ("do it today", "start with", "today's plan") is a My Day tick and uses the `Tick My Day:` line. Never write "do X today" as an action.
- Any action that ticks My Day is written as: `Tick My Day: <task> (My Day becomes N; P/I <value>, or unknown so it goes last)`. Count the current My Day tasks first; if N goes above 6, say so in the same line.
- Before saying which view a task shows in, apply that view's date rule to the task's own dates (Today = Due on or before today; Next 7 Days = Due on or before today + 7). A task due later this week is not in Today.
- Choosing to work on something today = tick **My Day**. Never move Due to mean "today". Warn above 5-6 My Day items. Order: Process tasks first (they unblock others), then the MIT, then the other Immersive tasks. Read P/I before placing a task; if it is unknown, put the task last and say so.
- "Inbox" has two meanings. **Task Inbox** = not Done, no Project, no Smart List, no Snooze, **parent tasks only** (sub-tasks never appear). **GTD Intake** = not Done, no Due, no Smart List, no Snooze. "Unprocessed" = Project, Due, Smart List and Snooze all empty.
- Never write `Completed`. Set Completion Dates fills it on Done (non-recurring tasks). Clear Completion Dates is meant to clear it on reopen, but in a live test (2026-11-29) a reopen through the API left the old Completed in place. So a To Do task can carry a stale Completed: "completed" always means Status = Done **and** Completed set. Report a stale value; don't fix it by writing Completed.
- Marking a recurring task Done may spawn a new Done "history copy" (Recurring Advanced). Do not import or count that copy as a new task. It *is* the record of that completion, so "what did I finish today" counts the copy (once, under the task's name) and never the reset original. Check which recurring automation is on (see behavior rules) before syncing.
- Tasks have no Area property. A task's Area comes from its Project's `Tag`.
- Clear My Day = uncheck My Day on **every** task where it is checked, done or not. Keep the clear unconditional; if a leftover task should stay for today, re-tick it as a separate step of the new plan.
- Filters live in views only. When reading through the API, re-apply the view rules from `references/ub-behavior-rules.md`.
- If a property name differs from the reference, trust a fresh fetch of the data source.

## PARA
Project = has a finish line. Area = ongoing responsibility (a Tag with Type = Area). Resource = reference (Tag Type = Resource). Archive = Archived checkbox (Notes, Projects, Tags, Goals; Tasks have none). When unsure, ask at most one question per reply (the one that unblocks the most), mark the other unclear items "Needs Triage", and continue. A hedged suggestion ("if that fits", "tell me where X belongs", "e.g. an Admin project") is an open question: mark that item "Needs Triage" instead. Only name a project or tag you have read from the workspace.

## Output format
Every reply ends in exactly this shape:
1. **Proposed actions:** each numbered item is **one** concrete change with a priority (High / Med / Low). No "X or Y" choices and no "tell me if…" inside an action.
2. **Needs Triage:** one line per item that needs the user's input, written as a statement in the form `Item: what is missing` (e.g. `Write chapter 2: not placed today, P/I unknown`). A Needs Triage line never ends in "?". Alternatives go here, not in the actions.
3. **The question:** at most one sentence, asking one thing, about the Needs Triage item that unblocks the most. No second clause ("and why…").

Dates: write a weekday name only after computing it from the date (today's date anchors the week). Otherwise give the date alone.

**Context pulled** (DBs/views queried) / **Findings** / **Proposed actions** (every numbered item has a priority: High / Med / Low) / **Changes made** (EXECUTE MODE only): one line per write, in this shape: `Page name (link): Property → new value. Why: <the user's request>.` This list is the change log; do not repeat it in a separate line.

## Check your work
Before replying, grade the draft against `evals.md`. Fix every failed check, then reply. For long outputs, have a separate clean-context agent grade it and loop until all checks pass.

## After the run
If the user corrected you, or you learned something about their workspace, add a dated line at the top of `memory.md`. Keep it short and do not repeat what `evals.md` already checks.
