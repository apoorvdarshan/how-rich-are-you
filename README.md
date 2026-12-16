# How Rich Are You?

[Try the calculator](https://how-rich-are-you.apoorvdarshan.com/) to see where your income might land worldwide, complete with a ’90s percentile meter and a meme GIF.

Enter an amount, pick a currency by its flag or code, and choose **Year**, **Month**, **Week**, or **Day**. The rank updates as you type. Press **Calculate Now!** to draw a reaction GIF from the shuffled deck.

[![How Rich Are You? Retro income calculator preview](assets/og-image.jpg)](https://how-rich-are-you.apoorvdarshan.com/)

## Try these numbers

Choose **USD** and **Year** to see three points on the calculator’s built-in curve:

| Annual income | Estimated percentile | Class |
| ---: | ---: | :--- |
| $2,000 | 32.0% | BELOW MID |
| $20,000 | 86.0% | COMFY |
| $34,000 | 93.0% | VERY RICH |

At $20,000, the calculator estimates that 86% of people earn less. It compares **income** only. It doesn’t account for savings, debt, or local living costs.

## How the estimate works

1. [The calculator](app.js) converts the amount to US dollars using [ExchangeRate-API](https://open.er-api.com/v6/latest/USD), with bundled rates as a fallback.
2. It scales monthly income by 12, weekly income by 52, and daily income by **365**. For a day rate paid only on workdays, enter your yearly total instead.
3. It interpolates between points on a hand-shaped curve using a logarithmic income scale. A fixed population of 8.293 billion turns the percentile into a rough rank and a count of people below it.

This is a toy estimate for entertainment. The figures are approximate and shouldn’t be used for financial advice or statistical analysis. The curve draws on public guideposts from the [UN World Population Prospects 2024](https://www.un.org/development/desa/pd/world-population-prospects-2024) and the [World Inequality Report 2022 / WID.world](https://wir2022.wid.world/executive-summary/).

## Run locally

From the repository root, start a static server with Python 3:

```sh
python3 -m http.server 3000
```

Open http://localhost:3000. The page uses plain HTML, CSS, and JavaScript, so local use needs no package install or build step.

## Privacy and network requests

The income calculation runs in your browser. The calculator fetches exchange rates without sending your income. The 100-entry reaction deck mixes bundled GIFs with images loaded from Giphy and Tenor.

On the live site, the visitor counter appears once it loads from `visits.apoorvdarshan.com`. It uses local storage to count each browser at most once per UTC day. If storage is blocked, it only reads the count. The counter skips localhost.

## Deployment

Cloudflare Workers serves the static site using [wrangler.jsonc](wrangler.jsonc). Each push to `main` triggers Workers Builds: `npm run build` [copies the site](static-build.mjs) into `dist/`, then `npx wrangler deploy` publishes it. Cloudflare adds its cookieless Web Analytics beacon at the edge.

The desktop layout is designed around a 1200 × 630 frame. On mobile, the form and results stack. Open Graph and X cards use the [shared preview image](assets/og-image.jpg).

## License

[MIT](LICENSE) © 2026 Apoorv Darshan
