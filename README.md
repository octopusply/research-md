# research-md

A skill for AI agents (Claude, and any agent that reads skill folders) that keeps a persistent research record, `RESEARCH.md`, for long-running research projects.

Chat context gets lost. RESEARCH.md does not. With this skill, the agent:

- **reads** the record before every task and checks it against the code and results,
- **updates** it after every discussion, run or analysis, without being reminded,
- keeps facts, results, hypotheses and plans apart with status tags,
- never deletes failed attempts, never marks unrun work as done, never records a suggestion as a decision,
- keeps an assumptions register, so that when an assumption changes it knows exactly which results to rerun.

## Contents

```
research-md/
├── SKILL.md                 instructions for the agent
├── references/template.md   skeleton for a new RESEARCH.md
└── README.md                this file
```

## Install

- **Claude (claude.ai / desktop):** upload the zipped folder as a skill in Settings, if your organisation allows it.
- **Claude Code:** copy the folder to `~/.claude/skills/research-md/` (personal) or `.claude/skills/research-md/` in a repository (shared with the project).

## Use

Ask in plain words, for example:

- "Set up a RESEARCH.md for this project."
- "Update the research record with today's results."
- "Read RESEARCH.md and tell me where we are."

## Based on

A widely shared prompt on keeping Markdown research records for AI-assisted research (record content, reading rules, update rules, principles, organisation), extended with an assumptions register, a superseded tag, source dates for external facts, and a check against overstating known issues.
