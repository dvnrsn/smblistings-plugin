# SMB Listings plugin and MCP server

Ask your AI to find you a business to buy. SMB Listings gathers businesses for sale from public marketplaces and broker sites, with asking price, revenue, cash flow and multiple. We check most sites every day. The biggest ones can take longer.

This repository has two ways in:

- **The Claude Code plugin**: the MCP server plus a deal-sourcing skill that searches, checks each asking price against similar listings, works out whether a loan would still leave you paid, and tells you which one to call first.
- **The hosted MCP server**, for Claude, ChatGPT, VS Code, Cursor and any other app that takes a remote MCP server. There is nothing to install or run.

You need a free account: https://smblistings.ai/sign-up. The Free plan includes 100 listings a month, no card. Paid plans are at https://smblistings.ai/pricing.

## Install the plugin in Claude Code

```text
/plugin marketplace add dvnrsn/smblistings-plugin
/plugin install smblistings@smblistings
```

Run `/mcp`, pick `smblistings` and sign in. Then try:

> Find me an HVAC business in Texas making $200K to $1M a year.

Setup for claude.ai and Claude Desktop, what it sends and what it won't do: [smblistings/README.md](smblistings/README.md).

## Connect the MCP server on its own

| | |
| --- | --- |
| Address | `https://smblistings.ai/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, or an API key from your [dashboard](https://smblistings.ai/dashboard) sent as `Authorization: Bearer <key>` |
| Official MCP Registry name | `ai.smblistings/smblistings` |

**Claude and ChatGPT**: add a custom connector with the address above and sign in when it asks.

**VS Code with GitHub Copilot**: add this to `.mcp.json` in your workspace, with your key in the `SMBLISTINGS_API_KEY` environment variable.

```json
{
  "mcpServers": {
    "smblistings": {
      "type": "http",
      "url": "https://smblistings.ai/api/mcp",
      "headers": { "Authorization": "Bearer ${SMBLISTINGS_API_KEY}" }
    }
  }
}
```

Cursor, Codex, Gemini CLI, Zed, Cline and others: https://smblistings.ai/docs

## Tools

| Tool | What it does |
| --- | --- |
| `search_listings` | Search by industry, place, price, revenue, cash flow and more |
| `get_listing` | One business, with every site it's on and its price history |
| `new_listings` | Businesses that recently came on the market |
| `listing_changes` | Price cuts, restated figures, and deals under contract or gone |
| `get_comps` | What similar businesses ask, plus SBA loans on closed acquisitions |
| `loan_payments` | The monthly payment on a purchase and what's left for you |
| `draft_loi` | A draft letter of intent for your attorney (Buyer and Pro plans) |
| `buy_box_quiz` | A few questions that turn into a saved buy box |
| `save_buy_box` | Save what you're looking for, and get new matches by email or in a queue for your agent |
| `list_buy_boxes` | Your saved buy boxes |
| `delete_buy_box` | Delete one |
| `buy_box_matches` | Listings that match a buy box |
| `next_matches` | Unread matches in an agent's queue |
| `ack_matches` | Clear the matches you've handled |
| `list_sources` | The sites the listings come from |
| `exclude_sources` | Leave sites out of your results |
| `get_credits` | Your plan and how many listings are left this month |
| `send_feedback` | Send us a message, once you've approved it |

Prices are asking prices, not sale prices, and the financials are the seller's own.

## What's in this repository

The plugin, the skill and the server's setup details. The server itself is hosted at smblistings.ai and its code isn't here.

Questions or a wrong listing: open an issue, or ask your assistant to send us feedback.

## License

MIT, for the files here. The listings data is covered by the terms at https://smblistings.ai/terms.
