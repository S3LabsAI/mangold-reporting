# mangold-reporting

GOAL reporting site for Mangold & Associates. Static HTML, no build step, no dependencies.

| Path | Page |
| --- | --- |
| `index.html` | Report hub: 60 and 30 day account snapshots, one card per report |
| `reports/campaign-overview.html` | Auto and Home together, life of the campaigns (Nov 17 to Dec 31, 2026) |
| `reports/30-day-comparison.html` | Auto and Home together, Dec 2 to Dec 31, 2026 compared with Nov 2 to Dec 1, 2026 |
| `reports/auto-campaign.html` | Auto (IA), last 60 days (Nov 2 to Dec 31, 2026) and last 30 days (Dec 2 to Dec 31, 2026) |
| `reports/home-campaign.html` | Home (IA), last 60 days and last 30 days |

Each page is a single self-contained file. The only external request is the Sora and Outfit webfonts from Google Fonts. Pages follow the viewer's light or dark setting, carry a toggle, and print in light mode.

`vercel.json` serves the repo root as a static site with clean URLs. Search engines are blocked with an `X-Robots-Tag` header and `robots.txt`. Anyone with the link can still open the pages.

Preview locally:

```sh
python3 -m http.server 8000
```
