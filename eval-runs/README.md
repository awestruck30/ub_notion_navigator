# Eval runs

Offline test of the skill against `scenarios.md` (mock connector data, no Notion calls). One agent answers using the skill; a separate clean-context agent grades the answers against `skills/ub-notion-navigator/evals.md`.

| Round | Scope | Result | What changed afterwards |
|---|---|---|---|
| 1 | S1–S5 | 48/50 | Settled order (Process → MIT → other Immersive); every action gets a priority; one question per reply |
| 2 | S1–S5 | 49/50 (S2–S5 clean) | Added the empty-select filter rule (`does_not_equal` drops empty values) |
| 3 | S1 | All pass | — |
| 4 | S1–S8 (S6–S8 new: Simple recurring on My Day, Next Due for an overdue task, bare phone captures) | 60/60 | Grader side notes saved as lessons in memory.md |
