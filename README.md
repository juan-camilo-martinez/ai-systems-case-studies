# AI systems case studies

I'm Juan Camilo Martínez, an AI automation engineer and forward deployed engineer. This repository holds architecture write-ups of eight systems I designed, built and ran in 2026, for clients and for my own work. There is no client code or data here. Each write-up covers the context, a diagram, the key decisions and why I made them, verified numbers, and the incidents that changed how I built the system. Every figure comes from git history, test runs, audit reports or measurement logs, and carries its date where it matters.

## The systems

| System | What it does | Stack | Key number | Write-up |
|---|---|---|---|---|
| Strategic management platform and multichannel agent (La Falla D.F.) | Turns a company's strategy documents into 7 strategic axes, goals, risks, cash and tasks; a multichannel agent acts only through signed tools | FastAPI, PostgreSQL, pgvector, React, OpenClaw, MCP | 4,783 tests passing across 297 files as the deploy gate (Dec 4) | [01](01-strategic-management-platform.md) |
| Hermes team agents | Personal AI agents for a reconstruction committee, with a per-message model router and human-confirmed email, calendar and Drive actions | Hermes Agent, Claude, FastAPI, Docker | 5 member profiles in one container | [02](02-hermes-team-agents.md) |
| Self-organizing inbox (Cerebro) | Files dropped in a Drive folder get classified, renamed, filed and written into a cited wiki | n8n, FastAPI, Jev, NVIDIA NIM, Groq, git | 97% area accuracy on 71 documents | [03](03-self-organizing-inbox.md) |
| El Buscador (La Falla D.F.) | Finds funding calls, extracts rules, dates and amounts from PDFs, and scores strategic fit | n8n, Airtable, Playwright, RAG with pgvector | 11,189 chunks from 197 documents | [04](04-opportunity-intelligence.md) |
| Stakeholder API (La Falla D.F.) | Consolidates contact files into one master table with an API, sheet sync and n8n intake flows | Python ETL, FastAPI, PostgreSQL, Apps Script, n8n | 14 source files, 5 n8n flows | [05](05-stakeholder-api.md) |
| Project Lab | A local app where Claude Code fills project records over MCP, behind an evidence gate and owner approval | FastAPI, SQLite, MCP SDK, Next.js | 1,522 tests passing, 226 commits in 6 days | [06](06-project-lab-mcp.md) |
| Automated feasibility studies (BIM) | Sourced parameters drive a development pro forma, a zoning capacity analysis, Excel, Word, a deck, Revit models and Blender renders | Python, Revit add-ins, Blender | 5 reference totals reproduced to the peso | [07](07-bim-reconstruction-pipeline.md) |
| Case pipeline (Profin) | Intake form to legal documents, invoice and client email, with the CRM board as the state machine | n8n, CRM, ERP invoicing, Google Docs, Gmail | 4 workflows, 75 nodes | [08](08-case-pipeline-n8n.md) |

For BIM work (Revit automation, PDF to CAD, IFC, field damage assessment), see [bim-automation-workflows](https://github.com/juan-camilo-martinez/bim-automation-workflows).

## How I work

- **Spec first.** Changes start as an OpenSpec proposal with a design and a task list. The management platform alone has 112 specs and 157 archived changes.
- **Tests as a deploy gate.** The test suite runs inside the built Docker image, and a build is promoted only when the gate reports a counted number of passing tests with zero failures.
- **Evidence gates before AI output is stored.** A model's extraction is written only when it carries a quote that exists in the source. When the evidence is missing, the value stays unknown or waits for a person.
- **Human confirmation before outbound actions.** Agents draft emails, events and uploads. A person confirms each one, and the credentials stay outside the agent.
- **Probes for retired models.** Provider model names expire without notice. A probe checks the model names in the code against the provider's live catalogue every 6 hours and turns the health panel red when one disappears.

## Incidents

The incidents that taught me the most are in [incidents.md](incidents.md): five full stories with problem, root cause, fix and guard, and a table of 25 more.
