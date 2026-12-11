# goalodds

Live soccer prediction-market odds, order-book depth and fixtures from Polymarket, rebuilt. goalodds is a local forwarding client for the hosted MCP service at api.frontofgoal.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_match_data`** — Fetch full context for one Front of Goal event page: teams, kickoff, venue, referee, form, and every market with live odds and CLOB token IDs. Required: `event_slug`.
- **`get_live_odds`** — Current midpoint price for up to 20 Polymarket CLOB token IDs (from get_match_data's outcomes). Required: `token_ids`.
- **`get_order_book`** — Bid/ask levels for one Polymarket CLOB token ID. Required: `token_id`.
- **`list_upcoming_matches`** — Upcoming fixtures with kickoff time, teams, and competition.
- **`get_biggest_movers`** — Soccer markets with the largest 1-day price swings, above a minimum liquidity floor.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/goalodds mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "goalodds": {
      "command": "npx",
      "args": ["-y", "@reneturcios/goalodds", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/goalodds
docker run --rm ghcr.io/cloudcorprecords/goalodds get_match_data '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
goalodds get_match_data '{"event_slug":"example-slug"}'
goalodds get_live_odds '{"token_ids":["a","b"]}'
goalodds --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `GOALODDS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://api.frontofgoal.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so goalodds sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `goalodds error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
