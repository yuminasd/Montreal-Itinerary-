<script lang="ts">
	import { onMount } from 'svelte';

	type Reel = { id: string; title: string; handle: string; note?: string };

	const REELS: Record<string, Reel> = {
		aura: { id: 'Dc3ZECkh1ra', title: 'AURA at Notre-Dame Basilica', handle: '@angelikadtx', note: 'Planned' },
		petitDep: { id: 'DfYI1jjPnHR', title: 'Le Petit Dep', handle: '@toronto.sisters' },
		bagel: { id: 'DZAqitwBZPy', title: 'St-Viateur Bagel', handle: '@joey_wellness' },
		petitChamplain: { id: 'DeA3y5YAk3f', title: 'Petit-Champlain, Quebec City', handle: '@foodtraveleisure' },
		toboggan: { id: 'DhGWXbOyLWr', title: 'Terrasse Dufferin toboggan', handle: '@explorewithanubhav' },
		wheel: { id: 'DPkg3MhDabw', title: 'Grande Roue de Montreal', handle: '@julia_tastes', note: 'Booked' },
		marche: { id: 'DfTIGY6ut0b', title: 'Grand Marche de Noel', handle: '@zai.eats' },
		atwater: { id: 'Dg_AnKDxcJS', title: 'Atwater Market, Saint-Henri', handle: '@emilierossignolarts' }
	};

	const BY_DAY: Record<string, string[]> = {
		dec26: ['wheel', 'petitDep', 'aura'],
		dec27: ['aura', 'wheel', 'petitDep'],
		dec28: ['bagel', 'petitDep', 'aura'],
		dec29: ['petitChamplain', 'toboggan'],
		dec30: ['toboggan', 'petitChamplain'],
		dec31: ['wheel', 'marche', 'aura'],
		jan1: ['marche', 'wheel'],
		jan2: ['atwater', 'bagel'],
		jan3: ['wheel', 'petitChamplain', 'atwater']
	};

	let { day }: { day: string } = $props();
	const reels = (BY_DAY[day] ?? []).map((k) => REELS[k]);
	let playing = $state<string | null>(null);
	let track: HTMLDivElement;
	let root: HTMLElement;

	// Day pages are generated markup with the footer inside; move the
	// carousel to just before the footer so it sits after Back/Next.
	onMount(() => {
		// Breakpoint variants re-render after mount, so keep re-placing
		// the carousel before the (current) footer until it sticks.
		const place = () => {
			const footer = document.querySelector('footer');
			if (footer && root && !(root.compareDocumentPosition(footer) & Node.DOCUMENT_POSITION_FOLLOWING))
				footer.before(root);
		};
		place();
		const watcher = new MutationObserver(place);
		watcher.observe(document.body, { childList: true, subtree: true });
		const stop = setTimeout(() => watcher.disconnect(), 4000);
		return () => { watcher.disconnect(); clearTimeout(stop); };
	});

	function scrollByCard(dir: number) {
		track?.scrollBy({ left: dir * 340, behavior: 'smooth' });
	}
</script>

{#if reels.length}
	<section bind:this={root} class="reel-carousel" aria-label="Reels for this day">
		<div class="reel-head">
			<h2>Reels for this day</h2>
			<div class="reel-nav">
				<button type="button" aria-label="Previous reel" onclick={() => scrollByCard(-1)}>&larr;</button>
				<button type="button" aria-label="Next reel" onclick={() => scrollByCard(1)}>&rarr;</button>
			</div>
		</div>
		<div class="reel-track" bind:this={track}>
			{#each reels as reel (reel.id)}
				<article class="reel-card">
					{#if playing === reel.id}
						<iframe
							title={reel.title}
							src={`https://www.instagram.com/reel/${reel.id}/embed/`}
							loading="lazy"
							allowfullscreen
							scrolling="no"
						></iframe>
					{:else}
						<button type="button" class="reel-poster" onclick={() => (playing = reel.id)}>
							<span class="reel-play" aria-hidden="true"><svg viewBox="0 0 24 24" width="30" height="30"><path d="M7 4 L20 12 L7 20 Z" fill="#f85452"/></svg></span>
							<span class="reel-poster-title">{reel.title}</span>
							<span class="reel-poster-hint">Tap to play</span>
						</button>
					{/if}
					<div class="reel-meta">
						<p class="reel-title">
							{reel.title}
							{#if reel.note}<span class="reel-note">{reel.note}</span>{/if}
						</p>
						<p class="reel-handle">
							{reel.handle} &middot;
							<a href={`https://www.instagram.com/reel/${reel.id}/`} target="_blank" rel="noreferrer">
								Open in Instagram
							</a>
						</p>
					</div>
				</article>
			{/each}
		</div>
	</section>
{/if}

<style>
	.reel-carousel {
		width: 100%;
		max-width: 1260px;
		margin: 0 auto;
		padding: 48px 10px 8px;
		box-sizing: border-box;
	}
	.reel-head {
		display: flex;
		align-items: end;
		justify-content: space-between;
		gap: 16px;
		border-top: 2px solid #f85452;
		padding-top: 20px;
		margin-bottom: 20px;
	}
	.reel-head h2 {
		font-family: 'cinema sunday:Regular', Georgia, serif;
		color: #f85452;
		font-size: clamp(32px, 6vw, 56px);
		line-height: 1.1;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		margin: 0;
	}
	.reel-nav {
		display: flex;
		gap: 8px;
	}
	.reel-nav button {
		width: 44px;
		height: 44px;
		border: 2px solid #f85452;
		background: #fdf9f6;
		color: #f85452;
		font-size: 20px;
		cursor: pointer;
	}
	.reel-nav button:hover {
		background: #f85452;
		color: #fdf9f6;
	}
	.reel-track {
		display: flex;
		gap: 20px;
		overflow-x: auto;
		scroll-snap-type: x mandatory;
		padding-bottom: 16px;
		-webkit-overflow-scrolling: touch;
	}
	.reel-card {
		flex: 0 0 min(320px, 82vw);
		scroll-snap-align: start;
		background: #fffdf9;
		border: 2px dashed #f85452;
		padding: 12px;
		box-sizing: border-box;
	}
	.reel-card iframe {
		width: 100%;
		height: 480px;
		border: 0;
		display: block;
		background: #fdf9f6;
	}
	.reel-poster {
		width: 100%;
		height: 480px;
		border: 0;
		cursor: pointer;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 18px;
		padding: 24px;
		box-sizing: border-box;
		background:
			repeating-linear-gradient(-45deg, rgba(248, 84, 82, 0.08) 0 12px, transparent 12px 24px),
			#fdf9f6;
		color: #f85452;
		text-align: center;
	}
	.reel-play {
		width: 72px;
		height: 72px;
		border-radius: 9999px;
		border: 3px solid #f85452;
		display: grid;
		place-items: center;
		font-size: 28px;
		padding-left: 5px;
		box-sizing: border-box;
	}
	.reel-poster-title {
		font-family: 'Casual Human:Regular', cursive;
		font-size: 34px;
		line-height: 1.15;
	}
	.reel-poster-hint,
	.reel-handle {
		font-family: 'Fragment Mono:Regular', monospace;
		font-size: 13px;
		text-transform: uppercase;
		letter-spacing: -0.02em;
	}
	.reel-meta {
		padding: 14px 4px 4px;
		color: #49493d;
	}
	.reel-title {
		font-family: 'Fragment Mono:Regular', monospace;
		font-size: 16px;
		margin: 0 0 6px;
	}
	.reel-note {
		color: #fdf9f6;
		background: #f85452;
		padding: 2px 8px;
		margin-left: 8px;
		font-size: 12px;
		text-transform: uppercase;
		white-space: nowrap;
	}
	.reel-handle {
		margin: 0;
		color: #f85452;
	}
	.reel-handle a {
		color: inherit;
	}
</style>
