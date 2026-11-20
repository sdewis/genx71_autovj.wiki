# Installation

GenX71 AutoVJ can be run via **Docker Compose** (recommended) or natively on **Linux (Ubuntu/Kubuntu)**.

---

## Option 1: Docker & Docker Compose (Recommended)

### Prerequisites
- [Docker Engine](https://docs.docker.com/engine/install/) (24.0+)
- [Docker Compose v2](https://docs.docker.com/compose/install/) (`docker compose`)

### 1. Clone the repository

```bash
git clone https://github.com/sdewis/genx71_autovj.git
cd genx71_autovj
```

### 2. Start the container

```bash
docker compose up -d --build
```

> **Note (`permission denied` on `docker.sock`):** If you see `permission denied while trying to connect to the docker API`, either run with `sudo docker compose up -d --build` or add your user to the `docker` group:
> ```bash
> sudo usermod -aG docker $USER
> newgrp docker
> ```

This builds the image with Python 3.12, `ffmpeg`, DejaVu/Liberation fonts, and Playwright Chromium, then starts the FastAPI server + 24/7 APScheduler daemon on port `8710`.

### 3. Verify it is running

```bash
docker compose ps
docker compose logs -f genx71-autovj
```

Once healthy, open:
- **Localhost:** `http://localhost:8710`
- **LAN / Mobile:** `http://<your-host-ip>:8710`

### Persistent Volumes

`docker-compose.yml` mounts three host directories so your data survives container rebuilds:

| Host Path | Container Path | Purpose |
| :--- | :--- | :--- |
| `./data` | `/app/data` | SQLite database (`autovj.db`), settings, TikTok cookies, post history |
| `./output` | `/app/output` | Rendered 1080×1920 MP4 videos |
| `./cache` | `/app/cache` | Cached audio previews (`cache/audio`) & single artwork (`cache/artwork`) |

### Environment Variables

You can override defaults when running `docker compose` (or in a `.env` file next to `docker-compose.yml`):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `8710` | Host port mapped to container port `8710` |
| `TZ` | `Europe/London` | Timezone used by the 24/7 scheduler (`daily_post_times`) |

Example with custom timezone and port:

```bash
TZ=America/New_York PORT=9000 docker compose up -d
```

### Updating

```bash
git pull
docker compose up -d --build
```

---

## Option 2: Native Linux (Kubuntu / Ubuntu)

### Automated Installer (with Tailscale + systemd)

```bash
git clone https://github.com/sdewis/genx71_autovj.git
cd genx71_autovj
chmod +x setup_kubuntupc.sh
./setup_kubuntupc.sh
```

This script:
1. Installs `ffmpeg`, `python3-venv`, `python3-pip`, and `curl`.
2. Installs and starts `tailscaled` for secure remote access.
3. Creates `.venv`, installs `requirements.txt`, and installs Playwright Chromium (`playwright install --with-deps chromium`).
4. Installs and enables the `genx-autovj.service` systemd unit.

### Manual Run (Development)

```bash
./run.sh
```

### Running Tests

```bash
source .venv/bin/activate
PYTHONPATH=. pytest -v
```
