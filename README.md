# oref-map — מפת העורף

Live map of Israel showing [Pikud HaOref](https://www.oref.org.il) (Home Front Command) alerts as colored area polygons per location.

**Live**: https://oref-map.org

<table>
  <tr>
    <td align="center"><img src="web/og-image.jpg" width="480" alt="Desktop"/><br/>Desktop</td>
    <td align="center"><img src="web/screenshot-mobile.jpg" width="200" alt="Mobile"/><br/>Mobile</td>
  </tr>
</table>

## Features

- Colored Voronoi area polygons per location — adjacent same-colored areas merge into contiguous zones
- Timeline to replay any day since the war began (2026-02-28)
- Sound alerts — optional audio notifications for new alerts (muted by default, toggle via 🔇)
- Click any area to see its alert history
- About modal — click ⓘ or the title for info and disclaimer

| Color | Meaning |
|-------|---------|
| 🔴 Red | Rocket/missile fire |
| 🟣 Purple | Drone/aircraft infiltration |
| 🟤 Brown | Terrorist infiltration |
| 🟡 Yellow | Early warning / preparedness — go near your shelter, sirens may follow |
| 🟢 Green | Event ended (fades out after 2 minutes) |

## Development

```sh
./web-dev        # start dev server at http://localhost:8788
```

Requires [Node.js](https://nodejs.org) and `npx` (comes with npm). Uses [Wrangler](https://developers.cloudflare.com/workers/wrangler/) to serve `web/` and run the API proxy functions locally.

The polygon data file (`locations_polygons.json`) is not in the repo — `./web-dev` downloads it automatically from the live site if missing.

## Deploy

Pushing to `main` deploys the [Cloudflare Pages](https://pages.cloudflare.com) site and the ingestion Worker through GitHub Actions. To deploy the site by hand:

```sh
./deploy
```

The relay (`oref-relay/`) is updated by hand on its host; see `oref-relay/SETUP.md`.

## Structure

```
web/
  index.html          # single-file map app (all JS/CSS inline)
  oref_points.json    # location → [lat, lng] lookup
functions/
  api/
    alerts.js, history.js, alarms-history.js  # thin wrappers around _proxy.js
    _proxy.js         # 303-redirects alert requests to the relay
    day-history.js    # serves a day's alert history from R2
    analytics.js      # Cloudflare analytics summary for visitor counts
    analytics-daily.js # daily visit counts for the about page
oref-relay/
  index.js            # relay: polls Oref from a residential Israeli connection
ingestion/
  src/index.js        # cron Worker: appends the archive to R2 day files
tools/                # backfill and audit scripts for the R2 history
worker/               # legacy proxy Workers, unused (Oref blocks them)
```

## Contributing

Contributions are welcome! This is a civic project built for anyone in Israel who wants better situational awareness during alerts.

Ways to help:
- **Bug reports** — open an issue if something looks wrong
- **Location data** — if a polygon is missing or misplaced, open an issue with the location name
- **Features & fixes** — PRs are very welcome! Please keep each PR focused on a single feature or fix. For anything beyond a small bug fix, open an issue first so we can discuss the approach before you invest the effort
- **Feature flags** — beta/experimental features are gated behind `f-` URL params (e.g. `?f-log`). To add a new flag, check `FF.<name>` in JS or use the `f-gated` CSS class for visibility toggling. See `CLAUDE.md` for details.

To run locally, see the [Development](#development) section above.

## Author

Created by [Maor Conforti](https://github.com/maorcc).

## Contributors

Thanks to [@uripeer3](https://github.com/uripeer3), [@tomerkon](https://github.com/tomerkon), [@michalrymland](https://github.com/michalrymland), [@ravitzm21](https://github.com/ravitzm21), [@tomeras91](https://github.com/tomeras91), and [@talmiller2](https://github.com/talmiller2) for contributing to this project.

## Data

Polls the Oref APIs through the relay:

- **Live alerts** (`/api/alerts`) — every 1 second
- **History** (`/api/history`) — every 10 seconds
