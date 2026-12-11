# OwnerEdge: a proof of concept for data-driven rental property decisions

**Status:** Proof of concept and demonstration platform. It was never sold as a product; I use it for my own research into investment opportunities.
**Role:** Solo developer: concept, financial modeling, frontend, API, deployment
**Timeline:** First version February 2026; expanded into a full improvement planner in December 2026
**Stack:** React 19, TypeScript, Vite, Tailwind CSS, FastAPI (Python 3.13), RentCast API, Supabase, Vitest, pytest, Vercel, Railway
**Try it:** [Live demo](https://owneredge.vercel.app/?demo) (runs on generated sample data for a fictional market; start on the Market step and press Search comps)

## The question it answers

A rental owner is deciding whether to put money into a property: a kitchen remodel, in-unit laundry, an added bedroom. Those calls are often made on instinct. OwnerEdge asks: **which improvements should I make, what will they do to the property's income and value, how should I pay for them, and am I better off keeping the property or selling it?**

## What I built

A single-page app with an API behind it, laid out as a four-step worksheet under a pinned band that shows the property's rent, the market median and where the property sits in the market.

- **Market:** searches comparable rentals near an address (median, range, quartiles, rent per square foot, building age, days on market). It scores every comp against an expected rent to flag underperforming properties as value-add candidates, and shows the ZIP code's rent trend over two years.
- **Improvements:** 23 improvement types in 12 categories, with rent premiums, costs and typical downtime scaled to the local market tier and a local construction cost factor. The list depends on the property type: single-family houses, small multifamily and apartment buildings each get the improvements that suit them.
- **Decide:** works one improvement through to a one-sentence verdict, a 10-year cash chart with the payback point, and an options table. Work can be timed for the next tenant turnover, so only the extra empty weeks count as lost rent. Premiums can also be measured from the local comps by marking which ones already have the feature. Ticked options become the improvement plan.
- **Pro forma:** a full NOI model (income lines, expenses, unit mix, debt service, projections over the hold) with the plan applied to the whole property. From there:
  - **Paying for it:** cash or a loan, with cash flow by year, break-even, NPV and IRR.
  - **Who would buy it:** what a home buyer, an investor and a wholesaler would each pay, before and after the plan.
  - **Keep or sell:** every way out ranked in today's dollars, optionally after federal tax (depreciation, recapture and capital gains).
  - **Buy and improve:** purchase, rehab and a refinance for a property being considered.
  - **Data lookups:** a sale value estimate from sale comps, and public-record details (taxes, last sale, assessment) by address.
  - **A printable plan** for a lender or partner, with photos.
- **Across properties:** a portfolio view of every saved property, rent alerts when a property rents 10% or more below its comps, tracking of work done against the plan, accounts that sync properties across devices, and backup files.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. In the browser: React + TypeScript app on Vercel]
    direction LR
    U[Owner or investor] --> W[Saved properties<br/>and plans]
    W --> S[(Supabase account<br/>sync)]
  end
  subgraph R2 [2. Data: FastAPI on Railway, behind an access key]
    direction LR
    A[API proxy] -- persistent cache --> C[(Cached lookups)]
    A --> R[RentCast: rent comps,<br/>sale value, public records,<br/>rent trends]
  end
  subgraph R3 [3. Back in the browser: analysis]
    direction LR
    L[Client-side models:<br/>payback, NOI, NPV and IRR,<br/>buyers, after-tax] --> PDF[Printable<br/>plan]
  end
  R1 -- "address, property details" --> R2
  R2 -- "comps, values, records, trends" --> R3
```

## Decisions

**Working within a 50-request-a-month data budget.** The rental data API's free tier allows 50 requests a month. The backend is a thin proxy that caches every lookup for 7 days on a persistent volume, so the cache survives deploys and repeat research on the same property is free. Results that come back empty aren't cached, so a bad search can be retried. Lookups that rarely change, such as a sale value estimate, are saved with the property and fetched again only when asked.

**An access key on the API.** The demo is public, but the real-data API is not. Every endpoint that can spend quota requires a shared key, and the API refuses all such requests if the key isn't configured, so a missing setting can't leave it open.

**No owner names.** The public-record lookup returns the owner's name, but the API drops it before anything reaches the browser. The app only needs taxes, sale history and the assessment.

**Calculations on the client.** All the financial models (payback, NOI, mortgage, NPV and IRR, buyer prices, depreciation and tax) run in the browser as plain TypeScript modules. Results update instantly as inputs change, the API stays small, and the math is tested on its own: 206 unit tests for the models and 19 for the API.

**One answer per screen.** The app is designed as a worksheet: blue for figures the user types, ink for calculated ones, and rules above subtotals and totals. Each screen leads with its answer as a sentence before the supporting figures.

**Turning raw comps into a judgment.** A list of nearby rents doesn't say much by itself. The area analysis builds an expected rent for each comp from its size, bedrooms and age, then sorts properties into outperforming (above 110% of expected), average and underperforming (below 85%). That turns a comp search into a shortlist of value-add candidates.

**Quick to build, quick to change.** The first version went from an empty repo to a deployed app in about two days. The December expansion followed the same approach: small steps, each tested and deployed (44 commits in all).

## How it's been used

I use OwnerEdge as a research tool to size up opportunities: checking whether a market supports a rent increase, comparing improvement options for a specific property, deciding whether a plan is worth financing, and weighing keeping a property against selling it. It also serves as a working demonstration of the concept for conversations about the idea.

## Demo mode

The public demo runs entirely on generated sample data. Comp searches, rent trends and sale value estimates return deterministic results for a fictional market, "Sampleton, CA", with a few built-in over- and under-performers so the area analysis has something to find. Demo mode never calls the API, so it costs nothing in data quota, and it keeps its sample property separate from any real saved properties and accounts.

## What I'd do differently

- **Use real data for improvement premiums by default.** The built-in premium and cost ranges are industry-style estimates adjusted by market tier. Measuring a premium from local comps is now possible, but it depends on the user marking which comps have the feature. A production version would learn premiums from listing data automatically.
- **Share plans by link.** Accounts now exist, so the next step is a read-only link to a plan instead of a printed PDF.
- **Count purchase-period costs.** Buy and improve doesn't yet include interest on a short-term loan during the work or a seasoning period before the refinance.
