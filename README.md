# libraryledger

Game library backlog, account value and hardware compatibility analysis, rebuilt. libraryledger is a local forwarding client for the hosted MCP service at api.gamerspilot.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`steam_backlog`** — Summarise a Steam library's backlog: total games, how many were never played, total playtime, the most-played game, a playtime distribution, and highly rated games the player owns but has never opened. Required: `profile`.
- **`steam_account_value`** — Estimate what a Steam library is worth: replacement cost at current US Steam prices, full retail value, value at every game's all-time low, value of never-played games, cost per hour, and how many games were priced. Required: `profile`.
- **`should_i_buy_game`** — Decide whether a player should buy a specific game, from their own library: whether they already own it, how many barely-played games in the same genres they own (with examples), and today's best price against the all-time low. Required: `profile`, `game`.
- **`steam_machine_compatibility`** — Check a player's 40 most-played Steam games against Valve's Steam Machine and Steam Deck ratings (Verified, Playable, Unsupported), with shares weighted by playtime. Required: `profile`.
- **`steam_family_plan`** — For 2 to 6 Steam profiles, show what a Steam Family would pool: shared library size, what each member gains and brings, games several members bought separately, and games excluded from Family Sharing. Required: `profiles`.
- **`steam_game_stats`** — Look up one Steam game by name: Metacritic and Steam user scores, how hard it is to 100% (average achievement unlock rate and percentile against other Steam games), and best current price with the all-time low. Required: `game`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/libraryledger mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "libraryledger": {
      "command": "npx",
      "args": ["-y", "@reneturcios/libraryledger", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/libraryledger
docker run --rm ghcr.io/cloudcorprecords/libraryledger steam_backlog '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
libraryledger steam_backlog '{"profile":"test profile"}'
libraryledger steam_account_value '{"profile":"test profile"}'
libraryledger --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `LIBRARYLEDGER_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://api.gamerspilot.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so libraryledger sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `libraryledger error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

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
