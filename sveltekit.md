# SvelteKit setup

Local Media Player uses Svelte 5, TypeScript, SvelteKit, Tailwind CSS 4, and Vite. Bun 1.4.4 manages dependencies and runs the package scripts, matching the version pinned in GitHub Actions.

## Static application

- `svelte.config.js` uses `@sveltejs/adapter-static`.
- `src/routes/+layout.js` enables prerendering.
- The production output is `build/`, with no application server or upload endpoint.
- GitHub Actions publishes the static output to GitHub Pages.

The first page renders without a selected folder. Browser-only operations, including folder picking, audio, notification permission, and timer intervals, belong in event handlers, client effects, or `onMount`. Do not access browser globals during server rendering.

## Components and styles

`src/routes/+page.svelte` stacks the library, audio player, and Pomodoro timer in a single column. It owns the repeat mode and coordinates queue navigation. The components live in `src/lib/components/` and use Svelte 5 runes for reactive state. Repeat all wraps the track table's sorted sequence; Repeat one is handled by the audio player.

`src/routes/+layout.svelte` imports `src/app.css`. The stylesheet imports Tailwind and defines the shared light/dark theme, panels, buttons, fields, text styles, and focus states. Use these shared styles rather than adding independent versions of the same controls.

`music-metadata` reads track tags, artwork, and duration directly from local `File` objects. Object URLs provide playback and artwork without uploading files.

## Commands

```sh
bun install --frozen-lockfile
bun run dev
bun run check
bun run lint
bun run build
bun run preview
```

The development and preview commands keep running until stopped. Check for an existing server before starting one. Restart a preview process after rebuilding so its asset list matches the new static output.

See [readme.md](readme.md) for features and browser requirements, and [AGENTS.md](AGENTS.md) for the source map and development conventions.
