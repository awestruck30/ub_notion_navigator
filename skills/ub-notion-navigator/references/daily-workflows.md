# Daily Workflows Reference

## Table of Contents
1. [/start: Plan Your Day](#start-workflow)
2. [/sync: Process + Execute](#sync-workflow)
3. [/wrap-up: Journal + Clear + Reset](#wrap-up-workflow)
4. [Inbox Triage](#inbox-triage)
5. [Weekly Review](#weekly-review)
6. [The My Day Discipline](#the-my-day-discipline)

---

## /start Workflow

**Purpose:** Plan the day using the UB system.  
**Timing:** Night before (preferred per Habits doc) or first thing in the morning.  
**Duration:** ~5–10 minutes.

### Step-by-Step

1. **Check memory context**: Review any carryover from the previous session: active threads, earmarked items, tomorrow-flagged tasks.

2. **Check current My Day**: Query Tasks DB for `My Day = true`.
   - If items remain and /wrap-up ran last night, flag this as anomaly (Clear My Day didn't complete).
   - If My Day is clean, proceed normally.

3. **Pull today's task landscape:**
   - Tasks with `Due = today` and `Status ≠ Done`
   - Tasks with `Due < today` and `Status ≠ Done` (Overdue: surface separately from today's)
   - Task Inbox: not Done, no Project, no Smart List, no Snooze (Due ignored)
   - GTD Intake: not Done, no Due, no Smart List, no Snooze (Project ignored)
   - Tasks with `Smart List = Do Next` (high-readiness)

4. **Surface aging items**: Tasks untouched for 7+ days: the **`Edited`** property (last_edited_time) before today - 7 days.

5. **Check active Projects**: Any approaching deadlines or stalled work (no task activity in 14+ days).

6. **Present the briefing**, organized as:
   - **From memory**: key context, active threads, earmarked items
   - **Due today**: hard deadlines
   - **Overdue**: slipped tasks
   - **Inbox**: unprocessed items needing triage
   - **Aging**: stale items to reconsider
   - **Active projects**: upcoming deadlines or stalled work

7. **Help set the MIT (Most Important Thing):**
   - Ask: "What's your MIT today?"
   - Surface candidates from due/overdue/Do Next
   - MIT should be the hardest/most important thing: "eat the frog," do it early

8. **Build the My Day list:**
   - MIT + 2–3 secondary items (per Habits doc: not a full task list)
   - Warn if list exceeds 5–6 items (Frank's overcommitment signal)
   - Tag each task with P/I (Process = quick unblocking; Immersive = deep focus)
   - Suggested order: Process tasks first (unblock parallel work) → MIT → remaining Immersive tasks
   - Ask about Energy and Location if relevant for batching

9. **Confirm and update My Day**: For each approved task, set `My Day = true` via API.

10. **Check for yesterday's completions**: In the *next* reply (after the MIT answer), ask: "Anything from yesterday you finished that should be marked Done?" Only one question per reply.

---

## /sync Workflow

**Purpose:** Process captured notes and support execution during the day.  
**Timing:** Throughout the day, as needed.  
**Duration:** ~2–5 minutes per sync.

### Step-by-Step

1. **Process scratch pad** (`./scratch_pad.md`): Extract:
   - Action items → create as Tasks in Notion
   - Decisions made → append to daily note
   - Notes to file → create in Notes DB with appropriate Type
   - Follow-up items → Tasks or memory
   - Context updates → memory

2. **Check for meeting transcripts** (`./Meetings/`): For each unprocessed file:
   - Summarize: who, what, decisions, action items, deadlines
   - Extract tasks with owners
   - Identify People relations if possible
   - Mark raw file as processed (rename with `PROCESSED_` prefix)

3. **Create Tasks in Notion** for each action item:
   - Status: `To Do` (default)
   - Set `My Day = true` if it should happen today
   - Include Project relation if identifiable (ask if uncertain: don't guess)

4. **Create Meeting notes** in Notion:
   - Type: `Meeting`
   - Set `Note Date` to meeting date
   - Add People relations for all attendees identified
   - Link to related Tasks

5. **Update daily note** with sync log: append timestamp + summary of what was processed.

6. **Clear scratch pad**: Leave only a header line; raw material has been captured to Notion.

7. **Report back:**
   - Tasks created (with Notion links)
   - Meetings summarized
   - Items needing clarification
   - Current My Day count (warn if approaching 5–6)

### Rules
- Always default new tasks to `Status: To Do`
- Always set `Note Date` on Journal and Meeting notes
- Ask before guessing on Project assignment
- Show what you'll create before creating (require confirmation in EXECUTE MODE)
- Never change due dates to reflect "doing today": use My Day checkbox only
- Preserve raw transcripts after processing

---

## /wrap-up Workflow

**Purpose:** Journal, clear My Day, and reset for tomorrow.  
**Timing:** Evening.  
**Duration:** ~10–15 minutes.  
**Sequence:** Reflect FIRST, then clear: this order is non-negotiable per the Habits doc.

### Phase 1: Process Stragglers

1. **Final scratch pad check**: Process anything remaining (same as /sync).
2. **Final meetings check**: Process any unprocessed files in `./Meetings/`.

### Phase 2: Journal + Reflect (Habit 4)

3. **Review the day's My Day tasks**: Query `My Day = true`. Categorize: Done vs. not done.

4. **Ask the reflection question first.** Write the journal only after the user answers; never write placeholders such as "<from user>".
5. **Create or update today's journal entry** (Type: `Journal`, Note Date: today):
   - **Wins**: tasks completed, progress made
   - **What didn't go to plan**: incomplete items and why
   - **Lessons learned**: patterns, insights, surprises
   - **Carryover**: what needs to move to tomorrow

   Ask the user: "Any wins, lessons, or thoughts to capture?"

### Phase 3: Clear + Reset (Habit 5)

5. **Mark completions**: For any task the user confirms as done:
   - Set `Status = Done`
   - Do NOT write `Completed`: the Set Completion Dates automation sets it
   - If the task is recurring, expect it to reset to To Do with a new Due, and (if Recurring Advanced is on) a new Done history copy to appear. Do not count the copy as a new task
   - Set `My Day = false`

6. **CLEAR MY DAY: the critical step:**
   - For ALL remaining My Day tasks (done or not): set `My Day = false`
   - Recurring tasks completed today under the Simple automation are back to To Do with a future Due and **still on My Day**. Clearing removes them too; don't report them as unfinished.
   - This replicates the "Clear My Day" button (its block ID is in `context/workspace.md`). The button asks "Clear all tasks from My Day?", then unchecks My Day on every task where it is checked
   - Per Frank: "You are supposed to come here every single day and add tasks to a **blank** Execute section. If you leave everything here, you sabotage the entire point."

7. **Check Review Queue**: Surface Notes with `Review Date ≤ today`.

8. **Prep for tomorrow** (optional: matches UB "night before" preference):
   - Show recently-edited tasks sorted by last-edited descending (matches "Plan Tomorrow" view)
   - Ask: "Want to pre-flag anything for My Day tomorrow?"

### Phase 4: Update Memory

9. **Write memory update:**
   - Current focus (active projects + key tasks)
   - What's waiting on others and who
   - Tomorrow-specific items (especially pre-flagged My Day items)
   - Recent decisions or context to carry forward
   - Remove anything resolved or stale
   - Keep under 100 lines: quick reference, not a journal

10. **End of day summary:**
    - What was accomplished
    - What's carrying forward
    - Items needing attention first thing tomorrow
    - Any at-risk items

---

## Inbox Triage

**Trigger:** Any request to triage inbox, clear unclassified items, or classify new captures.

### Steps

1. **Pull all Inbox items:**
   - Tasks DB: not Done AND Project, Smart List and Snooze empty (Task Inbox). Also list tasks with Due, Smart List and Snooze empty (GTD Intake) when the user works GTD-style. Exclude `Shopping List = true` unless asked
   - Notes DB: not Archived AND Tag, Project and People empty AND Type not Daily/Book/Recipe/Journal/Meeting (Notes Inbox). Notes with a URL are web clips (Clip Inbox)
   - Created in the last 7 days (prioritize recent; don't go further back without asking)

2. **For each item, determine:**
   - PARA classification (Project / Area / Resource / Archive)
   - Relevant Project to link (a task's Area comes from its Project's Tag), or Tag for a note
   - If actionable: convert to or link a Task with a clear next action
   - Tags to apply

3. **Clarification rule:** Ask at most ONE question per reply, about the item where the answer unblocks the most. Label every other uncertain item `Needs Triage` and move on.

4. **Output Triage Summary:**
```
TRIAGE SUMMARY
==============
Items processed: N
- Projects assigned: N
- Areas assigned: N
- Resources filed: N
- Converted to tasks: N
- Needs Triage (uncertain): N

Key changes:
- [Item name] → [Classification + reason]
- ...

Uncertain items (waiting on input):
- [Item name]: [Question]
```

---

## Weekly Review

**Before suggesting where to file anything, read Projects and Tags.** Run every check in this section (Tags, Delegated, Doing 7+ days, passed Snooze dates included); each is one query, so none is left "not checked".

**Trigger:** "Weekly review", "review my projects", "what's stale", or Sunday/end-of-week context.  
**Default mode:** REVIEW MODE: propose changes, don't execute.

### Steps

1. **Stalled projects**: Active Projects with no linked Task activity in 14+ days, or no Do Next task.

2. **Task health check:**
   - Overdue tasks (Due < today, Status ≠ Done)
   - Tasks with `Smart List = Delegated`: check if unblocked
   - Tasks with Project, Due, Smart List and Snooze all empty: inbox leakage
   - Tasks with a passed Snooze date (Snooze never expires by itself)
   - Tasks in `Doing` status for 7+ days (Status = Doing AND `Edited` before today - 7 days): stuck?

3. **Area upkeep check**: Areas that have no active Project or recent activity (may need attention or Someday/Maybe tasks).

4. **Resource and note audit**: Notes with no Tag, Project or People (Notes Inbox rule): likely need filing.

5. **Output:**

**A. Review Dashboard**
```
WEEKLY REVIEW: [Date]
======================
Active Projects: N (N stalled)
Tasks overdue: N
Tasks in Doing 7+ days: N
Inbox leakage (no context): N
Notes needing filing: N
Delegated items to follow up: N
```

**B. Top 10 Cleanup Actions** (prioritized)
```
1. [Action]: [Reason]: [Priority: High/Med/Low]
...
```

**C. Proposed Edits** (in REVIEW MODE: await approval before executing)

---

## The My Day Discipline

This is the single most important UB habit. The entire system depends on it.

**The rule:** My Day must be cleared **every single day** without exception.

**Why:** My Day is a deliberate daily construction: a blank slate you fill intentionally each morning. If tasks accumulate across days, it becomes a dumping ground indistinguishable from a backlog, and the system collapses.

**What happens to uncompleted tasks:** They don't disappear. After clearing My Day, they're still visible in Overdue, Today, Inbox, and Do Next views: and the Plan Tomorrow view (sorted by last-edited descending) surfaces recently-touched tasks to deliberately re-add them next morning.

**The feedback loop:** Watching the Execute view fill up during /start is the check against overcommitting. If My Day already has 6 items, that's the signal to stop adding.

**For the Claude Code agent:** The `/wrap-up` command replicates the Clear My Day Notion button programmatically (button ID in `context/workspace.md`). It unchecks `My Day` on ALL tasks that have it checked, regardless of completion status.
