# RAUF BR Rank Glory Bot

Free Fire BR Rank Glory bot (Python asyncio). Terminal wizard + local web dashboard.

## Structure
- `bot/` - latest stable build (Glory + War mode)
- `legacy/original/` - original build (reference)
- `website/` - static landing page for Netlify/Vercel

## Run (Termux / Linux)
```bash
cd bot
pip install -r requirements.txt
python3 app.py
```

Dashboard: `http://127.0.0.1:20000`

## Notes
- Accounts are created on demand; `accounts.json` starts empty.
- Guild join sends a request via native `RequestJoinClan`; approval-based guilds need the leader to accept.
- Glory: 5-10,000 per vote/match, no cap, per-country + per-user tracking.
- Use only accounts/guilds you own or are authorized to manage.
