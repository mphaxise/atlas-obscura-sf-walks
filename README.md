# Atlas Obscura SF Walks

Query [Atlas Obscura](https://www.atlasobscura.com) points of interest in San Francisco and generate interactive walking maps between them.

---

## The idea

Atlas Obscura has hundreds of weird, wonderful, and hidden places catalogued in San Francisco — but there's no way to build a walkable route between them. This app fixes that.

Enter a neighborhood or drop a pin → get a curated list of Atlas Obscura POIs within walking distance → generate a route → walk it.

---

## Core user flow

1. User enters SF neighborhood, landmark, or lat/lng coordinates
2. App queries Atlas Obscura for POIs within a configurable radius (default: 1 mile)
3. Results appear as pins on an interactive map (Leaflet.js or Mapbox)
4. User selects 2–5 POIs to build a walking route
5. App calls a routing API (OpenRouteService or Google Directions) and renders the route
6. Optional: export to Google Maps or download as GPX

---

## Suggested tech stack

| Layer | Option A | Option B |
|---|---|---|
| POI data | Atlas Obscura scraper (Puppeteer/Cheerio) | Cached JSON dump of SF listings |
| Map | Leaflet.js + OpenStreetMap tiles | Mapbox GL JS |
| Routing | OpenRouteService (free tier) | Google Directions API |
| Frontend | Vanilla JS + HTML | React (lightweight) |
| Backend | Node.js/Express (serve cached data) | Static site + Cloudflare Worker |

---

## First milestone

**Goal:** Single-page app showing Atlas Obscura SF POIs on a map with at least one generated walking route between 3+ nearby spots.

Steps:
- [ ] Scrape or collect Atlas Obscura SF listings (name, description, lat/lng, URL)
- [ ] Seed a `data/sf-pois.json` file with 20–50 verified entries
- [ ] Render pins on Leaflet map with popups (name, description, AO link)
- [ ] Add radius filter by neighborhood or user location
- [ ] Build route between selected POIs using OpenRouteService
- [ ] Display estimated walk time and distance per leg

---

## End-of-day outcome (first session)

A working single-page prototype where:
- SF Atlas Obscura POIs appear on a map
- User can select a start neighborhood and see nearby spots
- At least one hardcoded sample route is rendered with walk time

---

## Data strategy

Atlas Obscura has no official public API. Options:

1. **Scraper** — use Puppeteer or Cheerio to crawl `atlasobscura.com/things-to-do/san-francisco-california` and paginate through listings. Capture: name, teaser, URL, lat/lng (available in page metadata or embedded JSON-LD).
2. **Cached data** — manually curate `data/sf-pois.json` for a pilot and defer scraping to v2.
3. **Unofficial community datasets** — check if any open datasets of AO listings exist on GitHub or Kaggle.

Start with option 2 (manual seed data) to move fast, spike scraper in parallel.

---

## Stretch features

- **Thematic routes** — filter by category (underground, architectural, historical, weird)
- **Time-budget walks** — "I have 2 hours, show me a loop"
- **Difficulty filter** — flat routes only, hills OK, etc.
- **Save & share** — generate a shareable link to a custom route
- **iNaturalist crossover** — overlay nature observation hotspots alongside AO POIs
- **Offline export** — GPX file download for use in AllTrails or Gaia GPS

---

## Repo structure (suggested)

```
atlas-obscura-sf-walks/
├── data/
│   └── sf-pois.json          # seeded POI list
├── scripts/
│   └── scrape.js             # Atlas Obscura scraper (Puppeteer)
├── public/
│   ├── index.html            # main app
│   ├── app.js                # map + routing logic
│   └── styles.css
├── server.js                 # optional Express server to serve data
├── package.json
└── README.md
```

---

## Notes

- Atlas Obscura ToS may limit scraping — check before deploying a live scraper
- OpenRouteService free tier: 2,000 requests/day — sufficient for MVP
- For SF-specific coverage, `atlasobscura.com/things-to-do/san-francisco-california` has 100+ listings across all categories
- Lat/lng is usually embedded in the page as JSON-LD (`@type: TouristAttraction`) or in a map embed — both are parseable without browser rendering if using Cheerio

---

*Idea captured: February 25, 2026 — scaffolded by Skedy*
