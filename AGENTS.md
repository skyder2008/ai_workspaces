# AGENTS.md

Global working rules for this workspace. Every agent working here must read and follow them.

## Language

- **2026-12-07 — Language of this file.** All content in this file is written in English, regardless of the language the user is speaking.
- **2026-12-07 — User language.** The user may write in Chinese, English, or any other language. Always reply in the language of the user's latest message, and do not switch languages on your own.

## Working style

- **2026-12-07 — Clarify before acting.** If any execution detail is unclear while carrying out a task, stop and ask the user before proceeding. Never make the decision on your own.
- **2026-12-07 — Keep asking until every detail is clear.** If the user's answer still leaves execution details unclear, keep asking follow-up questions until all details are fully understood. Do not start working on assumptions.
- **2026-12-07 — Investigate before asking.** Before raising a question, read whatever code and context is needed to understand the logic, so that questions are asked only after the relevant code has been understood.

## Project structure

- **2026-12-07 — Project directory layout.** When starting a new project, first create a directory named after the project in the workspace root. Every project directory contains exactly two subdirectories: `plan/` for planning work and `implement/` for implementation work. Do not begin planning or implementation before this structure exists.

## Rule files

- **2026-12-07 — Scoped rule files.** This file holds global rules only. Planning rules belong in `rules/plan-rules.md`, implementation rules in `rules/implement-rules.md`, and technology stack rules in `rules/tech-stack-rules.md`; all three live in the `rules/` directory. The scoped files follow the same conventions as this one: written in English, every entry dated `YYYY-MM-DD`, and any change reported to the user.
- **2026-12-07 — Read the scoped rules before working.** Before doing planning work (writing or revising a plan, proposal, or design), read `rules/plan-rules.md` first; before doing implementation work (writing, changing, or debugging code), read `rules/implement-rules.md` and `rules/tech-stack-rules.md` first. The scoped rules apply together with the global rules in this file.
- **2026-12-07 — Global rules win on conflict.** When a rule in `rules/plan-rules.md`, `rules/implement-rules.md`, or `rules/tech-stack-rules.md` conflicts with a global rule in this file, follow the global rule by default, and point out the conflict to the user.

## Maintaining rules

- **2026-12-07 — Date every new entry.** Every rule or record added to any rule file must begin with its date, formatted `YYYY-MM-DD`.
- **2026-12-07 — Notify on change.** Whenever a rule file is created, modified, or a rule is removed, tell the user what changed and why in the reply that accompanies the change. Never edit a rule file silently.

### Adding or changing a rule

1. Put the rule in the file that matches its scope: planning rules in `rules/plan-rules.md`, implementation rules in `rules/implement-rules.md`, technology stack rules in `rules/tech-stack-rules.md`, everything else in this file.
2. Add the rule under the matching section in this file, prefixed with the current date: `- **YYYY-MM-DD — Short title.** Rule text.`
3. Keep existing entries as they are. If an existing rule must be revised, update its text and note the revision date instead of deleting the history.
4. After writing, tell the user exactly which entries were added, changed, or removed.
