# Shoreline + Seattle Events Dashboard — Plan

*Drafted June 2026. A personal events website: everything happening nearby, browsable by day, week, and month.*

---

## What we're building

A read-only website (separate from the Scout PWA) that aggregates local events for
Shoreline and the greater Seattle area into one calendar, refreshed automatically
every day. Categories tuned to Eric's interests:

- **Arts** — galleries, theater, museums, art walks
- **Music** — concerts, festivals, small venues
- **Nature** — bird walks, trail work parties, parks programs, botanic gardens
- **Farmers markets** — Shoreline + Seattle neighborhood markets
- **Gardening** — plant sales, classes, Tilth Alliance, native plant society
- **Biking** — Cascade Bicycle Club rides and events
- **Movies** — SIFF, indie cinemas, outdoor movies
- **Community** — library events, City of Shoreline, King County parks

Views: **Today / This Week / This Month**, with category filter chips and an
area filter (Shoreline & north end vs. all of Seattle). No accounts, no auth —
it's a personal dashboard.

---

## Why this architecture

The hard part of any events aggregator is **data sourcing**, so that was researched
first (June 2026). Key findings:

### Structured sources (free APIs/feeds — the backbone)

| Source | Format | Covers |
|--------|--------|--------|
| Ticketmaster Discovery API | JSON API (free key, 5k calls/day) | Concerts, theater, big events |
| King County Master Calendar | Socrata open-data JSON (`data.kingcounty.gov/resource/grxi-zqg2.json`) | County parks & civic events |
| Seattle.gov calendars (Parks & Rec, special events) | Trumba feeds — `.json`/`.ics`/`.rss` | City events, parks programs |
| UW Botanic Gardens | Trumba feeds (`trumba.com/calendars/uwbg.json`) | Gardening, nature |
| KCLS libraries (Shoreline, Richmond Beach, Lake Forest Park) | BiblioCommons events, RSS export | Talks, classes, community |
| Seattle Public Library | BiblioCommons events, RSS export | Author talks, workshops |
| City of Shoreline | CivicPlus calendar — iCal/RSS per category | The core local source |
| WA Native Plant Society | DPCalendar ICS export | Plant sales, walks (incl. Kruckeberg) |
| Farmers markets | Hardcoded recurrence rules (schedules are seasonal/weekly) | Shoreline Sat 10–2 Jun–Oct; SFM's 7 Seattle markets |

### Scrape-only sources (best-effort, phase 3)

- **Cascade Bicycle Club** — Drupal listing page, scrape-friendly
- **SIFF calendar** — structured HTML, no feed
- **EverOut Seattle** (The Stranger) — best editorial coverage in the city but
  aggressively bot-blocked (Cloudflare 403s to datacenter IPs). Attempt last,
  degrade gracefully.
- Indie cinemas (Grand Illusion, Central Cinema) — WordPress sites, possible iCal

### Dead ends (verified, don't revisit)

- Eventbrite public search API — killed Feb 2020 (org-by-org lookup only)
- Bandsintown / Songkick — API access gated/closed to aggregators
- REI Experiences — program shut down Jan 2025
- Free movie-showtimes APIs — none exist (Gracenote/MovieGlu are paid; TMDB has no showtimes)
- Seattle Times events (Evvnt), Visit Seattle, Seattle Met — no feeds, low value

---

## Architecture

Reuses the exact stack Scout already runs on — no new vendors.

```
┌─────────────────────────────────────────────────────┐
│  workers/events-cron  (Cloudflare Worker, daily cron)│
│                                                      │
│  source adapters → normalize → dedupe → categorize   │
│  (one module per source; Haiku assists with messy    │
│   HTML parsing + category tagging)                   │
└──────────────────────┬──────────────────────────────┘
                       │ writes
                       ▼
        R2: events/YYYY-MM.json  (one blob per month)
                       │ fetched by
                       ▼
┌─────────────────────────────────────────────────────┐
│  events-app/  (Vite + React, own Cloudflare Pages    │
│  project) — Today / Week / Month views, filters      │
└─────────────────────────────────────────────────────┘
```

**Decisions and reasoning:**

- **Pipeline, not live queries.** A daily cron normalizes everything into static
  JSON; the site just reads blobs. Fast, free, and a source going down never
  breaks the site — it just serves yesterday's data for that source.
- **R2 JSON blobs, not a database.** A personal dashboard doesn't need D1/SQL.
  One JSON file per month (~hundreds of events) is trivially cacheable and the
  frontend can do all filtering client-side. Can graduate to D1 later if needed.
- **Lives in this repo** under `events-app/` + `workers/events-cron/`, following
  the existing `workers/edition-cron` pattern. Deployed as its own Cloudflare
  Pages project so it gets its own URL. Easy to extract to its own repo later.
- **Claude Haiku in the pipeline** (already-provisioned Anthropic key) for two
  jobs: parsing scraped HTML into structured events, and assigning categories
  when a source doesn't provide one. Runs once daily on a bounded set — cost is
  pennies/month.

### Normalized event schema

```json
{
  "id": "src-hash",
  "title": "", "description": "",
  "start": "ISO8601", "end": "ISO8601", "allDay": false,
  "venue": "", "address": "", "lat": 0, "lng": 0,
  "area": "shoreline | north-seattle | seattle | eastside",
  "category": "arts | music | nature | market | gardening | biking | movies | community",
  "price": "", "url": "", "source": "", "imageUrl": ""
}
```

Dedupe: fuzzy match on (title, date, venue) since Ticketmaster/city/EverOut will
overlap.

### Frontend

- Vite + React, static, own Pages project.
- **Scout v2 design language** — Fraunces display, Geist Mono datelines/labels,
  ink-on-paper, press green only for "today". It'll read like a daily events
  broadsheet, which fits the brand world.
- Views: Today (default), Week (7-day agenda), Month (grid like Scout's calendar).
- Category chips + area toggle + text search, all client-side.
- PWA installable later if it earns a home-screen spot.

---

## Phases

### Phase 1 — MVP (structured sources only)
1. Scaffold `events-app/` (Vite + React) and `workers/events-cron/`.
2. Adapters: Ticketmaster, King County Socrata, Seattle.gov Trumba, UW Botanic
   Gardens Trumba, hardcoded farmers markets.
3. Normalize → dedupe → write monthly JSON to R2 (new `events` prefix in the
   existing bucket or a small new bucket).
4. Frontend with Today/Week/Month + category filters.
5. Deploy: new Pages project + worker cron. **Needs from Eric: a free
   Ticketmaster API key** (developer.ticketmaster.com, instant signup).

### Phase 2 — Local depth
6. KCLS + SPL BiblioCommons feeds (filtered to north-end branches).
7. City of Shoreline CivicPlus feed (confirm exact iCal URL in a browser — the
   site blocks datacenter IPs, so verify from a residential connection once).
8. WNPS DPCalendar ICS. Area tagging + distance-from-Shoreline sort.

### Phase 3 — Scrapers + smarts
9. Cascade Bicycle Club, SIFF, indie cinemas — fetch + Haiku HTML-to-JSON.
10. EverOut best-effort (expect bot-blocking from Cloudflare IPs; if blocked,
    skip rather than fight it).
11. "Today's picks" — Haiku ranks the day's events against an interests profile;
    optional morning email digest via Resend (already provisioned).

---

## Costs

Everything rides on existing paid services (Cloudflare, Anthropic) or free tiers
(Ticketmaster, Socrata, Trumba, BiblioCommons). No new spend. Worker cron +
R2 reads are well inside Cloudflare's included quotas.

## Risks

- **Scraper rot** — scraped sources (SIFF, Cascade, EverOut) will break silently;
  mitigate with per-source freshness timestamps surfaced in the UI footer.
- **Bot-blocking from Cloudflare IPs** — EverOut (and possibly others) 403
  datacenter traffic. Treated as best-effort; the structured backbone doesn't
  depend on them.
- **Movie showtimes** — no free API exists, so movies coverage = SIFF + indie
  calendars + outdoor-movie listings, not multiplex showtimes. Acceptable.
