# Lead Radar

A local tool that finds newly opened cafés and restaurants in an area you draw on a map. I built it to find potential customers for [Aries Menu](https://ariesmenu.com.tr), a QR menu product I run.

![Map and results](https://i.imgur.com/2Q27SlG.png)

## How it works

1. **Pick an area.** Draw a circle or polygon on a Leaflet map and choose categories such as café or patisserie.
2. **Collect.** The app runs the open source [google-maps-scraper](https://github.com/gosom/google-maps-scraper) locally for that area.
3. **Score.** Each place gets a 0–10 *freshness* score: few reviews, a high rating with few reviews, and words like "yeni" or "grand opening" push it up. Places with 100+ reviews go down. The goal is to spot businesses that opened recently.
4. **Add notes (optional).** If you add an OpenRouter key, an LLM reads each record and returns a short note, a lead quality score and a suggested next step as JSON. Without a key, simple rules fill these fields.
5. **Review.** Results appear in a table in the dashboard, along with the status of each step.

## Data and limits

- Everything is stored locally in `data/` as JSON. Nothing is uploaded except the records sent to OpenRouter when AI notes are on.
- It collects public business listing fields you choose in the dashboard, such as name, category, address, phone, website, Instagram, rating, review count and opening hours.
- Google Maps terms restrict automated collection, so this is a personal research tool. Use it at a small scale and don't share or sell the data.
- The freshness score is a heuristic, not a verified opening date.
- The LLM can be wrong. Treat its quality score as a hint.

## Stack

Node.js 20 with no npm dependencies · plain HTML, CSS and JS · Leaflet · OpenRouter (OpenAI-compatible API)

## Run locally

Requirements: Node.js 20+ and the `google-maps-scraper` binary in `tools/` (on Windows, `tools/google-maps-scraper.exe`).

```bash
cp lead-radar-pro/.env.example lead-radar-pro/.env
npm start
```

Then open [localhost:3030](http://localhost:3030). Model and API settings can also be changed in the dashboard.

## Project structure

```
lead-radar-pro/
├── src/
│   ├── server.mjs        API and static files
│   ├── orchestrator.mjs  runs collect → score → notes
│   ├── scraper.mjs       calls the scraper binary
│   ├── scoring.mjs       freshness score
│   ├── enricher.mjs      LLM notes
│   └── store.mjs         local JSON storage
└── public/               dashboard
```
