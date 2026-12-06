# Daybreak: an AI news-prep pipeline for a national radio network

**Role:** Sole developer, working with the brief's editor as product owner
**Timeline:** February 2026 to present (150+ commits, in production daily)
**Stack:** Python, FastAPI, vanilla JavaScript, Anthropic Claude, xAI Grok, X API, RSS, Resend, Gmail IMAP, Railway, GitHub Actions, pytest

## The problem

A national talk-radio network sends its hosts and producers a daily brief: ten stories, each with an analysis paragraph, source links and a bookable guest. One editor built it by hand every night, reading hundreds of stories, and it took 2 to 3 hours.

## What I built

A pipeline that does the first 80% of the work and leaves the editorial calls to the editor.

1. **Collect.** Every afternoon it scans 65 RSS feeds and 110 X accounts: 700 to 800+ candidate stories.
2. **Enrich.** It fetches the full text of each article, with rate limits per domain.
3. **Triage.** Two AI providers (Claude and Grok) rank the candidates independently. Each picks 12 recommended stories and 8 alternates.
4. **Draft.** Both providers write publication-ready paragraphs with direct quotes, source citations and suggested guests from a contacts database.
5. **Deliver.** The drafts are emailed to the editor, and a web dashboard shows the two providers side by side.
6. **Learn.** After the real edition goes out, the system pulls it from the inbox and compares it with the AI drafts. The comparison feeds a self-training loop that proposes prompt changes.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. Collect overnight]
    direction LR
    A[65 RSS feeds<br/>110 X accounts] --> B[Collect +<br/>dedupe] --> C[Fetch full<br/>articles]
  end
  subgraph R2 [2. Two AIs rank and draft side by side]
    direction LR
    D1[Claude:<br/>triage + draft] --> E[Dashboard + email<br/>to the editor]
    D2[Grok:<br/>triage + draft] --> E
  end
  subgraph R3 [3. Learn from what the editor published]
    direction LR
    F[Editor publishes;<br/>edition ingested<br/>by email] --> H[Drafts compared<br/>with published] --> I[Training proposals<br/>reviewed, then applied<br/>to the step 2 prompts]
  end
  R1 --> R2
  R2 --> R3
```

## Decisions

**Two providers instead of one.** I run Claude and Grok on every edition rather than choosing one. The editor gets two takes on each story and can pick the better paragraph. If one provider has an outage, the other still delivers (per-provider fallback, plus retries with backoff on 429s and 5xx errors).

**Measuring "did the AI pick the right stories?"** My first version matched AI picks to published stories by URL. It badly undercounted, because the editor often cites a different outlet's article about the same event. I replaced it with an LLM judge that matches by *news event*, one-to-one, with tests for the edge cases. The honest number is that each provider's draft matched about 24% of published stories over a month. 75% of published stories were in the candidate pool, though, so the remaining gap is in selection, not collection. That told me where to focus.

**Self-training with guardrails.** The system looks at patterns over several days (not one-day noise) and writes proposed prompt patches. The editor reviews and applies them from the dashboard. Early on, a training patch removed source links from the drafts, so I added a patch guard. It blocks training changes that would remove required elements, and it routes anything that needs a code change into a separate "code change" proposal instead of a prompt edit.

**Built for handover, not just for me.** The client's team needed to run it without me. So I added role-based login, self-service password reset (time-limited and rate-limited), health endpoints, failure-alert emails with "what to do" steps, per-step timeouts, a daily backup workflow, CI with 140+ tests, and an operator runbook.

## Results

- Editor time down from **2 to 3 hours to 45 to 60 minutes** per edition.
- Runs unattended on a daylight-saving-aware schedule, five nights a week. End to end takes about 30 to 40 minutes.
- Infrastructure costs about **$105 a month** plus AI usage.
- Every final decision stays human: AI output is always labeled as a draft.

## What I'd do differently

- **Rank before fetching.** Today it downloads all 800 articles before triage. Ranking on headlines first and fetching only the top 50 would cut runtime by about 80%.
- **Build the measurement first.** I calibrated prompts for months before the event-level matcher existed. With a trustworthy score from day one, those early cycles would have been faster and better aimed.
