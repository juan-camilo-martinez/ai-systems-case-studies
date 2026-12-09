# BIM reconstruction pipeline: from sourced parameters to Revit models and proposals

**Client:** an own project: reconstruction proposals for two residential complexes damaged by an earthquake.
**My role:** I designed and built the pipeline and produced the stage 1 deliverables.
**Written for:** architects and construction project managers who need feasibility numbers, models and documents that agree with each other.

## Context

A reconstruction proposal needs a financial model, a building profile that respects zoning, sketch models with renders, a written proposal and a presentation. When these live in separate files, one change (say, parking) leaves the others out of date.

I built one pipeline where every parameter lives in a table with its source and a firmness level, a single evidence gate checks each quote against its source text, and every output is generated from the same tables. No number in the Excel models, the proposal or the deck is typed by hand.

## Architecture

```mermaid
flowchart TD
    SRC["City GIS layers, norms, damage layers, listings"] --> C["Project vault: raw files and text"]
    C --> EG["Single evidence gate"]
    EG -->|"manual, portal or AI rows"| T["Parameter tables with source and firmness"]
    T --> CAP["Zoning capacity calculator"]
    CAP --> P["Building profile per site"]
    P --> ENG["Financial engine: scenarios and sensitivity"]
    ENG --> X["Excel models and figure files"]
    X --> DOC["Proposal in Markdown and Word"]
    X --> DECK["HTML presentation, 25 slides"]
    P --> REV["Revit 2027 add-ins via job files"]
    REV -->|"FBX in metres"| BL["Blender renders and sheets"]
    REV -->|"model reading"| TEST["Tests compare Revit to the profile"]
```

There is no model at runtime. Claude was the coding agent, and any row it extracted is tagged as AI and goes through the same evidence gate.

## Key decisions and why

1. **One evidence gate for every row.** Manual entries, listing-portal data and AI-extracted values all pass the same check: the quote must exist in the source text.
2. **Firmness levels on every parameter.** Each value is decided, derived, reported or unknown. I downgraded four seed rows that looked firmer than their evidence.
3. **A golden test for the financial engine.** The engine reproduces a reference project's spreadsheet to the peso on its five totals, including direct costs of 190,215,066,500 COP.
4. **Zoning first, then money.** The capacity calculator takes the plot, the zoning norm and the housing program, and produces the building profile that both the financial engine and the Revit models use.
5. **Revit driven through a file mailbox.** The pipeline writes a JSON job, Revit 2027 runs the add-ins headless, writes results and a done marker, and closes. A test reads the model back and compares it with the profile.
6. **Generated text that follows the numbers.** Slide sentences are chosen by conditions on the figures, so a message changes when the figures change.

## Numbers

- 82 commits and 21 branches on December 3 and 4, 2026; 62 Python modules, about 8,279 lines
- 295 tests passed with 2 skipped, including golden and mutation checks
- 152 GIS queries (38 layers across 4 lots)
- Building profiles of 14 floors: 391 apartments on one site and 379 on the other, with 470 and 455 parking spaces
- 224 and 195 traced figures for the two sites
- A 33-article co-ownership legal route, marked as not legal advice
- A 25-slide deck with 0 WCAG AA failures

## What broke and what I changed

- **The first financial result was too optimistic.** Parking was missing from the budget. I applied the city rule of 1 space per apartment, costed in a basement. The first scenario for one site went from -20,958 to -44,489 million COP. A mutation test that hard-codes 400 spaces turns the outputs test red.
- **A slide header became false.** After the parking fix, a header still claimed the policy decides whether the result is positive. I made the header neutral and added a test that the message changes when the figures change.
- **The test suite slowed from about 10 s to 180 s.** The evidence gate re-read large OCR texts in every test. A cache keyed by path and modification time brought it to 6 s, and a test checks that a changed source file is read again.
- **One site was drawn with 13 floors instead of 14.** Larger apartments needed more area than the profile allowed. I regenerated the profile and re-ran Revit and Blender, and the Revit read-back test now catches a floor-count mismatch.

## Stack

Python 3.12 (openpyxl, shapely, pyproj, python-docx, pytest), ArcGIS REST, OpenStreetMap, Revit 2027 add-ins in C#, Blender 4.5, Playwright.

## Status

Stage 1 was completed in December 2026, except the community documents and an optional infrastructure item. It runs locally.

More BIM automation work: [bim-automation-workflows](https://github.com/juan-camilo-martinez/bim-automation-workflows)
