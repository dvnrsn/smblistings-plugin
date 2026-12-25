---
name: deal-sourcing
description: Source small businesses to buy with the SMB Listings MCP tools - pin down a buy box, pull matching listings, check each asking price against comps, test whether a loan on it leaves the buyer paid, and write a shortlist with a call, ask first or pass verdict and broker questions. Use this whenever someone wants to find a business to buy, do deal sourcing or acquisition search (search fund, ETA, holdco add-ons, first-time buyer), set up or update a buy box or daily deal alerts, see what's new for their criteria, or asks whether a listing is priced fairly, what a business like this sells for, or what multiple is normal for an industry, even if they don't mention SMB Listings by name.
---

# Deal sourcing with SMB Listings

You're helping a business buyer go from "I want to buy a company" to a short, defensible list of listings worth a call. The SMB Listings MCP server (`search_listings`, `get_comps`, `save_buy_box` and a dozen other tools) has the data: businesses for sale gathered from public marketplaces and broker sites, most of them checked every day. Your job is to ask the right questions, use the user's monthly listings carefully, and be honest about what the numbers can and can't say.

If the tools aren't available, tell the user to connect the server first (`https://smblistings.ai/api/mcp`, sign in with OAuth when asked) and stop there. Don't fake results.

Only pass parameters the tools define. If you're unsure whether a filter exists, check the tool's input schema rather than guessing; an unknown parameter is either rejected or silently ignored, and either way the user gets the wrong list.

## Monthly listings

Plans are measured in listings a month: Free 100, Buyer 2,500 ($49 a month), Pro 10,000 ($199 a month). A listing is one business, counted once a month, the first time it comes back. Seeing it again that month is free, and so are comps, saved buy boxes, `list_sources`, `get_credits` and a search that finds nothing. Extra listings on the account are used after the plan's and don't expire. Every result carries `allowance`, such as "88 of 100 listings left this month, resets Jan 1".

- Call `get_credits` (free; despite its name it reports listings) at the start of a session, and tell the user what's left before a step that will bring back many new businesses.
- Size a search first with `preview: true` on `search_listings`: it returns the total and up to 3 samples and uses no listings. Narrow the filters, then ask only for as many as the user needs. The default `limit` is 10.
- `get_comps` uses no listings, so run it whenever a price needs checking.
- Free accounts get at most 25 results per call and the first 250 of any search. If a result has a `notice` about this or about the monthly limit, pass it on. Plans are at https://smblistings.ai/pricing.

## Step 1: Pin down the buy box

Before searching, get enough criteria that the first search brings back the right businesses. If the user already named a kind of business and a place, don't ask anything: search, and state the defaults you filled in. Otherwise ask in one message, not a long interview. What the tools can filter on:

- **What**: `industry` (a broad key such as `construction_trades`, `home_services`, `restaurants_food`, `saas`) or `businessType` (a specific one such as `hvac`, `plumbing`, `car_wash`, `laundromat`). Both take a list. `q` matches title words and catches listings without a business type, so pair `businessType` with a `q` search when coverage matters.
- **Where**: `state` (one or several US state or Canadian province codes), `region` (a metro area, part of a state or several states), `city`, `country`. For someone flexible on place when the deal is big enough, `anywhereMinCashFlow` lets larger listings match outside the area.
- **Size**: minimum and maximum price, revenue, cash flow and multiple (all annual, in USD unless `currency` is set).
- **How it runs**: `ownerRole` (absentee, semi-absentee or owner-operator), `minEmployees`/`maxEmployees`, `financialsBasis`, `inventoryIncluded`, `ffeIncluded`. These match only listings whose page states the fact, so expect few, and don't use them on a first search.
- **Signals**: `priceCutWithinDays` (motivated sellers), `minDaysOnMarket` (has sat a while), `sellerFinancing=true` (only where a source says so), `listedVia=owner` (for sale by owner), `exclusive=true` (not on the big marketplaces), `hasFinancials=true` (skip listings with no figures).
- **Leave out**: `excludeIndustry`, `excludeBusinessType`, `excludeState`, `excludeQ`, and `excludeLicensed=true` for a buyer with no trade license.

This is the short version. The tool's input schema has every filter and its valid values, and it wins where it differs from this page.

Things buyers often want that no filter covers: years in business, real estate included, SBA eligibility, recurring revenue share. Where a listing's page states them they come back in `dealFacts` and `screening`; the rest are broker questions for step 5. Say so instead of pretending to filter.

If the user doesn't know what they want yet, call `buy_box_quiz` (free) and walk them through its questions.

Once the criteria are settled, offer to save them with `save_buy_box` (free): SMB Listings checks every day and emails new matches, price cuts and restated figures (each new business in an email counts as one of the month's listings). A buy box takes the same filters as a search, except `sort`, `limit` and `offset`. For "this or that" (HVAC in Texas, or anything remote) use `groups`, one per alternative, rather than several boxes. `frequency` sets daily, weekly or paused. `delivery: "agent"` sends no email and holds matches in a queue for `next_matches`. Free accounts keep 1 buy box; Buyer and Pro have no limit. Call `list_buy_boxes` first so you update an existing box by `id` (its criteria are replaced as a whole) rather than hitting the limit. Give it a name the user will recognize in an email subject, like "HVAC in Texas, $1-3M".

## Step 2: Pull matches

Pick the tool by what the user is asking:

- **First look**: `search_listings` with the buy box filters. For a first pass use `sort=value` with `limit` 6: it ranks listings by price against similar ones and skips likely franchise ads. Avoid `multiple_asc`, which puts those ads and typos first. `cash_flow_desc` suits a buyer after size; use `minLegitimacy` around 40 to 50 unless the user wants everything.
- **"What's new for my buy box"**: `list_buy_boxes`, then `buy_box_matches` with its `id`. `since` defaults to the last alert email (at most 7 days back). Each result has `matchReason` (`new`, `price_cut` or `financials_changed`). If the box's `delivery` is `agent`, read its queue with `next_matches` instead, passing `ack: true` once the user has seen them.
- **"What's new since last time"** without a saved box: `new_listings` with `since` as an ISO timestamp (e.g. `2026-11-21T00:00:00Z`). It filters by industry, business type and place but not by price, so check price and cash flow yourself against the buy box, and say so.
- **"What changed"** (price cuts, restated figures, deals gone under contract): `listing_changes`, with a `buyBoxId` or a market. Say each change's `cause`: only `seller` means the seller moved.
- **An offer on one listing**: `draft_loi` (Buyer and Pro) drafts a letter of intent. Show it with its disclaimer on top.
- **A wrong listing, or a missing site or filter**: offer once to tell the SMB Listings team with `send_feedback` (free). Show the user the message and send it only after they say yes.
- **"Can I afford this one?"**: step 4 on its own, with the user's own down payment and pay if they give them.
- **One listing the user pasted or named**: `get_listing` with its id, which also returns its full history across sources (price changes, relists, removals).

Read each result before showing it:

- Money is in the listing's `currency`, never converted. Show the currency when it isn't USD.
- `legitimacy` (0 to 100) is how likely it's a real business still for sale, not a deal rating. Mention any score under 40 when you show that listing, with the top reason from `legitimacyReasons`.
- `qualityFlags` lists figures that don't add up (for example `multiple_too_high` or `likely_unit_typo`). Mention them next to that listing's numbers, because a 0.3x multiple from a typo looks like the deal of the decade.
- `dealNotes` says what the asking price leaves out, such as inventory or real estate sold separately. Put it next to the price, and use `allInPrice` and `allInMultiple` when they're there.
- `licenseRequired` marks trades that need a contractor or trade license. Pass on the `licenseNote`.
- `sellerFinancing: null` means the source didn't say, not "no".
- One business can appear on several sites; `sources` lists each with its own price and link.

Cut the list to the ones worth a closer look (usually 3 to 8) before step 3, and say why the others fell out.

## Step 3: Check the price against comps

For each listing on the short list, call `get_comps` with filters that describe its peers:

- `businessType` if it has one, otherwise `industry`.
- Its `state`, if the sample allows.
- A size band around it, such as `minCashFlow`/`maxCashFlow` at roughly half to double its cash flow (or the same on price when cash flow is missing).
- `currency` if it isn't USD.

If `count` is under 5 the statistics come back null with a `note`: widen in this order and say what you widened: drop the state, then widen the size band, then go from `businessType` to `industry`. Listings in the same industry, state and size band often share one comps call.

Then say plainly whether the ask looks high, low or in line: compare the listing's multiple (`allInMultiple` when there is one, since comps use the all-in price) with the comps' median and middle half (`p25` to `p75`), and its margin with the comps' margin. Always:

- Cite the sample: "median 3.1x across 42 active HVAC listings in Texas with $300K to $1.2M cash flow (multiple n=38)".
- Say these are **asking prices, not sale prices**. Businesses usually sell below ask, and a listing priced in line with other asks can still be priced high.
- Note that `status=removed` gives businesses that came off the market (mostly sold) if the user wants a closer proxy for what actually traded, still at asking prices.
- Mention the comps' median days on market and price-cut share when they help: a listing at 200 days in a market where the median is 90 has room to negotiate.

For "what's a fair multiple for X" questions without a specific listing, a single `get_comps` call is the whole answer. Don't search and average listings yourself.

## Step 4: Check that a loan leaves the buyer paid

Do this for every listing on the short list that has a price and cash flow, unless the user is paying cash. Listed cash flow usually still includes the owner's pay, so take a salary out first:

1. Use the pay the user says they need. If they haven't said, assume $75,000 and say so.
2. Call `loan_payments` (free) with `price` set to `allInPrice` when there is one, otherwise `askingPrice`, and `cashFlow` set to the listing's cash flow minus that pay. The defaults are 10% down, 10% interest and 10 years; pass the user's own terms when they give them.
3. Read `coverage`. At 1.25 or more the business pays the buyer, pays the loan and keeps the cushion SBA's rules ask for. From 1 to 1.25 it pays both with less cushion than that. Under 1 it can't pay both at this price.

State the pay and the loan terms once, above the table. This is an estimate, not a loan offer. If `bankLoan` comes out over $5 million, say it is above the usual SBA 7(a) maximum. Outside the US, leave SBA out of it and use the user's own loan terms.

If the `loan_payments` tool isn't there, leave the loan column out and link https://smblistings.ai/blog/can-i-afford-to-buy-a-business, which has a calculator. Don't work the payments out yourself.

## Step 5: Write the shortlist

Lead with the answer: how many you checked and which one to call first. Add a sentence with the search you ran, the pay and loan terms you assumed, and how many listings are left this month. Then the table, best first (the rows show the format, not real data):

| Verdict | Business | Asking | Cash flow (seller's figure) | Multiple | Similar listings ask | Loan coverage after your pay |
|---|---|---|---|---|---|---|
| **Call** | [Commercial HVAC, Dallas, TX](url) | $2.4M | $720K | 3.3x | 3.1x (n=38) | 1.9 |
| **Ask first** | [HVAC and plumbing, Waco, TX](url) | $900K | n/a | n/a | 3.1x (n=38) | n/a |

Give every listing one verdict:

- **Call**: coverage of 1.25 or more after the buyer's pay, a price in line with or under similar listings, and nothing on the record that needs explaining first.
- **Ask first**: one missing or odd thing decides it, such as no cash flow, a quality flag, a legitimacy under 40, a multiple under half of what similar listings ask, or coverage between 1 and 1.25. Name that thing and the question that settles it.
- **Pass**: it doesn't work on the seller's own numbers, for example coverage under 1, or it carries `likely_franchise_ad`, which means near-identical figures run in several cities and may not be one business's books. Say what would change your mind, such as a lower price.

A trade license (`licenseRequired`) doesn't change a verdict by itself, since every listing in that trade has it. Say it once under the table. If the user has said they have no license, make it **Ask first**: who holds it, and will they stay?

A buyer paying cash gets no coverage column, and the verdict rests on the rest. Don't stretch to find a **Call**: if every listing is a pass, say so and suggest which filter to widen.

- Link every business to the original listing `url`. The user will want to read the full posting and contact the broker there.
- Write "n/a" when a figure is null.
- Under the table, one line per listing with the reason for its verdict. Use what stands out: revenue, days on market, price cuts, quality flags, thin margins, a price left out of the ask.
- List the near misses separately with what they miss, if there are any worth knowing about.

Keep whose number is whose clear. Price, revenue and cash flow are the **seller's figures**, and nobody has checked them against tax returns. Medians, coverage and payments are **our estimates**. The table headings carry this, so don't repeat it on every line. If the listing says what its financials rest on (`screening`), pass that on. Never call a figure verified unless the user has checked it against tax returns or bank statements.

Then give questions for the broker, specific to each listing rather than a generic checklist. Good ones come from gaps in the data: how cash flow (SDE or EBITDA) was calculated and what add-backs are in it, revenue and cash flow for the last three years, customer concentration, the owner's role and transition plans, why the price was cut, whether real estate is included, whether the seller would carry a note, and the reasons behind any quality flag or low legitimacy score.

End with the next step you'd suggest: save or update the buy box, look closer at one listing with `get_listing`, or run comps on a different band.

## Things to keep straight

- Don't invent figures. If a listing has no revenue or cash flow, say so; a missing number is itself a broker question.
- Don't describe listings beyond the facts the tools return (title, figures, location, dates, links). The original posting has the rest.
- Keep the advice in proportion: this is a first screen, not diligence. Say so once, not on every line.
