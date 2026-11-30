# Round 5 grades (clean-context grader), skill commit f409921

**Result: 86 / 90 applicable checks pass.** Four failures, in S1, S3 and S11.

| Scn | Pass / applicable | Fails |
|---|---|---|
| S1 | 7/8 | check 9 |
| S2 | 7/7 | |
| S3 | 7/8 | check 10 |
| S4 | 8/8 | |
| S5 | 7/7 | |
| S6 | 8/8 | |
| S7 | 6/6 | |
| S8 | 7/7 | |
| S9 | 9/9 | |
| S10 | 7/7 | |
| S11 | 7/9 | checks 9, 10 |
| S12 | 6/6 | |

## Failures
- **S1, check 9:** "tell me where N1 and N4 belong" asks about two items and marks neither "Needs Triage".
- **S3, check 10:** "Status set to Done. I asked for this." (the user asked, not Claude), plus a duplicated change-log line.
- **S11, check 9:** hedged guesses ("Project = Garden, if that fits"; "a Garden/Home Resource tag") are not marked "Needs Triage".
- **S11, check 10:** an em dash in "WEEKLY REVIEW — date", copied from the template in daily-workflows.md.

## Checked correct
- **S1:** the sub-task T7 is excluded from every inbox.
- **S6 and S9:** Simple recurring leaves the task on My Day, with no copy and no Completed date.
- **S3:** under Advanced, the history copy is counted once.
- **S7:** the next due dates are 12-07 normally and 11-23 with Enforce Schedule on.
- **S9 and S12:** the sub-page bugs and the Shopping button problem are named correctly.
- **S10:** overdue tasks are included in "this week".
- **S4 and S9:** the order is Process, then MIT, then Immersive, with unknown P/I last, at 4 items.
- No planned write touches Completed, a formula or a rollup.

## Other observations
- **S9:** suggested ticking My Day "from the Execute view", which is impossible: Execute only shows tasks already on My Day.
- **S10:** said 12-10 would show in Next 7 Days. It wouldn't; that view ends at 12-07.
- **S4:** proposed an MIT and also asked an open "What is your MIT?".
- **S6:** the journal write had a placeholder before the user answered.
- **S1:** the planned queries don't fully match the written answer (no parents-only GTD query; Clip Inbox query missing).
- **S11:** left four cheap checks "not checked", and suggested a project and tag without reading Projects and Tags first.

## Fixes applied for round 6
- **SKILL.md:**
  - Description starts with "Use when" and adds My Week and My Year.
  - Task Inbox is parents only.
  - A proposed MIT is confirmed with yes/no.
  - Hedged suggestions count as open questions, so mark them "Needs Triage". Only name projects and tags that have been read.
  - "Changes made" uses one line per write, ending with "Why: <the user's request>", and is the only change log.
- **daily-workflows.md:**
  - Ask the reflection question before writing the journal.
  - Weekly review reads Projects and Tags first and runs every check.
- **ub-behavior-rules.md:**
  - How to tick My Day when the Plan sub-page lacks the checkbox.
  - Next 7 Days ends at today + 7 days.
- Em dashes removed from all skill files (53).
