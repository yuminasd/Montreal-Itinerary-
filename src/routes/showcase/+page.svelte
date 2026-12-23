<script lang="ts">
	// Parent-safe story version of the trip, in the site's existing design
	// language (cream #fdf9f6, red #f85452, cinema sunday display,
	// Casual Human handwriting, Fragment Mono labels, stamp cards).
	// No costs, booking references, or exact addresses.
	type Reel = { id: string; label: string };
	type Day = {
		n: number;
		date: string;
		title: string;
		stamp: string;
		color: string;
		status: string;
		body: string;
		spots: string[];
		reels?: Reel[];
	};
	const days: Day[] = [
		{ n: 1, date: 'Sat Dec 26', title: 'We arrive', stamp: 'POUTINE', color: '#f85452', status: 'Booked · flights + stay',
			body: 'We land in Montreal at night, get to our place in the Plateau, and sleep. Very exciting start, I know.',
			spots: ['Evening flight Calgary → Montreal', 'Check in, Plateau', 'Sleep'] },
		{ n: 2, date: 'Sun Dec 27', title: 'Old Montreal', stamp: 'CATHEDRAL', color: '#c2187a', status: 'Planned · AURA not booked yet',
			body: 'Cobblestone streets, the Old Port, and hopefully the AURA light show inside Notre-Dame Basilica. That is the one I am most excited to show her. (AURA dates are flexible — an evening later in the week works too.)',
			spots: ['Old Montreal + Old Port', 'Notre-Dame Basilica', 'AURA light show (planned)'],
			reels: [{ id: 'Dc3ZECkh1ra', label: 'AURA at Notre-Dame' }] },
		{ n: 3, date: 'Mon Dec 28', title: 'Eating through the Plateau', stamp: 'Bagel', color: '#2b6cb0', status: 'Planned · roam for food',
			body: 'Le Petit Dep for coffee, St-Viateur for bagels, and thrifting and shopping on Saint-Laurent. This is the romantic date activity portion. Mostly eating.',
			spots: ['Le Petit Dep', 'St-Viateur Bagel', 'Saint-Laurent thrifting', 'La Banquise poutine'],
			reels: [ { id: 'DfYI1jjPnHR', label: 'Le Petit Dep' }, { id: 'DZAqitwBZPy', label: 'St-Viateur Bagel' } ] },
		{ n: 4, date: 'Tue Dec 29', title: 'Quebec City', stamp: 'Castle', color: '#f85452', status: 'Booked · train + overnight stay',
			body: 'We take the train in the morning and stay overnight. Petit-Champlain at Christmas looks like a snow globe — and maple syrup dessert, obviously.',
			spots: ['Morning train to Quebec City', 'Petit-Champlain', 'Maple dessert', 'Overnight in Saint-Roch'],
			reels: [{ id: 'DeA3y5YAk3f', label: 'Petit-Champlain at Christmas' }] },
		{ n: 5, date: 'Wed Dec 30', title: 'Quebec City, part two', stamp: 'SLIDE', color: '#d69e00', status: 'Booked · evening train back',
			body: 'The toboggan slide on the Dufferin Terrace. Yes, it is exactly as cold and as fun as it looks. Then the train back to Montreal that evening.',
			spots: ['Terrasse Dufferin toboggan', 'Old Quebec wandering', 'Evening train to Montreal'],
			reels: [{ id: 'DhGWXbOyLWr', label: 'Dufferin Terrace toboggan' }] },
		{ n: 6, date: 'Thu Dec 31', title: "New Year's Eve", stamp: 'THREADS', color: '#222222', status: 'Booked · Ferris wheel + museum',
			body: 'The art museum in the afternoon, the Grande Roue Ferris wheel, then we roam the streets for food and count down to midnight outside with everyone else.',
			spots: ['MMFA art museum', 'Grande Roue (booked)', 'Roam for food', 'Midnight outdoors, Grand Minuit'],
			reels: [{ id: 'DPkg3MhDabw', label: 'Grande Roue' }] },
		{ n: 7, date: 'Fri Jan 1', title: "New Year's Day", stamp: 'WHEEL', color: '#e56aa0', status: 'Planned · slow morning',
			body: 'Slow morning, then the Grand Marché de Noël — Christmas market, lights, snacks. A proper first day of the year.',
			spots: ['Slow morning', 'Grand Marché de Noël, afternoon into evening'],
			reels: [{ id: 'DfTIGY6ut0b', label: 'Grand Marché de Noël' }] },
		{ n: 8, date: 'Sat Jan 2', title: 'Saint-Henri', stamp: 'MARKET', color: '#2b6cb0', status: 'Planned · last full day',
			body: 'Atwater Market, more good food, last bit of shopping, and one last nice walk before we fly home the next morning.',
			spots: ['Atwater Market', 'Saint-Henri shops', 'Last walk'],
			reels: [{ id: 'Dg_AnKDxcJS', label: 'Atwater Market' }] }
	];
	let open = $state<Record<string, boolean>>({});
</script>

<svelte:head><title>Our Trip — Jay &amp; Allyssa</title></svelte:head>

<main>
	<header>
		<a class="back" href="/">← Stamps</a>
		<p class="hand">JAY &amp; ALLYSSA</p>
		<p class="mono">DEC 26 – JAN 03 · 9 DAYS · MONTREAL + QUEBEC CITY</p>
	</header>

	<section class="hero">
		<h1>Bonjour,<br />je m'appelle<br />Jia-Gang.</h1>
		<p class="lede">
			As we all know, Allyssa has been working really hard studying and working. I felt really
			bad playing video games while she was working so hard. So she suggested I plan a vacation
			itinerary, since she's off for winter break.
		</p>
	</section>

	<section class="options">
		<p class="mono red">THE OPTIONS</p>
		<div class="chips">
			<span>Chicago</span><span>Vancouver</span><span>Seattle</span><span>Orlando</span>
			<span class="picked">Montreal ✓</span>
		</div>
		<p>
			We went through many options and eventually settled on Montreal. Why? Because when you
			think of Christmas adventures, Montreal is the perfect place.
		</p>
		<p>
			So we're going on a magical one-week vacation. Shopping, eating good food, and many, many
			romantic date activities — for all the months we missed out on.
		</p>
	</section>

	{#each days as d (d.n)}
		<article class="day">
			<div class="stamp" style="--c:{d.color}">
				<span class="num">{String(d.n).padStart(2, '0')}</span>
				<span class="word">{d.stamp}</span>
				<span class="sdate">{d.date}</span>
			</div>
			<div class="daybody">
				<p class="mono red">DAY {d.n} · {d.date.toUpperCase()}</p>
				<h2>{d.title}</h2>
				<p class="status">{d.status}</p>
				<p>{d.body}</p>
				<ul>
					{#each d.spots as s (s)}<li>{s}</li>{/each}
				</ul>
				{#if d.reels}
					<div class="reels">
						{#each d.reels as r (r.id)}
							<div class="reel">
								{#if open[r.id]}
									<iframe
										src="https://www.instagram.com/reel/{r.id}/embed"
										title={r.label}
										loading="lazy"
										allowfullscreen
									></iframe>
								{:else}
									<button onclick={() => (open[r.id] = true)}>
										<span class="play">▶</span>
										<span>{r.label}</span>
										<small>tap to play reel</small>
									</button>
								{/if}
								<a href="https://www.instagram.com/reel/{r.id}/" target="_blank" rel="noreferrer">
									Open in Instagram ↗
								</a>
							</div>
						{/each}
					</div>
				{/if}
			</div>
		</article>
	{/each}

	<section class="finale">
		<p>
			And that's the trip. One week, two cities, a lot of bagels, and Allyssa finally gets a
			break. We fly home Sunday morning, Jan 3.
		</p>
		<p class="parfait">Parfait.</p>
		<p class="mono">JAY &amp; ALLYSSA · 2026–2027</p>
	</section>
</main>

<style>
	main { max-width: 1100px; margin: 0 auto; padding: 24px 20px 80px; color: #222; background: #fdf9f6; }
	header { display: flex; flex-wrap: wrap; gap: 12px 24px; align-items: baseline; justify-content: space-between; border-bottom: 2px solid #f85452; padding-bottom: 16px; }
	.back { font-family: 'Fragment Mono:Regular', monospace; color: #f85452; text-decoration: none; }
	.hand { font-family: 'Casual Human:Regular', cursive; font-size: 44px; color: #f85452; margin: 0; line-height: 1; }
	.mono { font-family: 'Fragment Mono:Regular', monospace; font-size: 13px; letter-spacing: .04em; text-transform: uppercase; }
	.red { color: #f85452; }
	.hero h1 { font-family: 'cinema sunday:Regular', Georgia, serif; font-weight: 400; text-transform: uppercase; letter-spacing: .06em; color: #f85452; font-size: clamp(56px, 11vw, 130px); line-height: 1.05; margin: 48px 0 24px; }
	.lede, .options p, .finale p { font-size: clamp(17px, 2.4vw, 21px); line-height: 1.6; max-width: 720px; }
	.options { margin: 56px 0; }
	.chips { display: flex; flex-wrap: wrap; gap: 10px; margin: 16px 0 24px; }
	.chips span { font-family: 'Fragment Mono:Regular', monospace; border: 2px dashed #f85452; padding: 8px 14px; border-radius: 999px; color: #888; text-decoration: line-through; }
	.chips .picked { background: #f85452; color: #fff; border-style: solid; text-decoration: none; }
	.day { display: grid; grid-template-columns: 190px 1fr; gap: 28px; padding: 40px 0; border-top: 2px dashed #f2b8b5; }
	.stamp { --c: #f85452; background: var(--c); color: #fdf9f6; aspect-ratio: 3/4; display: flex; flex-direction: column; justify-content: space-between; padding: 16px; border: 6px dashed #fdf9f6; outline: 2px solid var(--c); position: sticky; top: 24px; }
	.stamp .num { font-family: 'Fragment Mono:Regular', monospace; font-size: 15px; }
	.stamp .word { font-family: 'cinema sunday:Regular', Georgia, serif; font-size: 34px; text-transform: uppercase; letter-spacing: .05em; overflow-wrap: anywhere; }
	.stamp .sdate { font-family: 'Fragment Mono:Regular', monospace; font-size: 13px; text-transform: uppercase; }
	.daybody h2 { font-family: 'cinema sunday:Regular', Georgia, serif; font-weight: 400; text-transform: uppercase; letter-spacing: .05em; color: #f85452; font-size: clamp(38px, 6vw, 64px); margin: 6px 0; line-height: 1.1; }
	.status { display: inline-block; font-family: 'Fragment Mono:Regular', monospace; font-size: 12px; text-transform: uppercase; border: 1.5px solid #f85452; color: #f85452; border-radius: 999px; padding: 4px 12px; }
	.daybody p { font-size: 18px; line-height: 1.6; max-width: 680px; }
	.daybody ul { font-family: 'Fragment Mono:Regular', monospace; font-size: 14px; line-height: 2; padding-left: 18px; }
	.reels { display: flex; flex-wrap: wrap; gap: 20px; margin-top: 20px; }
	.reel { width: min(320px, 100%); }
	.reel button { width: 100%; aspect-ratio: 9/13; background: #222; color: #fdf9f6; border: 6px dashed #fdf9f6; outline: 2px solid #f85452; cursor: pointer; display: flex; flex-direction: column; gap: 10px; align-items: center; justify-content: center; font-family: 'Fragment Mono:Regular', monospace; font-size: 15px; padding: 20px; }
	.reel button:hover { background: #f85452; }
	.play { font-size: 40px; }
	.reel iframe { width: 100%; aspect-ratio: 9/13; border: 0; background: #fff; }
	.reel a { font-family: 'Fragment Mono:Regular', monospace; font-size: 13px; color: #f85452; display: inline-block; margin-top: 8px; }
	.finale { border-top: 2px solid #f85452; margin-top: 24px; padding-top: 40px; }
	.parfait { font-family: 'cinema sunday:Regular', Georgia, serif; text-transform: uppercase; letter-spacing: .08em; color: #f85452; font-size: clamp(64px, 12vw, 140px); margin: 24px 0; line-height: 1; }
	@media (max-width: 700px) {
		.day { grid-template-columns: 1fr; gap: 18px; }
		.stamp { aspect-ratio: auto; flex-direction: row; align-items: center; position: static; }
		.stamp .word { font-size: 26px; }
		.hand { font-size: 34px; }
	}
</style>
