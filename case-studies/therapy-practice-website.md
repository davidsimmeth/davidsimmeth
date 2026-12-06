# A therapy practice's WordPress site: SEO, AEO, security and stability

**Role:** Sole technical lead (client: a private therapy practice in Southern California)
**Timeline:** February 2026 to present (ongoing care)
**Stack:** WordPress, PHP 8.3, MySQL, WP-CLI over SSH, Yoast SEO, JSON-LD schema, llms.txt, GA4, Wordfence, Git, Python, Claude Code custom skills

## The problem

The practice's site was built on a 2019 theme that its vendor no longer maintains, on shared hosting behind a web application firewall. Google had indexed only **2 pages**. The PHP version was end-of-life, several plugins were years out of date, and analytics was a retired Universal Analytics tag. The goal was not a rebuild: keep the existing design and theme, and make the site current, visible, secure and stable.

## What I did

**1. Found why Google couldn't see the site.** An old `robots.txt` blocked the theme and plugin folders, so Google couldn't render any page, and it pointed to dead third-party sitemaps. Fixing it and resubmitting the sitemap took indexing from **2 pages to 13 in five days, then to about 50**.

**2. On-page and local SEO.** I wrote custom titles and meta descriptions for every page. The site-wide LocalBusiness/MedicalBusiness + Person schema went in as a must-use plugin, because the firewall blocked saving code through the admin. I also restructured the service pages and internal links, cleaned up the business listing, and set redirects for retired pages.

**3. Answer engine optimization (AEO).** People increasingly ask AI assistants instead of searching, so I made the site easy for them to read and cite:
- An `llms.txt` file at the site root: a plain-language summary of the practice, its therapies and key facts, written for AI systems.
- `robots.txt` rules that explicitly allow the major AI crawlers.
- FAQPage structured data on the FAQ page, so each question and answer can be picked up on its own.

**4. Kept the existing theme working on a modern stack.** Moving PHP from 7.4 to 8.3 exposed two problems. The theme's bundled LESS compiler used syntax that's fatal in PHP 8, so I patched it and kept the original for easy re-patching. Then the page editor crashed. I traced it through the debug log to all 23 custom-field definitions in the database: an old migration had wrapped their serialized PHP data in `<p>` tags. PHP 7 had tolerated that, and PHP 8 throws a fatal error. A single SQL fix restored them. I also brought the outdated premium plugins up to current, licensed versions, backing up and verifying the site at each step.

**5. Security hardening.** I set up a web application firewall, scheduled malware scanning and two-factor sign-in, rotated credentials and salts, and removed unused plugins and stale access. Changes were reversible by design (backups first, files moved aside rather than deleted) and each was checked against the site's live functions, including a separate app that shares the hosting account.

**6. Measurement and tooling.**
- **Analytics:** GA4 rebuilt with lead tracking (contact-form sends, phone and email clicks) as key events.
- **Content backup:** WP-CLI exports to Markdown in Git, run through the theme's shortcodes so the dynamically built pages are captured too.
- **Audit tool:** a reusable SEO audit tool (a Claude Code skill). It checks indexing, rankings, titles and stale directory data, and compares each run with the saved history.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. The live site]
    direction LR
    A[Firewall / CDN] --> B[WordPress +<br/>existing theme,<br/>PHP 8.3]
    B --> C[mu-plugins:<br/>schema, FAQ schema,<br/>GA4 events,<br/>layout-shift fix]
    B --> D[(MySQL)]
  end
  subgraph R2 [2. Managed from a local repo]
    direction LR
    E[Local repo] -- export to Markdown --> F[Git history]
  end
  subgraph R3 [3. Ongoing monitoring]
    direction LR
    G[SEO audit skill] --> H[Dated audit reports,<br/>compared run to run]
  end
  R1 ---|"managed over SSH + WP-CLI"| R2
  R2 --> R3
```

## Results

- Indexed pages: **2 to about 50**.
- **#1** for "trauma therapist" in the practice's city. **#1 to #2** for "EMDR therapy" in the city, often with several of the site's pages on page 1. Page 1 for several specialty therapies, and statewide for one specialty.
- Layout shift (CLS) **0.25 to 0.015**. Desktop PageSpeed **93**.
- The same design, now on a supported PHP version with current plugins, a working editor, a clean security scan, AI-readable content and real lead measurement.

## What I'd do differently

- **Start with a full audit.** Today I begin any inherited WordPress site with a user, plugin and file audit before touching SEO, so security and update work is planned rather than found along the way.
- **Sort out plugin licenses early.** Several premium plugins had lapsed licenses, which blocked their updates. Renewing them at the start would have kept the site current from day one.
