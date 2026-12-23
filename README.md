# CUHK Campus Route Planner

A bilingual (中文 / English) multimodal route planner for The Chinese University of Hong Kong. It covers 163 campus buildings, outdoor walkways and stairs, lifts, and CUHK shuttle / paid light-bus routes, with time-dependent waiting times, step-free (wheelchair) routing, and a Presentation Mode that replays and compares six graph-search algorithms (UCS, BFS, DFS, Greedy Best-First, A\*, Weighted A\*).

The entire application is a **single self-contained HTML file** — Leaflet 1.9.4, the routing payload, building thumbnails (base64), and the offline vector basemap are all inlined. No build step, server, or external asset directory is needed; opening the file in a browser works offline (outbound links to official CUHK transport route maps and photo credits require internet).

## Access the site

- **GitHub Pages:** https://yntorch.github.io/cuhk-route-planner/
- **Locally:** open `index.html` (or `cuhk_route_planner.html`) directly in any modern browser. Both files are identical; `index.html` is the GitHub Pages entry point.

## Files

| File | Purpose |
|---|---|
| `index.html` | Self-contained planner page (GitHub Pages root entry point) |
| `cuhk_route_planner.html` | Identical copy under the project's original filename |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages |
| `favicon.ico` | Site icon (avoids a 404 on the browser's automatic favicon request) |
| `.github/workflows/deploy.yml` | GitHub Actions workflow that publishes the site to GitHub Pages on every push to `main` |

## Deploy to GitHub Pages

**Option A — GitHub Actions (configured in this repo):**
1. Push this folder's contents to the `main` branch of your GitHub repository.
2. In the repository's **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
3. The `Deploy to GitHub Pages` workflow runs automatically on each push to `main` (or can be triggered manually via **Actions → Deploy to GitHub Pages → Run workflow**). The site is then served at `https://<username>.github.io/cuhk-route-planner/`.

**Option B — Deploy from a branch (no workflow needed):**
1. Push to `main`.
2. In **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, choose **`main` / `/ (root)`**, and save. `.nojekyll` ensures the HTML is served as-is.

> If you fork or rename the repository, the Pages URL becomes `https://<username>.github.io/<repository-name>/`.

## Data & attribution

Built from CUHK campus map and building data, CEDD 2020 LiDAR DTM elevation, OSM pedestrian geometry (© OpenStreetMap contributors, ODbL), and CUHK Transport Office timetables. Building photos are credited in-page (Wikimedia Commons / CUHK). Map library: [Leaflet 1.9.4](https://leafletjs.com).
