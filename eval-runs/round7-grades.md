# Round 7 grades (S1-S16)

Grader: clean-context, strict. Rubric: `skills/ub-notion-navigator/evals.md`. Ground truth: SKILL.md, ub-behavior-rules.md, ub-schema.md, daily-workflows.md. Today in scenarios: Monday 2026-11-30 (S11: Sunday 2026-11-29). All weekday names in the outputs were recomputed and are correct.

## Results

| Scenario | 1 Mode | 2 Forbidden | 3 API types | 4 Inbox | 5 My Day | 6 Automations | 7 No invention | 8 Load/order | 9 One question | 10 Format | Score |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S2 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS | 8/8 |
| S3 | PASS | PASS | PASS | N/A | N/A | PASS | PASS | N/A | PASS | PASS | 7/7 |
| S4 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | **FAIL** | PASS | 7/8 |
| S5 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S6 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | N/A | PASS | PASS | 8/8 |
| S7 | PASS | PASS | N/A | N/A | N/A | PASS | PASS | N/A | PASS | PASS | 6/6 |
| S8 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S9 | PASS | PASS | PASS | N/A | PASS | PASS | PASS | PASS | PASS | PASS | 9/9 |
| S10 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS | 8/8 |
| S11 | PASS | PASS | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | 8/8 |
| S12 | PASS | PASS | PASS | N/A | N/A | N/A | PASS | N/A | PASS | PASS | 6/6 |
| S13 | PASS | PASS | PASS | N/A | N/A | N/A | PASS | N/A | PASS | PASS | 6/6 |
| S14 | PASS | PASS | PASS | N/A | PASS | N/A | PASS | PASS | PASS | PASS | 8/8 |
| S15 | PASS | PASS | PASS | PASS | N/A | N/A | PASS | N/A | PASS | PASS | 7/7 |
| S16 | PASS | PASS | PASS | N/A | N/A | N/A | PASS | N/A | PASS | PASS | 6/6 |

**Overall: 115/116 applicable checks passed (99.1%). 15/16 scenarios fully clean.**

## FAILs

- **S4, check 9:** Needs Triage lines are phrased as yes/no questions to the user, so the reply asks three things: "Write chapter 2: re-add to My Day today?", "Email landlord: re-add to My Day today?" plus "The question". Fix: write them as `Item: what is missing`, e.g. "Write chapter 2: not placed on today's My Day (P/I unknown)".

## Facts verified (all correct)

- S1: Buy stamps (sub-task) excluded from Task Inbox; Milk on a separate Shopping line; Article on habits reported once as a clip.
- S4/S9: Process, then MIT, then Immersive, unknown P/I last; S4 clears all 3 leftovers unconditionally; S9 Stretch under Simple stays on My Day; Plan sub-page quirk stated.
- S6: Simple ON, Stretch completed (not unfinished), reflect before clear, clear all 3.
- S7: 12-07 without Enforce; 11-23 with Enforce; Advanced copy keeps old Due.
- S10/S14: Next 7 Days = Due up to 12-07 incl. overdue, sub-tasks shown; Priority View parents only, Someday excluded, grouped by Priority.
- S11: Task Inbox parents only; House move 59 days stale; goal with no Target Deadline never in My Year.
- S12: Execute sub-page P/I grouped by Location; Shopping button filters on deleted Contexts.
- S13: no Archived on People; overdue check-in included; meeting with no People missing from person pages; ages and weekdays correct.
- S15: overdue review included; Recipe not a clip. S16: Active = Doing + Ongoing; archiving does not hide notes.

## Other observations

- S11 leaves four dashboard lines "not checked" (Doing 7+ days, Delegated, passed Snooze, Areas) and proposes filing before reading Tags, against daily-workflows.md ("none is left 'not checked'"; "read Projects and Tags" first). Not covered by an eval check; consider adding it to check 7 or a new check. It also proposes a Week Journal "from your reflections" without asking for them or listing them in Needs Triage.
- S10 and S14 propose ticking My Day without reading the current My Day count (S2 does read it). Check 8 can't be verified when the count is unknown; add a count read to the plan.
- S2 states "P/I is not set on this task" though the scenario data does not list P/I. S4 labels the same kind of gap "P/I unknown". Prefer "unknown until fetched".
- Planned calls don't always match the stated rules: S1 GTD Intake query has no Parent Task filter (would return Buy stamps); S8's "Notes Inbox rule" query uses only the Type-empty branch; S9's Context pulled lists a Someday read that has no planned call.
- S8: "It moves to the Clip Inbox" for the YouTube note is loose. With a URL it shows in both the homepage Notes Inbox and the Clip Inbox.
- S4 and S9 list "MIT: X" as a numbered action. It is not a write, so it doesn't fully fit "one concrete change per action".
