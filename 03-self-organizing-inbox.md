# Cerebro: a Drive inbox that files itself and writes a cited wiki

**Client:** a homeowners' committee planning the reconstruction of a 232-family residential complex after an earthquake.
**My role:** I designed, built and ran the knowledge base and its automation.

## Context

Minutes, transcripts, financial models, Revit files and legal resolutions reached the committee from many people. The shared Drive grew messy, and nobody could say which financial model was current.

I built Cerebro, an Obsidian knowledge base with three layers: source copies with text versions, a model-written wiki with citations, and naming rules. A member drops a file into one Drive folder. The system classifies, renames and files it, extracts the text, and writes the wiki entry and meeting page.

## Architecture

```mermaid
flowchart TD
    F["File dropped in the Drive inbox"] -->|"n8n checks every minute"| X["Service extracts text, OCR and Whisper fallbacks"]
    X --> K["Classifier: area, folder, type, replaces"]
    K -->|"confidence 0.90 or more"| M["Rename and move in Drive"]
    K -->|"doubt or replaces a file"| Q["Stays in inbox for a person"]
    M --> R["Raw copy and text layer, git commit"]
    R -->|"queue checked every 2 minutes"| W["Wiki writer: Nemotron, Groq fallback"]
    W --> V["Wiki entry and meeting page, git commit"]
    V -->|"sync every minute"| P["Obsidian on my PC"]
    V --> HA["Hermes agents, read-only"]
    classDef ai fill:#b8f5d0,stroke:#0b3d24,color:#0b3d24;
    class K,W ai
```

## Key decisions and why

1. **Two confidence thresholds.** The classifier acts on its own at 0.90 or higher and asks a person from 0.60. Detecting that a file replaces a previous version scored 76% in testing, so every replacement waits for a human, whatever the confidence.
2. **A cheap classifier and a separate writer.** Classification runs on Jev, a small decision model, with daily caps of 400 calls and USD 0.10. The writer runs on NVIDIA's free Nemotron tier, falls back to Groq, and retries up to 12 times with backoff from 10 to 480 minutes.
3. **A strict output contract for the writer.** No invented figures, every claim cites a source, and a calculated figure beats a hand-typed one. Doubts go to a "to review" list.
4. **Git as the audit log.** Every automated move and wiki edit is a commit, so any change can be traced and reverted.
5. **A text layer with fallbacks.** Spreadsheets are extracted with formulas shown next to values. A page or slide with fewer than 25 characters triggers OCR (up to 60 images per document). Audio is transcribed with Whisper on Groq on demand, capped at 6 hours a day.
6. **Sync never overwrites.** The PC and server sync every minute. A conflict writes a marker file and stops. After 60 failed runs, a desktop alert fires.

## Numbers

- Classifier test on 71 documents with labels hidden (October 22, 2026): area 97%, subfolder 92%, type 99%, previous version 76%. The high-confidence band was 96% fully correct. The test cost USD 0.0182
- Classifier v1 to v2 on October 19: author detection went from 69% to 94%
- Total classifier spend: 556 calls, about USD 0.075, from October 19 to November 26
- 70 wiki pages, 119 text sources, 418 commits from October 22 to December 7 (249 by the automation)

## What broke and what I changed

- **Nine days of green runs on a broken service.** The service ran without an init process, so finished git child processes were never reaped. 38,463 zombies piled up, the service user ran out of process slots, and git failed with "cannot fork". The 36 n8n nodes calling the service continued on error, so every run looked green. I set `init: true` and recreated only that container. An alerting plan is written and not yet applied. Full story in [incidents.md](incidents.md#2-nine-days-of-green-runs-on-a-broken-service).
- **The writer misread a financial model.** For one set of scenarios it took columns of old hand-typed sale values as results and confused two similar place names. I replaced the entry with one checked against the spreadsheets and added the rule "a calculated figure beats a hand-typed one" to the writer prompt.
- **Image-only decks entered nearly empty.** Two presentations made of images produced almost no text. I added the Tesseract OCR fallback and rewrote the affected entries the same day.
- **The repository grew too heavy.** It reached 569 MB, and each new Revit version added about 43 MB. New Revit, audio and video files are now excluded from git. Their text and Drive ID stay in the manifest.

## Stack

n8n, FastAPI, Python 3.12, Docker, git, Obsidian, Google Drive API, TypeSafe Jev, NVIDIA NIM, Groq (gpt-oss-120b, Whisper), Tesseract, ffmpeg.

## Status

The classifier was measured on my PC from October 19, 2026. The automation ran on the server from October 22, 2026 to early December 2026.
