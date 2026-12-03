# Kitsura Proxies Bot

[English](README.md) · [Русский](README-RU.md)

A Telegram bot for distributing existing MTProxy endpoints, with an aiogram 3 interface and SQLite storage. It does not create proxy servers or carry user traffic.

## Features and limits

- Selects an active proxy with the lowest recorded assignment count.
- Counts each user–proxy pair once; this is assignment history, not live server load or bandwidth measurement.
- Lists available locations and connection links.
- `/admin` manages endpoints, activation, usage statistics, and optional user notifications.

The source implements a single bot process using long polling. Multiple instances and high-load behavior have not been established by a test suite in this repository.

## Setup

Use Docker Compose, or Python 3.11+ for a local process.

```sh
git clone https://github.com/catoo-hub/kitsura-proxies.git
cd kitsura-proxies
cp .env.example .env
```

Edit `.env` before starting:

| Variable | Purpose |
| --- | --- |
| `BOT_TOKEN` | Bot token from [BotFather](https://t.me/BotFather); required. |
| `ADMIN_IDS` | Comma-separated numeric Telegram IDs allowed to administer the bot. |
| `DB_PATH` | Optional SQLite path; local default is `bot_database.db`. Compose sets `data/bot_database.db`. |

Keep `.env` and the database private: the database stores Telegram identifiers and proxy connection details. Create the parent directory yourself when choosing a custom database path.

### Docker

```sh
docker compose up -d --build
docker compose logs -f bot
```

The bind mount `./data:/app/data` keeps the database on the host. Back up `data/` before replacing or moving a deployment. `docker compose down` stops the bot; do not delete the data directory when upgrading.

### Local Python

```sh
python -m venv venv
```

Activate with `source venv/bin/activate` on Linux/macOS, or `./venv/Scripts/Activate.ps1` in PowerShell, then:

```sh
python -m pip install -r requirements.txt
python -m src.main
```

## Usage and structure

Send `/start` to the bot. An administrator can use `/admin` to add an existing MTProxy link and location; no endpoints are bundled.

- `src/main.py`: Telegram handlers and polling.
- `src/database.py`: SQLite tables, assignment counters, and endpoint management.
- `src/config.py`: `.env` loading, administrator IDs, and connection links.

[Contributing](CONTRIBUTING.md) · [GPL-3.0 license](LICENSE.txt)
