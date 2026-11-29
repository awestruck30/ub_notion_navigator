# Example: inbox triage (REVIEW MODE)

**User:** triage my inbox

**Context pulled**
- Tasks data source, Task Inbox rule: not Done, Project/Smart List/Snooze empty (Shopping List items left out). 4 items.
- Notes data source, Notes Inbox rule: not Archived, no Tag/Project/People, Type not Journal/Meeting/Daily/Book/Recipe. 2 items.

**Findings**
| Item | Kind | Proposed | Why |
|---|---|---|---|
| "Email Alex re: Q3 report" | Task | Project = Quarterly Client Reporting; P/I = Process | Clear next action for an ongoing Area project |
| "Mock exam 2" | Task | Project = Certification Exam – August 2026; Due = 2026-12-06 | Real date set by the study plan |
| "Look into index funds" | Task | Smart List = Someday | No commitment yet |
| "Fix bike" | Task | Needs Triage | No matching project. One question below |
| "Reporting methods article" | Note (URL set) | Tag = Reporting (Resource) | Reference material; it is a web clip |
| "Idea: weekly review checklist" | Note | Project = Planning System Build | Feeds the /wrap-up build |

**Proposed actions**
1. (High) Set the four task fields above. Status and Priority untouched; no Completed writes.
2. (Med) File the two notes by setting Tag / Project. Each leaves every note inbox once set.
3. (Med) Question: is "Fix bike" part of Health Setup, or should it get a new "Home" Area project?

TRIAGE SUMMARY: 6 processed · Projects assigned 3 · Smart List 1 · Resources filed 1 · Needs Triage 1.
Nothing was changed. Say "go ahead" to apply items 1–2.
