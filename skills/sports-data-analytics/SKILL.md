---
name: sports-data-analytics
description: Query live sports fixtures, scores, global TV broadcast channels, 1,468-league bookmaker margin and upset benchmarks, and run no-vig Bet Sanity or Parlay Reality math via the Live2Sport Remote MCP server.
---

# Live2Sport Sports Data & Bet Analytics

Use the `live2sport-mcp` Remote MCP server (`https://live2sport.com/mcp`) to answer questions about upcoming/live/finished sports matches, global TV broadcast listings, historical league market benchmarks, and transparent no-vig betting math.

## Available Tools

| Tool | Use When |
| --- | --- |
| `list_sports` | User asks which sports are supported or you need exact sport slugs (e.g. `soccer`, `basketball`, `tennis`, `hockey`, `esports`). |
| `list_matches` | User asks for today's/tomorrow's/recent fixtures, live or final scores, TV broadcast channels, or odds for a sport, league, or team. |
| `get_league_benchmarks` | User asks about bookmaker margin (vig), favorite win rate, upset rate, draw rate, or Over 2.5 / BTTS averages across 1,468 leagues (350,000+ matches). |
| `check_bet` | User wants to evaluate a single bet's fair no-vig probability, bookmaker margin, and structural risk signals against league benchmarks. |
| `check_parlay` | User wants to evaluate a multi-leg parlay/accumulator (compounded vig, hidden fee per $100, fair combined odds, and per-leg risk flags). |

## Response Guidelines

- Present fixtures, TV channels, and league comparisons in clean Markdown tables.
- For `check_bet` and `check_parlay`, always show the fair no-vig probability, the bookmaker margin (vig %), and the hidden cost per $100 stake clearly.
- Frame all bet and parlay outputs as transparent mathematical and statistical analysis, never as guaranteed financial or betting advice.
