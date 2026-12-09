# Stakeholder API and commercial automations

**Client:** La Falla D.F., an audiovisual production company in Colombia.
**My role:** I designed and built the data pipeline, the API, the sheet sync and the n8n flows.

## Context

The commercial team kept its contacts in 14 different CSV files: clients, allies, suppliers and filming locations, institutions and prospects. The files used different columns, had duplicates, and many rows lacked an email or phone. The team needed one master list it could still edit in a spreadsheet, plus a way to add new contacts from WhatsApp and LinkedIn without retyping them.

I built an ETL that consolidates the files into one stakeholder master table, a FastAPI service on top of it, a two-way sync with a Google Sheet, and five n8n flows for intake and outreach.

## Architecture

```mermaid
flowchart TD
    CSV["14 contact files"] -->|"normalize, keep source"| ETL["ETL and dedup"]
    ETL --> M["Stakeholder master table in Postgres"]
    M --> RULES["Keyword rule classifier"]
    M --> API["FastAPI stakeholder API"]
    GS["Google Sheet for the team"] -->|"Apps Script on edit"| API
    API -->|"pull every 5 minutes"| GS
    WA["WhatsApp message"] --> N8N["n8n intake flows"]
    LI["LinkedIn via Chrome extension"] --> N8N
    N8N -->|"extract fields as JSON"| LLM["gpt-4o-mini"]
    LLM --> API
    API --> OUT["Monthly supplier outreach, weekly LinkedIn drafts"]
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class LLM ai
```

## Key decisions and why

1. **The classifier is keyword rules.** Each contact gets one business category by precedence: manual review, then clients, allies, suppliers and locations, institutions and government, prospects, and finally uncategorized. Rules are cheap, explainable and easy to test, and the team can read why a contact landed where it did.
2. **The LLM only extracts fields.** In the WhatsApp and LinkedIn flows, gpt-4o-mini turns a free-text message into a JSON contact record. The API and the rules do everything after that.
3. **Zero data loss.** A row without any contact data is kept and marked for manual review. Every record stores the source file and sheet it came from.
4. **Conservative deduplication.** The key is the normalized email and phone, plus the LinkedIn URL. The most complete row survives, fields are merged, and sources are concatenated. The dedup script runs as a dry run unless told otherwise.
5. **The team keeps its spreadsheet.** An Apps Script sends each edit to the API as a PATCH or POST, and a pull every 5 minutes brings API changes back. Columns the API does not know go into a JSONB `extras` field, so nothing typed in the sheet is lost.
6. **Small surface, simple auth.** The service runs in Docker behind an API-key header, with endpoints for classification, stakeholder CRUD, activation, interactions and LinkedIn ingest.

## Numbers

- 14 heterogeneous input files consolidated into one master table
- 5 n8n flows with 61 nodes: WhatsApp contact intake (19 nodes), monthly supplier outreach (12), weekly LinkedIn drafts (11), LinkedIn Chrome-extension ingest (11) and a manual interaction log (8)
- The repository had 31 commits from April 19 to July 19, 2026, and 119 tracked files
- The same repository held the first version of the management gateway that later became the Centro de Gerencia: 113 endpoints and 254 test functions

## What broke and what I changed

- **The Docker build could not find the classifier.** The `.dockerignore` excluded the rules module, so the image build failed at `COPY`. I removed it from the ignore list and the service deployed.
- **Drive errors were hard to read.** A Google Drive 403 came back as a generic failure. I changed the handler to surface the full reason from Google, so a permission problem now shows its real cause.
- **Accented headers landed in the extras field.** Sheet headers with accents did not match the unaccented base columns, so those values went into `extras`. The values were kept, and I documented the mismatch in the handoff so the column mapping could be corrected.

## Stack

Python ETL (SQLite during consolidation, then PostgreSQL), FastAPI, Docker on EasyPanel, Google Apps Script, Google Sheets, n8n, OpenAI gpt-4o-mini, Chatwoot for the WhatsApp intake.

## Status

First deployed on April 19, 2026. The service ran on the shared server until December 2026. Its management gateway grew into the [strategic management platform](01-strategic-management-platform.md).
