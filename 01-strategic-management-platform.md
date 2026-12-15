# Strategic management platform and multichannel agent

**Client:** La Falla D.F., an audiovisual production company in Colombia.
**My role:** I designed, built, deployed and operated the system.

## Context

The CEO kept the company strategy in documents and needed one place to run the company from them, week by week.

I built Centro de Gerencia. It turns those documents into 7 strategic axes with goals and milestones, a risk matrix, a cash position, tasks synced with Google Tasks, and projects with a work breakdown structure. Each morning the CEO gets a short list of proposals to accept or reject.

Gentil, the company's multichannel assistant, runs on OpenClaw, reads the platform through an MCP server, and acts only through signed tools.

## Architecture

```mermaid
flowchart TD
    IN["Drive, uploads, URLs, video"] -->|"OCR, Firecrawl, Whisper"| GATE["Permission gate"]
    GATE -->|"typed extraction"| LLM["LLM cascade: Groq, NVIDIA NIM, DeepSeek"]
    LLM -->|"only items with evidence"| DB["PostgreSQL and pgvector"]
    LLM --> KG["Knowledge graph"]
    FIN["CEO finance sheet"] --> API
    GW["Google Tasks, Calendar, Gmail"] -->|"two-way sync"| API
    DB --> API["FastAPI backend"]
    KG --> API
    API --> UI["React dashboard for the CEO"]
    API --> MCP["MCP server with HMAC tokens"]
    TG["Team chat channels"] --> AG["Gentil on OpenClaw"]
    AG --> MCP
    API --> MON["Celador monitor and alerts"]
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class LLM,AG ai
```

## Key decisions and why

1. **Deterministic escalation in the LLM cascade.** Tier 1 is Groq (free, fast). Tier 2 is NVIDIA NIM (free, 90-second wall-clock cap, circuit breaker). Tier 3 is DeepSeek, the paid safety net. A call escalates only on an HTTP failure or invalid output. I set the order by measuring 1,539 real calls in one day.
2. **A wall-clock cap on every provider.** An HTTP timeout only measures gaps between bytes, and one request hung for 50+ minutes. Every call now has a real wall-clock cap.
3. **The agent acts only through signed tools.** Write actions need a two-step HMAC confirmation token that works once. An output gate marks any action the agent claims without a matching row in the action ledger.
4. **Tests run inside the built Docker image before every deploy.** A build is promoted only when every check passes against a ratchet baseline. Rollback is a re-tag.
5. **Every table declares its data class.** A table is either rebuildable from documents or holds human decisions. A test fails if a new table declares neither, so a strategic reset cannot erase decisions.

## Numbers

- 4,783 tests passing across 297 test files (December 4, 2026)
- 818 commits; 112 OpenSpec specs and 157 archived changes
- 5,914 knowledge graph nodes, 8,356 document chunks, 104 tables (November 20)
- Cold-cache semantic search went from 11,931 ms to 69 ms after moving to pgvector
- Median latency in the 1,539-call study: 1.3 s on Groq, 31.5 s on NVIDIA, 3.1 s on DeepSeek. The slow free tier in the middle cost about 99 minutes of waiting to save USD 0.18
- Two audits: 498 findings across 12 modules (August 24) and 73 findings (November 27: 3 critical, 27 major, 43 minor); 49 roadmap items closed by December 8

## What broke and what I changed

- **The agent said it did something it never did.** The CEO answered "Sí" to an offer to assign a task. The router read only the last message, sent the turn to the lane without tools, and the model invented the outcome. The router now reads the previous turn. Full story in [incidents.md](incidents.md#3-yes-is-an-action).
- **Three months of silent agent degradation.** Failover hid a dead key: 97 of 98 runs fell to a model nobody chose, and actions timed out at 15 s against 18 to 20 s of latency. I removed dead providers, set a 90-second action timeout with an honest "nothing was executed" error, and wrote 5 tests that failed on the old code.
- **A strategic reset erased human decisions.** It cut 124 projects and 117 goals down to 13 goals and 4 demo projects. I removed decision tables from the reset, then found that PostgreSQL `TRUNCATE ... CASCADE` wipes child tables even with `SET NULL` keys. The reset now uses `DELETE`.
- **CEO videos never processed.** Traefik's default 60-second read timeout cut a 240 MB upload at 60.35 s, before it reached the app. I raised it to 900 s and the same file succeeded in 124.8 s.

## Stack

Python 3.12, FastAPI, SQLAlchemy, PostgreSQL 17, pgvector, React, OpenClaw, MCP, Groq, NVIDIA NIM, DeepSeek, Whisper, Google Workspace APIs, n8n, Docker Swarm, Traefik, OpenSpec, pytest.

## Status

Ran in production from April to December 2026. Since September the CEO also added features with Codex (a finance sheet reader, a weekly task review), which I integrated into the platform and its test gate.
