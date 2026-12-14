# 日本語 — 道 (Russian Edition)

Live at [japanese-russian.vercel.app](https://japanese-russian.vercel.app)

A lightweight, offline-capable Japanese study PWA for Russian speakers, covering the path from **N5 to N1** across vocabulary, grammar, kanji, reading, and listening. It uses vanilla HTML, CSS, and JavaScript with no build step, plus optional Vercel serverless functions for shared lesson packs and Telegram study updates.

## How it works

- **Daily missions:** builds a focused session mixing due reviews, new items, short reading, and recall practice, leaning toward weaker skills.
- **Spaced repetition & mastery:** progress grows from actual recall reps rather than passive browsing, with gentle daily momentum decay so missing one day does not wipe everything out.
- **Journey & roadmap:** tracks JLPT milestones, heatmaps, and rough readiness estimates per level.
- **Offline first:** works out of the box from `seed-data.js` and stores progress in `localStorage`.

## Project layout

- `index.html` main study home (daily mission, streak, badges, practice)
- `roadmap.html` N5 to N1 progress map and study heatmap
- `grammar-reference.html` searchable grammar notes
- `admin.html` lesson pack editor, bulk import, and backup tools
- `api/` optional Vercel serverless endpoints (`seed`, `debug`, `remind`, Telegram reporting)

## Deploying to Vercel

Deploy the repository root as a static site + `/api` functions. Optional environment variables for synced content and Telegram reports:

| Variable | Purpose |
| :--- | :--- |
| `KV_REST_API_URL` | Upstash Redis REST URL |
| `KV_REST_API_TOKEN` | Upstash Redis REST token |
| `TELEGRAM_TOKEN` | Telegram bot token for study reports |
| `TELEGRAM_CHAT_ID` | Destination chat ID |

After deploying with Redis configured, seed initial lessons once via `/api/seed?secret=YOUR_SEED_SECRET` and check `/api/debug`.

## Running locally

```bash
python3 -m http.server 8080
```
