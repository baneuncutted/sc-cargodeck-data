# SC CargoDeck - Open Star Citizen Market Data & Remote MCP

Open monthly economy snapshots for Star Citizen (Stanton, Pyro and Nyx), published by [SC CargoDeck](https://sccargodeck.com).

All figures come from live UEX Corp market feeds combined with verified player terminal scans from [Price Capture](https://sccargodeck.com/en/price-capture), aggregated over rolling 30-day windows.

## Live Pages & Direct Downloads

- **Interactive Market Report (EN):** https://sccargodeck.com/en/market-report
- **Marktbericht (DE):** https://sccargodeck.com/de/marktbericht
- **Rapport marché (FR):** https://sccargodeck.com/fr/rapport-marche
- **Live JSON API:** https://sccargodeck.com/api/market-report.json
- **Live CSV API:** https://sccargodeck.com/api/market-report.csv
- **Trade Route Planner:** https://sccargodeck.com/

## Files in This Repository

- `latest/market-report.json` and `latest/market-report.csv` hold the newest monthly snapshot.
- `data/YYYY-MM/` archives each monthly release so historical patch-to-patch comparisons stay reproducible.
- `server.json` and `smithery.yaml` describe the free, read-only SC CargoDeck remote MCP server.

### CSV Columns

`commodity`, `patch`, `period_days`, `median_buy_auec`, `median_sell_auec`, `best_buy_auec`, `best_buy_station`, `best_buy_system`, `best_sell_auec`, `best_sell_station`, `best_sell_system`, `best_margin_auec`, `change_30d_pct`, `volatility_pct`, `stability`, `terminals`, `samples`, `player_scans`

## Remote MCP Server (`com.sccargodeck/mcp`)

SC CargoDeck exposes a free, read-only Streamable HTTP MCP endpoint for Claude, ChatGPT, Gemini, Cursor, VS Code and local LLMs:

- **Endpoint:** `https://sccargodeck.com/mcp`
- **Official MCP Registry ID:** `com.sccargodeck/mcp`
- **Setup Guide:** https://sccargodeck.com/mcp
- **Discovery Files:**
  - https://sccargodeck.com/.well-known/mcp/server.json
  - https://sccargodeck.com/.well-known/mcp/server-card.json
  - https://sccargodeck.com/.well-known/ai-catalog.json

## License & Attribution

Published under **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/).

Free to reuse in spreadsheets, videos, bots and community analysis with attribution:

> Source: SC CargoDeck (https://sccargodeck.com/en/market-report)

*Unofficial Star Citizen fan project, not affiliated with Cloud Imperium Games.*
