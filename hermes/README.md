# AlphAI for Hermes Agent

Stock news, SEC filings, Form 4 insider trades, earnings reads and the macro calendar from
[AlphAI](https://alphai.io). Every article arrives already read: which tickers it touches, what it
means for each one, a category and a 1-10 relevance score, with a link to the source.

The package is two JSON files that point Hermes at AlphAI's hosted MCP server. There is no code in it.

## Install

You need Hermes Agent 1.0.0 or newer.

```
hermes plugins install alphai --enable
hermes mcp login alphai
```

The second command opens your browser. Sign in or create a free account, then approve access.

## Ask it something

- Using AlphAI, what are the most important stories on NVDA this week?
- Using AlphAI, which insiders bought their own stock in the last 7 days, and did several buy at the same company?
- Using AlphAI, what did Micron report last quarter compared with its own guidance?
- Using AlphAI, what is on the macro calendar tomorrow?
- Using AlphAI, brief me on my watchlist.

## Read-only

The plugin connects to `https://mcp.alphai.io/mcp?read_only=true`. At that address the server lists and
runs only the tools that read, and the sign-in asks for read scopes only, so nothing here can change your account.

Your news alerts are visible to the agent but not editable. Change them at
[alphai.io/account/alerts](https://alphai.io/account/alerts). If you want the agent to manage them
(Basic and Pro plans), add the full server yourself:

```
hermes mcp add alphai-full --url https://mcp.alphai.io/mcp --auth oauth
```

## Scheduled runs and servers without a browser

Sign in once and scheduled runs use the same login. On a machine with no browser, create an API key named
`hermes` at [alphai.io/account](https://alphai.io/account), put it in the profile's `.env` as
`ALPHAI_API_KEY` yourself (don't paste it into a chat), and add this to `config.yaml` instead of the plugin:

```yaml
mcp_servers:
  alphai:
    url: https://mcp.alphai.io/mcp?read_only=true
    headers:
      Authorization: "Bearer ${ALPHAI_API_KEY}"
```

If Hermes is already running, restart it (`hermes gateway restart`) so it picks up the key.

## Uninstall

```
hermes mcp logout alphai
hermes plugins remove alphai
```

Removing the plugin alone leaves the saved login on your machine, so sign out first. To revoke access on our side,
disconnect Hermes at [alphai.io/account/mcp-connections](https://alphai.io/account/mcp-connections).

## Limits

A free account has 20 calls a minute and 100 a day. Paid plans start at $2.99 a month:
[alphai.io/pricing](https://alphai.io/pricing).

## Where your data goes

Every tool call goes to `mcp.alphai.io` under your account, and the answer goes into your session, so your model
provider sees it. AlphAI keeps MCP request logs, including tool arguments, for about 90 days
([privacy policy](https://alphai.io/privacy)). The package has no telemetry.

AlphAI's analysis is AI-generated and meant for research. It is not investment advice, and the plugin cannot trade.

Questions: [info@alphai.io](mailto:info@alphai.io)
