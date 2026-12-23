# Live2Sport Sports Data & Bet Analytics (Antigravity Plugin)

Zero-auth Google Antigravity plugin powered by the hosted Remote MCP server at `https://live2sport.com/mcp`.

## What It Includes

- **Remote MCP Server (`live2sport-mcp`)**: `https://live2sport.com/mcp` (Streamable HTTP, zero-auth, Remote Agents compatible)
- **Skill (`sports-data-analytics`)**: Guides the agent across all 5 read-only tools:
  - `list_sports` — 27+ supported sports disciplines
  - `list_matches` — Daily fixtures, live/finished scores, global TV broadcast channels, and market odds
  - `get_league_benchmarks` — 1,468-league historical benchmarks (350,000+ matches: vig %, favorite win %, upset %, draw %, Over 2.5 / BTTS)
  - `check_bet` — Single-bet no-vig fair probability, margin, and structural risk evaluation
  - `check_parlay` — Multi-leg accumulator compounded vig, hidden fee per $100, and fair combined odds

## Install

```bash
agy plugin install https://github.com/nazarini18/live2sport-antigravity-plugin
```

## Links

- Sports API & MCP Docs: https://live2sport.com/sports-api.php
- Global Sports Data Index: https://tvevents.org/sports-index/
- Bet Sanity Checker: https://tvevents.org/tools/bet-checker/
- Parlay Reality Checker: https://tvevents.org/tools/parlay-checker/
