# Montreal Itinerary — Jay & Allyssa

SvelteKit (TypeScript, Svelte 5, Tailwind CSS 4) conversion of the Figma Make
design. Routes: `/` (envelope hero + stamp grid), `/dec26`–`/dec31`,
`/jan1`–`/jan3` (day pages with Back/Next). Custom Allyssa cursor on
hover-capable devices. Fonts self-hosted in `static/assets/fonts/`
(cinéma sunday, Casual Human, At Hauss, Fragment Mono, Rubik, Inter,
DM Sans, Crimson Text, Roboto Mono).

## Develop

```bash
npm install
npm run dev
npm run check
npm run build
```

## Deploy on Vercel (no terminal)

1. Push this repo to GitHub.
2. Go to vercel.com → Add New → Project → Import this GitHub repo.
3. Framework preset: SvelteKit (auto-detected). Root directory: `./`.
   Build command and output are auto-configured via `@sveltejs/adapter-auto`,
   which detects Vercel at build time.
4. Deploy. Every push to `main` redeploys; pull requests get preview links.

Netlify also works: Add new site → Import from GitHub → build command
`npm run build` (adapter-auto detects Netlify too).
