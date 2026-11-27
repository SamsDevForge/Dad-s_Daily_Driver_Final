# Dad’s Daily Driver

A **Father’s Day project** that brings everyday information and tasks into one mobile dashboard you can install as a web app on a supported browser. Check the weather and news, track medicine and events, and keep frequently used documents together.

[Open the web demo](https://dad-s-daily-driver-final.vercel.app/)

## What you can do

- Set up a profile and choose the city used for weather.
- Read weather and news briefs, with sample content available when a live provider is unconfigured.
- Manage medicine schedules and events from the dashboard.
- Add and search documents by name, category, and tags.

## Run in your browser

Use Node.js 22.13+ or a newer supported LTS release. From the repository root:

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. The default mode keeps app data in this browser. Sample weather and news work without API keys.

## Run with the local API

Copy [`.env.example`](.env.example) to `.env` and set `VITE_USE_BACKEND=true`. Keep the server on port 4000 for the default Vite proxy.

```bash
npm run dev:full
```

The Express service stores records in `server/data/dads-daily-driver.sqlite` and serves uploaded files from its local uploads directory. Set `OPENWEATHER_API_KEY` and `NEWSDATA_API_KEY` on the server if you want live feeds. Values prefixed with `VITE_` go into the client build, so leave browser API key variables empty when keeping credentials server-side. Use sample documents in the public demo.

## Build and check

```bash
npm run lint
npm run build
```

The React interface and data adapters are in [`src/`](src/). The API and SQLite setup are in [`server/`](server/).
