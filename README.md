# B5 Stock Dashboard Data

Automated public data feed for the B5 Stock Command Center.

- Source: Google Sheets
- Refresh: daily at 07:15 Asia/Bangkok
- Output: `data/stock.json`

## Dashboard

- Web page: https://amnattyy-cyber.github.io/b5-stock-dashboard/ (GitHub Pages, served from the repo root)
- The page reads `data/stock.json` from this repo, so it updates whenever the data refresh commits.
