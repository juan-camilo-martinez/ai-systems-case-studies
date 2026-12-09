# Hermes: personal AI agents for a reconstruction committee

**Client:** a homeowners' committee planning the reconstruction of a 232-family residential complex after an earthquake.
**My role:** I handle method and automation for the committee. I designed, built and deployed this system.

## Context

The committee splits its work into five areas, from finance to legal. Each member needed answers from the project knowledge base with citations, plus help with the real work: financial scenarios in Excel, building models in IFC, and reports in Word and PDF.

I gave each member a personal agent with its own memory and files. The agent answers from the knowledge base first, cites its sources, and then gives its own recommendation. A person confirms every email, event or upload before it leaves.

## Architecture

```mermaid
flowchart TD
    U["Committee member in a browser"] -->|"HTTPS via Traefik"| C["Chat service: login, spend caps, history"]
    C -->|"how hard is this message?"| J["Jev picks model and effort"]
    J --> C
    C -->|"one route per profile"| H["Hermes container: 5 member profiles"]
    H -->|"Haiku, Sonnet or Opus"| A["Anthropic API"]
    H --> V["Knowledge base, read-only"]
    H --> T["Excel recalculation, Word and PDF, IFC"]
    H -->|"proposes an action block"| C
    C -->|"person clicks confirm"| G["Gmail, Calendar, Drive"]
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class J,A ai
```

## Key decisions and why

1. **One container, five profiles.** Hermes Agent serves every member profile through one gateway, with a route per profile. Each profile has its own persona, memory and working folder. The container is capped at 4 GB of RAM and 2 CPUs.
2. **A model router per message.** A small decision model (Jev, from TypeSafe) answers three closed questions: which tier, how much effort, and whether the request is risky. Moving up a tier needs confidence of 0.3 or more, moving down needs 0.6. A risk score above 0.7 forces Opus with high effort. If Jev does not answer within 2.5 s, a local heuristic takes over, and it can only move up.
3. **Outbound actions need a human click.** The agent writes a fenced email, event or upload block, and the interface opens a pre-filled confirmation window. The Google OAuth token lives only in the chat service, so the agent never sees it.
4. **The knowledge base is read-only, with rules.** A current version beats a draft, the newest financial model rules, and every figure is checked against the source text before it is quoted. Agent memory never stores project figures, passwords or owners' personal data.
5. **Excel scenarios never touch the original.** The skill copies the model, changes cells, recalculates with headless LibreOffice and adds a sheet that lists the AI's changes.
6. **Guards against self-modification.** Commands like `rm -rf`, `curl` and `pip install` are denied. A watchdog restores each profile's config from a root-only copy every 10 minutes.

## Numbers

- 30 commits over November 24 and 25, 2026, about 4,707 lines of my own code
- 5 member profiles plus 1 root profile in one container; chat service capped at 512 MB
- Email capped at 30 sends a day and 12 recipients; daily spend caps per member and per team
- 14 encrypted nightly backups kept

## What broke and what I changed

- **Per-profile ports never opened.** I first set up one port per profile. On the server I found that per-profile gateways never bind their own ports, and the root gateway serves every profile under its own path. I switched the chat to that URL template.
- **The config watchdog caused a restart loop.** Hermes rewrites its own config on startup. My first watchdog took its snapshot before that rewrite, so it kept "restoring" and restarting. I moved the snapshot to 25 seconds after the restart.
- **A conversation froze after repeated restarts.** Hermes paused a session with a half-finished reply and rejected every new message to it. The chat now opens a new session and replays the history once.
- **"Send by email" sent the agent's private notes.** The email used the whole reply as the body. The agent now puts recipients, subject and body in a separate "email ready" card, and only that card is sent after the member confirms.

Open item: the spend counter ignores prompt caching and overstates cost, so the provider console is the reference.

## Stack

Hermes Agent (Nous Research, image pinned by digest), Claude Haiku, Sonnet and Opus, TypeSafe Jev, FastAPI, vanilla JavaScript with server-sent events, SQLite, Docker Compose, Traefik, openpyxl, headless LibreOffice, pandoc, ifcopenshell, Tesseract, Google APIs. Tested against a simulated Hermes that emits the real streaming events.

## Status

Built on November 24 and 25, 2026, presented to the committee on November 25, and ran until early December 2026.
