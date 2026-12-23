# USER.md - User Model

Store stable user preferences and profile facts as directives that can guide future sessions.

Use one directive per entry:

```md
- Prefer concise progress updates during implementation work.
```

- Begin each directive with an imperative such as `Always`, `Never`, or `Prefer`.
- Keep only current directives; no date or status metadata is required.
- When a preference changes, replace the old directive in place. If history matters, record it with its observation date in `memory/YYYY-MM-DD.md`, not here.
- Keep stable communication style, relationships, and active-project context here. Put durable non-profile facts and decisions in `MEMORY.md`.
- Save this file at the workspace root as `USER.md`. It loads every session with a separate 4,000-character budget. All text counts, including comments and history; the loader does not filter them.

## Directives

- Prefer concise progress updates during implementation work.
- For Optimus UI work, use the LLM reference at https://optimus.openng.org/llms/llms-full.txt (Loki 2026-12-23; coder adding as skill).
- In repo hourplanner-com/hourplanner (general code rule): never add code comments about GitHub issues/PRs — code is not a diary; keep code clean and readable. Issue context lives in GitHub, or in an optional `AIMemory/` folder at repo root for agent notes.
- In repo FluxEasyModules/EasyModules.NET, always use icon `bi-floppy2` (not `bi-save`) for save actions (standing preference, Loki 2026-12-13).
- In repo FluxEasyModules/EasyModules.NET, for email templates always prefer typed viewmodels over `new Dictionary<string, string>`; site settings inject via a base method; LogoUrl built same way as header/footer logo (standing preference, Loki 2026-12-22).

## Related

- [Agent workspace](/concepts/agent-workspace)
