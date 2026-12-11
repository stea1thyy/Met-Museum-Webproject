# Frontend

This is the Astro/React website. It displays the museum home page and two
exhibition-floor pages. It is separate from the Python API in
[`../API_Backend_Server/`](../API_Backend_Server/).

## Run locally

```powershell
npm ci
npm run dev
```

Open <http://127.0.0.1:4321>. Start the backend separately at
<http://127.0.0.1:5000> so exhibition and artwork data can load.

## Pages and source

- `/` — home page
- `/floor1` — first-floor collections
- `/floor2` — second-floor collections
- `src/pages/` — Astro route files
- `src/components/` — React exhibition and artwork components
- `public/` — static images and other public assets

## Build

```powershell
npm run build
npm run preview
```
