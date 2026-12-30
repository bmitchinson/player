<script lang="ts">
	interface FolderItem {
		path: string;
		name: string;
		depth: number;
		isSelected: boolean;
	}

	interface FolderSidebarProps {
		folders: FolderItem[];
		onFolderSelect?: (folderPath: string) => void;
		selectedFolder?: string | null;
	}

	let { folders = [], onFolderSelect, selectedFolder = null }: FolderSidebarProps = $props();

	function handleFolderClick(folder: FolderItem) {
		onFolderSelect?.(folder.path);
	}

	function getFolderIcon(depth: number): string {
		if (depth === 0) return '📁';
		return '📂';
	}
</script>

<section
	class="subpanel flex h-full w-full flex-col overflow-hidden"
	aria-labelledby="folders-heading"
>
	<div class="border-theme border-b p-3">
		<h3 id="folders-heading" class="subpanel-title">Folders</h3>
	</div>

	{#if folders.length === 0}
		<div class="empty-state flex-1">
			<p>No folders available</p>
		</div>
	{:else}
		<div class="flex-1 overflow-y-auto">
			{#each folders as folder (folder.path)}
				<button
					class="interactive-row flex min-h-10 w-full items-center gap-2 py-2 pr-3 text-left text-sm {selectedFolder ===
					folder.path
						? 'is-selected'
						: ''}"
					aria-current={selectedFolder === folder.path ? 'true' : undefined}
					style="padding-left: {folder.depth * 12 + 12}px"
					onclick={() => handleFolderClick(folder)}
					type="button"
				>
					<span aria-hidden="true">{getFolderIcon(folder.depth)}</span>
					<span class="min-w-0 flex-1 break-words">{folder.name}</span>
					{#if selectedFolder === folder.path}
						<span aria-hidden="true">●</span>
					{/if}
				</button>
			{/each}
		</div>
	{/if}
</section>
