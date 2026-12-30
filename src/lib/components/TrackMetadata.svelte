<script lang="ts">
	interface ITrackMetadata {
		title?: string;
		album?: string;
		artist?: string;
		track?: number;
		duration?: number;
		artwork?: string;
	}

	interface TrackMetadataProps {
		metadata?: ITrackMetadata | null;
		fileName?: string | null;
		isLoading?: boolean;
	}

	let { metadata = null, fileName = null, isLoading = false }: TrackMetadataProps = $props();

	function formatDuration(seconds?: number): string {
		if (!seconds) return '--:--';
		const mins = Math.floor(seconds / 60);
		const secs = Math.floor(seconds % 60);
		return `${mins}:${secs.toString().padStart(2, '0')}`;
	}

	function getDisplayTitle(): string {
		if (metadata?.title) return metadata.title;
		if (fileName) return fileName.replace('.mp3', '');
		return 'Unknown track';
	}
</script>

<div class="w-full">
	<div class="space-y-3">
		<h2 id="now-playing-heading" class="panel-title">Now playing</h2>

		{#if isLoading}
			<p class="empty-state" role="status">Reading track details</p>
		{:else if metadata || fileName}
			<div class="space-y-6">
				<!-- Album Artwork -->
				<div class="mx-auto aspect-square w-full max-w-72">
					{#if metadata?.artwork}
						<img
							src={metadata.artwork}
							alt="Album artwork"
							class="subpanel h-full w-full object-contain"
						/>
					{:else}
						<div class="subpanel muted flex h-full w-full items-center justify-center text-sm">
							<p>No artwork</p>
						</div>
					{/if}
				</div>

				<!-- Metadata -->
				<dl class="grid min-w-0 grid-cols-1 gap-3 sm:grid-cols-2">
					<div>
						<dt class="field-label muted">Title</dt>
						<dd class="break-words">{getDisplayTitle()}</dd>
					</div>

					<div>
						<dt class="field-label muted">Artist</dt>
						<dd class="break-words">{metadata?.artist || '—'}</dd>
					</div>

					<div>
						<dt class="field-label muted">Album</dt>
						<dd class="break-words">{metadata?.album || '—'}</dd>
					</div>

					<div>
						<dt class="field-label muted">Track</dt>
						<dd class="break-words">{metadata?.track || '—'}</dd>
					</div>

					<div>
						<dt class="field-label muted">Length</dt>
						<dd class="tabular-nums">{formatDuration(metadata?.duration)}</dd>
					</div>
				</dl>
			</div>
		{:else}
			<p class="empty-state">No track selected</p>
		{/if}
	</div>
</div>
