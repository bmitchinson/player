<script module lang="ts">
	export interface TimerSettings {
		focusMinutes: number;
		breakMinutes: number;
		quantity: number;
	}

	export interface TimerState {
		phase: 'focus' | 'break';
		status: 'idle' | 'running' | 'paused' | 'finished';
		session: number;
		remainingMs: number;
		deadline: number | null;
	}

	export function formatTimer(durationMs: number): string {
		const seconds = Math.max(0, Math.ceil(durationMs / 1000));
		return `${Math.floor(seconds / 60)
			.toString()
			.padStart(2, '0')}:${(seconds % 60).toString().padStart(2, '0')}`;
	}

	export function parseTimerInput(value: string): number | null {
		const match = /^(\d{1,5}):([0-5]\d)$/.exec(value.trim());
		return match ? (Number(match[1]) * 60 + Number(match[2])) * 1000 : null;
	}

	export function createAlarmSamples(sampleRate: number): Float32Array {
		const bellSeconds = 1.65;
		const spacingSeconds = 0.33;
		const cycleSeconds = spacingSeconds * 2 + bellSeconds + 4;
		const samples = new Float32Array(Math.ceil(cycleSeconds * sampleRate));

		for (let bell = 0; bell < 3; bell++) {
			const offset = Math.round(bell * spacingSeconds * sampleRate);
			for (let index = 0; index < Math.ceil(bellSeconds * sampleRate); index++) {
				const time = index / sampleRate;
				const envelope = time < 0.03 ? time / 0.03 : Math.exp((-6 * (time - 0.03)) / 1.57);
				const fade = Math.min(1, Math.max(0, (bellSeconds - time) / 0.05));
				const tone =
					Math.sin(2 * Math.PI * 660 * time) * 0.07 + Math.sin(2 * Math.PI * 1320 * time) * 0.018;
				samples[offset + index] += tone * envelope * fade;
			}
		}
		return samples;
	}

	export function createTimer(durationMs: number): TimerState {
		return { phase: 'focus', status: 'idle', session: 1, remainingMs: durationMs, deadline: null };
	}

	export function tickTimer(timer: TimerState, now: number): TimerState {
		if (timer.status !== 'running' || timer.deadline === null) return timer;
		const remainingMs = Math.max(0, timer.deadline - now);
		return {
			...timer,
			remainingMs,
			status: remainingMs === 0 ? 'finished' : 'running',
			deadline: remainingMs === 0 ? null : timer.deadline
		};
	}

	export function startTimer(timer: TimerState, settings: TimerSettings, now: number): TimerState {
		if (timer.status === 'running') return timer;
		let next = timer;
		if (timer.status === 'finished') {
			if (timer.phase === 'focus' && timer.session < settings.quantity) {
				next = { ...timer, phase: 'break', remainingMs: settings.breakMinutes * 60_000 };
			} else if (timer.phase === 'break') {
				next = {
					...timer,
					phase: 'focus',
					session: timer.session + 1,
					remainingMs: settings.focusMinutes * 60_000
				};
			} else {
				next = createTimer(settings.focusMinutes * 60_000);
			}
		}
		return { ...next, status: 'running', deadline: now + next.remainingMs };
	}

	export function pauseTimer(timer: TimerState, now: number): TimerState {
		const next = tickTimer(timer, now);
		return next.status === 'running' ? { ...next, status: 'paused', deadline: null } : next;
	}

	export function extendTimer(timer: TimerState, addedMs: number, now: number): TimerState {
		const next = tickTimer(timer, now);
		const remainingMs = next.remainingMs + addedMs;
		const running = next.status === 'running' || next.status === 'finished';
		return {
			...next,
			remainingMs,
			status: running ? 'running' : next.status,
			deadline: running ? now + remainingMs : null
		};
	}
</script>

<script lang="ts">
	import { onMount } from 'svelte';

	let { onComplete }: { onComplete?: () => void } = $props();

	let focusMinutes = $state<number | undefined>(25);
	let breakMinutes = $state<number | undefined>(5);
	let quantity = $state<number | undefined>(4);
	let settings = $state<TimerSettings>({ focusMinutes: 25, breakMinutes: 5, quantity: 4 });
	let timer = $state<TimerState>(createTimer(25 * 60_000));
	let idleExtraMs = $state(0);
	let audioNotice = $state('');
	let audioContext: AudioContext | undefined;
	let alarmSource: AudioBufferSourceNode | undefined;
	let alarmMode = $state<'test' | 'completion' | null>(null);
	let alarmRequest = 0;
	let editing = $state(false);
	let editedTime = $state('');
	let editError = $state('');
	let notificationsEnabled = $state(false);
	let notificationsSupported = $state(false);
	let notificationPermission = $state<NotificationPermission>('default');
	let requestingPermission = $state(false);
	let notificationNotice = $state('');
	let notification: Notification | undefined;

	const notificationStatus = $derived(
		!notificationsSupported
			? 'Notifications unavailable'
			: notificationNotice ||
					(notificationPermission === 'denied' ? 'Notification permission denied' : '')
	);

	const safeFocusMinutes = $derived(
		focusMinutes !== undefined && Number.isFinite(focusMinutes) && focusMinutes > 0
			? focusMinutes
			: 25
	);
	const remainingMs = $derived(
		timer.status === 'idle' ? safeFocusMinutes * 60_000 + idleExtraMs : timer.remainingMs
	);
	const countdown = $derived(formatTimer(remainingMs));
	const totalSessions = $derived(timer.status === 'idle' ? quantity || 4 : settings.quantity);
	const finalFocus = $derived(timer.phase === 'focus' && timer.session === settings.quantity);
	const startLabel = $derived(
		editing || timer.status === 'paused'
			? 'Resume timer'
			: timer.status !== 'finished'
				? 'Start'
				: finalFocus
					? 'Start again'
					: timer.phase === 'focus'
						? 'Start break'
						: 'Start focus'
	);
	const statusMessage = $derived(
		timer.status === 'finished'
			? finalFocus
				? 'All focus sessions complete'
				: timer.phase === 'focus'
					? 'Focus complete'
					: 'Break complete'
			: timer.status === 'paused'
				? 'Paused'
				: timer.status === 'running'
					? 'Running'
					: 'Ready'
	);

	async function prepareAlarm(): Promise<AudioContext | undefined> {
		try {
			if (!('AudioContext' in window)) {
				audioNotice = 'Alarm unavailable';
				return;
			}
			audioContext ??= new AudioContext();
			if (audioContext.state === 'suspended') await audioContext.resume();
			audioNotice = '';
			return audioContext;
		} catch {
			audioNotice = 'Alarm playback blocked';
		}
	}

	function stopAlarm() {
		alarmRequest++;
		alarmMode = null;
		const source = alarmSource;
		alarmSource = undefined;
		if (source) {
			try {
				source.stop();
			} catch {
				// A source that failed to start can already be stopped.
			}
			source.disconnect();
		}
	}

	async function startAlarm(mode: 'test' | 'completion') {
		stopAlarm();
		const request = alarmRequest;
		alarmMode = mode;
		const context = await prepareAlarm();
		if (request !== alarmRequest) return;
		if (!context || context.state !== 'running') {
			alarmMode = null;
			audioNotice ||= 'Alarm playback blocked';
			return;
		}

		try {
			const samples = createAlarmSamples(context.sampleRate);
			const buffer = context.createBuffer(1, samples.length, context.sampleRate);
			buffer.getChannelData(0).set(samples);
			const source = context.createBufferSource();
			source.buffer = buffer;
			source.loop = true;
			source.connect(context.destination);
			alarmSource = source;
			source.start();
		} catch {
			stopAlarm();
			audioNotice = 'Alarm playback unavailable';
		}
	}

	function toggleAlarm() {
		if (alarmMode) {
			stopAlarm();
			closeNotification();
		} else {
			void startAlarm('test');
			notifyTimer('test');
		}
	}

	function editCountdown() {
		const now = Date.now();
		syncTimer(now);
		stopAlarm();
		closeNotification();
		timer = pauseTimer(timer, now);
		editedTime = formatTimer(
			timer.status === 'idle' ? safeFocusMinutes * 60_000 + idleExtraMs : timer.remainingMs
		);
		editError = '';
		editing = true;
	}

	function selectTimeInput(input: HTMLInputElement) {
		input.focus();
		input.select();
	}

	function closeNotification() {
		notification?.close();
		notification = undefined;
	}

	function refreshNotificationSupport() {
		notificationsSupported = window.isSecureContext && 'Notification' in window;
		if (notificationsSupported) notificationPermission = Notification.permission;
		if (!notificationsSupported || notificationPermission !== 'granted')
			notificationsEnabled = false;
	}

	async function setNotifications(enabled: boolean) {
		closeNotification();
		refreshNotificationSupport();
		notificationNotice = '';
		notificationsEnabled = enabled && notificationsSupported;
		if (!notificationsEnabled) return;
		requestingPermission = true;
		try {
			notificationPermission = await (Notification.permission === 'default'
				? Notification.requestPermission()
				: Promise.resolve(Notification.permission));
			notificationsEnabled = notificationPermission === 'granted';
			if (notificationPermission === 'default')
				notificationNotice = 'Notification permission not granted';
		} catch {
			notificationsEnabled = false;
			notificationNotice = 'Notification permission unavailable';
		} finally {
			requestingPermission = false;
		}
	}

	function notifyTimer(mode: 'test' | 'completion') {
		if (!notificationsEnabled) return;
		refreshNotificationSupport();
		if (!notificationsSupported || notificationPermission !== 'granted') {
			notificationsEnabled = false;
			return;
		}
		closeNotification();
		try {
			const current = new Notification('Local Media Player', {
				body:
					mode === 'test'
						? 'Test alarm'
						: `${timer.phase === 'focus' ? 'Focus' : 'Break'} ${timer.session} of ${settings.quantity} complete`,
				tag: 'local-media-player-pomodoro',
				requireInteraction: true,
				silent: true
			});
			notification = current;
			current.onclick = () => {
				window.focus();
				current.close();
			};
			current.onclose = () => {
				if (notification === current) notification = undefined;
			};
			current.onerror = () => {
				if (notification !== current) return;
				notificationNotice = 'Desktop notification failed';
				notificationsEnabled = false;
				closeNotification();
			};
		} catch {
			notificationNotice = 'Desktop notification failed';
			notificationsEnabled = false;
		}
	}

	function syncTimer(now = Date.now()) {
		if (timer.status !== 'running') return;
		timer = tickTimer(timer, now);
		if (timer.status === 'finished') {
			onComplete?.();
			notifyTimer('completion');
			void startAlarm('completion');
		}
	}

	function start() {
		const editedDuration = editing ? parseTimerInput(editedTime) : null;
		if (editing && (editedDuration === null || editedDuration <= 0)) {
			editError = 'Invalid time';
			return;
		}
		if (timer.status === 'idle') {
			if (
				focusMinutes === undefined ||
				!Number.isInteger(focusMinutes) ||
				focusMinutes < 1 ||
				focusMinutes > 999 ||
				breakMinutes === undefined ||
				!Number.isInteger(breakMinutes) ||
				breakMinutes < 1 ||
				breakMinutes > 999 ||
				quantity === undefined ||
				!Number.isInteger(quantity) ||
				quantity < 1 ||
				quantity > 99
			)
				return;
			settings = { focusMinutes, breakMinutes, quantity };
			timer = createTimer(focusMinutes * 60_000 + idleExtraMs);
			idleExtraMs = 0;
		}
		stopAlarm();
		closeNotification();
		void prepareAlarm();
		if (editedDuration !== null) {
			timer = { ...timer, remainingMs: editedDuration, status: 'paused', deadline: null };
			editing = false;
			editError = '';
		}
		timer = startTimer(timer, settings, Date.now());
	}

	function pause() {
		const now = Date.now();
		syncTimer(now);
		stopAlarm();
		closeNotification();
		timer = pauseTimer(timer, now);
	}

	function stop() {
		stopAlarm();
		closeNotification();
		timer = createTimer(safeFocusMinutes * 60_000);
		idleExtraMs = 0;
		editing = false;
		editedTime = '';
		editError = '';
	}

	function addMinutes(minutes: number) {
		stopAlarm();
		closeNotification();
		void prepareAlarm();
		if (editing) {
			const duration = parseTimerInput(editedTime);
			if (duration === null) {
				editError = 'Invalid time';
				return;
			}
			editedTime = formatTimer(duration + minutes * 60_000);
			editError = '';
			return;
		}
		if (timer.status === 'idle') {
			idleExtraMs += minutes * 60_000;
			return;
		}
		const now = Date.now();
		syncTimer(now);
		stopAlarm();
		closeNotification();
		timer = extendTimer(timer, minutes * 60_000, now);
	}

	export function handleMusicPlay() {
		stopAlarm();
		closeNotification();
		if (!editing && timer.status === 'finished' && timer.phase === 'focus') addMinutes(1);
	}

	onMount(() => {
		refreshNotificationSupport();
		notificationsEnabled = notificationsSupported && notificationPermission === 'granted';
		const checkTimer = () => syncTimer();
		const interval = window.setInterval(checkTimer, 200);
		document.addEventListener('visibilitychange', checkTimer);
		window.addEventListener('focus', refreshNotificationSupport);
		return () => {
			window.clearInterval(interval);
			document.removeEventListener('visibilitychange', checkTimer);
			window.removeEventListener('focus', refreshNotificationSupport);
			stopAlarm();
			closeNotification();
			void audioContext?.close().catch(() => {});
		};
	});
</script>

<section class="panel space-y-5" aria-labelledby="pomodoro-heading">
	<h2 id="pomodoro-heading" class="panel-title">🍅 Pomodoro</h2>

	<form
		class="space-y-5"
		onsubmit={(event) => {
			event.preventDefault();
			start();
		}}
	>
		<fieldset class="grid grid-cols-1 gap-4 sm:grid-cols-3" disabled={timer.status !== 'idle'}>
			<div class="space-y-1">
				<label for="focus-minutes" class="field-label block"
					>Focus <span class="muted text-xs">minutes</span></label
				>
				<input
					id="focus-minutes"
					type="number"
					min="1"
					max="999"
					step="1"
					required
					bind:value={focusMinutes}
					class="field tabular-nums"
				/>
			</div>
			<div class="space-y-1">
				<label for="break-minutes" class="field-label block"
					>Break <span class="muted text-xs">minutes</span></label
				>
				<input
					id="break-minutes"
					type="number"
					min="1"
					max="999"
					step="1"
					required
					bind:value={breakMinutes}
					class="field tabular-nums"
				/>
			</div>
			<div class="space-y-1">
				<label for="session-quantity" class="field-label block"
					>Quantity <span class="muted text-xs">focus sessions</span></label
				>
				<input
					id="session-quantity"
					type="number"
					min="1"
					max="99"
					step="1"
					required
					bind:value={quantity}
					class="field tabular-nums"
				/>
			</div>
		</fieldset>

		<div class="space-y-2">
			<p class="field-label muted">
				{timer.phase === 'focus' ? 'Focus' : 'Break'}
				{timer.session} of {totalSessions}
			</p>
			{#if editing}
				<label for="countdown-edit" class="sr-only">Remaining time in minutes and seconds</label>
				<input
					id="countdown-edit"
					type="text"
					autocomplete="off"
					spellcheck="false"
					placeholder="MM:SS"
					bind:value={editedTime}
					use:selectTimeInput
					oninput={() => (editError = '')}
					aria-invalid={editError ? 'true' : undefined}
					aria-describedby={editError ? 'countdown-error' : undefined}
					class="field max-w-72 text-4xl font-semibold tracking-tight tabular-nums"
				/>
				{#if editError}
					<p id="countdown-error" class="helper-text" role="alert">{editError}</p>
				{/if}
			{:else}
				<div role="timer" aria-live="off" aria-label="Time remaining">
					<button
						type="button"
						onclick={editCountdown}
						aria-label={'Edit timer, ' + countdown + ' remaining'}
						class="rounded text-5xl font-semibold tracking-tight tabular-nums"
					>
						{countdown}
					</button>
				</div>
			{/if}
			<p class="muted text-sm" role="status">{statusMessage}</p>
		</div>

		<div class="flex flex-wrap gap-3">
			<button type="submit" disabled={timer.status === 'running'} class="button button-primary"
				>{startLabel}</button
			>
			<button type="button" onclick={pause} disabled={timer.status !== 'running'} class="button"
				>Pause timer</button
			>
			<button type="button" onclick={stop} class="button">Stop timer</button>
			<button type="button" onclick={() => addMinutes(1)} class="button">Add 1 minute</button>
			<button type="button" onclick={() => addMinutes(3)} class="button">Add 3 minutes</button>
			<button type="button" onclick={toggleAlarm} aria-pressed={alarmMode !== null} class="button">
				{alarmMode ? 'Stop alarm' : 'Test alarm'}
			</button>
		</div>
	</form>

	<div class="space-y-2">
		<label class="choice" for="desktop-notifications">
			<input
				id="desktop-notifications"
				type="checkbox"
				checked={notificationsEnabled}
				disabled={!notificationsSupported || requestingPermission}
				onchange={(event) => void setNotifications(event.currentTarget.checked)}
			/>
			Desktop notifications
		</label>
		{#if requestingPermission || notificationStatus}
			<p class="helper-text" role="status">
				{requestingPermission ? 'Waiting for notification permission' : notificationStatus}
			</p>
		{/if}
	</div>
	{#if audioNotice}
		<p class="helper-text" role="status">{audioNotice}</p>
	{/if}
</section>
