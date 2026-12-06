# Dialoga: an AI Bible study app on iOS and Android

**Role:** Solo developer: product, design, mobile app, backend, prompts, release
**Timeline:** January 2026 to present (400+ commits). Live on the App Store and Google Play.
**Stack:** React Native + Expo (TypeScript), Zustand, SQLite, i18next, Node/TypeScript backend on Railway, Anthropic Claude (xAI Grok as standby), EAS Build and over-the-air updates

## The problem

Most Bible apps give you either plain text or one fixed commentary. General AI chatbots can talk about Scripture, but they don't know which passage you're reading or which tradition you come from. They will also cheerfully preach, pray "as" a fellow believer, or quote copyrighted translations.

## What I built

A Bible reader with an AI study companion built in:

- **The Bible:** 11 translations stored on the device in SQLite (31,102 verses each), so reading works offline. Includes a word-by-word Greek interlinear for the New Testament, plus full-text and AI "smart" search.
- **The AI companion:** tap verses and ask about them. Answers are grounded in the selected passage. They are tailored to the reader's tradition (Catholic, Protestant, Orthodox, non-denominational), to preferences like Calvinist or Arminian, and to the reader's study level.
- **English and Spanish:** the whole app, the AI answers, the interlinear glosses and the guided study path.
- **Other features:** a guided discipleship course with a Socratic AI mentor, a biblical timeline (15 eras, 75 rulers, 49 events), a reading tracker and chapter summaries.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TD
  subgraph R1 [1. On the phone or tablet]
    direction LR
    UI[React Native UI] --> DB[(SQLite:<br/>11 translations)]
    UI --> ST[Zustand store:<br/>profile + preferences]
  end
  subgraph R2 [2. On the server: Node/TS API on Railway]
    direction LR
    API[Receives passage,<br/>question, preferences] --> PB[Prompt builder:<br/>theology guardrails,<br/>tradition, study level] --> PV{Provider<br/>layer}
  end
  subgraph R3 [3. AI answer and safety checks]
    direction LR
    CL[Claude<br/>default] --> EG[Echo guard +<br/>licensed-text check]
    GR[Grok<br/>standby, one env var] -.-> EG
    EG --> ANS[Answer shown<br/>in the app]
  end
  R1 -- "passage + question + preferences" --> R2
  R2 --> R3
```

## Decisions

**Guardrails for a sensitive subject.** The system prompt encodes a posture toward Scripture, a theological scope, pastoral care for questions about suffering and doubt, and absolute prohibitions: no preaching, no praying as a person, no claiming to settle disputed doctrine. Where a tradition really is split, the AI presents the positions fairly instead of picking one.

**Copyright that the AI must never see.** Three modern translations (NLT, NKJV, NBLA) are licensed with a strict rule: the licensed text may never reach the AI, not even in conversation history. My solution was to have readers of those translations *read* the licensed text while the AI receives a public-domain stand-in of the same chapter. When testing showed the model sometimes quoted licensed wording from memory, I added a check that catches and removes it.

**Not depending on one AI vendor.** I put every AI call behind a provider layer, so production can switch to Grok by changing one environment variable, with no app update. A new vendor is only added after thorough testing confirms it meets our standards and gives consistent results, so I built a **cross-provider eval harness**:
- 79 test cases go through the real API routes.
- Automatic guardrail checks run on every answer.
- Each model grades the other's answers blind.
- Each run is compared with the last saved baseline, ending in a READY or NOT READY verdict.

The first runs found 4 blockers on the standby model. I closed them with prompt rules and an "echo guard" against prompt injection, which catches a demanded phrase even when it's hidden in base64 or a role-play. The next run came back READY.

**Shipping solo on two stores.** I used custom Claude Code skills to automate parallel iOS and Android builds and submissions, plus over-the-air updates for JavaScript-only fixes. Backend prompt changes ship without any app release.

## Results

- **Live on the Apple App Store and Google Play** (v1.4.24, December 2026).
- Bilingual from end to end, including the AI.
- 265 backend tests, plus a repeatable eval suite I can run before any prompt or model change.

## What I'd do differently

- **Build the eval harness first.** For most of the year I checked prompt changes with a 12-question regression script. The full eval suite made quality measurable. With it from the start, many prompt tweaks would have been decided by data instead of spot checks.
- **Plan localization from day one.** Adding Spanish later meant going back through every screen, prompt and data file.
