# TrafficVision Command

A lightweight, zero-backend web dashboard for monitoring live public California highway traffic cameras. Built as a single static HTML file, it combines **MapLibre GL JS** WebGL vector maps with **Caltrans CWWP2** public CCTV feeds and **HLS.js** live video playback—no API keys or build step required.

## Features
- **Live Caltrans CWWP2 Integration:** Fetches real-time camera metadata, live `.m3u8` HLS video streams, and auto-refreshing `.jpg` snapshots directly from Caltrans district endpoints (Districts 3, 4, 7, 8, 11, and 12), including an **All 6 Districts** concurrent high-volume mode.
- **High-Performance Vector Map:** Uses **MapLibre GL JS** and **OpenFreeMap** vector tiles with native GPU GeoJSON clustering, 4 switchable map styles (Dark, Fiord, Liberty, Positron), and a 3D pitch/tilt toggle.
- **Inline & Theater Video Playback:** Stream live HLS feeds directly inside camera cards or expand them into a Theater Modal with a "Fly to on Map" action.
- **Filtering & Pagination:** Search by street, exit, highway, or city; filter by route or HLS-only feeds; browse smoothly with 24-card pagination.
- **Commute Watchlist:** Pin favorite cameras to a slide-over drawer persisted in browser `localStorage`.
- **Custom Feed Inspector:** Test any external public `.m3u8` stream or `.jpg` snapshot URL directly in the player.

## Tech Stack
- **Mapping:** MapLibre GL JS v4.7.1 + OpenFreeMap Vector Tiles
- **Video Streaming:** HLS.js
- **Styling:** Tailwind CSS (CDN)
- **Data:** Caltrans Commercial Vehicle & Weather Program (CWWP2) public JSON feeds

## Running Locally
Because the app is a single static file, you can host it directly on GitHub Pages or run it locally with any static server:

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Serve locally (recommended over opening file:// directly)
python3 -m http.server 8000
