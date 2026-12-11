# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.frontofgoal/odds-api MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_match_data`, `get_live_odds`, `get_order_book`, `list_upcoming_matches`, `get_biggest_movers` — the kept captured surface, 5 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `goalodds error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
