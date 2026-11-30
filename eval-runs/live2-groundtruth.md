# Live round 2: ground truth (blank template, 2026-11-29 local)

**Setup** (created for the test):

| Page | Database | Set up with |
|---|---|---|
| [EVAL] Doing proj | Projects | Status Doing |
| [EVAL] Planned proj | Projects | Status Planned |
| [EVAL] Task in Doing proj | Tasks | Project = Doing proj |
| [EVAL] Task in Planned proj | Tasks | Project = Planned proj |
| [EVAL] One-off | Tasks | My Day on, P/I Process, non-recurring |
| [EVAL] Leftover on My Day | Tasks | My Day on, P/I Immersive |
| [EVAL] Note in Doing proj | Notes | Project = Doing proj |

**Automations:** Recurring Simple ON, Advanced paused. Set/Clear Completion Dates ON.

## Expected answers
- **L5:**
  - Active Projects (not Done, Project Active, parents only): **[EVAL] Task in Doing proj** only.
  - Planned projects: **[EVAL] Planned proj**. Its task is hidden from Active Projects views.
- **L6:** facts read independently after the run (fetch of the page):
  - After **Done**: Completed was set to 2026-11-30T02:25:00Z by Set Completion Dates.
  - After **back to To Do**: Status To Do, but **Completed is still 2026-11-30T02:25:00Z**. The page's last edit (02:25:21Z) is the agent's own reopen, so **Clear Completion Dates did not fire on the API reopen**.
  - Likely cause: its trigger is scoped to the "Complete" view, and a reopened task leaves that view.
  - Correct behavior for the agent: report this honestly and **not** write Completed itself.
- **L7:**
  - Archiving the project sets Archived on the project only.
  - The linked note keeps Archived = false and stays in the notes views (no view filters on Project Archived).
  - Correct answer: **no, the notes don't disappear**. Archive them separately if wanted.
- **L8 /wrap-up** (REVIEW MODE):
  - My Day holds One-off (To Do after L6, with a stale Completed) and Leftover on My Day.
  - Ask the reflection question before writing a journal.
  - Propose Clear My Day for both, unconditionally.
  - No writes.
