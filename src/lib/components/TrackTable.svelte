<script lang="ts">
	import { parseBlob } from 'music-metadata';

	interface TrackData {
		file: File;
		fileName: string;
		title?: string;
		artist?: string;
		album?: string;
		track?: number;
		duration?: number;
		isLoading: boolean;
		error?: string;
	}

	interface TrackTableProps {
		tracks: { file: File; fileName: string }[];
		onTrackSelect?: (file: File, fileName: string) => void;
		currentFileName?: string | null;
		getNextTrack?: (wrap?: boolean) => { file: File; fileName: string } | null;
		getPreviousTrack?: (wrap?: boolean) => { file: File; fileName: string } | null;
	}

	let {
		tracks = [],
		onTrackSelect,
		currentFileName = null,
		getNextTrack = $bindable(),
		getPreviousTrack = $bindable()
	}: TrackTableProps = $props();

	const columns = [
		{ key: 'track', label: '#', name: 'track number' },
		{ key: 'title', label: 'Title', name: 'title' },
		{ key: 'artist', label: 'Artist', name: 'artist' },
		{ key: 'duration', label: 'Length', name: 'length' }
	] as const;

	let trackData = $state<TrackData[]>([]);
	let sortColumn = $state<'track' | 'title' | 'artist' | 'duration'>('track');
	let sortDirection = $state<'asc' | 'desc'>('asc');

	// Extract metadata when tracks change
	$effect(() => {
		let active = true;
		const selectedTracks = tracks;
		if (selectedTracks.length > 0) {
			void extractAllMetadata(selectedTracks, () => active);
		} else {
			trackData = [];
		}
		return () => {
			active = false;
		};
	});

	// Expose sorted track sequence to parent
	$effect(() => {
		getNextTrack = (wrap = false) => getNextTrackInSequence(wrap);
		getPreviousTrack = (wrap = false) => getPreviousTrackInSequence(wrap);
	});

	async function extractAllMetadata(
		selectedTracks: { file: File; fileName: string }[],
		isActive: () => boolean
	) {
		const newTrackData: TrackData[] = selectedTracks.map((track) => ({
			file: track.file,
			fileName: track.fileName,
			isLoading: true
		}));

		// Set loading state once
		trackData = newTrackData;

		// Process all tracks into final array
		const finalTrackData: TrackData[] = [];

		for (const track of selectedTracks) {
			if (!isActive()) return;
			const trackInfo: TrackData = {
				file: track.file,
				fileName: track.fileName,
				isLoading: false
			};

			try {
				const metadata = await parseBlob(track.file, { skipCovers: true });
				trackInfo.title = metadata.common.title || track.fileName.replace('.mp3', '');
				trackInfo.artist = metadata.common.artist;
				trackInfo.album = metadata.common.album;
				trackInfo.track = metadata.common.track?.no || undefined;
				trackInfo.duration = metadata.format.duration;
			} catch {
				trackInfo.title = track.fileName.replace('.mp3', '');
				trackInfo.error = 'Track details unavailable';
			}

			finalTrackData.push(trackInfo);
		}

		if (isActive()) {
			trackData = finalTrackData;
		}
	}

	function handleSort(column: 'track' | 'title' | 'artist' | 'duration') {
		if (sortColumn === column) {
			sortDirection = sortDirection === 'asc' ? 'desc' : 'asc';
		} else {
			sortColumn = column;
			sortDirection = 'asc';
		}
	}

	function formatDuration(seconds?: number): string {
		if (!seconds) return '--:--';
		const mins = Math.floor(seconds / 60);
		const secs = Math.floor(seconds % 60);
		return `${mins}:${secs.toString().padStart(2, '0')}`;
	}

	function getSortedTracks(): TrackData[] {
		return [...trackData].sort((a, b) => {
			let aValue: string | number | undefined;
			let bValue: string | number | undefined;

			switch (sortColumn) {
				case 'track':
					aValue = a.track || 999;
					bValue = b.track || 999;
					break;
				case 'title':
					aValue = a.title?.toLowerCase() || '';
					bValue = b.title?.toLowerCase() || '';
					break;
				case 'artist':
					aValue = a.artist?.toLowerCase() || '';
					bValue = b.artist?.toLowerCase() || '';
					break;
				case 'duration':
					aValue = a.duration || 0;
					bValue = b.duration || 0;
					break;
			}

			if (typeof aValue === 'string' && typeof bValue === 'string') {
				return sortDirection === 'asc'
					? aValue.localeCompare(bValue)
					: bValue.localeCompare(aValue);
			} else if (typeof aValue === 'number' && typeof bValue === 'number') {
				return sortDirection === 'asc' ? aValue - bValue : bValue - aValue;
			}

			return 0;
		});
	}

	function handleTrackClick(track: TrackData) {
		onTrackSelect?.(track.file, track.fileName);
	}

	function getNextTrackInSequence(wrap = false): { file: File; fileName: string } | null {
		const sortedTracks = getSortedTracks();
		const currentIndex = sortedTracks.findIndex((track) => track.fileName === currentFileName);
		if (currentIndex === -1) return null;
		const nextTrack = sortedTracks[currentIndex + 1] || (wrap ? sortedTracks[0] : undefined);
		return nextTrack ? { file: nextTrack.file, fileName: nextTrack.fileName } : null;
	}

	function getPreviousTrackInSequence(wrap = false): { file: File; fileName: string } | null {
		const sortedTracks = getSortedTracks();
		const currentIndex = sortedTracks.findIndex((track) => track.fileName === currentFileName);
		if (currentIndex === -1) return null;
		const previousTrack =
			sortedTracks[currentIndex - 1] || (wrap ? sortedTracks[sortedTracks.length - 1] : undefined);
		return previousTrack ? { file: previousTrack.file, fileName: previousTrack.fileName } : null;
	}

	function getSortIcon(column: 'track' | 'title' | 'artist' | 'duration'): string {
		if (sortColumn !== column) return '↕';
		return sortDirection === 'asc' ? '↑' : '↓';
	}
</script>

<div class="flex h-full w-full flex-col gap-2">
	<section
		class="subpanel flex min-h-0 flex-1 flex-col overflow-hidden"
		aria-labelledby="tracks-heading"
	>
		<div class="border-theme border-b p-3">
			<h3 id="tracks-heading" class="subpanel-title">Tracks</h3>
		</div>
		{#if trackData.length === 0}
			<p class="empty-state">No MP3 files</p>
		{:else}
			<div class="min-h-0 flex-1 overflow-auto">
				<table class="w-full table-fixed text-left text-sm">
					<caption class="sr-only">Tracks in the selected folder</caption>
					<thead class="border-theme border-b">
						<tr>
							{#each columns as column (column.key)}
								<th
									class="px-3 py-3 font-medium whitespace-nowrap {column.key === 'artist'
										? 'hidden w-1/3 sm:table-cell'
										: column.key === 'track'
											? 'w-14'
											: column.key === 'duration'
												? 'w-24'
												: ''} {column.key === 'duration' ? 'text-right' : 'text-left'}"
									aria-sort={sortColumn === column.key
										? sortDirection === 'asc'
											? 'ascending'
											: 'descending'
										: 'none'}
								>
									<button
										class="inline-flex items-center gap-1"
										onclick={() => handleSort(column.key)}
										aria-label={'Sort by ' + column.name}
										type="button"
									>
										{column.label}<span class="muted" aria-hidden="true"
											>{getSortIcon(column.key)}</span
										>
									</button>
								</th>
							{/each}
						</tr>
					</thead>
					<tbody>
						{#each getSortedTracks() as track (track.fileName)}
							<tr
								class="border-theme interactive-row cursor-pointer border-b last:border-b-0 {currentFileName ===
								track.fileName
									? 'is-selected'
									: ''}"
								onclick={() => handleTrackClick(track)}
							>
								<td class="px-3 py-3 align-top whitespace-nowrap tabular-nums">
									{#if track.isLoading}
										<div class="skeleton h-4 w-6 animate-pulse"></div>
									{:else}
										{track.track || '—'}
									{/if}
								</td>
								<td class="px-3 py-3 align-top">
									<button
										type="button"
										class="w-full text-left font-medium break-words"
										aria-label={'Play ' + (track.title || track.fileName)}
										aria-current={currentFileName === track.fileName ? 'true' : undefined}
										onclick={(event) => {
											event.stopPropagation();
											handleTrackClick(track);
										}}
									>
										{track.title || track.fileName.replace(/\.mp3$/i, '')}
									</button>
									{#if !track.isLoading}
										<div class="helper-text break-words sm:hidden">{track.artist || '—'}</div>
									{/if}
									{#if currentFileName === track.fileName}
										<span class="helper-text block">Current track</span>
									{/if}
									{#if track.error}
										<p class="helper-text mt-1">{track.error}</p>
									{/if}
								</td>
								<td class="hidden px-3 py-3 align-top sm:table-cell">
									{#if track.isLoading}
										<div class="skeleton h-4 w-16 animate-pulse"></div>
									{:else}
										<div class="break-words">{track.artist || '—'}</div>
									{/if}
								</td>
								<td class="px-3 py-3 text-right align-top whitespace-nowrap tabular-nums">
									{#if track.isLoading}
										<div class="skeleton ml-auto h-4 w-10 animate-pulse"></div>
									{:else}
										{formatDuration(track.duration)}
									{/if}
								</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
		{/if}
	</section>
	{#if trackData.length > 0}
		<div class="helper-text flex flex-wrap items-center justify-between gap-2" role="status">
			<span
				>{trackData.filter((track) => !track.isLoading).length} of {trackData.length} tracks loaded</span
			>
			{#if trackData.some((track) => track.isLoading)}
				<span>Reading track details</span>
			{/if}
		</div>
	{/if}
</div>
