# RAUF BR Rank Glory Bot

Free Fire **BR Rank Glory** bot in Python (asyncio) with a terminal wizard and a local web dashboard.

> Brand: **RAUF BOT** · Board: **RAUF BR RANK GLORY**
> Developer: **RAUF** · [@rauf02](https://t.me/rauf02) · Telegram: [@buildwithrauf](https://t.me/buildwithrauf)

---

## Features

- **10 countries** - IND, BD, PK, ME, ID, TH, VN, SG, US, GB (India first)
- **On-demand accounts** - no pre-generated pool; pick a country and count and the bot creates fresh accounts for that run
- **RAUFZEN naming** - accounts are created as `RAUFZEN_...`
- **Auto profile** - bio, banner and Homer applied on every account
- **Fixed bio** - `CREATE BY RAUFZEN | RAUF | TG: @buildwithrauf`
- **Guild join** - native `RequestJoinClan` with the region host detected from the JWT
- **Glory system** - 5 to 10,000 per vote/match, **no 1,500/1,000 cap**, per-country and per-user tracking
- **War mode** - run only inside a time window (`HH:MM-HH:MM`) and stop automatically when glory stops coming
- **Local dashboard** - country cards, totals, active bots, per-bot glory, live log
- **Termux friendly**

---

## Structure

| Path | Content |
|---|---|
| `bot/` | Latest stable build (Glory + War mode) |
| `legacy/original/` | Original build (reference only) |
| `website/` | Static landing page for Netlify / Vercel |

---

## Requirements

- Python 3.10+
- Termux (Android) or Linux
- Internet connection

```bash
pip install -r requirements.txt
```

The bot also ships `auto_deps.py`, which tries to install/bypass missing modules on Termux.

---

## Run on Termux

```bash
cd bot
pip install -r requirements.txt
python3 app.py
```

Wizard:

1. **Launch mode** - 4 accounts, 8 accounts, custom count (1-50), or load existing `accounts.json`
2. **Server region** - any of the 10 countries
3. **Guild ID** - type a guild ID, or `0` to skip
4. **War window** - `1` = always, `2` = time window
5. **Glory idle stop** - stop after N minutes without glory (`0` = never)

Dashboard: <http://127.0.0.1:20000>

---

## Dashboard

- `/` or `/dashboard` - country cards, glory totals, bots, live status
- `/api/ping`, `/api/state`, `/api/progress`, `/api/glory_status`
- `POST /api/create_team` - `{"region":"IND","clan_id":"3057581972","count":4}`

---

## Website

`website/` is a static landing page. Deploy it on Netlify (drag & drop the folder) or Vercel:

```bash
cd website
vercel --prod
```

> The live dashboard cannot run on Netlify/Vercel - it needs the bot's local API. Only the landing page is static.

---

## Notes & limitations

- **Guild join is a request.** In approval-based guilds the leader must accept it. Some guilds also require a minimum account level (`BR_CLAN_ACCOUNT_LEVEL_NOT_ENOUGH`).
- **War status is not auto-detected.** Garena's clan-war flow uses a separate clan server; the bot uses a time window that you configure.
- **Glory is awarded at match end.** The dashboard may show `0` while bots are still `IN_MATCH`.
- Live Garena versions and endpoints change; if a region stops working, update its server/version entry in `app.py`.

---

## Security

Never commit runtime files. The included `.gitignore` blocks:

```
accounts.json  glory.json  devices.json  token_cache.json
clan_state.json  clan_history.json  teams/  .env
```

They contain guest passwords, JWT tokens and device fingerprints.

---

## Disclaimer

Use only with accounts and guilds that you own or are authorized to manage. Automating Free Fire may violate Garena's Terms of Service - use at your own risk.

---

Made by **RAUF** · [@rauf02](https://t.me/rauf02) · [@buildwithrauf](https://t.me/buildwithrauf)
