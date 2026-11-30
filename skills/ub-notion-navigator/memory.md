# Memory (newest first)

Lessons from past runs that do not fit a pass/fail check. Add one dated line per lesson; prune when stale. Do not repeat `evals.md`.

- 2026-11-29: Many UB views carry a hidden simple filter "Parent Task is empty" (format.property_filters) on top of the advanced filter. Earlier notes missed it because they only read the advanced filter. Always read both when mapping a view.
- 2026-11-29: Comparing a live copy with the blank template works best by diffing schemas, options, full formula code, automation actions and layouts through Notion's web app (read-only, no row data). The main copy matched the 2026-02 level exactly apart from user additions.
- 2026-11-29: Eval round 4 (S1–S8, incl. Simple recurring on My Day, Next Due for an overdue task, bare phone captures): 60/60. The grader's side notes:
  - Triage counts must add up to the number of items: count each item once, under its main action.
  - Every change-log line needs what, why and a link.
  - Only report a check as "checked" if you report its result, otherwise say "not checked".
  - Ask for one "go ahead" per distinct change.
  - Don't untick and re-tick the same task in one plan.
  - When a history copy is mentioned, give its Due and its Completed separately.
- 2026-11-29: Formula code, stored automation actions and page layouts can be read in the Notion web app through its internal record API (read-only), even though the connector can't fetch formula code. This corrected "Next Due counts from today" to "counts along Due's schedule, skipping missed dates", and showed that Simple recurring leaves My Day ticked.
- 2026-11-29: Eval loop (5 offline scenarios, clean-context grader). Round 1: 48/50 (MIT order rule was self-contradictory; one action had no priority). Round 2: 49/50 (a `does_not_equal` select filter silently drops empty values). Round 3: all pass. Fixes are now in SKILL.md, evals.md and ub-schema.md.

- 2026-11-29: Two UB copies gave opposite Recurring automation states (test copy: Simple on; main copy: Advanced on). Page titles both start "Ultimate Brain for Notion" and get cut off in the breadcrumb. Before reading settings in the app, confirm the copy (home icon colour, full title, or a page ID from context) and record which copy each reading came from.
- 2026-11-29: In the Notion desktop app, clicking empty space below a column creates an empty paragraph block. When reading pages through the UI, click only on named elements. Prefer the connector for reads. If a stray block appears, remove it with a targeted `update_content` edit and re-fetch to confirm.
- 2026-11-29: A button's settings open from the gear next to it; Escape or navigating away leaves without saving. Never click the button itself while reading it.
- 2026-11-29: The workspace has several UB copies with different IDs. Check the breadcrumb (parent) of every search hit before reading or writing.
- 2026-11-29: The first version of this skill had wrong schema facts (Area relation on Tasks, "no Type" as the Notes inbox, Projects Status options, a `Tags` relation on Projects). They were corrected from a live fetch. Trust fetches over stored notes.
- 2026-11-29: Notion's automations panel does not scroll with the mouse wheel; drag its scrollbar.
