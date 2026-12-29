# TrafficVision Command — Live California Traffic Cameras

A serverless, single-file web dashboard for monitoring live public California highway traffic cameras. Built with **MapLibre GL JS**, **OpenFreeMap** vector tiles, **HLS.js**, and **Caltrans CWWP2** public CCTV feeds—no API keys, backend, or build step required.

🔗 **Live Demo:** https://chuchainz.github.io/Live-traffic-cam/ *(enable via Settings → Pages → Deploy from `main`)*

## Features
- **Live Caltrans CWWP2 Integration:** Pulls real-time camera locations, live `.m3u8` HLS video streams, and auto-refreshing `.jpg` snapshots directly from Caltrans district endpoints (Districts 3, 4, 7, 8, 11, and 12), plus an **All 6 Districts** concurrent high-volume mode.
- **High-Performance Vector Map:** Powered by **MapLibre GL JS v4.7.1** and **OpenFreeMap** WebGL vector tiles with native GPU GeoJSON clustering, 4 switchable map styles (`Dark`, `Fiord`, `Liberty`, `Positron`), and a **3D Tilt** toggle.
- **Inline & Theater Playback:** Stream live HLS feeds directly inside camera cards or open them in the Theater Modal with a **Fly to on Map** button.
- **Search, Filter & Pagination:** Filter by street, exit, highway route, or HLS-only streams with smooth 24-card pagination.
- **Commute Watchlist:** Pin favorite cameras to a slide-over drawer saved locally in browser `localStorage`.
- **Custom Feed Inspector:** Test any external public `.m3u8` stream or `.jpg` snapshot URL directly in the player.

## Tech Stack
- **Mapping:** MapLibre GL JS + OpenFreeMap Vector Tiles
- **Video Streaming:** HLS.js
- **Styling:** Tailwind CSS (CDN)
- **Data Source:** Caltrans CWWP2 Public CCTV JSON Feeds

## Running Locally
Because the app is a single static HTML file, you can run it locally with any static HTTP server:

```bash
git clone [https://github.com/chuchainz/Live-traffic-cam.git](https://github.com/chuchainz/Live-traffic-cam.git)
cd Live-traffic-cam
python3 -m http.server 8000
