---
name: research-md
description: Create, read or update RESEARCH.md, a persistent research record that lets any person or AI agent pick up a long-running research project without the chat history. Use when the user asks to set up, update or sync the research record, summarise the project so far, or start or finish a work session on a research project.
---

# research-md

RESEARCH.md is the long-term memory of a research project. It holds the goal, data, methods, decisions, results, failures and next steps, so that a new chat, a different model or a colleague can understand the project and continue it from the file alone.

The code, the data and the result files are the facts. RESEARCH.md describes them and must match them.

## When to use which mode

| Mode | Trigger | What to do |
|---|---|---|
| **Create** | No RESEARCH.md exists, or the user asks to set one up | Build it from the conversation and the project files (see "Gathering material") |
| **Read** | Start of any task on the project | Read RESEARCH.md first, then check it against the code and results before planning |
| **Update** | After a discussion, idea, derivation, code change, run or analysis; or the user asks to sync | Add what is new, change what is outdated, keep the history |

Update without being reminded. If a task ends with something worth recording, update the file in the same session, even when the task failed.

## Where the file lives

1. If the project has a repository, save `RESEARCH.md` in its root.
2. If the project uses a shared knowledge space (a claude.ai Project, a wiki, a docs folder), save a copy there too, at a stable path, and tell the user that path.
3. If a documentation system already exists, follow it. Do not create a second file that does the same job.
4. Small projects: one RESEARCH.md. Large projects: split by topic (ideas, theory, experiments, log, decisions) under `docs/research/`, and keep RESEARCH.md as the index that links to them.

## Gathering material (Create and Update)

Collect from every source available, in this order:

1. **The existing RESEARCH.md**, if any. Never rebuild it from scratch when one exists.
2. **The user's own statements** in the conversation: goals, constraints, choices, preferences.
3. **The project files**: scripts and their numbering, result tables, figures, logs, configs, `git log`.
4. **Outputs the user pasted** (console output, tables). Copy numbers exactly; never round silently.
5. **External facts** (dataset metadata, paper details): check them at the source and record the source and the date checked.

If something cannot be found, write `TBD (to confirm: ...)`. Never fill a gap with a guess.

## Structure

Use `references/template.md` as the skeleton. The sections are:

0. How to use this file, status tags, last updated
1. People, setup and environment
2. Background and goals (motivation, core question, related work, gap, expected contribution)
3. Idea and how it evolved (original idea, core reasoning, hypotheses, what changed and why)
4. Methods, models and assumptions (definitions, formulas or algorithms, parameters and why, open theoretical issues)
5. Data (source, statistics, paths, preprocessing, splits, purpose, known problems)
6. Assumptions register (each provisional assumption, its evidence, and which results depend on it)
7. Planned experiments (purpose, hypothesis, design, controls, metrics, plan)
8. Completed experiments (ID, config, code path, log, result path, status)
9. Results and analysis (numbers, observations, interpretation, support or refutation)
10. Failed attempts and negative results (what, why it failed, what was learned)
11. Decisions and changes (date, decision, reason, who decided)
12. Current status, open problems, next steps with priority
13. Working conventions (code style, naming, commit messages, communication preferences)
14. References and changelog

Leave out sections that do not apply (for example formulas in a purely empirical project), but keep the numbering stable once the file exists.

## Status tags

Tag every claim:

- **[Verified]** checked in data, code or output
- **[Result]** output of something that was actually run
- **[Theory]** derived or proven, not yet tested empirically
- **[Provisional]** in use, but not settled
- **[Hypothesis]** an idea not yet tested
- **[Plan]** not yet run
- **[Superseded]** kept for history, replaced by a later entry (link to it)

## Rules

**Truth**
- Keep verified facts, theoretical conclusions, experimental results, hypotheses and plans clearly apart.
- Never invent results, proofs, citations or references.
- Never record an experiment as done before it has run.
- Never record a suggestion from a discussion as a decision. A decision needs the user's confirmation. A proposal from the assistant is a [Plan] or [Hypothesis] until then.
- State every assumption, default setting and limitation you introduced. Do not hide them.

**History**
- Never delete, hide or quietly drop failed attempts and negative results. Move them to "Failed attempts" with the reason.
- When an earlier entry turns out to be wrong, say so: mark it [Superseded], write the correction and the evidence, and add a line to "Decisions and changes". Do not silently edit old entries.
- Do not change goals, hypotheses, protocols or confirmed decisions on your own.

**Traceability**
- Every result names the script, config, data version and output file it came from.
- Every number is copied from an output, never retyped from memory.
- Every external fact names its source and the date it was checked.

**Before reporting a problem**
- Check RESEARCH.md first: is this already a known, flagged uncertainty? If so, say "known issue, still open", not "new error found". Overstating a known issue costs the user trust and time.
- When an assumption changes, use the assumptions register to list exactly which results must be rerun, rather than "everything".

**Style**
- Concise, clear and complete. No repeated content, no padding, no over-engineering.
- Write in the language the user works in. If the user asks for bilingual documents, keep both languages paragraph by paragraph.
- Tables for registers (experiments, decisions, assumptions); short bullets for everything else.

## Read mode: before starting a task

1. Read RESEARCH.md, especially status, next steps, decisions, assumptions and failed attempts.
2. Check it against reality: do the listed scripts and result files exist, does `git log` match the "completed" list?
3. Report any mismatch to the user before working.
4. Do not re-plan the project away from the record, repeat finished experiments or revive rejected ideas, unless the user asks and the reason is recorded.

## Update mode: after a task

1. Diff the session against the file: new results, new decisions, new failures, changed status, new open questions.
2. Apply the changes in the right sections; tag them; add the date.
3. Update "Last updated", "Current status" and "Next steps".
4. Run the checklist below.
5. Tell the user in two or three lines what changed, and where the file is saved.

## Checklist before saving

- [ ] Every result has a source (script, output path) and exact numbers
- [ ] Nothing unrun is marked done; nothing suggested is marked decided
- [ ] Failed attempts from this session are recorded
- [ ] Corrections are marked as corrections, with evidence
- [ ] Assumptions register lists what depends on each provisional assumption
- [ ] Status and next steps match the actual state of the project
- [ ] No guesses: unknowns are marked TBD
- [ ] No duplicated sections or files

The goal: the research process is true, continuous, transparent, traceable and reproducible, and any researcher or AI agent can continue it from this file.
