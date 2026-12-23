<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';
	import { afterNavigate } from '$app/navigation';
	import { page } from '$app/state';
	import ReelCarousel from '#lib/ReelCarousel.svelte';
	const day = $derived(page.url.pathname.replace(/^\//, ''));
	let { children } = $props();
	let root: HTMLDivElement;

	function observe() {
		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)');
		const watcher = new IntersectionObserver((entries) => {
			for (const { target, isIntersecting } of entries) {
				if (isIntersecting && target.getAttribute('data-in-view') === 'false' && !reduced.matches) {
					target.animate(
						[{ scale: 0.75, opacity: 0 }, { scale: 1, opacity: 1 }],
						{ duration: 800, delay: 100, easing: 'cubic-bezier(.215,.61,.355,1)', fill: 'backwards' }
					);
				}
				target.setAttribute('data-in-view', String(isIntersecting));
			}
		});
		root?.querySelectorAll('[data-appear]').forEach((n) => watcher.observe(n));
		return watcher;
	}
	onMount(() => {
		let watcher = observe();
		const variants = new MutationObserver(() => { watcher.disconnect(); watcher = observe(); });
		variants.observe(root, { childList: true, subtree: true });
		return () => { watcher.disconnect(); variants.disconnect(); };
	});
	afterNavigate(() => {
		if (window.location.hash === '#itinerary')
			document.getElementById('itinerary')?.scrollIntoView();
	});
	function onError(event: Event) {
		if (!(event.target instanceof HTMLImageElement)) return;
		const image = event.target;
		image.hidden = true;
		if (image.alt) {
			const fallback = document.createElement('span');
			fallback.className = 'absolute inset-0 grid place-items-center bg-[#fdf9f6] p-2 text-sm text-[#49493d]';
			fallback.textContent = image.alt;
			image.after(fallback);
		}
	}
</script>

<svelte:head><title>Jay &amp; Allyssa — Montreal Itinerary</title></svelte:head>

<div bind:this={root} class="min-h-screen overflow-x-clip bg-[#fdf9f6]" onerrorcapture={onError}>
	{@render children()}
	{#key day}<ReelCarousel {day} />{/key}
</div>
