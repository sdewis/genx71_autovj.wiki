# Usage Guide

## 1. Accessing the Studio & Installing the PWA

Open the web interface in your browser:
- **Desktop:** `http://localhost:8710`
- **Samsung Galaxy S24 Ultra (Wi-Fi LAN):** `http://<host-lan-ip>:8710`
- **Samsung Galaxy S24 Ultra (Tailscale):** `http://<tailscale-ip>:8710`

To install as a standalone mobile app on Android/Chrome:
1. Open the URL in Chrome or Samsung Internet.
2. Tap the browser menu (**⋮**) → **Add to Home screen** / **Install app**.

---

## 2. Connecting TikTok (Session Cookies)

GenX71 AutoVJ uploads videos to TikTok Studio using Playwright with your browser session cookies.

1. Log into [TikTok](https://www.tiktok.com) in your desktop browser.
2. Export your TikTok cookies as JSON (for example, using a cookie exporter browser extension — ensure `sessionid` is present).
3. In the GenX71 AutoVJ Studio UI, open **Settings / Cookies**, paste the JSON array, and save.
4. Check the **Cookie Health** indicator on the dashboard to confirm `healthy: true`.

> **Tip:** Keep **Auto Publish** (`auto_publish`) set to `false` initially so uploads land in your **TikTok Drafts** for review before switching to direct publishing.

---

## 3. Generating Videos Manually

From the Studio UI (or `POST /api/generate`), you can:
- **Pick a specific track** from the 1978–1996 catalog, or leave blank for automatic selection (respecting deduplication and blacklist rules).
- **Choose a 9:16 template:**
  - `vinyl` — Spinning 12" vinyl record + sleeve cover
  - `cd` — 3D CD Jewel Case with glossy reflection
  - `retro` — Glassmorphic Audiophile Card with progress bar
- **Force Wildcard:** Override the default 25% wildcard chance to pick a Top 21–40 hidden gem.
- **Publish or Render Only:** Preview the rendered 1080×1920 MP4 directly in the UI (`/output/<filename>.mp4`) before posting to TikTok.

---

## 4. 24/7 Autonomous Scheduler & Jitter

The background `APScheduler` daemon runs automatically inside the server/container:
- **`schedule_enabled`**: `true` / `false`
- **`daily_post_times`**: Comma-separated `HH:MM` times (default: `12:30,19:15`, evaluated in the container's `TZ`).
- **`jitter_minutes`**: Gaussian random offset (`±N` minutes, default `30`) added to each scheduled slot to avoid bot-like posting intervals.
- **`wildcard_chance`**: Percentage chance (`0–100`, default `25`) of picking a Top 21–40 Wildcard track.
- **`watermark_opacity`**: Opacity of the **Seany GenX** watermark (`0.40` default).

---

## 5. Catalog, Blacklist & Deduplication

- **Deduplication:** Once a track is posted (or saved as a draft), it is recorded in `posts` and excluded from future automatic picks.
- **Add Tracks:** Add custom 1978–1996 hits via the UI or `POST /api/tracks`.
- **Blacklist:** Block specific artists or artist+title combinations via the UI or `POST /api/blacklist`.

---

## 6. Troubleshooting

- **Scheduled times run at the wrong hour in Docker:** Check the `TZ` environment variable in `docker-compose.yml` (defaults to `Europe/London`).
- **TikTok upload redirects to login:** Your `sessionid` cookie has expired. Re-export fresh cookies from your browser and update them in Settings.
- **Missing fonts or `ffmpeg` errors (native install):** Ensure `ffmpeg` and `fonts-dejavu-core` are installed (`sudo apt-get install ffmpeg fonts-dejavu-core`). In Docker, these are pre-installed.
- **View container logs:** `docker compose logs -f genx71-autovj`
