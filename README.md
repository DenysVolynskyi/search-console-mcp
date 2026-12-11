# Google Search Console MCP server (hosted): connect Search Console to Claude and ChatGPT

A remote, read-only Google Search Console MCP server by [Variafy](https://www.variafy.com). Connect it to Claude, ChatGPT, Claude
Code, Cursor or any MCP client, connect your Google account once in Variafy, and ask about queries, pages, clicks and positions in plain language.
Nothing to install or run.

```
https://www.variafy.com/mcp
```

## What you can ask

- "Queries where we rank 5 to 15 with more than 100 impressions in the last 28 days."
- "Pages that lost the most clicks compared with the previous month."
- "Which queries bring clicks to the pricing page?"
- "Do we pay for Google Ads clicks on queries where we already rank in the top 3?"

## What it does

- **Reads** Search Console properties you can access: queries, pages, countries, devices, clicks, impressions, CTR and position.
  Read-only.
- **Next to your ads**: Google Ads, Meta Ads, GA4, Amazon Ads and Pinterest Ads in the same conversation.

## Is there an official Search Console MCP server?

As of 23 October 2026, Google's list of supported MCP servers does not include Search Console. Community servers exist that you
run yourself with your own Google Cloud credentials. Variafy is hosted: one address, and your Google account is connected once in Variafy.

Step-by-step setup for ChatGPT and Claude:
[variafy.com/guides/connect-search-console-to-chatgpt-claude](https://www.variafy.com/guides/connect-search-console-to-chatgpt-claude).
## Connect in one minute

The server address is `https://www.variafy.com/mcp`. There is nothing to install or run. You sign in with your Variafy account
(OAuth) the first time the assistant uses it.

| Client | How to add it |
|---|---|
| ChatGPT | Find **Variafy** in the ChatGPT app directory and connect it. |
| Claude | Find **Variafy** in the Claude connector directory, or add a custom connector with the address above. |
| Claude Code | `claude mcp add --transport http variafy https://www.variafy.com/mcp`, then `/mcp` to sign in. |
| Cursor | Add `{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp" } } }` to `~/.cursor/mcp.json`. |
| Codex, Gemini CLI | Install the plugin from [variafy-plugins](https://github.com/DenysVolynskyi/variafy-plugins). |
| Other MCP clients | Use the address above. Clients without OAuth can send a token from the Variafy console as `Authorization: Bearer …`. |

Check that it works: ask *"Call start_here and show my ad accounts."*

## Plans

The free plan needs no card: one ad account per platform and 50 changes a month. Reading data and pausing ads never count
toward the limit. Paid plans start at $39 a month. Details: [variafy.com/#pricing](https://www.variafy.com/#pricing).

## About this repository

Variafy is a hosted service, so this repository holds no server code: it documents how to connect it. The connector is listed in
the official MCP Registry as `com.variafy/variafy`. Variafy is independent and not affiliated with Meta or Google.

- Help and setup for every assistant: [variafy.com/help](https://www.variafy.com/help)
- Privacy: [variafy.com/privacy](https://www.variafy.com/privacy) · Terms: [variafy.com/terms](https://www.variafy.com/terms)
- Support: support@variafy.com · Issues and questions: open an issue in this repository.
