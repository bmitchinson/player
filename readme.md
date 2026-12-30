# Local Media Player

A browser-based MP3 player and Pomodoro timer for local music folders.

Hosted at [player.mitchinson.dev](https://player.mitchinson.dev).

## Music

- Pick a local folder and browse its subfolders. Hidden files and folders are skipped.
- Sort tracks by track number, title, artist, or length. Playback follows the table's sort order.
- View embedded album artwork and track details.
- Play, pause, seek, or mute playback.
- Cycle the repeat button through Repeat off, Repeat all, and Repeat one. Off plays through the selected folder once; all loops its current sort order; one repeats the current track. Manual next/previous controls still change tracks, with boundary wrapping only in Repeat all mode.
- Adjust volume with a full-width slider in 0.1% steps, synchronized with the native audio controls.
- Use system media controls where the browser supports the Media Session API.

Music library, Now playing, and Pomodoro form a single column at every screen width. Folder navigation sits beside the track table on desktop and above it on smaller screens. Now playing stays hidden until a folder is selected.

Files are read on the device, not uploaded. Track metadata is not persistently cached. The selected library and timer state are kept in memory and reset when the page reloads.

## Pomodoro

Set focus minutes, break minutes, and the quantity of focus sessions. The defaults are 25 minutes, 5 minutes, and 4 sessions. Start, pause, resume, or stop the countdown. Stop timer cancels the sequence, silences the alarm, closes its notification, and returns to Ready at the configured focus duration. It preserves your settings, unlocks them for editing, and does not resume music.

Each phase waits for you to start the next. There is no additional break after the final focus session.

- Timer completion starts a locally generated repeating alarm and pauses music without losing the playback position. Each group has three dings starting 0.33 seconds apart, followed by four seconds of silence after the last ding fades.
- Stop alarm dismisses the sound and any open timer notification without cancelling the countdown. Starting, resuming, stopping, editing, or extending the timer also stops the alarm, as does resuming music.
- Click the countdown to pause and edit its remaining time as `MM:SS`. Resume timer applies a positive duration and continues the same phase, including after completion. Add-minute buttons also work on the edited value without resuming it.
- Add 1 minute or Add 3 minutes extends the current phase. A finished timer restarts; a paused timer stays paused. Time added before Start is included in the first focus session.
- Resuming music after a focus timer finishes starts a one-minute extension of that focus session. This also works with system media controls when they trigger the browser's play event.
- Test alarm starts the same repeating sequence used on completion without changing the countdown. It also sends a "Test alarm" desktop notification when notifications are enabled and permission is granted, without requesting permission again. The button becomes Stop alarm while the sequence is active.
- Desktop notifications start enabled when the browser already has permission. Otherwise they stay off until you enable the checkbox and grant permission. Unchecking the box disables notifications for the current session and stays off when switching away and back; reloading uses the browser's permission again.
- Clicking a test or completion notification attempts to bring the player forward and closes the notification without silencing the alarm or changing the countdown. Use Add 1 minute to extend a finished phase, or Stop timer to cancel the sequence.

Notification appearance and visibility depend on the browser and OS settings. The app cannot force a minimized window to center or bypass Do Not Disturb. The tab must remain open; browser or device suspension can delay completion signals. The countdown uses an absolute deadline so delayed updates do not accumulate timing drift.

## Browser requirements

Folder selection requires desktop Chrome or Edge and a secure context, such as HTTPS or `http://localhost`. An ordinary remote HTTP address may load the page while blocking folder access and notifications. On a Windows desktop running the app through WSL2, localhost forwarding can provide access at `http://localhost:5173`.

Audio playback, the generated alarm, notifications, and system media controls depend on the browser's API support and permissions. Notification permission is requested only when the checkbox is enabled, never on page load or timer completion.

## Development

Use Bun 1.4.4 and the committed lockfile. No backend is required.

```sh
bun install --frozen-lockfile
bun run dev
```

The default development address is `http://localhost:5173`. To listen on other network interfaces:

```sh
bun run dev --host 0.0.0.0 --port 5173
```

Development and preview servers are long-running processes. Check whether the port is already in use before starting another server. An agent should run a requested server in the background and keep its log outside the source tree.

## Checks and production build

```sh
bun run check
bun run lint
bun run build
bun run preview
```

The static build is written to `build/`. GitHub Actions builds with Bun 1.4.4 and deploys that directory to GitHub Pages. `PUBLIC_COMMIT_SHA` supplies the footer version during deployment; local builds show `dev` when it is unset or set to `development`.

See [sveltekit.md](sveltekit.md) for framework details and [AGENTS.md](AGENTS.md) for project structure and contributor guidance.
