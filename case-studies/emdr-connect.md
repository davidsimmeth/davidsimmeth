# EMDR Connect: migrating a community site from WordPress to a static site non-developers can edit

**Role:** Sole developer
**Timeline:** January 2026 build. Content updates continue through the year.
**Stack:** Astro, MDX, Decap CMS, Netlify (hosting, Identity, redirects, headers), Formspree, Node scripts
**Live:** [emdrconnect.com](https://www.emdrconnect.com)

## The problem

EMDR Connect is a peer community for EMDR therapists in the Los Angeles area. It has run speaker meetups and workshops since 2015. Its WordPress site took ongoing upkeep (core, theme and plugin updates, a database, hosting costs) for what is really a small events site. The goal was to move off WordPress to something faster, cheaper and almost maintenance-free, without losing content or search history, and while keeping it easy for volunteer facilitators, who aren't developers, to post events themselves.

## What I built

A static Astro site on Netlify's free tier:

- **Events:** an upcoming and past events listing generated from Markdown, and detail pages with speaker bios and photos, map links and cost.
- **RSVPs:** a form handled by Formspree (no server to maintain), with a branded thank-you page.
- **Self-service editing:** facilitators sign in at `/admin` with Google through Netlify Identity and edit events in **Decap CMS**. Each save commits to Git and redeploys the site.
- **Migration:** a scraper script moved the event history (17 events) out of WordPress. 301 redirects map old event URLs to the new pages, and 410 Gone responses on old WordPress paths speed their removal from search results.
- **Simple to run:** plain static files with standard security headers. No database, server code or plugins to keep updated.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. Facilitator edits an event]
    direction LR
    F[Facilitator] -- Google sign-in --> CMS[Decap CMS<br/>at /admin] -- commit --> GH[(Git repo:<br/>events as Markdown)]
  end
  subgraph R2 [2. Netlify builds and serves the site]
    direction LR
    N[Astro<br/>static build] --> S[Static site +<br/>security headers]
    V[Visitor] --> S
  end
  subgraph R3 [3. Visitor RSVPs]
    direction LR
    RF[RSVP form] --> FS[Formspree] --> M[Email to<br/>organizers]
  end
  R1 -- "each save triggers a build" --> R2
  R2 --> R3
```

## Decisions

**Static, but editable.** A static site is fast and needs almost no upkeep, but it normally means a developer has to publish every change. Decap CMS with Git-backed content keeps the simplicity of static hosting and still lets a non-technical facilitator add an event in a form. I set up separate media folders for speaker and facilitator photos, so the media library stays organized.

**Don't lose search history.** The old site had years of indexed event URLs. I mapped the ones with direct replacements, sent the rest to the events page, and returned 410 for WordPress system paths. That way the migration didn't throw away the site's search presence or leave a pile of 404s.

**Move only what needed moving.** The community also runs an email discussion list on the old host. Rather than migrate a working list, I moved it to its own subdomain so the main domain could go fully static.

## Results

- **$0 hosting** on Netlify's free tier, with no WordPress core, theme or plugins to maintain.
- Facilitators publish and edit events themselves through the CMS.
- Fast static pages, the event archive preserved, and the old URLs redirected.

## What I'd do differently

- **Add the RSVP list to the CMS.** RSVPs arrive by email. A simple attendee view per event would save the organizers from tallying by hand.
