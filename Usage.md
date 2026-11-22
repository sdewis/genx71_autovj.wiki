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

## 3. Generating Videos & Visual Style Packs

GenX71 AutoVJ renders 1080×1920 9:16 MP4 videos deterministically using **Headless Chromium HTML5 Canvas + FFmpeg** (**zero AI tokens at runtime**), with the lightweight Python/Pillow renderer kept as an automatic safety fallback.

From the **Studio** tab (or `POST /api/generate`), you can:
- **Choose a Visual Style Pack:**
  - `auto` — **✨ Auto-Rotate Style Pack (Era-Weighted)** *(Default)*: Automatically selects an era-fitting style across 1978–1996 while guaranteeing the feed never repeats the last 2 posted styles.
  - `hifi` — **Hi-Fi Audiophile**: Studio-lit Ken Burns backdrop, drifting bokeh, 3D spinning vinyl + tonearm (pre-1988) or 3D glossy CD jewel case with sweeping reflection (1988+), and mirrored 24-band LED spectrum.
  - `vhs` — **VHS / MTV Broadcast**: CRT monitor bezel, VHS tracking lock-in intro, scanlines, beat-triggered RGB chromatic aberration, `▶ PLAY SP` OSD timer, phosphor oscilloscope, and classic MTV lower-third credits.
  - `neon` — **Neon Tubes (80s Synth)**: Synthwave sunset sky, animated 3D perspective neon floor grid, flicker-on intro, and dual cyan/pink glowing neon frame.
  - `riso` — **Risograph Zine Poster**: Warm archival cream paper with halftone dot texture, offset ink registration plate, masking-taped sleeve, and rubber-stamp chart badge.
  - `kinetic` — **Kinetic Color-Block**: Bold saturated color-block fields extracted from the single's real cover art, giant cropped parallax typography, and beat-popping cover frame.
  - `cassette` — **Cassette / Boombox Deck**: Brushed metal deck with custom printed cassette label, dual spinning tape reels with winding tape packs, and twin backlit amber analog VU meters (`-20 .. +3 dB`).
  - Legacy aliases (`vinyl`, `cd`, `retro`, and **Classic Era Lock**) remain supported and map cleanly onto the `hifi` variants.
- **Force Wildcard:** Override the default 25% wildcard chance to pick a Top 21–40 hidden gem.
- **Auto-Queue on Generate:** Automatically add newly rendered videos to the Scheduled Post Queue.

### What Every Rendered Video Includes
- **Real Single Sleeve & Dynamic Color Palette:** Fetches authentic Vinyl/CD single cover art (`core/artwork.py`) and adapts each style's lighting, accents, and color blocks to the sleeve.
- **35–45s Intelligent Audio Clip + 24-Band FFT Beat Reactivity:** Sources full tracks via `yt-dlp` (with Deezer/iTunes preview fallback padded to ≥30s), clips the highest-energy chorus/hook, and extracts 24 log-spaced FFT bands + bass/kick onset impulses.
- **3 Fading Track Trivia Facts:** Displays 3 curated trivia facts per track (with automatic Wikipedia/fallback lookup and SQLite caching for custom tracks) styled to match each visual pack.
- **Transparent Neon Station Bug:** Your glowing **Seany GenX** neon sign (`assets/genx_neon_logo.png`, brick wall removed) floats cleanly in the top-left TikTok safe zone with a subtle beat pulse.

---

## 4. Regional Voice Hook TTS (UK & US DJ Intros)

In **Admin → Regional Voice Hook TTS**, you can enable optional cloned-voice DJ intros powered by the CPU-only Coqui XTTS-v2 `tts-worker` sidecar:
- **Upload Voice Samples:** Upload a ~15–30s clean voice recording for **UK** and/or **US** profiles (with an optional per-upload **Clean background noise** checkbox for noisy clips).
- **Auto Regional Routing:** Automatically pairs UK chart tracks with the UK voice profile and US Billboard tracks with the US voice profile (or override per video).
- **"Talk Up the Post" Radio-Ramp Mix:** Mixes the DJ intro smoothly over a ducked intro ramp into the main song hook (targeting ~58s total, safely under TikTok's 60s limit) with live `ON AIR` captions on screen.
- **Async TTS Queue:** When TTS is enabled, jobs enter `TTS PENDING` in the **History** tab and process asynchronously in the background. You can **Retry TTS** or **Skip TTS / No TTS** from any pending/failed History card.

---

## 5. Scheduled Queue & History (Delete Render / Re-Render)

- **Queue Tab:** Drag-and-drop cards (or use ⬆️ / ⬇️) to reorder upcoming scheduled posts, preview videos, post immediately, or remove items from the queue.
- **History Tab:** View all rendered, queued, draft, posted, and TTS-pending tracks with **▶️ Preview**, **📅 Queue**, **🚀 Post**, and **🗑️ Delete**:
  - Clicking **🗑️ Delete** (`DELETE /api/posts/{post_id}`) permanently removes the History entry and deletes the rendered `.mp4` (and any per-post cached TTS clip) from disk, **automatically unlocking that track** so you can re-render it with a different style or voice hook right away.

---

## 6. 24/7 Autonomous Scheduler & Jitter

The background `APScheduler` daemon runs automatically inside the server/container:
- **`schedule_enabled`**: `true` / `false`
- **`daily_post_times`**: Comma-separated `HH:MM` times (default: `12:30,19:15`, evaluated in the container's `TZ`).
- **`jitter_minutes`**: Gaussian random offset (`±N` minutes, default `30`) added to each scheduled slot to avoid bot-like posting intervals.
- **`wildcard_chance`**: Percentage chance (`0–100`, default `25`) of picking a Top 21–40 Wildcard track.
- **`default_template`**: Default style (`auto` for Era-Weighted Auto-Rotate, or any specific style ID).
- **`watermark_opacity`**: Opacity of the **Seany GenX** neon station bug (`0.65` default).

---

## 7. Charts Catalog, Load New Items, Blacklist & Deduplication

- **✨ Load New Items & Page Shifting:** Click **✨ Load New Items** on the **Charts** tab (`POST /api/tracks/load-new?count=25`) to pull **25 fresh, deduplicated 1978–1996 UK/US chart singles** directly into **Page 1**:
  - **Page Shifting:** Each load creates a new batch at **Page 1**, automatically pushing the previous Page 1 to **Page 2**, Page 2 to **Page 3**, and so on. Use the Prev / Next or numbered page buttons (`GET /api/tracks?page=<n>`) to browse earlier batches.
  - **Hybrid Sourcing:** Fetches real historical UK Top 10 and US Billboard Year-End Hot 100 singles from the public English Wikipedia API first, automatically topping up or falling back to an expanded built-in curated GenX pool if offline or rate-limited.
  - **Global Search:** Typing in the Charts search box (`GET /api/tracks?q=...`) searches across **all pages**, regardless of which page a track has been shifted to.
- **Deduplication:** Once a track is rendered, queued, drafted, or posted, it is recorded in `posts` and excluded from future automatic picks. Deleting a render in **History** unlocks the track again.
- **Add Tracks:** Add custom 1978–1996 hits via the **Charts** tab (`+ Add Custom GenX Track`) or `POST /api/tracks` — custom tracks are added directly into the current **Page 1**.
- **Blacklist:** Block specific artists or artist+title combinations via the UI or `POST /api/blacklist`. Blacklisted tracks are also excluded from future **Load New Items** batches.

---

## 8. Troubleshooting

- **Scheduled times run at the wrong hour in Docker:** Check the `TZ` environment variable in `docker-compose.yml` (defaults to `Europe/London`).
- **TikTok upload redirects to login:** Your `sessionid` cookie has expired. Re-export fresh cookies from your browser and import them in **Admin**.
- **TTS worker unavailable:** Run `docker compose ps` and `docker compose logs -f tts-worker` to confirm the sidecar finished loading the XTTS-v2 model.
- **Missing fonts or `ffmpeg` errors (native install):** Ensure `ffmpeg`, `fonts-dejavu-core`, and `fonts-liberation` are installed. In Docker, these are pre-installed.
- **View container logs:** `docker compose logs -f genx71-autovj`
