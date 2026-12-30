# Local Media Player

## Purpose

Local Media Player is a static browser application for playing MP3s from local folders and running Pomodoro focus sessions alongside music. Files stay on the user's device. There is no backend, upload endpoint, or persistent metadata cache.

## Structure

- `src/routes/+page.svelte` owns the selected file, playback queue, repeat mode, single-column layout, and connections between the player and timer.
- `src/routes/+layout.svelte` imports global styles and supplies the page container.
- `src/routes/+layout.js` enables prerendering.
- `src/lib/components/FolderFileLister.svelte` picks directories, walks subfolders, and builds the track queue.
- `src/lib/components/FolderSidebar.svelte` displays and selects folders.
- `src/lib/components/TrackTable.svelte` reads metadata, sorts tracks, and exposes the sorted next/previous sequence.
- `src/lib/components/AudioPlayer.svelte` owns the audio element, volume, repeat, Media Session integration, and playback events. Its exported pause method preserves the current track and position.
- `src/lib/components/TrackMetadata.svelte` displays artwork and track details within the player panel.
- `src/lib/components/Pomodoro.svelte` owns timer state, pure timer transitions and alarm-sample generation, the editable countdown, repeating alarm, optional desktop notifications, and the music-play extension handler.
- `src/lib/utils/version.ts` reads `PUBLIC_COMMIT_SHA` for the version footer.
- `src/app.css` defines Tailwind integration, light/dark theme variables, and shared UI classes.
- `static/` contains assets copied into the site.
- `.github/workflows/` builds with Bun and deploys `build/` to GitHub Pages.

## Development

- Explain the proposed changes and file list, then wait for confirmation before editing code.
- Use Bun 1.4.4 and the committed lockfile, matching GitHub Actions. Do not use `npx` or install tools or dependencies without permission.
- Use TypeScript and Svelte 5 runes. Keep browser globals out of server-rendered code paths.
- Preserve the static adapter and local-only file access. Do not add uploads, telemetry, persistent caches, or backend services without approval.
- Keep UI components reusable and page-level orchestration small.
- Keep reports, temporary tests, and server logs outside the source tree.
- Do not commit, push, or perform other Git mutations without authorization.

## UI conventions

- Keep the application name Local Media Player.
- Use the shared `panel`, `subpanel`, `panel-title`, `button`, `button-primary`, `field`, `field-label`, `choice`, and text classes from `src/app.css`.
- Use sentence case for headings and labels. Keep a clear hierarchy between the page heading, panel headings, and field labels.
- Keep UI copy short. Do not add explanatory paragraphs or redundant instructions. The header uses a brief feature list; other UI text should be labels, values, statuses, or errors.
- Headings, labels, buttons, and short statuses have no terminal punctuation. Any necessary complete sentence uses a period.
- Do not show Now playing until a folder has been selected. Use one empty-state label when no track is selected.
- Keep Music library, Now playing, and Pomodoro in a single column at all screen widths. Folder navigation can sit beside the track table on desktop.
- Preserve keyboard access, visible focus states, and system light/dark preferences.
- Use `interactive-row` for row hover styling. Do not reuse Tailwind display utility names such as `list-item` for custom classes; they override native table rows and flex layouts.
- Do not add dividing lines above the footer or between track metadata and its length.

## Playback behavior

- The repeat button cycles off, all, one, then off. The default is off; there is no visible Stop button.
- Repeat off advances through the selected folder's current sort order and stops at the end. Repeat all wraps that order in both directions. Repeat one replays the current track on completion, while manual next/previous still change tracks.
- A null next/previous result from the table is a queue boundary, not a reason to fall back to the unsorted queue.
- Removing the visible Stop control does not remove system Media Session stop support.

## Timer and browser behavior

- The countdown uses an absolute deadline rather than decrementing once per interval.
- Clicking the countdown pauses it and opens an editable `MM:SS` value. Resume timer validates a positive duration and resumes the current phase without advancing the session. Add-minute buttons update an active edit without resuming it.
- The completion alarm and Test alarm use the same looping Web Audio buffer. Each group starts three dings 0.33 seconds apart and waits four seconds after the last ding fades.
- Test alarm also sends a "Test alarm" desktop notification when notifications are enabled and permission is already granted. It does not request permission or change the timer. Share notification support, error handling, and cleanup with completion notifications; Stop alarm closes the current notification as well as stopping the sound.
- Stop the alarm on dismissal, timer start/resume/stop/edit/extension, music play, and component cleanup. Cancel pending audio startup so a late permission response cannot restart a dismissed alarm.
- Stop timer cancels the entire sequence, closes its notification, clears any countdown edit, and returns to Ready at the configured focus duration and first session. Preserve the user's settings, unlock them, and do not resume music.
- Clicking a notification only requests window focus and closes that notification. Do not stop the alarm or change the timer; the user can then extend the phase or use Stop timer on the page.
- Completion pauses music without clearing the file or playback position. Starting the next phase is manual.
- Adding time to a finished timer restarts its current phase. Adding time while paused does not resume it.
- Music play after focus completion starts a one-minute extension. Music play after break completion does not extend the break.
- Initialize notifications from the browser's existing opt-in on mount: enable only when supported in a secure context and permission is already granted. Do not prompt or send a notification on load.
- Request new permission only from the checkbox interaction and handle denial or unsupported APIs without breaking the timer. Preserve an unchecked choice during the current session, including on window focus. On reload, initialize from browser permission again.
- Notifications cannot guarantee window focus or bypass OS notification settings. Do not use blocking alerts or promise forced window attention.
- Folder selection and notifications need supported browser APIs and a secure context. Describe requirements in documentation rather than adding general browser-support banners to the UI.
- Library and timer state are in memory and are not restored after a reload.

## Validation and servers

Run the available checks after changes:

```sh
bun run check
bun run lint
bun run build
```

There is no committed automated test runner. Timer transition functions are exported from the Pomodoro component's module script for isolated checks. Type checks and server-rendered checks do not replace browser testing of layout, playback, sound, or desktop notifications.

Check for an existing listener before starting a server. `bun run dev` and `bun run preview` are held processes, so agents should background them when hosting is requested. Keep logs outside the repository. Restart the preview server after rebuilding to refresh its asset list.

Update [readme.md](readme.md) and [sveltekit.md](sveltekit.md) when features, browser requirements, or development commands change. Document the current application, not a chronology of changes.
