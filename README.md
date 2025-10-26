# Free Fire Auto Like Bot (Telegram)

A Telegram worker bot that sends likes to Free Fire UIDs and supports daily auto-like tasks at **7:00 AM Asia/Dhaka**.

## Commands
```
/like <uid>
/auto <uid> <days>
/myautos
/removeauto <uid>
/stauto

# Admin
/permitlike, /permitauto, /rmlike, /rmauto
/setlimit <telegram_id> <like|auto> <limit>
/removelimit <telegram_id> <like|auto>
/viewlimits
/stats
```

## Deploy to Render (recommended)
### 1) Push this repo to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<you>/ff-auto-like-bot.git
git push -u origin main
```

### 2) Create a **Worker** on Render
- **New +** → **Blueprint** (if using `render.yaml`) or **Worker** (use Procfile)
- If using Blueprint, Render reads `render.yaml` and creates the service.
- Otherwise:
  - Runtime: **Python**
  - Build command: `pip install -r requirements.txt`
  - Start command: `python bot_main.py`

### 3) Environment Variables
- `TELEGRAM_TOKEN` (required)
- `ADMIN_IDS` — comma-separated Telegram user IDs (e.g., `123,456`)
- `FF_API_KEY` — optional, defaults to `gst`

### 4) Persistent Disk
Add a disk and mount it at `./data` (Render path in `render.yaml`: `/opt/render/project/src/data`).
This keeps your SQLite DB between deploys.

## Local run
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export TELEGRAM_TOKEN=123:ABC...  # set ADMIN_IDS as needed
python bot_main.py
```

## Notes
- If you see timezone errors in very limited environments (e.g., Pyodide), ensure tzdata is present.
- All database files are stored under `./data`.
