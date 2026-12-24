<script lang="ts">
	import { onMount } from 'svelte';

	type Reel = { kind: 'reel'; id: string; title: string; handle: string; note?: string };
	type Collage = { kind: 'graphic'; title: string; place: string; src: string; stamp: string; credit?: string };
	type Card = Reel | Collage;

	const R = (id: string, title: string, handle: string, note?: string): Reel => ({ kind: 'reel', id, title, handle, note });
	const C = (title: string, place: string, file: string, stamp: string, credit?: string): Collage => ({ kind: 'graphic', title, place, src: `/assets/places/${file}.svg`, stamp, credit });
	// Photo cards are actual place photos found via image search, downloaded and
	// embedded locally (source page in credit). Cards follow each page's text order.

	const BY_DAY: Record<string, Card[]> = {
		// Dec 26 text: flight arrival 11:34pm, taxi downtown, Poutine La Banquise
		dec26: [
			R('DYwv9RpOL_7', 'La Banquise poutine tasting', '@joseph_video'),
			R('DVKJBy2ESLB', 'La Banquise poutine, in the snow', '@montrealonly'),
			C('La Banquise', 'Poutine La Banquise', 'la-banquise', 'DEC.26')
		],
		// Dec 27 text: brunch (Dandy, Crew Cafe), Rue Saint-Paul shopping, Old Port ferris wheel, AURA Basilica
		dec27: [
			C('Dandy pancakes', 'Trendy brunch', 'dandy', 'DEC.27'),
			R('DW2fsCZAUWi', 'Crew Collective and Cafe', '@_sudoutdoors_'),
			C('Crew Cafe', 'Crew Cafe', 'crew-cafe', 'DEC.27'),
			R('DeUnQDPOeTz', 'Vintage shopping, Old Montreal', '@sam.de.notre.dame'),
			C('Rue Saint-Paul', 'Designer shopping, Old Montreal', 'rue-saint-paul', 'DEC.27'),
			C('Grande Roue, Old Port', 'Ferris wheel after dark', 'grande-roue', 'DEC.27'),
			R('Dc3ZECkh1ra', 'AURA at Notre-Dame Basilica', '@angelikadtx', 'Planned')
		],
		// Dec 28 text: St-Viateur Bagel, Bernie Beigne donuts, Saint-Laurent vintage (Empire Exchange, Seconde)
		dec28: [
			R('DZAqitwBZPy', 'St-Viateur Bagel', '@joey_wellness'),
			C('St-Viateur Bagel', 'Mile End', 'st-viateur', 'DEC.28'),
			R('DWvHs30DotJ', 'Bernie Beigne donuts glazing', '@foodgressing'),
			C('Bernie Beigne donuts', 'Bernie Beigne', 'bernie-beigne', 'DEC.28'),
			R('DgVQSG8xkBd', 'Kapara Vintage, Saint-Laurent', '@kaparavintage'),
			C('Empire Exchange', 'Vintage, Boulevard Saint-Laurent', 'empire-exchange', 'DEC.28'),
			C('Boulevard Saint-Laurent', 'Vintage and local crawl', 'saint-laurent', 'DEC.28')
		],
		// Dec 29 text: VIA Rail to Quebec City, red door, La Buche, Dufferin Toboggan
		dec29: [
			R('DSp3pMnjor3', 'VIA Rail Montreal to Quebec City', '@boraozturk14'),
			C('VIA Rail in the snow', 'Montreal to Quebec City', 'via-rail', 'DEC.29', 'viarail.ca'),
			R('DeA3y5YAk3f', 'Petit-Champlain red door', '@foodtraveleisure'),
			C('The red door, Petit-Champlain', 'Old Town Quebec City', 'red-door', 'DEC.29', 'fodors.com'),
			R('DMsiF-suneJ', 'La Buche maple flavours', '@adventureswithcarli'),
			C('La Buche', 'Old Town Quebec City', 'la-buche', 'DEC.29', '2foodtrippers.com'),
			R('DhGWXbOyLWr', 'Dufferin Toboggan at dusk', '@explorewithanubhav'),
			C('Terrasse Dufferin toboggan', 'Quebec City', 'dufferin', 'DEC.29')
		],
		// Dec 30 text: Montmorency Falls cable car, Dog Sled, Ice Canoeing, Strom Spa, VIA back
		dec30: [
			R('DUOYbXTgY44', 'Montmorency Falls, frozen', '@canada'),
			C('Montmorency Falls cable car', 'Bigger than Niagara', 'montmorency', 'DEC.30', 'comejoinmyjourney.com'),
			R('DVIZSLmjeIZ', 'Dog sledding near Quebec City', '@anish.nkr'),
			C('Dog sled team', 'Dog Sled', 'dog-sled', 'DEC.30', 'experience.transat.com'),
			R('DV1x700ASBC', 'Ice canoeing, St. Lawrence', '@jade_chasseqc'),
			C('Ice canoeing', 'Ice Canoeing', 'ice-canoe', 'DEC.30', 'boboandchichi.com'),
			C('Strom Spa', 'Strom Spa', 'strom-spa', 'DEC.30', 'parcourscanada.com'),
			C('Tea ceremony with Jeremy', 'Visit family friend Jeremy', 'tea-ceremony', 'DEC.30', 'local-t.com')
		],
		// Dec 31 text: MBAM Chiharu Shiota, dinner and evening stroll Old Montreal
		dec31: [
			R('DdwMyl2ir7b', 'MBAM Chiharu Shiota exhibition', '@mbamtl'),
			C('Chiharu Shiota at MBAM', 'MBAM exhibition', 'mbam', 'DEC.31', 'mbam.qc.ca')
		],
		// Jan 1 text: Arthurs Nosh Bar brunch, Grand Marche de Noel, ferris wheel
		jan1: [
			R('DgDE8rgTiLK', "Arthur's Nosh Bar brunch", '@tastet.ca'),
			C("Arthur's Nosh Bar", 'Slow brunch', 'arthurs', 'JAN.01'),
			R('DfTIGY6ut0b', 'Grand Marche de Noel', '@zai.eats'),
			C('Grand Marche de Noel', 'Place des Festivals', 'grand-marche', 'JAN.01'),
			R('DPkg3MhDabw', 'Grande Roue ferris wheel', '@julia_tastes'),
			C('Grande Roue', 'Ferris wheel ride', 'jan1-roue', 'JAN.01')
		],
		// Jan 2 text: Atwater Market, Leche donuts, Bernice matcha, Estudio Niksen, Bota Bota spa
		jan2: [
			R('DbbDA1IRJV-', 'Atwater Market tour', '@placesinmtl'),
			C('Atwater Market', 'Saint-Henri morning', 'atwater', 'JAN.02'),
			R('DWcaAN_Ek5M', 'Leche Desserts tasting', '@marleeats_'),
			C('Leche donuts', 'Leche', 'leche', 'JAN.02'),
			C('Bernice matcha', 'Bernice', 'bernice', 'JAN.02'),
			R('DNhLN6OOFFW', 'Estudio Niksen store tour', '@mangiabeneboys'),
			C('Estudio Niksen', 'Saint-Henri shopping', 'niksen', 'JAN.02'),
			R('DXA0iSdjI8Y', 'Bota Bota winter spa day', '@bymonicahart'),
			C('Bota Bota spa', 'Bota Bota', 'bota-bota', 'JAN.02')
		],
		// Jan 3 text: 6:15am rush to airport, back to Calgary
		jan3: [
			R('DOQDw63jWO5', 'Montreal YUL to Calgary YYC', '@genevievecote_official'),
			C('Montreal airport departures', '6:15am rush to the airport', 'yul', 'JAN.03'),
			C('Back to Calgary', 'Home', 'yyc', 'JAN.03')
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
		{#if day === 'dec30'}
			<p class="day-note">Also today: visit family friend Jeremy for a tea ceremony</p>
		{/if}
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
						<div class="destination">
							<img src={card.src} alt={`Photo of ${card.title}, ${card.place}`} />
						</div>
						<div class="reel-meta">
							<p class="reel-title">{card.title}<span class="reel-note">Photo</span></p>
							<p class="reel-handle">{card.place} &middot; {card.stamp}{#if card.credit} &middot; photo: {card.credit}{/if}</p>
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

	.day-note {
		font-family: 'Casual Human:Regular', cursive;
		color: #f85452;
		font-size: clamp(28px, 5vw, 44px);
		line-height: 1.2;
		margin: 0 0 24px;
	}
	.destination { height: 480px; overflow: hidden; background: #fdf9f6; }
	.destination img { width: 100%; height: 100%; object-fit: cover; display: block; }
</style>
