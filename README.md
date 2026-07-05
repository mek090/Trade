# Trading Research Lab UI

Static dashboard prototype for the BrainAi Trading Research Lab.

## What it shows

- BTC 1h arena run summary
- Read-only / paper-trading decision: WATCH / no trade
- Hyperliquid-derived metrics and trigger levels

## Local preview

Open `index.html` directly in a browser, or run:

```bash
npx serve .
```

## Vercel

This is a static site. Vercel can deploy it without a build step.

```bash
vercel --prod
```

Safety note: this is a research dashboard only; it does not place trades.
