# Project Lab: an MCP server and evidence gate for AI coding sessions

**Client:** my own tool, built because I needed it.
**My role:** I designed it, wrote the specs, and directed the build with an agent harness.

## Context

I start every AI-assisted project from the same starter kit. The record of each project (name, origin, decisions, technologies, credentials, work breakdown) lived in scattered notes. A census of my PC found 535 skill files with 188 distinct names, 31 of them with divergent versions.

Project Lab is a local app that creates each new project from the kit, opens a Claude Code session in the new folder, and lets that session fill in the project record over MCP. Everything the AI writes arrives as a draft with a verified quote from the project's own notes. Only I can approve it, in a live window.

## Architecture

```mermaid
flowchart TD
    B["New project button or lab_create_project"] --> K["Copy the starter kit, env files never opened"]
    K --> O["Open Claude Code in the new folder"]
    O -->|"stdio"| MCP["Lab MCP server: 6 tools"]
    MCP --> EG["Evidence gate: quote must exist in project notes"]
    EG -->|"draft with quote"| DB["SQLite with WAL"]
    DB -->|"poll every 2 seconds"| W["Next.js window"]
    W -->|"owner approves or rejects"| DB
    S["lab scan"] -->|"names and versions only"| DB
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class O ai
```

## Key decisions and why

1. **The app calls no model.** The intelligence is the Claude session that uses it over MCP. The MCP server shares the app's database, so it works with the window closed.
2. **An evidence gate on every AI write.** The quote must exist in a file under the project's notes, and the value must appear inside the quote. The verdict is signed and bound to the field and value, and a database trigger flags any bypass.
3. **Only the owner writes "approved" or "rejected".** Database triggers and an authorship module enforce it. In testing, 61 approval-forgery attempts and 47 forged identities all failed.
4. **Credentials as names only.** The scanner stores conventional `UPPER_SNAKE` variable names, never values.
5. **Hardened for a password-less local app.** The server binds to loopback on an exclusive port. A Host and Origin allowlist returns 403 before any route runs. Archiving uses the Recycle Bin, and a syntax-tree test forbids delete primitives in the code.
6. **Built with a gated agent harness.** Each roadmap point ran through a planner, a generator, an adversarial reviewer with mutation testing, and an evaluator, in its own git worktree. After 3 rounds, a design reviewer steps in.

## Numbers

- 226 commits from December 3 to 8, 2026, across 17 OpenSpec changes
- Latest full run (December 8): 1,522 pytest tests passed with 4 skipped, 171 of 171 vitest tests, 15 of 15 Playwright gates
- 6 database migrations; the first one created 33 tables
- WBS core: the previous code failed or hung on 137 of 2,521 malformed inputs, the new code on 0; 114 of 114 mutants killed
- Credential scanner: 0 names stored from more than 158,000 split base64, base32 and hex lines
- First real project: 255 files copied, 0 env files

## What broke and what I changed

- **A 445-byte YAML file grew the database to 136 MB.** YAML aliases allowed an expansion bomb, and concurrent scans duplicated records about 1 time in 10. I banned aliases and anchors, capped file sizes at 64 KiB and 256 KiB, and wrapped scans in `BEGIN IMMEDIATE` with a unique index.
- **A fragment of a private key was stored as a variable name.** The first lexer treated an unquoted PEM line as a name. Patching the lexer let 21 of 37 new shapes through. A design reviewer replaced it with a name-shape rule tested against 100,000 adversarial files and 54 public templates. The measured loss of legitimate names was 0.53%.
- **"Ana" matched inside "mañana".** The evidence gate used substring matching, so a name could be "proven" by any word that contained it. I switched to whole-word matching with at least 2 letters and removed invisible Unicode format characters during normalization.
- **The evaluator stopped the WBS core.** Undo could fail silently when a stored snapshot had the wrong type, and a concurrent edit could lose a write with no test failing. The harness rule stopped the point after the extra round with its diagnosis. A redesign moved validity checks into the data types themselves, with two-phase decisions.

## Stack

Python 3.12, FastAPI, SQLAlchemy, Alembic, SQLite, MCP Python SDK, Next.js 16, TypeScript, TanStack Query, pytest, vitest, Playwright.

## Status

Working local prototype, built from December 3 to 8, 2026. About 13 of 42 roadmap points are closed. It runs only on my machine by design.
