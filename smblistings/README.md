# SMB Listings for Claude

Businesses for sale from public marketplaces and broker sites, with asking price, revenue, cash flow and multiple. SMB Listings checks most sites every day. The biggest ones can take longer. This plugin gives Claude two things in one install:

- **The SMB Listings MCP server** (`https://smblistings.ai/api/mcp`): search listings, pull valuation comps, save a buy box that emails you new matches.
- **The deal-sourcing skill**: a workflow that turns "find me a business to buy" into a buy box, a filtered search, a comps check and a loan check on each listing, and a shortlist that says call, ask first or pass, with questions for the broker. It also keeps an eye on how many of your month's listings are left.

You need an SMB Listings account. Sign up at https://smblistings.ai/sign-up; the Free plan includes 100 listings a month, no card. A business counts once a month, the first time it comes back, and comps use none. Buyer is $49 a month for 2,500 listings and Pro is $199 for 10,000: https://smblistings.ai/pricing

## Claude Code

```text
/plugin marketplace add dvnrsn/smblistings-plugin
/plugin install smblistings@smblistings
```

Restart Claude Code if it asks, then run `/mcp`, pick `smblistings` and sign in. No API key needed: you approve the connection on smblistings.ai and that's it.

## claude.ai and Claude Desktop

The plugin format is Claude Code only, so add the two halves separately:

1. **Connector**: open Customize, then Connectors, then Add custom connector. Name it `SMB Listings`, use the URL `https://smblistings.ai/api/mcp`, click Connect and sign in. On Team and Enterprise plans an owner adds it under Organization settings, then Connectors.
2. **Skill**: zip the `skills/deal-sourcing` folder (the zip should contain the `deal-sourcing` folder with `SKILL.md` inside), then upload it under Customize, then Skills.

## What it connects to

Only the SMB Listings server at `https://smblistings.ai/api/mcp`, with the account you sign in to. It sends your search filters, any buy box you save, and feedback you approve. It runs no scripts and reads no files on your computer.

## Try it

- "Find me an HVAC business in Texas making $200K to $1M a year."
- "Is this listing priced fairly?" (paste the SMB Listings id or describe it)
- "Set up my buy box: home services in the Southeast, $1M to $3M, and email me new ones."
- "What's new for my buy box this week?"

## What it won't do

It won't tell you what a business actually sold for. The comps are asking prices, and the skill says so every time. Sellers are optimists; this is the nearest thing to a cure we've found.

It also won't do your diligence. It gets you to the first broker call with better questions.

## Links

- API and MCP docs: https://smblistings.ai/docs
- Valuation multiples by industry: https://smblistings.ai/data/valuation-multiples

## License

MIT, for the files in this plugin. The listings data comes from your SMB Listings account and is covered by the terms at https://smblistings.ai/terms.
