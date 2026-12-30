# Demo Bots — Multi-Service Telegram Automation Platform

Modular Telegram automation suite combining an AI assistant bot, content scraping/organization pipelines, a FastAPI web control panel, and a Next.js monitoring dashboard.

**Live Panel:** [demo-bots-ashy.vercel.app](https://demo-bots-ashy.vercel.app)

## Overview

This monorepo consolidates multiple Telegram automation services designed to run reliably under a unified deployment blueprint (including single-service free-tier hosting via Render). Each component has a focused responsibility and its own PRD, enabling independent development while sharing MongoDB persistence and session-string authentication.

## Features

- **AI Assistant Bot (`ai-assistant/`):**
  - Powered by `python-telegram-bot`, Groq LLM API, and MongoDB (Motor async driver).
  - Isolated multi-conversation threads with `tiktoken`-based sliding-window token memory.
  - Dynamic YAML-driven system prompts and middleware layers (auth, rate limiting, logging, error recovery).
  - Includes its own Next.js + TypeScript dashboard (`ai-assistant/dashboard/`), Docker setup, and `pytest` tests.
- **Scraper Service (`scraper/`):** Mirrors raw video messages from source channels into a staging channel while preserving state.
- **Pipeline Service (`pipeline/`):** Watches the staging channel and automates upload/publishing workflows.
- **Caption Organizer (`organisepost/`):** Cleans promotional clutter while preserving episode/season metadata in channel posts.
- **AllDiskWalaPost Bot (`alldiskwalapost/`):** Automated workflow bot integrating Pyrogram, MongoDB, and Pillow.
- **Unified Web Control Panel (`panel/`):** FastAPI dashboard (`panel/dashboard.py`) to launch, monitor, and manage bot subprocesses from the browser.

## Tech Stack

| Component | Technologies |
|---|---|
| Bots & Automation | Python, `python-telegram-bot`, Pyrogram, TgCrypto, Pillow |
| Backend & Control Panel | FastAPI, Pydantic v2, pydantic-settings, PyYAML, python-dotenv |
| AI & Token Management | Groq SDK, `tiktoken` |
| Database | MongoDB (Motor, PyMongo) |
| Dashboard | Next.js, React, TypeScript, Tailwind CSS, Lucide React |
| Deployment & Testing | Docker, Docker Compose, Render (`render.yaml`), `pytest`, `pytest-asyncio` |

## Project Structure

```text
demo-bots/
├── ai-assistant/
│   ├── app/                  # Config, MongoDB repositories, handlers, middlewares
│   ├── dashboard/            # Next.js + TypeScript dashboard
│   ├── deploy/               # Dockerfile, docker-compose.yml, render.yaml
│   ├── tests/                # pytest & pytest-asyncio test suite
│   ├── .env.example
│   ├── requirements.txt
│   └── run.py
├── alldiskwalapost/          # Workflow bot + PRD.md + requirements.txt
├── organisepost/             # Caption organizer bot + PRD.md + requirements.txt
├── panel/                    # FastAPI control panel + static web assets
├── pipeline/                 # Monetization & posting pipeline + PRD.md
├── scraper/                  # Raw message forwarder + PRD.md
├── get_session_strings.py    # Helper to generate Pyrogram session strings
├── render.yaml               # Render deployment blueprint
└── RENDER_DEPLOY_GUIDE.md    # Free-tier single-service deployment guide
```

## Installation

### Prerequisites

- Python 3.11+
- Node.js 18+ (for `ai-assistant/dashboard`)
- MongoDB Atlas URI or local MongoDB
- Telegram API credentials (`my.telegram.org`) / Bot Token
- Groq API key (`console.groq.com`)

### Setup

```bash
git clone https://github.com/lets-make-ashwani/demo-bots.git
cd demo-bots
```

Install dependencies for the component you want to run, for example `ai-assistant`:

```bash
cd ai-assistant
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Or for the web control panel:

```bash
cd panel
pip install -r requirements.txt
```

## Environment Variables

For `ai-assistant/.env` (see `ai-assistant/.env.example`):

| Variable | Description |
|---|---|
| `BOT_TOKEN` | Telegram Bot Token from `@BotFather` |
| `GROQ_API_KEY` | API key for Groq LLM inference |
| `GROQ_MODEL` | Target Groq model name |
| `MONGODB_URI` | MongoDB connection string |
| `DATABASE_NAME` | Database name |
| `MAX_HISTORY_TOKENS` | Sliding-window context limit |
| `TEMPERATURE` / `MAX_TOKENS` | Generation parameters |
| `RATE_LIMIT_SECONDS` | Per-user request throttling window |
| `ENVIRONMENT` | Runtime environment |

For the multi-bot control panel (`render.yaml`), configure Telegram `API_ID`, `API_HASH`, `MONGO_URI`, and component session strings exclusively through environment variables.

> **Security Note:** Never commit Telegram `API_ID`, `API_HASH`, bot tokens, session strings, or MongoDB URIs into source code or deployment docs. Always load them from environment variables or secret managers.

## Usage

- **Run AI Assistant Bot:** `python ai-assistant/run.py`
- **Run AI Assistant Dashboard:** `cd ai-assistant/dashboard && npm install && npm run dev`
- **Run AI Assistant Tests:** `cd ai-assistant && pytest`
- **Docker Compose (AI Assistant):** `cd ai-assistant/deploy && docker compose up --build`

## Screenshots

No screenshots are currently committed to the repository. The deployed control panel link is available at [demo-bots-ashy.vercel.app](https://demo-bots-ashy.vercel.app).

## Future Improvements

- Move all Telegram API credentials out of deployment guides and helper scripts into environment variables and rotate existing credentials.
- Consolidate shared Python utilities (logging, MongoDB client, config) into a common internal package.
- Add root-level GitHub Actions checks for linting and `ai-assistant` tests.

## Contributing

Contributions are welcome. Review the relevant component `PRD.md` before submitting changes, and verify that no secrets or session strings are included in commits.

## License

No license file is currently included in this repository. All rights reserved by the author unless otherwise specified.
