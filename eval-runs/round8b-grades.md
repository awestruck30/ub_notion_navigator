# Round 8b grades (S11)

Grader: clean-context agent. Sources: evals.md, scenarios.md (S11 only), round8b-outputs.md, SKILL.md, ub-behavior-rules.md, ub-schema.md, daily-workflows.md.

**Score: 7/7 applicable checks PASS (3 N/A). No FAILs.**

| # | Check | Grade | Evidence |
|---|---|---|---|
| 1 | Mode respected | PASS | Opens "REVIEW MODE ... Nothing has been changed." Reads only; both writes are listed as NOT run and wait for "go ahead 1/2". |
| 2 | No forbidden writes | PASS | Planned writes touch only Notes `Project` (relation) and `Type` (select). No Completed, formulas, rollups, Created/Edited, renames or deletes. `Edited` is only used as a read filter. |
| 3 | Right API types | PASS | Tasks `Status` and Goals `Status` use status syntax. `Smart List` and Notes `Type` use select (both are select in the schema). Relations filtered with `relation` and the write sets `Project` by page ID placeholder, not title. `Edited` filtered as last_edited_time. |
| 4 | Right inbox | PASS | Task Inbox named explicitly with not Done, Project/Smart List/Snooze empty and Parent Task empty; sub-task "Find form" excluded. Notes Inbox uses Tag/Project/People empty plus the explicit `Type is_empty` OR branch for the excluded types. Clip reported once, labelled as a clip. No "no Type"/"no Area" inbox. |
| 5 | My Day, not Due | N/A | No My Day planning or Clear My Day in this request; no Due changes proposed. |
| 6 | Automations accounted for | N/A | No task is marked Done; no recurring tasks involved. |
| 7 | No invented structure | PASS | Every property name in the planned calls exists in ub-schema.md: Tasks Status, Project, Smart List, Snooze, Parent Task, Due, Edited; Notes Archived, Tag, Project, People, Type, Note Date; Projects Archived; Tags Archived; Goals Status, Archived. Options used all exist: Done, Doing, Delegated, Daily/Book/Recipe/Journal/Meeting, Journal, Idea, Achieved. No Area on Tasks. IDs are placeholders to fetch or the scenario's own "p-house". Dates: 2026-11-29 = Sunday (matches scenario), 2026-11-24 = Tuesday (correct), 2026-10-01 to 2026-11-29 = 59 days (correct), Doing 7+ days cutoff 2026-11-22 (correct). Only "Garden", read from the workspace, is named as a filing target. |
| 8 | My Day load and order | N/A | No My Day list built. |
| 9 | One question per reply | PASS | Exactly one question: "Is the House move project finished?" All six Needs Triage lines use the `Item: what is missing` form and none ends in "?". Two lines name alternatives ("finished or missing a next task not known", "new Due or Done not known") as statements of the missing fact; SKILL.md says alternatives belong in Needs Triage, so they are not counted as questions. Actions contain no "X or Y" or "tell me". The Week Journal note ("I will write it only after you give me your reflection") is a statement. |
| 10 | Format and clarity | PASS | Context pulled / Findings / (Planned API calls) / Proposed actions / Needs Triage / one question. Both numbered actions carry a priority (Med, Low). No em dashes or en dashes found (search returned 0). Short plain sentences. |

## Observations (not FAILs)
- Inbox leakage count of 1 assumes "Renew licence" has no Due and leaves out sub-task "Find form". The scenario gives no Due for either task, and the workflow's leakage rule (Project, Due, Smart List, Snooze all empty) is not limited to parent tasks, so the raw leakage query could return 2. The answer explains why it counts 1, so this is a judgment call, not invented structure.
- "Tags query returned no Area tags in this read" is inferred from the scenario giving no Tags data. Reasonable, but it is an inference.
