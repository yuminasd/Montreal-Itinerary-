<script lang="ts">
	import { onMount } from 'svelte';

	type Reel = { kind: 'reel'; id: string; title: string; handle: string; note?: string };
	type Collage = { kind: 'collage'; title: string; spots: string[]; stamp: string };
	type Card = Reel | Collage;

	const R = (id: string, title: string, handle: string, note?: string): Reel => ({ kind: 'reel', id, title, handle, note });
	const C = (title: string, stamp: string, spots: string[]): Collage => ({ kind: 'collage', title, stamp, spots });

	const BY_DAY: Record<string, Card[]> = {
		dec26: [
			R('DTva86KDvbA', 'Snowfall in the Plateau', '@abedabroad'),
			C('Arrival night', 'DEC.26', ['Land late, taxi to the Plateau', 'Keypad check-in', 'First poutine if we are still standing']),
			R('DfYI1jjPnHR', 'Le Petit Dep', '@toronto.sisters')
		],
		dec27: [
			R('Dc3ZECkh1ra', 'AURA at Notre-Dame Basilica', '@angelikadtx', 'Planned'),
			R('DE-c6vCqVB6', 'Snowy Old Port postcard', '@canada'),
			C('Old Montreal day', 'DEC.27', ['Notre-Dame Basilica', 'Old Port + Grande Roue', 'Le Petit Dep, roam for food'])
		],
		dec28: [
			R('DZAqitwBZPy', 'St-Viateur Bagel', '@joey_wellness'),
			R('DgVQSG8xkBd', 'Kapara Vintage, Saint-Laurent', '@kaparavintage'),
			C('Plateau + thrifting', 'DEC.28', ['Bagels in Mile End', 'Saint-Laurent vintage', 'Snow day, short hops'])
		],
		dec29: [
			R('DeA3y5YAk3f', 'Petit-Champlain, Quebec City', '@foodtraveleisure'),
			C('Quebec City overnight', 'DEC.29', ['Early train in', 'Petit-Champlain red door', 'Maple dessert, Saint-Roch night'])
		],
		dec30: [
			R('DhGWXbOyLWr', 'Terrasse Dufferin toboggan', '@explorewithanubhav'),
			C('Quebec City, round two', 'DEC.30', ['Toboggan run', 'Place D\'Youville skating', 'Evening train back'])
		],
		dec31: [
			R('DPkg3MhDabw', 'Grande Roue de Montreal', '@julia_tastes', 'Booked'),
			R('DSaIEI1DIWe', 'Montreal, winter edition', '@montrealtravelers'),
			C('New Year\'s Eve', 'DEC.31', ['MMFA afternoon', 'Eat early, roam', 'Midnight outside, warmest layer'])
		],
		jan1: [
			R('DfTIGY6ut0b', 'Grand Marche de Noel', '@zai.eats'),
			C('New Year\'s Day', 'JAN.01', ['Slow morning', 'Grand Marche 3-10pm', 'Ferris wheel lights'])
		],
		jan2: [
			R('Dg_AnKDxcJS', 'Atwater Market, Saint-Henri', '@emilierossignolarts'),
			C('Saint-Henri day', 'JAN.02', ['Atwater Market', 'Studio Niksen', 'Canal-side wander'])
		],
		jan3: [
			C('Home day', 'JAN.03', ['One last quick sleep', 'Morning flight home', 'Montreal, parfait']),
			R('DTva86KDvbA', 'Snowfall in the Plateau', '@abedabroad')
		]
	};

	let { day }: { day: string } = $props();
	const cards = BY_DAY[day] ?? [];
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

{#if cards.length}
	<section bind:this={root} class="reel-carousel" aria-label="Reels for this day">
		<div class="reel-head">
			<h2>Preview this day</h2>
			<div class="reel-nav">
				<button type="button" aria-label="Previous reel" onclick={() => scrollByCard(-1)}>&larr;</button>
				<button type="button" aria-label="Next reel" onclick={() => scrollByCard(1)}>&rarr;</button>
			</div>
		</div>
		<div class="reel-track" bind:this={track}>
			{#each cards as card (card.kind === 'reel' ? card.id + card.title : card.title)}
				<article class="reel-card">
					{#if card.kind === 'reel'}
						{#if playing === card.id}
							<iframe title={card.title} src={`https://www.instagram.com/reel/${card.id}/embed/`} loading="lazy" allowfullscreen scrolling="no"></iframe>
						{:else}
							<button type="button" class="reel-poster" onclick={() => (playing = card.id)}>
								<span class="reel-play" aria-hidden="true"><svg viewBox="0 0 24 24" width="30" height="30"><path d="M7 4 L20 12 L7 20 Z" fill="#f85452"/></svg></span>
								<span class="reel-poster-title">{card.title}</span>
								<span class="reel-poster-hint">Tap to play</span>
							</button>
						{/if}
						<div class="reel-meta">
							<p class="reel-title">{card.title}{#if card.note}<span class="reel-note">{card.note}</span>{/if}</p>
							<p class="reel-handle">{card.handle} &middot; <a href={`https://www.instagram.com/reel/${card.id}/`} target="_blank" rel="noreferrer">Open in Instagram</a></p>
						</div>
					{:else}
						<div class="collage" aria-label={`Preview collage: ${card.title}`}>
							<img class="collage-main" src="/assets/18a3c4a09210ac9419761b4f4987500637eb1bd3.png" alt="" />
							<img class="collage-photo" src="/assets/baa7527a862cff03003b16ac99bafb10d321b6ab.png" alt="Jay and Allyssa" />
							<img class="collage-stamp" src="/assets/446747ae0add701d60bc5b2c879f3add6d06e306.png" alt="" />
							<span class="collage-date">{card.stamp}</span>
							<div class="collage-text">
								<p class="collage-title">{card.title}</p>
								<ul>{#each card.spots as spot}<li>{spot}</li>{/each}</ul>
							</div>
						</div>
						<div class="reel-meta">
							<p class="reel-title">{card.title}<span class="reel-note">Preview</span></p>
							<p class="reel-handle">Jay &amp; Allyssa &middot; {card.stamp}</p>
						</div>
					{/if}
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

	.collage { position: relative; height: 480px; overflow: hidden; background: #fdf9f6; }
	.collage-main { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: .9; }
	.collage-photo { position: absolute; right: 14px; top: 52px; width: 46%; aspect-ratio: 4/3; object-fit: cover; border: 6px solid #fffdf9; transform: rotate(4deg); box-shadow: 0 8px 24px rgba(73,73,61,.25); }
	.collage-stamp { position: absolute; left: 12px; top: 14px; width: 92px; transform: rotate(-7deg); }
	.collage-date { position: absolute; right: 14px; top: 14px; font-family: 'Fragment Mono:Regular', monospace; background: #f85452; color: #fdf9f6; padding: 4px 10px; font-size: 13px; letter-spacing: .08em; }
	.collage-text { position: absolute; left: 14px; right: 14px; bottom: 14px; background: rgba(253,249,246,.94); border: 2px dashed #f85452; padding: 14px 16px; }
	.collage-title { font-family: 'Casual Human:Regular', cursive; color: #f85452; font-size: 34px; line-height: 1.1; margin: 0 0 8px; }
	.collage-text ul { margin: 0; padding-left: 18px; font-family: 'Fragment Mono:Regular', monospace; font-size: 13px; line-height: 1.55; color: #49493d; text-transform: uppercase; }
</style>
