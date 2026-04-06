# Knowledge Base

**A living wiki that builds itself from your research.**

Knowledge Base is a Claude Code skill that turns scattered research files, PDFs, URLs, and notes into a structured, cross-linked wiki. It compiles raw sources into rich articles, answers questions against the wiki, and runs health checks to find gaps and inconsistencies. Every interaction makes it smarter.

Inspired by Karpathy's LLM Knowledge Base pattern: raw in, wiki out, queries compound.

## Install

```bash
git clone https://github.com/beknazar/knowledge-base.git ~/.claude/skills/knowledge-base
```

## How It Works

The knowledge base has a simple lifecycle:

```
Raw sources --> Compile --> Wiki articles --> Query --> Filed Q&A
     ^                                                    |
     |_____________ Lint (find gaps) _____________________|
```

**Sources go in.** Research papers, blog posts, call transcripts, market reports, PDFs, URLs. Anything with signal.

**Wiki comes out.** Structured articles with key facts, analysis, cross-links, and source attribution. Not summaries -- real, citable knowledge with specific numbers, dates, and names preserved.

**Queries compound.** When you ask a question, the answer gets filed back into the wiki as a Q&A article. The knowledge base grows with every interaction.

## Commands

### Init -- Set up a knowledge base
```
/knowledge-base init
```
Scans your project for existing research and docs, proposes a wiki structure, creates the `knowledge/` directory, and symlinks your source files.

### Add -- Ingest new sources
```
/knowledge-base add research/market-report.pdf
/knowledge-base add https://example.com/interesting-article
/knowledge-base add research/          # batch mode -- processes all files
```
Every source goes through a relevance gate before being accepted. Scores on relevance, novelty, specificity, and shelf life. Rejects duplicates and low-signal content.

### Compile -- Build the wiki
```
/knowledge-base compile
```
Reads all unprocessed raw sources and compiles them into wiki articles. Extracts key facts, cross-links related articles, and updates the master index. One source can feed multiple articles. Multiple sources can merge into one.

### Query -- Ask questions
```
/knowledge-base query "What are the top 3 competitors by pricing?"
```
Searches the wiki, synthesizes an answer with citations, and files valuable Q&A back into the wiki. Identifies gaps where the wiki doesn't have enough information yet.

### Lint -- Health check
```
/knowledge-base lint
```
Audits the entire wiki for inconsistencies, stale data, missing coverage, orphan articles, and broken links. Outputs a `HEALTH.md` report with prioritized fixes.

### Status -- Quick overview
```
/knowledge-base status
```
Shows article count, word count by category, last compile date, and recommends the next action.

## What the wiki looks like

Each compiled article follows a consistent structure:

```markdown
# Voice AI Provider Comparison

> Category: technical
> Sources: raw/stt-benchmarks-2026.md, raw/tts-pricing-survey.md
> Last updated: 2026-04-01
> Related: [[voice-ai-market-overview]], [[latency-optimization]]

## Summary
Two-sentence executive summary of the article.

## Key Facts
- Concrete, citable facts with specific numbers
- Prices, dates, benchmarks, names preserved

## Analysis
Deeper connections and implications.

## Open Questions
What's still unknown or needs verification.
```

## Example

Starting from a project with 50+ scattered research files:

```
/knowledge-base init
# Scans project, finds 52 files across research/, docs/, context/
# Proposes categories: technical, market, fundraising, gtm, people
# Creates knowledge/ structure with symlinks

/knowledge-base compile
# Reads all 52 sources
# Produces 28 wiki articles (~45,000 words)
# Cross-links articles, builds master index

/knowledge-base query "Who are the key investors we've talked to?"
# Searches wiki, synthesizes answer with citations
# Files Q&A back as wiki/qa/key-investor-contacts.md

/knowledge-base lint
# Finds 3 inconsistencies, 5 stale articles, 2 coverage gaps
# Outputs HEALTH.md with prioritized fixes

/knowledge-base status
# 29 articles | 52 sources | 47,200 words | Last compiled: today
```

## The Relevance Gate

Not everything gets in. The `add` command scores every source on four criteria:

| Criterion | What it measures |
|-----------|-----------------|
| **Relevance** | How related is this to the project? |
| **Novelty** | Does this add new information? |
| **Specificity** | Are there concrete facts, names, numbers? |
| **Shelf life** | Will this still be useful in 3 months? |

Score 6-8: accepted. Score 4-5: asks you. Score 0-3: rejected with explanation.

Auto-rejects: files over 50K words, pure code, duplicates, insight-free transcripts.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI, desktop app, or IDE extension)
- A project with research files, docs, or notes to compile

## Author

Bek -- [@beknabdik](https://x.com/beknabdik)

## License

MIT
