# El Buscador: funding-call discovery and fit scoring

**Client:** La Falla D.F., an audiovisual production company in Colombia.
**My role:** I designed, built and ran the pipeline.

## Context

A production company lives on grants, tenders and prizes. Calls are spread across many sites, the rules sit inside PDFs, and dates change. The team needed open calls that fit the strategy, each with its official rules, closing date and amount.

El Buscador finds calls on a schedule, files them in Airtable, enriches each one from the official documents, and scores its fit. The management platform reads the results directly.

## Architecture

```mermaid
flowchart TD
    T["Monday cron, Airtable checkbox, email alerts"] --> D["n8n discovery: search and Firecrawl"]
    D -->|"type gate and dedup"| A["Airtable: programs and modalities"]
    A --> N["Deep navigation finds the rules PDF"]
    N --> R["RAG service: dates, amounts, requirements"]
    R -->|"PDF-backed value wins"| DD["Dedup and reconcile"]
    DD --> S["ADN fit score"]
    S --> V["Airtable views and Centro de Gerencia"]
    W["Weekly watcher"] -->|"reopened calls"| TG["Telegram alerts"]
    C["Daily provider canary"] --> TG
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class R,S ai
```

## Key decisions and why

1. **Structure-first extraction.** HTML pages go through Playwright. Text PDFs go through pymupdf and pdfplumber table parsing, escalating to a vision model when cells come out fragmented. Scanned PDFs go to vision. Prose goes to RAG on pgvector with self-hosted BGE-M3 embeddings. A verbatim and digit guard runs before any value is written.
2. **The value backed by the official PDF wins.** When sources disagree, the PDF value wins and the change is logged.
3. **The model cites, the code computes.** The strategic evaluator asks the LLM only for evidence. Code computes the score: fit 25, urgency 20, indicator 20, risk 15, capacity 20. A disqualifier multiplies the score by zero. A strategy change invalidates stored scores.
4. **Independent fallbacks and a daily canary.** Model IDs are pinned in configuration. Fallback providers are billed separately (Groq, then Gemini Flash variants). A canary runs every morning at 07:30 Colombia time and sends classified failure reasons to Telegram.
5. **Push instead of polling.** Polling triggers exhausted the Airtable quota twice. I moved to Airtable webhooks, retired the poll, and added a quota meter with alarms at 70% and 90%.
6. **The watcher needs two signals.** It promotes a reopened call only when the classifier confidence is 0.90 or higher and a literal, anchored date exists in the source.

## Numbers

- 219 commits from June 3 to November 27, 2026; 57 test files
- 11,189 indexed chunks from 197 documents
- Test-quality audit in November: 1,550 tests, and the suite caught 26 of 31 deliberately injected faults
- Deduplication took the modality table from 69 to 40 records
- The original keyword rubric missed 11 of 14 calls the team actually pursued, and the call the company won scored 22 against a priority threshold of 60
- 33 labelled exam cases ready for the next scoring version (December 3)

## What broke and what I changed

- **Providers died and jobs still reported success.** Four scheduled jobs failed for weeks while each one reported success: one provider's credits ran out and Groq retired a Llama model. Earlier, a 401 and a 403 had left the first watcher blind for two months. I added independently billed fallbacks, pinned model IDs, classified errors and the daily canary. One 403 came from Groq's Cloudflare edge blocking the default `Python-urllib` user agent, so all scripts now share one User-Agent.
- **The keyword rubric was miscalibrated.** Six common words alone could reach "priority", and the rubric could not read negation. After the audit I built the evaluator where the model cites and code computes, and prepared a labelled exam to validate it.
- **RAG broke vertical key-value tables and mixed up opening and closing dates.** I added signal-based header detection and closing-date disambiguation, and turned the golden set into a standing gate.
- **The audit found two critical gaps.** An amount that does not appear in the source could reach Airtable without a review flag, and dedup could delete a record even when merging its data had failed. A reality check of 20 records on December 3 also found 9 with the wrong source URL and 18 without a closing date. The decided fix: a browser agent with a judge for calls without a usable PDF, every value through the evidence gate, and an explicit "not published" value when nothing is found. That fix was still in progress.

## Stack

n8n, Airtable, Python, Playwright, Firecrawl, SearXNG, FastAPI, PostgreSQL, pgvector, BGE-M3, Groq, Gemini Flash, TypeSafe Jev, Telegram.

## Status

Ran from June to December 2026. Discovery used Perplexity at first and moved to self-hosted SearXNG and Firecrawl in late June. Scoring version 3 was decided on November 27.
