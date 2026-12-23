<script lang="ts">
	import Home from '#lib/pages/home.svelte';
</script>

<Home />

<a class="showcase-link" href="/showcase">Our story →</a>

<style>
	.showcase-link {
		position: fixed;
		right: 18px;
		bottom: 18px;
		z-index: 10000;
		background: #f85452;
		color: #fdf9f6;
		font-family: 'Fragment Mono:Regular', monospace;
		font-size: 14px;
		text-decoration: none;
		padding: 12px 18px;
		border: 3px dashed #fdf9f6;
		outline: 2px solid #f85452;
		border-radius: 999px;
	}
	.showcase-link:hover {
		background: #222;
		outline-color: #222;
	}
</style>
