# How Rich Are You?

A dependency-free 90s-style web calculator that turns income into a playful global rank estimate.

![How Rich Are You? Open Graph preview](assets/og-image.jpg)

Live site: https://how-rich-are-you.apoorvdarshan.com/

## Features

- 90s-style single-page income rank calculator.
- Desktop layout shaped for a 1200x630 Open Graph-style preview.
- Mobile responsive layout with stacked form/results.
- Most-used currency dropdown with flags.
- 100-item broke/rich meme GIF reaction pool from bundled files plus hardcoded Giphy/Tenor media URLs.
- One shuffled random GIF appears only after each calculation.
- Old-school visible visitor counter from `visits.apoorvdarshan.com`: it counts each browser at most once a day and appears once the count loads.
- Open Graph and Twitter/X preview image at `assets/og-image.jpg`.

Run it locally:

```sh
python3 -m http.server 3000
```

Then open `http://localhost:3000`.

## Deploy

The site is served as static assets by Cloudflare Workers (`wrangler.jsonc`). Every push to `main` deploys through Workers Builds, which runs `npm run build` (copies the site into `dist/`) and then `npx wrangler deploy`. Cloudflare Web Analytics is turned on for the domain, so Cloudflare adds its cookieless beacon to the page at the edge; the code in this repo loads no analytics.

## Data Notes

This is a toy estimate, not financial advice or a rigorous statistical product. The percentile curve is hand-shaped from public global inequality guideposts and deliberately shown as approximate.

References used for context:

- UN World Population Prospects 2024: https://www.un.org/development/desa/pd/world-population-prospects-2024
- World Inequality Report 2022 / WID.world: https://wir2022.wid.world/executive-summary/

## License

MIT
