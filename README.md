# Magic: The Gathering Ranking Bot

A Discord bot for tracking Magic: The Gathering Commander games with your playgroup. Register players and their decks, log match results with placements, and look up stats like win rates and average placement, all from within Discord. A command-line REPL is included for inspecting and managing the database outside of Discord.

Built with Python 3.12, discord.py and SQLite, on top of [kkrypt0nn's Python Discord Bot Template](https://github.com/kkrypt0nn/Python-Discord-Bot-Template).

---

## Commands

| Command | What it does |
| --- | --- |
| `/addplayer` | Start tracking a new player |
| `/removeplayer` | Remove a player's records |
| `/players` | Show a table of tracked players |
| `/deck` | Add a deck to a player's library, with card search through [Scryfall](https://scryfall.com/) |
| `/match` | Log a new match |
| `/history` | View previous matches |
| `/stats` | View stats for a player |

---

## Features

- Slash commands, organized into modular cogs
- Persistent data storage with SQLite (aiosqlite)
- Colored console logging, plus file logging to `discord.log`
- Docker and Docker Compose support
- Configuration through environment variables

---

## Project Structure

```
mtg-bot/
├── bot.py              # Main bot entry point
├── database_REPL.py    # Interactive database CLI
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── cogs/               # Command modules (auto-loaded)
├── database/           # SQLite schema and DatabaseManager
└── utils/              # Shared utilities
```

---

## Prerequisites

- Python 3.12+
- A Discord bot token ([create one here](https://discord.com/developers/applications)), with the **Message Content Intent** enabled for the bot

---

## Setup

**1. Clone the repository**

```bash
git clone https://github.com/notred27/MTG-Ranking-Bot.git
cd MTG-Ranking-Bot
```

**2. Configure environment variables**

Copy the example env file and fill in your values:

```bash
cp example.env .env
```

Edit `.env`:

```env
TOKEN=your_discord_bot_token
PREFIX=!
INVITE_LINK=https://discord.com/oauth2/authorize?...
```

**3. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**4. Run the bot**

```bash
python bot.py
```

> **Note:** Depending on your system, you may need to use `py`, `python3`, or `python3.12` instead of `python`.

---

## Running with Docker

Make sure [Docker](https://www.docker.com/) is installed, then:

```bash
touch discord.log
docker compose up -d --build
```

Creating `discord.log` first stops Docker from making a folder with that name. The `-d` flag runs the container in detached (background) mode.

---

## Registering Slash Commands

The first time you run the bot, the application owner needs to sync the slash commands by sending this message in a server the bot has joined:

```
@YourBotName sync global
```

Global syncs can take a while to appear. Use `sync guild` instead to register them in the current server right away.

---

## Adding New Commands

Add a new `.py` file to the `cogs/` directory. The bot auto-loads all cogs on startup. Each cog should be a standard discord.py `Cog` class.

---

## Database

The bot uses SQLite via `aiosqlite`. The schema is defined in `database/schema.sql` and is applied automatically on first run. Use `database_REPL.py` for interactive inspection or manual queries.

---

## License

Licensed under the [Apache License 2.0](LICENSE.md).

---

## Credits

Bot template by [kkrypt0nn](https://github.com/kkrypt0nn/Python-Discord-Bot-Template).  
Per the template license, credits and a link to the original repository must be kept in all files containing the original code.
