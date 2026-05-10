# War Monitor

`War Monitor` is an orange-themed situational awareness dashboard focused on conflict tracking, geopolitical risk, infrastructure disruption, and live signal monitoring.

This repository is being adapted into an original Vercel-first deployment with:
- a multi-panel dashboard shell
- 2D / 3D map views
- alert and news feeds
- live status indicators
- Vercel API routes plus Redis-backed bootstrap data

## Quick Start

```bash
git clone https://github.com/Krellixx/War-Monitor.git
cd War-Monitor
npm install
npm run dev
```

Open `http://localhost:3000` or the Vite URL shown by the dev server.

## Variants

```bash
npm run dev:tech
npm run dev:finance
npm run dev:commodity
npm run dev:happy
```

## Deployment

The intended hosting target is `Vercel`, not GitHub Pages.

This app uses:
- a Vite frontend
- Vercel edge / serverless routes under `api/`
- middleware in `middleware.ts`
- Redis-backed bootstrap data for several panels

For a practical first launch, deploy the public dashboard on Vercel and provision the required Redis/env configuration there.

## Tech Stack

- TypeScript
- Vite
- Preact
- globe.gl / Three.js
- deck.gl / MapLibre
- Vercel Functions
- Upstash Redis

## Current Status

This fork is in active rework. The main goals are:
- replace old branding with `War Monitor`
- finish the orange / neon-orange theme
- remove remaining inherited marketing/content surfaces
- prepare a clean Vercel deployment flow

## Contributing

Contributions are welcome while the fork is being stabilized. Useful commands:

```bash
npm run typecheck
npm run build:full
```

## License

See `LICENSE` for the repository license and usage terms.
