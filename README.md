# Glasgow Parlour Planner

A one-page planning tool for starting a cafe and ice cream parlour in Glasgow. Every field is linked: rent, wages, menu prices, gelato batch costs and the rent-or-buy choice all flow into start-up costs, funding, a 36-month profit and cash forecast, and the overview.

Live version: https://claude.ai/artifact/2gug4ZPCQvioWUwtcxLqmZ

## What's in it

| Tab | What it does |
| --- | --- |
| Overview | Cash-runway chart, "where each £1 goes" sundae, what-if sliders, insights generated from the numbers |
| Concept & place | Glasgow area presets (rent and footfall), unit size, seats, hours |
| Premises: rent or buy | Real Glasgow listings (collected 30 Nov 2026) and a rent vs buy comparison: LBTT, commercial mortgage, upkeep, value growth, break-even year and break-even growth rate. Choosing "buy" changes the whole plan |
| Savings | Months to reach your contribution, and the monthly amount needed to be ready before fit-out |
| Start-up costs | Itemised budget with linked rows (fit-out per sq ft, seats, rent deposit, opening stock, cash reserve, purchase deposit and LBTT) |
| Funding | Own money, Start Up Loan, bank loan, grants, family money; repayments and the funding gap |
| Menu & sales | Prices including VAT, sales mix, margins, monthly seasonality for ice cream and cafe items |
| Stock & gelato | Gelato batch costing → cost per scoop → menu costs; par stock list → opening stock |
| Team | Rota with National Minimum Wage checks, employer NI, pension, Employment Allowance, shift cover |
| Running costs | Scottish business rates (2026/27 poundage, Small Business Bonus Scheme, RHL relief), overheads |
| Projections | 36 months: ramp-up, growth, inflation, April pay rises, automatic VAT registration, corporation tax or sole-trader set-aside, scenario comparison |
| Launch plan | Glasgow City Council, HMRC and Food Standards Scotland checklist, timed back from opening |
| Ideas & haiku | Haiku generator, syllable counter, ideas board |

## Claude Haiku suggestions (owner-only)

Each section has a "Suggest ideas with Claude" button (Overview: "Review my plan"; Ideas: "Write haiku from my plan"). It sends a compact summary of your current plan to **Claude Haiku** (`claude-haiku-5-5`) and streams back suggestions grounded in your figures.

How access is controlled:

- **Only on click.** Nothing calls the model on load, on a timer or while typing.
- **Owner only.** The page calls the claude.ai `user` capability and allows model calls only when `isOwner()` is true. Anyone else who opens the page sees the buttons disabled with "Only the plan's owner can use Claude here."
- **Your account.** Calls go through the claude.ai `sample` capability, which runs under the signed-in viewer's claude.ai account. Because only the owner is allowed to call, usage is always yours.
- **No API keys** are stored in the page or in this repo. Sign-in is claude.ai's own, so no separate auth system is needed.

Outside claude.ai (for example opening `index.html` from disk or GitHub Pages), `window.claude` doesn't exist, so the Claude features switch off and everything else works.

## Live listings

"Find live listings" (Premises tab, owner only) calls the **Parallel Search** connector's `web_search` tool through the claude.ai `mcp` capability, then asks Claude Haiku to extract address, size, rent, price and link into rows marked *live*. The tool's input schema is read at run time with `describeTool`. Listing details from search results can be out of date, so check each with the agent.

UK listing portals (Rightmove, Zoopla, Novaloca) offer no public API, and the page can't fetch other sites directly, so live search goes through the connector.

## Required claude.ai capabilities

Declared on the artifact:

```json
{
  "sample": {},
  "user": {},
  "mcp": { "servers": [ { "server": "Parallel Search", "tools": ["web_search"] } ] }
}
```

## Data and assumptions

Built-in figures are for 2026/27: National Living Wage £12.71 (18–20 £10.85, under-18 and apprentice £8.00); employer NI 15% above £5,000 with Employment Allowance up to £10,500; Scottish non-domestic rates poundage 48.1p / 53.5p / 54.8p, SBBS and 15% RHL relief; VAT registration at £90,000; non-residential LBTT 0% / 1% / 5% (bands at £150,000 and £250,000) and 1% of lease NPV above £150,000. Area rents, footfall, equipment and menu prices are worked-example estimates.

This is a planning model, not financial, tax or legal advice.

## Running locally

It's a single self-contained HTML file. Open `index.html` in a browser. Your plan saves to the browser's local storage; use **Save / load** to copy it out.

See `docs/ARCHITECTURE.md` for how the model works.
