# BOTZD

Telegram bot (TeleBot / pyTelegramBotAPI + SQLite).

## Setup
1) Create `.env` from `.env.example` and fill `BOT_TOKEN` (rotate your token if it was shared).
2) Install deps: `pip install -r requirements.txt`
3) Run: `python -m bot`

## Hosting / deploy notes
- Always start from the project root with module mode: `python -m bot`.
- Use the same interpreter/environment where dependencies are installed (recommended: project `.venv`).
- If hosting starts the entrypoint from a non-standard location, set `BOT_ROOT_DIR` to the real app folder (example: `/app`).
- `DATABASE_PATH` is now resolved from project root if relative. You can still set absolute path explicitly, for example:
	- Windows: `DATABASE_PATH=C:/path/to/bot.db`
	- Linux: `DATABASE_PATH=/opt/bot/bot.db`
- On startup, bot prints `BOOT runtime: ... src_sha1=... db=...` in logs. Verify these values on hosting to ensure the latest code and expected DB are used.
