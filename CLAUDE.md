# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project

`oref-map` is a live alert map of Israel ("מפת העורף") showing colored area polygons for alert statuses per location. It uses MapLibre GL JS + self-hosted PMTiles (Protomaps, Cloudflare R2). Polygons are pre-computed GeoJSON (`locations_polygons.json`). Static assets on Cloudflare Pages. Oref blocks datacenter/cloud IPs, so all Oref traffic goes through a relay (`oref-relay/`) on a residential Israeli connection, behind a Cloudflare Tunnel; Pages Functions at `/api/*` 303-redirect to it.

**Public URL**: https://oref-map.org

## Product principles

- **Complete history is non-negotiable.** Users rely on this system during active rocket attacks. If a missile hit 10 minutes ago and that event doesn't appear on the map or timeline, users lose trust in the system. Never accept gaps or missing events in displayed history — always ensure recent events are visible even if it requires redundant data sources.

## Commands

```bash
./web-dev                          # start dev server at http://localhost:8788 (wrangler pages dev)
./deploy                           # deploy static assets to Cloudflare Pages
cd ingestion && npx wrangler deploy  # deploy ingestion cron Worker
```

**If the dev server runs on a different machine than the browser**, the browser must still
reach it as `http://localhost:8788`; browsing `http://<host>:8788` breaks in two places.
`/api/alerts` 303-redirects to the production relay, whose CORS allowlist
(`oref-relay/index.js`, `DEFAULT_ALLOWED_ORIGINS`) covers only `oref-map.org` and the
localhost origins, so the fetch is blocked; and `functions/locations_polygons.json.js`
serves the local static polygons file only when the hostname is
`localhost`/`0.0.0.0`/`127.0.0.1`. Forward the port instead:

```bash
ssh -fNT -L 8788:localhost:8788 <host>
```

`?f-debugapi=oref-direct` (forces a direct fetch in the Pages Function) is no workaround
anymore: CloudFront answers it with 403.

## Structure

- `web/index.html` — Single-file map page (all JS/CSS inline)
- `web/prediction-mode.js` — Launch-direction prediction overlay (lazy-loaded)
- `web/oref_points.json` — Location → [lat, lng] lookup, loaded on demand by the ellipse and prediction modes
- `functions/api/` — Pages Functions: 303-redirect alert requests to the relay; `day-history` serves R2
- `oref-relay/index.js` — Node/Express relay: polls Oref, serves `/api2/{alerts,history,alarms-history}` and `/status`. Not deployed by CI; updated by hand on its host (runbook: `oref-relay/SETUP.md`)
- `worker/` — Legacy placement-pinned proxy Worker (proxy1-3). Still deployed by CI, unused: CloudFront blocks it
- `ingestion/src/index.js` — Cloudflare Worker cron: fetches the relay's `/api2/alarms-history` and appends to R2 day-history files
- `tools/backfill_history.py` — Manual script that adds entries missing from R2 day-history files, from the oref archive. Run from a residential Israeli connection
- `tools/audit_history.py` — Compares R2 with the oref archive (read-only report); `--apply` rewrites files to match it (exact seconds)
- `tools/poll-coderabbit.sh` — Polls CodeRabbit review status on a PR via GitHub commit status API
- `docs/map-requirements.md` — Feature requirements doc

## Docs — when to read which file

Read the relevant doc before making changes in that area:

| Task | Read |
|------|------|
| Operating the relay: deploy, health checks, systemd units, adding a second relay | `oref-relay/SETUP.md` (design and CloudFront block: `docs/architecture.md`) |
| Map rendering, basemap tiles, polygon source, API proxy architecture, Cloudflare setup | `docs/architecture.md` |
| Changing map bounds, replacing or extending PMTiles on R2, understanding tile coverage | `docs/architecture.md` § "Basemap Tiles (PMTiles on R2)" |
| Ellipse mode behavior, geometry math, cluster algorithm | `docs/ellipse-feature.md` |
| Alg-C ellipse service (Python backend), request/response format | `docs/ellipse-alg-C.md` |
| Ellipse probability window metric | `docs/ellipse-probability-window.md` |
| Feature requirements, UX decisions | `docs/map-requirements.md` |
| Oref API endpoints, response shapes, geo-blocking | `docs/oref-sources.md` (and this file) |

## Replacing the basemap tiles (one-time)

When the user asks to change or extend the PMTiles coverage:

1. **Download a new PMTiles file** using the `pmtiles` CLI (install: `brew install protomaps/homebrew-go-pmtiles/go-pmtiles`). It extracts only the needed bbox via HTTP range requests — no full 120 GB download:
   ```bash
   pmtiles extract https://build.protomaps.com/20260409.pmtiles middle-east.pmtiles \
     --bbox=22,3,73,50 --maxzoom=10 --download-threads=4
   ```
   Replace `20260404` with a recent date from https://maps.protomaps.com/builds/.
   The bbox format is `MIN_LON,MIN_LAT,MAX_LON,MAX_LAT`.

2. **Upload to R2** with:
   ```bash
   wrangler r2 object put <bucket-name>/middle-east.pmtiles \
     --file=<path-to-downloaded-file>.pmtiles \
     --content-type=application/vnd.mapbox-vector-tile
   ```
   The bucket name is visible in Cloudflare dashboard → R2. The public URL does not change.

3. **Update `maxBounds` in `web/index.html`** (search for `maxBounds`) to match the new bounding box.

4. **Verify** by running `npx pmtiles show <url>` to confirm the new bounds.

## Feature flags

Beta/debug features are gated behind URL parameters with an `f-` prefix (e.g. `?f-log`). On page load, a single block of JS parses all `f-*` params and:

1. Populates `window.FF` — a global dict keyed by flag name (e.g. `FF.ellipse`). Boolean flags store `true`; value-carrying flags (e.g. `?f-debugapi=host`) store the string value.
2. Adds a CSS class `f-<name>` to `<body>` — enabling pure-CSS gating.

**To gate a new feature:**
- **CSS-only** (e.g. hiding a menu item): add `class="f-gated"` to the element, then add a CSS rule `body.f-<name> #element.f-gated { display: block !important; }`.
- **JS-only**: check `if (FF.myfeature) { ... }`.

**Current flags:** `f-log` (on-screen console overlay), `f-debugapi` (force API proxy host), `f-predict` (launch source prediction lines, experimental).

## Oref API details

### Live Alerts API
- **URL**: `https://www.oref.org.il/warningMessages/alert/Alerts.json`
- Returns current active alert as JSON, or a BOM-only (`\ufeff`) empty body when no alert is active.
- Required headers: `Referer: https://www.oref.org.il/` and `X-Requested-With: XMLHttpRequest`
- Shape: `{"id", "cat", "title", "data": ["location", ...], "desc"}`
- `data` is an **array** of location strings.
- Snapshot of what's active *right now*. Short-lived alerts (including all-clears) may only last a few seconds and can be missed between polls.

### History API
- **URL**: `https://www.oref.org.il/warningMessages/alert/History/AlertsHistory.json`
- Returns ~1 hour of recent alerts (entries expire by age, not by count).
- Shape: `[{"alertDate", "title", "data": "location", "category"}, ...]`
- `data` is a **string** (single location), unlike the live API.
- `alertDate` format: `"YYYY-MM-DD HH:MM:SS"`
- Reliable record of all alerts including all-clears. Use this to reconstruct current state on page load.
- Also feeds into the timeline's `extendedHistory` to fill the R2 day-history lag (~3-18 min).

### Category numbers are unreliable
Do **not** use `cat`/`category` for classification — the same number is reused for different alert types across the two APIs. Always classify by **title text**.

### Known alert titles (as of March 2026)

| Title | Meaning | Map state |
|---|---|---|
| `ירי רקטות וטילים` | Rocket/missile fire | 🔴 Red |
| `ירי רקטות וטילים - היכנסו למרחב המוגן` | Rocket/missile fire + enter shelter (combined form) | 🔴 Red |
| `חדירת כלי טיס עוין` | Hostile drone/aircraft | 🟣 Purple |
| `נשק לא קונבנציונלי` | Non-conventional weapon | 🔴 Red |
| `חדירת מחבלים` | Terrorist infiltration | 🟤 Brown (#a0522d; distinct from rockets, deliberately absent from legend) |
| `חדירת מחבלים - אין לצאת מהמרחב המוגן` | Terrorist infiltration — stay in shelter | 🟤 Brown (stricter variant) |
| `היכנסו מייד למרחב המוגן` | Enter shelter immediately | Inherit (red/purple/brown from prior alert; red if none) |
| `היכנסו למרחב המוגן` | Enter the shelter | Inherit (red/purple/brown from prior alert; red if none) |
| `יש להיכנס למרחב מוגן בזמן ההתגוננות העומד לרשותכם.` | Enter shelter within your available defense time | Inherit (red/purple/brown from prior alert; red if none) |
| `בדקות הקרובות צפויות להתקבל התרעות באזורך` | Early warning — Iran launch, sirens expected in ~10 min | 🟡 Yellow |
| `על תושבי האזורים הבאים לשפר את המיקום למיגון המיטבי בקרבתך...` | Preparedness notice — improve shelter position, enter shelter if alert received | 🟡 Yellow |
| `יש לשהות בסמיכות למרחב המוגן` | Stay near the shelter | 🟡 Yellow |
| `התקרבו למרחב מוגן` | Approach a protected space (preparedness, milder than `היכנסו מייד`) | 🟡 Yellow |
| `איום מלבנון - התקרבו למרחב מוגן` | Threat from Lebanon — approach a protected space | 🟡 Yellow |
| `ירי רקטות וטילים - האירוע הסתיים` | Rocket event over | 🟢 Green (fades) |
| `חדירת כלי טיס עוין - האירוע הסתיים` | Aircraft event over | 🟢 Green (fades) |
| `ניתן לצאת מהמרחב המוגן` | Can leave shelter | 🟢 Green (fades) |
| `ניתן לצאת מהמרחב המוגן אך יש להישאר בקרבתו` | Can leave shelter but stay near it | 🟡 Yellow |
| `הסתיים אירוע חדירת מחבלים - ניתן לצאת מהבתים` | Terrorist event over, can leave home | 🟢 Green (fades) |
| `אירוע חדירת מחבלים הסתיים` | Terrorist event over (variant phrasing) | 🟢 Green (fades) |
| `השוהים במרחב המוגן יכולים לצאת...` | Shelter occupants can exit | 🟢 Green (fades) |
| `תושבי האזורים הבאים אינם צריכים לשהות יותר בסמיכות למרחב המוגן.` | No longer need to stay near shelter | 🟢 Green (fades) |
| `סיום שהייה בסמיכות למרחב המוגן` | End of stay near shelter | 🟢 Green (fades) |

- Green titles are matched by substring (`הסתיים` — covers `האירוע הסתיים` and `אירוע חדירת מחבלים הסתיים`; `ניתן לצאת` (excluding titles that also contain `להישאר בקרבתו`), `החשש הוסר`, `יכולים לצאת`, `אינם צריכים לשהות`, `סיום שהייה בסמיכות`) to catch variants. The bare title `עדכון` ("update") is also green.
- Yellow titles are matched by exact string or substring: `לשפר את המיקום למיגון המיטבי`, `להישאר בקרבתו`, `התקרבו למרחב מוגן` (substring — also catches the `איום מלבנון - …` prefixed form).
- Threat titles (red `ירי רקטות וטילים`, purple `חדירת כלי טיס עוין`, brown `חדירת מחבלים`) are matched by **substring**, so combined forms like `<threat> - היכנסו למרחב המוגן` classify by threat. The green "ended" check runs first, so `<threat> - האירוע הסתיים` stays green.
- API sometimes uses double spaces in titles — normalize with `.replace(/\s+/g, ' ')` before matching.
- Unknown titles default to Red and log a console warning.
- The `היכנסו ... למרחב המוגן` titles and `יש להיכנס למרחב מוגן בזמן ההתגוננות העומד לרשותכם` (matched by substring `בזמן ההתגוננות העומד לרשותכם`) are generic shelter commands and don't specify a threat type. They preserve the location's existing red/purple/brown state; if none, they default to red. These titles never appear in the R2 day-history archive (Oref doesn't push them).

### Extended History API (alert archive)
- **URL**: `https://www.oref.org.il/api/v1/AlertHistory/heb?from=YYYY-MM-DD&to=YYYY-MM-DD&cities=` (`to` is exclusive). Requires a full browser `User-Agent`.
- 200 entries per page, newest first; next page via `lastCreatedOn`/`lastTitle`/`lastCityName` from `lastRetrievedAlarm`.
- Shape: `{"lastRetrievedAlarm": {...}, "alarmsGroupedByDate": [{"key": "DD.MM.YYYY", "value": [{"data", "time": "HH:MM:SS", "dateTime": "YYYY-MM-DDTHH:MM:00", "category", "category_Desc", "rid"}]}]}`
- The relay's `/api2/alarms-history` returns at least the last 60 minutes of it in the old flat shape `{"data", "alertDate": "YYYY-MM-DDTHH:MM:SS", "category", "category_desc", "rid"}`, with exact seconds. It answers **502** if Oref can't be reached or the paging hits its safety cap, so ingestion never records a partial window.
- `category_desc` is the alert title. Classify the same way. `rid` is a unique ID per entry — used for deduplication.
- Replaces `alerts-history.oref.org.il/Shared/Ajax/GetAlarmsHistory.aspx` (hostname gone since ~2026-11; it rounded `alertDate` to the minute). See `docs/oref-sources.md`.
- **Not used by the client UI** — only consumed by the ingestion worker to populate R2 day-history. The regular history API (~50-60 min coverage) fills the R2 lag for the timeline.

### Dual polling rationale
The live API is polled every 1s for immediate danger display. The history API is polled every 10s because all-clear events are short-lived in the live API and would be missed — the history API is the reliable source for state transitions to green.

### Other available endpoints (not currently used; need a browser `User-Agent`)
- `https://www.oref.org.il/alerts/alertCategories.json` — alert category definitions
- `https://www.oref.org.il/alerts/alertsTranslation.json` — localized alert text
- `https://www.oref.org.il/alerts/RemainderConfig_heb.json` — shelter duration per area
- `https://www.oref.org.il/districts/districts_heb.json` — districts/areas list
- `https://www.oref.org.il/districts/cities_heb.json` — cities list with metadata
- `https://www.oref.org.il/districts/citiesNotes_heb.json` — per-city notes

### Geo-blocking and CloudFront
Since late November 2026 `www.oref.org.il` is behind **AWS CloudFront**, which returns **HTTP 403** to datacenter/cloud IPs **even inside Israel** (Cloudflare Workers and Pages Functions at TLV, Oracle Cloud). Non-Israeli IPs are blocked as before. Only residential Israeli connections work, so all Oref calls go through the relay. `/api/v1/*` and static JSON files also need a full browser `User-Agent`. See `docs/architecture.md` § "Access to Oref" and `docs/oref-sources.md`.

**Cloudflare Worker cron triggers do not obey placement** — a cron worker always runs from a non-Israeli colo. Placement no longer helps anyway, since CloudFront blocks Cloudflare egress IPs.

**Never put the relay's hostname or host details in this repo** beyond what the code already contains: the repo is public.
