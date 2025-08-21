# Telegram Bot on Render Free (Web Service + Healthcheck)

Some Render free workspaces don't allow the **Worker** service type. 
This template uses a **Web Service** and runs:
- your Telegram bot (long polling), and
- a tiny HTTP server for Render health checks.

## One‑click path

1) Create bot via @BotFather and copy the token.
2) Upload these files to a GitHub repo (keep them in repo root).
3) On Render: **New → Blueprint** and select your repo.
4) Set env var `TELEGRAM_TOKEN` with your token.
5) Deploy. Service type will be **web** (free plan).

## Local run

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export TELEGRAM_TOKEN=123:ABC   # Windows: set TELEGRAM_TOKEN=123:ABC
python main.py
```

## Files
- `main.py` — Telegram bot + aiohttp healthcheck.
- `requirements.txt` — deps (python-telegram-bot 21 + aiohttp).
- `render.yaml` — Web Service with `/healthz` health check.
- `.gitignore` — basics.
