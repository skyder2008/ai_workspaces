# implement-rules.md

Scoped rules for implementation work in this workspace. Read this file before doing implementation work (writing, changing, or debugging code), together with `tech-stack-rules.md` in the same directory.

These rules apply together with the global rules in `AGENTS.md` in the workspace root. On conflict, follow `AGENTS.md` and point out the conflict to the user.

Same conventions as `AGENTS.md`: written in English, every entry prefixed with its date (`YYYY-MM-DD`), and any change reported to the user.

## Rules

- **2026-12-07 — Break the plan into tasks before implementing.** Before implementing, read the plan document `solutions/<solution>/plan/<solution>-plan.md` and break it down into detailed execution tasks, written to `solutions/<solution>/implement/<solution>-tasks.md`. Give every task an ID (`T1`, `T2`, ...) and a clear description of what has to be done.
- **2026-12-07 — Order tasks by dependency.** In the tasks document, order the tasks so that each task comes after every task it depends on, and state each task's dependencies explicitly, so that the execution order is unambiguous.
- **2026-12-07 — Show the current task in the tasks document.** The tasks document must always show which task is currently being executed: keep a `Current task: <task ID>` line at the top, and mark each task with its status — `[ ]` pending, `[~]` in progress, `[x]` done. Update the document as work proceeds, so that the current task and the finished tasks stay accurate.
- **2026-12-09 — Follow the technology stack rules.** Before implementing, read `tech-stack-rules.md` in the same directory and follow it; it defines the default technology stack for implementation. If a solution needs to deviate from those defaults, ask the user first.
