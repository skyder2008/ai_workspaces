# AGENTS.md

Global working rules for this workspace. Every agent working here must read and follow them.

## Language

- **Language of this file.** All content in this file is written in English, regardless of the language the user is speaking.
- **User language.** The user may write in Chinese, English, or any other language. Always reply in the language of the user's latest message, and do not switch languages on your own.

## Working style

- **Clarify before acting.** If any execution detail is unclear while carrying out a task, stop and ask the user before proceeding. Never make the decision on your own.
- **Keep asking until every detail is clear.** If the user's answer still leaves execution details unclear, keep asking follow-up questions until all details are fully understood. Do not start working on assumptions.
- **Investigate before asking.** Before raising a question, read whatever code and context is needed to understand the logic, so that questions are asked only after the relevant code has been understood.

## Rule files

- **Scoped rule files.** This file holds global rules only. Solution directory rules belong in `rules/solution-rules.md`, planning rules in `rules/plan-rules.md`, implementation rules in `rules/implement-rules.md`, and technology stack rules in `rules/tech-stack-rules.md`; all four live in the `rules/` directory. The scoped files follow the same conventions as this one: written in English, and any change reported to the user.
- **Read the scoped rules before working.** Before starting a new solution, read `rules/solution-rules.md` first; before doing planning work (writing or revising a plan, proposal, or design), read `rules/plan-rules.md` first; before doing implementation work (writing, changing, or debugging code), read `rules/implement-rules.md` and `rules/tech-stack-rules.md` first. The scoped rules apply together with the global rules in this file.
- **Global rules win on conflict.** When a rule in `rules/solution-rules.md`, `rules/plan-rules.md`, `rules/implement-rules.md`, or `rules/tech-stack-rules.md` conflicts with a global rule in this file, follow the global rule by default, and point out the conflict to the user.

## Maintaining rules

- **Notify on change.** Whenever a rule file is created, modified, or a rule is removed, tell the user what changed and why in the reply that accompanies the change. Never edit a rule file silently.

### Adding or changing a rule

1. Put the rule in the file that matches its scope: solution directory rules in `rules/solution-rules.md`, planning rules in `rules/plan-rules.md`, implementation rules in `rules/implement-rules.md`, technology stack rules in `rules/tech-stack-rules.md`, everything else in this file.
2. Add the rule under the matching section in this file, in the form `- **Short title.** Rule text.`
3. Keep existing entries as they are. If an existing rule must be revised, update its text in place instead of deleting the history; git keeps the change history.
4. After writing, tell the user exactly which entries were added, changed, or removed.
