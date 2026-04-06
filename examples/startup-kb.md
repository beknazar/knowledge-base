# Example: Startup Knowledge Base

A startup with 50+ research files across fundraising, market analysis, technical architecture, and GTM strategy.

## Session

```
> /knowledge-base init

Scanning project for research and documentation...

Found 52 files across 4 locations:
  research/     -- 31 files (market reports, competitor analysis, benchmarks)
  context/      -- 8 files (product vision, team structure, process docs)
  docs/         -- 7 files (technical architecture, API design)
  notes/        -- 6 files (meeting notes, call transcripts)

Proposed wiki categories:
  technical/    -- STT/TTS benchmarks, API architecture, infrastructure
  market/       -- competitor landscape, pricing, market sizing
  fundraising/  -- investor profiles, deck strategy, SAFE terms
  gtm/          -- distribution channels, content strategy, SEO
  people/       -- key contacts, advisors, team
  strategy/     -- product roadmap, pricing model, positioning

Create this structure? [yes]
```

```
> /knowledge-base compile

Compiling 52 sources into wiki articles...

Created 28 articles:
  technical/stt-provider-comparison.md      (4,200 words, 3 sources)
  technical/tts-provider-comparison.md      (3,100 words, 2 sources)
  technical/latency-optimization.md         (2,800 words, 4 sources)
  market/voice-ai-landscape-2026.md         (5,400 words, 6 sources)
  market/competitor-pricing-matrix.md       (1,900 words, 3 sources)
  fundraising/seed-strategy.md              (3,600 words, 2 sources)
  fundraising/investor-tracker.md           (2,100 words, 5 sources)
  gtm/distribution-weapons.md              (4,800 words, 4 sources)
  gtm/seo-page-strategy.md                 (2,200 words, 2 sources)
  people/key-contacts.md                    (1,500 words, 3 sources)
  ...and 18 more

Total: 28 articles, 47,200 words
Cross-links added: 94
Coverage: 48/52 sources compiled (92%)
```

```
> /knowledge-base query "What's our cheapest STT option under 500ms latency?"

Searching wiki...
Reading: technical/stt-provider-comparison.md, technical/latency-optimization.md

Answer:
Based on the wiki, Deepgram Nova-2 offers the best price/latency ratio:
- Latency: ~300ms p50 (see wiki/technical/stt-provider-comparison.md)
- Price: $0.0043/min (see wiki/market/competitor-pricing-matrix.md)
- Tradeoff: WER is 8.2% vs. Whisper's 5.1% on noisy audio

AssemblyAI Universal-2 is the second option at ~400ms and $0.0050/min
with better accuracy on accented speech.

Gap: The wiki doesn't have latency data for Google Chirp 2 yet.

Filed as: wiki/qa/cheapest-stt-under-500ms.md
```

```
> /knowledge-base lint

Running health check...

# Knowledge Base Health Report

Articles: 29 | Sources: 52 | Coverage: 92%

## Critical (data conflicts)
- stt-provider-comparison.md says Deepgram is $0.0043/min
  but competitor-pricing-matrix.md says $0.0049/min
  [needs resolution -- check which is current pricing]

## Warnings
- 4 articles not updated in >30 days
- 3 sources not yet compiled (meeting-notes-*.md)
- investor-tracker.md has no cross-links to other articles

## Suggestions
- New article candidate: "Voice AI Regulatory Landscape"
  (mentioned in 3 sources but no dedicated article)
- Merge candidate: two separate TTS articles could be combined

Saved to: knowledge/HEALTH.md
```

## Result

From 52 scattered files to a queryable wiki with 29 cross-linked articles in two commands. Every query and lint pass makes it richer.
