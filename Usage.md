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

### Which Cookies to Export
- **Recommended:** Export **all cookies for `tiktok.com`** while logged into `https://www.tiktok.com`.
  - Supporting cookies such as `sid_tt`, `uid_tt`, `ttwid`, and `msToken` help keep your session valid and avoid extra security checks.
- **Required minimum:** At least **`sessionid`** (or **`sessionid_ss`**) must be present — the health check specifically verifies one of these tokens.

### How to Import or Paste Them

**Option A: Import `.json` Cookie File (Recommended)**
1. Log into [TikTok](https://www.tiktok.com) in Chrome, Edge, or Firefox.
2. Export your cookies as JSON using a browser extension such as **Cookie-Editor** or **EditThisCookie** (or Playwright storage state).
3. In the GenX71 AutoVJ Studio UI, open **Admin → TikTok Session Cookies**, then tap **Browse…** or drag & drop the `.json` file into the import dropzone (`POST /api/cookies/import`).
4. The backend validates and sanitizes the file (max 2 MB, strict TikTok domain filtering, `sessionid` expiration check) and populates the cookie textarea automatically.
   - Supported JSON formats: Cookie-Editor arrays (`[{ "name": "...", "value": "..." }]`), Playwright storage state (`{ "cookies": [...] }`), flat key/value objects (`{ "sessionid": "..." }`), and multi-site browser exports (non-TikTok cookies are automatically filtered out).

**Option B: Paste JSON or Raw Cookie Header Manually**
1. Copy either exported JSON or the `cookie:` request header from DevTools (`F12` → **Network** → any `tiktok.com` request: `sessionid=...; ttwid=...; msToken=...`).
2. Paste it into the **TikTok Session Cookies** textarea in **Admin** and click **Save & Validate Cookies** (`POST /api/cookies`).

Check the **TikTok** status pill in the header to confirm `TikTok: Ready` (`healthy: true`).

> **Tip:** Keep **Auto-Publish Directly** (`auto_publish`) unchecked initially so uploads land in your **TikTok Drafts** for review before switching to direct publishing.

---

## 3. Generating Videos Manually

From the Studio UI (or `POST /api/generate`), you can:
- **Pick a specific track** from the 1978–1996 catalog, or leave blank for automatic selection (respecting deduplication and blacklist rules).
- **Choose a 9:16 template:**
  - `vinyl` — Spinning 12" vinyl record + sleeve cover
  - `cd` — 3D CD Jewel Case with glossy reflection
  - `retro` — Glassmorphic Audiophile Card with progress bar
  - **Era Appropriate** checkbox (`era_appropriate: true`) — Automatically chooses the template based on the track's release year:
    - **1988+ (CD era):** selects `cd` (3D CD Jewel Case)
    - **Pre-1988 (Vinyl era):** 75% chance of `vinyl` and 25% chance of `retro` (Audiophile Card)
- **Force Wildcard:** Override the default 25% wildcard chance to pick a Top 21–40 hidden gem.
- **Publish or Render Only:** Preview the rendered 1080×1920 MP4 directly in the UI (`/output/<filename>.mp4`) before posting to TikTok.

### What Every Rendered Video Includes
- **35–45s Intelligent Audio Clip:** Sources full tracks via `yt-dlp` (with Deezer/iTunes preview fallback padded to ≥30s) and boundary-clips the highest-energy 35–45s hook (always ≥30s and under TikTok's 60s limit).
- **3 Fading Track Trivia Facts:** Displays 3 curated trivia facts per track (covering the entire built-in catalog, with automatic Wikipedia/fallback lookup and SQLite caching for custom tracks) fading smoothly in and out between 2s after start and 2s before end.
- **Animated Spin-Fade Watermark:** The **Seany GenX** logo spins and scales in at random non-overlapping TikTok safe-zone positions, holds, and fades out smoothly over 3 seconds (opacity controlled by `watermark_opacity`).

---

## 4. 24/7 Autonomous Scheduler & Jitter

The background `APScheduler` daemon runs automatically inside the server/container:
- **`schedule_enabled`**: `true` / `false`
- **`daily_post_times`**: Comma-separated `HH:MM` times (default: `12:30,19:15`, evaluated in the container's `TZ`).
- **`jitter_minutes`**: Gaussian random offset (`±N` minutes, default `30`) added to each scheduled slot to avoid bot-like posting intervals.
- **`wildcard_chance`**: Percentage chance (`0–100`, default `25`) of picking a Top 21–40 Wildcard track.
- **`default_template`**: Default visual template (`vinyl`, `cd`, or `retro`).
- **`era_appropriate_template`**: `true` / `false` (default `false`) — When enabled, scheduled runs automatically pick `cd` for 1988+ tracks and `vinyl` (75%) or `retro` audiophile (25%) for pre-1988 tracks.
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
