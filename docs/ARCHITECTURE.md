# Architecture

Everything lives in `index.html`: CSS, markup and one script block.

## State

`S` holds the whole plan as plain JSON (concept, menu, staff, overheads, start-up rows, funding, savings, premises, listings, checklist, ideas, saved scenarios). `DEF` is the worked example. State is saved to `localStorage` (key `glasgow-parlour-planner-v1`) and can be copied out and pasted back via Save / load. Undo keeps the last 40 states.

## Model

`model(S)` is a pure function that returns `M`, every derived figure:

1. **Premises**: market rent from size × £/sq ft; `prem()` runs the rent vs buy comparison year by year (lease LBTT on rent NPV at 3.5%, purchase LBTT, amortised mortgage, upkeep, value growth, selling costs, interest lost on cash put in). A bisection finds the break-even growth rate. In buy mode, rent becomes 0, upkeep becomes a running cost, the mortgage joins the loans and the deposit, LBTT and legal fees join start-up costs.
2. **Business rates**: rateable value (estimated at 90% of market rent, or entered), 2026/27 poundage, SBBS taper, 15% RHL relief.
3. **Menu**: per-item cost (from gelato batch costing when linked), net-of-VAT price, normalised mix share.
4. **36 months**: customers × seasonality × ramp-up × growth; sales gross and net of VAT (automatic registration once rolling 12-month turnover passes £90,000); ingredients, wastage, packaging, card fees; wages per role with holiday cover, employer NI per pay period, pension, Employment Allowance per tax year; overheads with inflation; loan and mortgage amortisation.
5. **Years**: totals, tax (corporation tax with marginal relief and loss carry-forward, or sole-trader set-aside), Annual Investment Allowance in year 1.
6. **Start-up and funding**: linked rows, contingency, cash reserve, funding gap, opening cash.
7. **Cash**: month-by-month balance, lowest point, payback month, break-even customers per day.
8. **Savings**: months to target and required monthly saving before the needed-by date.

`outs()` turns `M` into display strings for every `[data-o]` element; `refresh()` re-runs the model on each keystroke and updates outputs and charts without rebuilding inputs, so focus is never lost.

## Claude integration

`initAI()` resolves `claude.use('user')`, `claude.use('sample')` and, for the owner, `claude.use('mcp')`. State is `ok` only when `sample` exists and `user.isOwner()` is true. `askAI(id)` builds a prompt from `planSummary(id)` and calls `sample(prompt, {model: 'claude-haiku-5-5', cache: false, signal, onText})`, streaming into the section's output box (text only, never HTML). `findListings()` calls Parallel Search `web_search`, then `sample.json` to extract listings; values are validated (numbers ≥ 0, `https://` links only, length limits) before being added.
