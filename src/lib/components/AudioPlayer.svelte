<script module lang="ts">
	export type RepeatMode = 'off' | 'all' | 'one';

	export function nextRepeatMode(mode: RepeatMode): RepeatMode {
		return mode === 'off' ? 'all' : mode === 'all' ? 'one' : 'off';
	}
</script>

<script lang="ts">
	import { parseBlob } from 'music-metadata';
	import TrackMetadata from './TrackMetadata.svelte';

	interface ITrackMetadata {
		title?: string;
		album?: string;
		artist?: string;
		track?: number;
		duration?: number;
		artwork?: string;
	}

	interface AudioPlayerProps {
		audioUrl?: string | null;
		currentFileName?: string | null;
		currentFile?: File | null;
		onTrackEnd?: () => void;
		onStop?: () => void;
		onNext?: () => void;
		onPrevious?: () => void;
		onPlay?: () => void;
		repeatMode?: RepeatMode;
	}

	let {
		audioUrl = null,
		currentFileName = null,
		currentFile = null,
		onTrackEnd,
		onStop,
		onNext,
		onPrevious,
		onPlay,
		repeatMode = $bindable<RepeatMode>('off')
	}: AudioPlayerProps = $props();

	let audioElement = $state<HTMLAudioElement | undefined>();
	let metadata = $state<ITrackMetadata | null>(null);
	let isLoadingMetadata = $state(false);
	let volume = $state(1);
	let muted = $state(false);
	let volumePercent = $derived(`${Math.round(volume * 1000) / 10}%`);
	let autoplayTimeout: ReturnType<typeof setTimeout> | undefined;

	// Extract metadata when a new file is loaded
	$effect(() => {
		if (currentFile) {
			extractMetadata(currentFile);
		} else {
			// Clean up previous artwork URL if it exists
			if (metadata?.artwork) {
				URL.revokeObjectURL(metadata.artwork);
			}
			metadata = null;
			// Clear MediaSession metadata
			if ('mediaSession' in navigator) {
				navigator.mediaSession.metadata = null;
			}
		}
	});

	// Auto-play when new track is loaded
	$effect(() => {
		const element = audioElement;
		if (element && audioUrl) {
			autoplayTimeout = setTimeout(() => {
				element.play().catch((error) => {
					console.warn('Auto-play failed:', error);
				});
			}, 100);
			return () => clearTimeout(autoplayTimeout);
		}
	});

	// Pause for a timer without clearing the track or its playback position.
	export function pause() {
		clearTimeout(autoplayTimeout);
		audioElement?.pause();
	}

	function handlePlay() {
		if ('mediaSession' in navigator) navigator.mediaSession.playbackState = 'playing';
		onPlay?.();
	}

	function handlePause() {
		if ('mediaSession' in navigator) navigator.mediaSession.playbackState = 'paused';
	}

	async function extractMetadata(file: File) {
		isLoadingMetadata = true;
		try {
			const audioMetadata = await parseBlob(file);

			// Clean up previous artwork URL if it exists
			if (metadata?.artwork) {
				URL.revokeObjectURL(metadata.artwork);
			}

			// Extract artwork if available
			let artworkUrl: string | undefined;
			let artworkMimeType: string | undefined;
			if (audioMetadata.common.picture && audioMetadata.common.picture.length > 0) {
				const picture = audioMetadata.common.picture[0];
				const blob = new Blob([new Uint8Array(picture.data)], { type: picture.format });
				artworkUrl = URL.createObjectURL(blob);
				artworkMimeType = picture.format;
			}

			metadata = {
				title: audioMetadata.common.title,
				album: audioMetadata.common.album,
				artist: audioMetadata.common.artist,
				track: audioMetadata.common.track?.no || undefined,
				duration: audioMetadata.format.duration,
				artwork: artworkUrl
			};

			// Set MediaSession metadata
			setMediaSessionMetadata(metadata, artworkUrl, artworkMimeType);
		} catch (error) {
			console.warn('Failed to extract metadata:', error);
			metadata = null;
			// Clear MediaSession metadata on error
			if ('mediaSession' in navigator) {
				navigator.mediaSession.metadata = null;
			}
		} finally {
			isLoadingMetadata = false;
		}
	}

	function setMediaSessionMetadata(
		metadata: ITrackMetadata,
		artworkUrl?: string,
		artworkMimeType?: string
	) {
		// Set MediaSession metadata if supported
		if ('mediaSession' in navigator) {
			const mediaMetadata: MediaMetadataInit = {
				title: metadata.title || currentFileName || 'Unknown track',
				artist: metadata.artist || '',
				album: metadata.album || ''
			};

			// Add artwork if available
			if (artworkUrl && artworkMimeType) {
				mediaMetadata.artwork = [
					{
						src: artworkUrl,
						type: artworkMimeType,
						sizes: '512x512'
					}
				];
			}

			navigator.mediaSession.metadata = new MediaMetadata(mediaMetadata);

			// Set up action handlers
			navigator.mediaSession.setActionHandler('play', () => {
				audioElement?.play();
			});
			navigator.mediaSession.setActionHandler('pause', () => {
				audioElement?.pause();
			});
			navigator.mediaSession.setActionHandler('stop', () => {
				handleStop();
			});

			// Enable next track if callback provided
			if (onNext) {
				navigator.mediaSession.setActionHandler('nexttrack', () => {
					onNext();
				});
			}

			// Enable previous track if callback provided
			if (onPrevious) {
				navigator.mediaSession.setActionHandler('previoustrack', () => {
					onPrevious();
				});
			}
		}
	}

	function handleTrackEnd() {
		if (repeatMode === 'one' && audioElement) {
			audioElement.currentTime = 0;
			audioElement.play().catch((error) => {
				console.warn('Repeat play failed:', error);
			});
		} else {
			onTrackEnd?.();
		}
	}

	function handleStop() {
		if (audioElement) {
			audioElement.pause();
			audioElement.currentTime = 0;
		}
		// Clean up artwork URL when stopping
		if (metadata?.artwork) {
			URL.revokeObjectURL(metadata.artwork);
		}
		// Clear MediaSession metadata when stopped
		if ('mediaSession' in navigator) {
			navigator.mediaSession.metadata = null;
		}
		onStop?.();
	}
</script>

<section class="panel w-full space-y-6" aria-labelledby="now-playing-heading">
	<TrackMetadata {metadata} fileName={currentFileName} isLoading={isLoadingMetadata} />

	{#if audioUrl && currentFileName}
		<div class="space-y-4">
			<audio
				bind:this={audioElement}
				bind:volume
				bind:muted
				src={audioUrl}
				controls
				preload="metadata"
				class="w-full"
				onended={handleTrackEnd}
				onplay={handlePlay}
				onpause={handlePause}
			>
				Your browser does not support the audio element.
			</audio>

			<div class="space-y-1">
				<div class="flex items-center justify-between gap-4">
					<label for="volume" class="field-label">Volume</label>
					<output for="volume" class="muted text-sm tabular-nums">
						{muted ? 'Muted' : volumePercent}
					</output>
				</div>
				<input
					id="volume"
					type="range"
					min="0"
					max="1"
					step="0.001"
					bind:value={volume}
					oninput={() => (muted = false)}
					aria-valuetext={volumePercent}
					class="h-10 w-full cursor-pointer"
				/>
			</div>

			<div class="flex flex-wrap items-center gap-4">
				<button onclick={() => (muted = !muted)} aria-pressed={muted} class="button" type="button">
					{muted ? 'Unmute' : 'Mute'}
				</button>
				<button
					type="button"
					class="button"
					onclick={() => (repeatMode = nextRepeatMode(repeatMode))}
					aria-label={'Repeat ' + repeatMode + '. Switch to repeat ' + nextRepeatMode(repeatMode)}
				>
					Repeat {repeatMode}
				</button>
			</div>
		</div>
	{/if}
</section>
