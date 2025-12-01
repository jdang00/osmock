<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import MainHeader from '$lib/components/MainHeader.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<MainHeader />

<main class="min-h-screen bg-slate-50">
	{@render children()}
</main>
