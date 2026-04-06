# How Knowledge Base Works

## The Karpathy Pattern

This skill implements a pattern inspired by Andrej Karpathy's approach to LLM-friendly knowledge management:

1. **Raw sources** are the ground truth -- research files, articles, transcripts, reports
2. **Wiki articles** are LLM-compiled summaries with structure, cross-links, and citations
3. **Queries** compound -- every good answer gets filed back into the wiki
4. **Lint passes** heal -- periodic health checks find inconsistencies and gaps

The key insight: LLMs are excellent at synthesizing scattered information into structured, cross-linked articles. But they need a system to do it consistently. That's what this skill provides.

## Directory Layout

```
knowledge/
├── INDEX.md              # Master index (auto-maintained)
├── raw/                  # Source material (symlinks or copies)
│   ├── research-paper.md
│   ├── web--blog-post.md
│   └── pdf--whitepaper.md
├── wiki/                 # Compiled articles
│   ├── technical/
│   ├── market/
│   ├── people/
│   ├── strategy/
│   └── qa/               # Filed Q&A (compounding)
└── HEALTH.md             # Latest lint report
```

### Raw sources

Files in `raw/` are either symlinks to existing project files or saved copies of external content. Symlinks are preferred for local files so the knowledge base doesn't duplicate data.

URLs are fetched and saved with metadata headers:

```markdown
---
source_url: https://example.com/article
fetched: 2026-04-01
---
Article content here...
```

### Wiki articles

Each article follows a consistent template:

- **Summary** -- 2-3 sentence overview
- **Key Facts** -- concrete, citable data points (numbers, dates, names)
- **Analysis** -- deeper connections and implications
- **Open Questions** -- what's still unknown

Articles are cross-linked using `[[wiki-style]]` references and grouped into categories.

### The Index

`INDEX.md` is the master map. An LLM should be able to read just the index and know which articles to pull for any question. It lists all sources, all wiki articles, and their categories.

## The Relevance Gate

The `add` command doesn't blindly accept everything. Each source is scored on four criteria (0-2 each):

- **Relevance** -- how related to the project domain
- **Novelty** -- does it add new information beyond existing sources
- **Specificity** -- concrete facts vs. generic content
- **Shelf life** -- durable knowledge vs. already outdated

Score 6-8 is accepted, 4-5 deferred to the user, 0-3 rejected with explanation.

## Compilation Strategy

During compile, the skill makes strategic decisions about article structure:

- One source can feed multiple articles (a market report may contain competitor data AND pricing data)
- Multiple sources merge into one article when they cover the same topic
- The goal is fewer, richer articles -- not a 1:1 mapping of sources to articles
- Specific numbers, dates, and names are always preserved (never summarized away)
- Uncertain claims are marked with `[needs verification]`
