<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="min-h-screen">
	<div
		class="mx-auto flex min-h-screen max-w-7xl flex-col items-center justify-start px-4 py-6 sm:px-8 sm:py-10"
	>
		{@render children?.()}
	</div>
</div>
