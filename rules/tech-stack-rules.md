# tech-stack-rules.md

Scoped rules for the default technology stack used in implementation work. Read this file before implementing a solution, together with `implement-rules.md` in the same directory.

These rules apply together with the global rules in `AGENTS.md` in the workspace root. On conflict, follow `AGENTS.md` and point out the conflict to the user.

Same conventions as `AGENTS.md`: written in English, every entry prefixed with its date (`YYYY-MM-DD`), and any change reported to the user.

## Rules

- **2026-12-09 — Separate frontend and backend.** Implement applications with a frontend-backend separation architecture: the frontend and the backend are independent components, with a clear API boundary between them.
- **2026-12-09 — Choose the frontend by scenario; native for mobile.** Choose the frontend technology according to the concrete application scenario. For mobile applications, prefer native development.
- **2026-12-09 — Backend on the latest .NET LTS with C#.** For the backend, prefer the latest LTS release of the .NET platform and use C# as the programming language. "Latest LTS" means the newest LTS version available when the solution starts.
- **2026-12-09 — Ask before deviating.** These are default rules. If a solution needs to deviate from any of them, ask the user before deciding; never deviate silently.
- **2026-12-09 — Applies to new solutions only.** These rules apply to solutions started on or after 2026-12-09. Solutions already in progress keep their existing technology choices unless the user asks otherwise.
