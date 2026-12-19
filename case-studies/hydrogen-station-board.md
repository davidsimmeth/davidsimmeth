# Hydrogen Station Board: where can I fill up right now?

**Status:** In daily personal use. Built for my own hydrogen fuel-cell car; not offered publicly.
**Role:** Solo developer: research, design, backend, phone app, deployment
**Timeline:** Built December 2026
**Stack:** TypeScript, React 19, Vite, Tailwind CSS, installable web app (service worker, Web Push), Supabase (Postgres, Edge Functions on Deno, pg_cron), Vercel, Vitest

## The question it answers

California has about 50 retail hydrogen stations, and a station listed as open often can't deliver a full fill when you get there. The state's public status service has good, minute-fresh data down to each dispenser and its kilograms of fuel, but on a phone it's an alphabetical list: no distance sort, no alerts, no history. Finding a station that will actually fuel the car means tapping through station pages one by one. This app answers one question fast: **where is the nearest station that can fill my car right now, and is it really working?**

## What I built

I started with research: a survey of the existing apps and owner complaints, and a close look at how the status service works. Its desktop map loads a public JSON feed that is regenerated about every minute, with per-dispenser status and inventory. That feed shows only the current state and keeps no history, so the first thing I built was an archiver; every day not recorded is lost for good.

- **Archiver:** reads the feed once a minute, politely (a conditional request that only downloads changes, and a User-Agent that names it as a community tool). It saves a row each time a dispenser's meaningful state changes, plus a compressed copy of each changed feed for 7 days. It has saved history every minute since the app went live.
- **Station details:** a scheduled reader picks up station names, locations, hours and operator messages from the station map every 15 minutes, and prices and phone numbers from the station pages twice a day. Message and price history is kept from day one.
- **Board:** the home screen sorts stations by distance from the phone. Each row says plainly whether the station can fill now, is limited, isn't working or is closed, with working dispensers out of total, kilograms in stock and price. Stations that can fill come first.
- **Station detail:** every dispenser's status and stock, the operator's latest message, hours, tap-to-call, directions in the phone's maps app, and how long the numbers have been unchanged.
- **Conflict warning:** flags a station when the telemetry says it's working but the operator's latest message says "out of service" or similar. The status service shows both and leaves the driver to work out which is right.
- **Alerts for favorite stations:** a phone notification when a station stops or starts working, when fuel drops below a threshold, or when the operator posts a new message.
- **Installable phone app:** added to the home screen, it opens instantly, shows the last board offline with its time, and receives notifications, including on iPhone.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. Source: the public station status service]
    direction LR
    F[Status feed<br/>every minute] --> M[Station map<br/>every 15 minutes]
    M --> P[Station pages<br/>twice a day]
  end
  subgraph R2 [2. Supabase: scheduled functions and Postgres]
    direction LR
    J[Archiver and<br/>page readers] --> H[(History: dispensers,<br/>messages, prices)]
    H --> A[Alert engine:<br/>holds, limits,<br/>quiet hours]
  end
  subgraph R3 [3. On the phone: installable web app on Vercel]
    direction LR
    B[Board sorted<br/>by distance] --> D[Station detail<br/>and favorites]
    D --> N[Notifications]
  end
  R1 -- "polite, cached reads" --> R2
  R2 -- "board data and Web Push" --> R3
```

## Decisions

**Free to run, by design.** The whole system runs on free plans. The archiver started as an always-on Node service; I moved it into scheduled Supabase Edge Functions so nothing needs a paid server. Both ran side by side for 24 hours, and the old service was retired only once that showed no gaps. Free plans set real limits: a short CPU budget per run (so the page parsing is light string matching, not a full HTML library), a monthly function quota (the design uses about a tenth of it), and a 500 MB database.

**Measuring the storage, not guessing.** After the first day I measured how fast the database was growing: about 28 MB a day, which would have filled the free plan in about two weeks. Most of each history row was a copy of the raw feed record that the saved feed copy already held. Dropping it and keeping feed copies 7 days instead of 30 shrank the database from 51 MB to 33 MB and slowed growth to a few MB a day. The next step, before it gets near the limit, is to move older history into compressed files that can still be read back.

**History can't be lost.** The archiver runs on its own schedule, separate from the page readers and alerts, so a bug in app code can't stop history from being saved. When I found that a long page read could hold up the archive run queued behind it, the page and map readers were changed to answer at once and finish in the background. Runs can't overlap and double-write, and the feed, map and pages are each fetched at a fixed, gentle rate. Phones never call the status service directly.

**Never show old data as current.** The board shows when the data was last checked, and a banner warns if the archive itself has stopped updating. Price and messages show their age when they're stale.

**Alerts that don't cry wolf.** A change must hold for two archiver runs (about two minutes) before it alerts, so a one-minute blip stays quiet. Each station sends at most one alert of a kind per 30 minutes, a low-fuel alert re-arms only after stock recovers well above the threshold, and quiet hours overnight hold everything except "back to working". Scheduled closures don't alert at all.

**Locked down without sign-in.** It's a personal app, so there are no accounts. Every table has row-level security with no public access, and the app reads through one read-only function. Changing favorites or alert settings needs a passcode that isn't built into the public app code: each phone gets it once by scanning a setup QR code made on my computer.

**Tested against real pages.** Parsing and alert rules are tested against saved copies of the real feed and pages: 115 tests across the server functions and the app.

## How it's used

I check the board before heading out to fill up, and favorites alert me when my usual stations go down, come back or run low. The archive has been saving history from the first day, which is the foundation for what comes next.

## What's next

The roadmap follows how much history the archive holds, not the calendar.

- **With about a month of history:** reliability per station (uptime over 7 and 30 days, typical outage length, last confirmed working) with an uptime chart; a fill log and fuel-card tracker (balance, burn rate, cost per mile); a one-tap export that pairs a failed fill with what the status service showed at the time; and sorting by price.
- **With three to six months:** a "fuel on arrival" forecast, tested against past data before it's shown; a confidence score that blends status, operator notes, data age, reliability and fill reports; and a trip planner that needs a reachable backup station at every stop.
- **A public version** only with the status service's permission. Until then it stays a personal tool, with the data source credited and its age always shown.
