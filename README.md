# Kelly File Host Bot

A Telegram bot that hosts and runs users' Python (`.py`), JavaScript (`.js`) and `.zip` projects.

## Features
- Upload `.py`, `.js` or `.zip` files and run them from the bot
- Auto-installs missing packages (pip / npm)
- Start, Stop, Restart, Delete and view Logs for each file
- Free / Subscribed / Admin / Owner file limits
- Admin panel: admins, subscriptions, broadcast, lock bot, run all scripts
- Every user upload is forwarded to the owner's inbox
- Auto-restarts scripts after the host restarts

## Files
| File | Purpose |
|------|---------|
| `main.py` | The bot |
| `requirements.txt` | Python packages |
| `.env` | Local secrets (do not upload to GitHub) |

## Environment variables
| Name | Required | Description |
|------|----------|-------------|
| `BOT_TOKEN` | Yes | Token from @BotFather |
| `ADMIN_ID` | Yes | Your Telegram numeric ID (owner) |
| `OWNER_USERNAME` | No | Username shown on the Contact Owner button |
| `STORAGE_CHANNEL_ID` | Recommended | Private backup channel ID (see Permanent backup) |
| `PORT` | No | Set automatically by Render |

## Run locally
```
pip install -r requirements.txt
python main.py
```
Create a `.env` file next to `main.py`:
```
BOT_TOKEN=your_bot_token
ADMIN_ID=your_telegram_id
```

## Deploy on Render
1. Push `main.py` and `requirements.txt` to a GitHub repo
2. Render -> New -> Web Service -> select the repo
3. Build Command: `pip install -r requirements.txt`
4. Start Command: `python main.py`
5. Add `BOT_TOKEN` and `ADMIN_ID` under Environment
6. Deploy

## Permanent backup (users' files survive restarts)
Render's free disk is wiped on every restart/redeploy. The bot saves everything in a **private Telegram channel** and restores it automatically.

**One-time setup**
1. Create a **private channel** (only for backups). Do not add anyone else.
2. Add your bot as **Admin** (post, delete and pin messages).
3. Get the channel ID (starts with `-100`), e.g. via @userinfobot / @RawDataBot.
4. Render -> Environment -> add `STORAGE_CHANNEL_ID` = that ID, then redeploy.

**How it works**
- Each user's folder is saved as `<user_id>.zip`; all bot data (users, files, subscriptions, admins, username, which scripts were running) is saved in a pinned `manifest.json`.
- Backup runs ~15 seconds after any change, every 5 minutes, and once more when Render stops the service.
- On startup with an empty disk the bot restores the database and folders, then auto-starts every script that was running. The owner gets a "Backup restored" message.
- `/backup` (admin) forces a backup now. Do not edit or delete messages in the backup channel.
- Limit: a user's folder must be under ~19 MB zipped (Telegram download limit). `node_modules`, `__pycache__` and `.log` files are skipped.

## Notes
- On Render's free plan the disk is not permanent. Set `STORAGE_CHANNEL_ID` so files and data are restored after every restart
- Never run the same bot token in two places at once (409 Conflict error)
