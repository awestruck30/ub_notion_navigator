# ub-notion-navigator

A Claude skill (packaged as a Claude Code plugin) for working safely in a Thomas Frank **Ultimate Brain 3.0** Notion workspace. It covers inbox triage, My Day planning, the /start, /sync and /wrap-up routines, weekly reviews, and syncing UB with outside tools.

It follows the "self-improving skill" pattern: a lean skill file, separate examples and context, a pass/fail **eval loop**, and a **memory** file that collects lessons over time.

```
.claude-plugin/plugin.json
skills/ub-notion-navigator/
├ SKILL.md                     what the skill does, when it triggers, the rules
├ evals.md                     10 pass/fail checks the skill grades its own output against
├ memory.md                    dated lessons from past runs (newest first)
├ examples/                    best-in-class outputs: triage, /start briefing, recurring sync
├ references/
│  ├ ub-schema.md              property names and API types (confirmed on UB 3.0)
│  ├ ub-behavior-rules.md      view filters, automations, buttons, "if X then Y", sync gotchas
│  └ daily-workflows.md        /start, /sync, /wrap-up, triage, weekly review
└ context/
   ├ workspace.example.md      template for your IDs, projects, people
   └ workspace.md              your private copy (git-ignored)
```

## Set up
1. Install the plugin, or copy `skills/ub-notion-navigator` into `~/.claude/skills/`.
2. Connect the Notion connector (MCP).
3. Copy `context/workspace.example.md` to `context/workspace.md` and fill in your database IDs and automation states. It is kept out of git.

## How it improves
- **Evals.** Before replying, the skill grades its draft against `evals.md`. For long outputs, a second agent with a clean context grades it, and the two loop until every check passes.
- **Memory.** When you correct it or it learns something about your workspace, it adds a dated line to `memory.md`.

## Safety
REVIEW MODE (read and propose) is the default. Writes happen only after "EXECUTE MODE" or "go ahead", and every write is logged.

The behavior rules were reverse-engineered from a stock UB 3.0 copy (view filters read through the Notion API; automations and buttons read in the app) and cross-checked against the official docs and videos. Automation on/off states differ between installs, so check yours.
