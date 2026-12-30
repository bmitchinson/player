# Contributor guidance

Follow [AGENTS.md](../AGENTS.md) for the application's purpose, source structure, UI conventions, browser constraints, and development workflow.

Use Bun, TypeScript, Svelte 5 runes, and the static SvelteKit adapter. Use the shared styles in `src/app.css` rather than introducing competing panel or control styles. Keep files local to the device and UI copy brief.

Before starting a development or preview server, check whether one is already running. These commands are long-running processes, not validation checks. Run `bun run check`, `bun run lint`, and `bun run build` for validation; keep server logs and temporary reports outside the repository.

[readme.md](../readme.md) describes user-facing features and browser requirements. [sveltekit.md](../sveltekit.md) describes the framework setup. Keep these documents accurate without adding work logs or implementation history.
