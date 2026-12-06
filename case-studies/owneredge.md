# OwnerEdge: a proof of concept for data-driven rental property decisions

**Status:** Proof of concept and demonstration platform. It was never sold as a product; I use it for my own research into investment opportunities.
**Role:** Solo developer: concept, financial modeling, frontend, API, deployment
**Timeline:** Built February 2026
**Stack:** React 19, TypeScript, Vite, Tailwind CSS, FastAPI (Python 3.13), RentCast API, Vercel, Railway
**Try it:** [Live demo](https://owneredge.vercel.app/?demo) (runs on generated sample data for a fictional market; start on the Rent Comps tab and press Search)

## The question it answers

A rental owner is deciding whether to put money into a property: a kitchen remodel, in-unit laundry, new flooring. Those calls are often made on instinct. OwnerEdge asks: **given this property's market, its rent, the cost, and the vacancy during the work, does the improvement pay for itself, and how fast?**

## What I built

A single-page app with an API behind it, in six connected tools:

- **Rental comps:** searches comparable rentals near an address. It shows the median, the range and percentiles, rent per square foot, building age and days on market.
- **Improvement premiums:** 17 improvement types in 11 categories, each with low, mid and high rent premiums and costs. These are scaled to the local market tier (budget to luxury) and ranked by return and payback period.
- **Location insights:** reads the comp set to see what actually drives rent in that area, and shows where the property sits in the local distribution.
- **ROI and comparison:** single-improvement ROI and side-by-side comparison of any number of options. The model includes renovation downtime, vacancy and higher maintenance.
- **Full NOI model:** income lines, operating expenses, debt service (payment, debt coverage, loan-to-value), unit mix, 1 to 10 year projections with escalators, and a value at a chosen cap rate.
- **Area analysis:** scores every comp's actual rent against its expected rent (based on size, bedrooms and age). It flags underperforming properties as possible value-add opportunities and finds market gaps such as premiums for newer buildings.
- **Proposals:** a printable improvement proposal with an investment summary and a 5-year projection.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. In the browser: React + TypeScript app on Vercel]
    direction LR
    U[Investor] --> W[Enters an address<br/>and filters]
    W --> P[(Saved property<br/>profiles)]
  end
  subgraph R2 [2. Rent comps: FastAPI on Railway]
    direction LR
    A[API proxy] -- 7-day cache --> C[(Cached comps)]
    A --> R[RentCast rental<br/>data API]
  end
  subgraph R3 [3. Back in the browser: analysis]
    direction LR
    L[Client-side models:<br/>ROI, NOI, premiums,<br/>area scoring] --> PDF[Printable<br/>proposal]
  end
  R1 -- "address, filters" --> R2
  R2 -- "comps + market stats" --> R3
```

## Decisions

**Working within a 50-request-a-month data budget.** The rental data API's free tier allows 50 requests a month. The backend is a thin proxy with a 7-day file cache (and an endpoint to clear it). That keeps the key off the client and makes repeat research on the same area free.

**Calculations on the client.** All the financial models (ROI, NOI, mortgage payment, projections, area scoring) run in the browser as plain TypeScript modules. Results update instantly as inputs change, the API stays small, and the math can be tested on its own.

**Turning raw comps into a judgment.** A list of nearby rents doesn't say much by itself. The area analysis builds an expected rent for each comp from its size, bedrooms and age, then sorts properties into outperforming (above 110% of expected), average and underperforming (below 85%). That turns a comp search into a shortlist of value-add candidates.

**Quick to demo, quick to change.** I went from an empty repo to a deployed app with all of this in about two days, by keeping the stack simple and shipping in small steps (21 commits). It's built to answer real questions quickly rather than to be a finished SaaS product.

## How it's been used

I use OwnerEdge as a research tool to size up opportunities: checking whether a market supports a rent increase, comparing improvement options for a specific property, and scanning an area for underperforming properties. It also serves as a working demonstration of the concept for conversations about the idea.

## Demo mode

The public demo runs entirely on generated sample data. Comp searches return a deterministic set of listings for a fictional market, "Sampleton, CA", with a few built-in over- and under-performers so the area analysis has something to find. Demo mode never calls the API, so it costs nothing in data quota, and it keeps its sample property separate from any real saved properties.

## What I'd do differently

- **Use real data for improvement premiums.** The premium and cost ranges are industry-style estimates adjusted by market tier. A production version would learn premiums from listings, comparing comps with and without each amenity.
- **Store profiles on a server.** Saved properties live in browser storage. That's fine for a demo, but a real product needs accounts and a database.
- **Add tests for the financial math** before anyone else relies on the numbers.
