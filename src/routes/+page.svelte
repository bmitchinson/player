<script lang="ts">
	import FolderFileLister from '$lib/components/FolderFileLister.svelte';
	import AudioPlayer from '$lib/components/AudioPlayer.svelte';
	import Pomodoro from '$lib/components/Pomodoro.svelte';
	import { version } from '$lib/utils/version';

	let audioUrl = $state<string | null>(null);
	let currentFileName = $state<string | null>(null);
	let currentFile = $state<File | null>(null);
	let trackQueue = $state<{ file: File; fileName: string }[]>([]);
	let currentTrackIndex = $state<number>(-1);
	let hasFolder = $state(false);
	let player = $state<{ pause: () => void } | undefined>();
	let pomodoro = $state<{ handleMusicPlay: () => void } | undefined>();

	// Functions to get next/previous track from sorted table
	let getNextTrack = $state<(() => { file: File; fileName: string } | null) | undefined>();
	let getPreviousTrack = $state<(() => { file: File; fileName: string } | null) | undefined>();

	function handleFileSelect(file: File, fileName: string) {
		// Find the index of this file in the queue
		const trackIndex = trackQueue.findIndex((track) => track.fileName === fileName);

		if (trackIndex !== -1) {
			currentTrackIndex = trackIndex;
			playTrack(trackIndex);
		}
	}

	function playTrack(index: number) {
		if (index < 0 || index >= trackQueue.length) return;

		const track = trackQueue[index];

		// Clean up previous URL
		if (audioUrl) {
			URL.revokeObjectURL(audioUrl);
		}

		// Create new URL for the selected file
		audioUrl = URL.createObjectURL(track.file);
		currentFileName = track.fileName;
		currentFile = track.file;
		currentTrackIndex = index;
	}

	function playNextTrack() {
		// Try to get next track from sorted table first
		const nextTrack = getNextTrack?.();
		if (nextTrack) {
			handleFileSelect(nextTrack.file, nextTrack.fileName);
		} else {
			// Fallback to original queue-based logic if table function not available
			if (currentTrackIndex < trackQueue.length - 1) {
				playTrack(currentTrackIndex + 1);
			}
		}
	}

	function playPreviousTrack() {
		// Try to get previous track from sorted table first
		const previousTrack = getPreviousTrack?.();
		if (previousTrack) {
			handleFileSelect(previousTrack.file, previousTrack.fileName);
		} else {
			// Fallback to original queue-based logic if table function not available
			if (currentTrackIndex > 0) {
				playTrack(currentTrackIndex - 1);
			}
		}
	}

	function updateTrackQueue(files: { file: File; fileName: string }[]) {
		hasFolder = true;
		trackQueue = files;
	}

	function handleStop() {
		// Clean up current URL
		if (audioUrl) {
			URL.revokeObjectURL(audioUrl);
		}

		// Reset state
		audioUrl = null;
		currentFileName = null;
		currentFile = null;
		currentTrackIndex = -1;
	}
</script>

<svelte:head>
	<title>Local Media Player</title>
	<meta name="description" content="A web-based MP3 player for local music files" />
</svelte:head>

<main class="w-full space-y-6 sm:space-y-8 {hasFolder ? '' : 'max-w-xl'}">
	<header class="space-y-3 px-1">
		<h1 class="text-3xl font-semibold tracking-tight sm:text-4xl">Local Media Player</h1>
		<ul class="muted list-disc space-y-1 pl-5 text-sm">
			<li>Play local MP3s</li>
			<li>Browse folders and album art</li>
			<li>Focus with a Pomodoro timer</li>
		</ul>
	</header>

	<div
		class="grid grid-cols-1 items-start gap-6 {hasFolder
			? 'xl:grid-cols-[minmax(0,3fr)_minmax(0,2fr)]'
			: ''}"
	>
		<div class="min-w-0">
			<FolderFileLister
				onFileSelect={handleFileSelect}
				onTrackQueueUpdate={updateTrackQueue}
				{currentFileName}
				bind:getNextTrack
				bind:getPreviousTrack
			/>
		</div>

		{#if hasFolder}
			<div class="min-w-0">
				<AudioPlayer
					bind:this={player}
					onPlay={() => pomodoro?.handleMusicPlay()}
					{audioUrl}
					{currentFileName}
					{currentFile}
					onTrackEnd={playNextTrack}
					onStop={handleStop}
					onNext={playNextTrack}
					onPrevious={playPreviousTrack}
				/>
			</div>
		{/if}
	</div>

	<Pomodoro bind:this={pomodoro} onComplete={() => player?.pause()} />

	<!-- Version Footer -->
	<footer class="helper-text text-center">
		<p>
			<a
				href={version.repositoryUrl}
				target="_blank"
				rel="noopener noreferrer"
				class="hover:underline"
			>
				Version {version.shortSha}
			</a>
		</p>
	</footer>
</main>
