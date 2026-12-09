# Case pipeline in n8n: intake to legal documents, invoice and client email

**Client:** Profin (Protección Financiera Colombia), a legal and financial services firm that handles credit-report removal cases.
**My role:** I designed and built the four workflows.

## Context

Every new case follows the same path. The client fills an intake form with their reported debts. The firm needs a client record, a fee estimate, a contract, a compliance form (SARLAFT), one power of attorney per creditor, an invoice, and a welcome email with all of it attached. Each step depends on data from the previous one.

I built the case lifecycle as four linked n8n workflows and used the firm's Trello board as the state machine. Moving a card to the next list is the only action a person takes. The workflows do the rest and refuse illegal moves.

The sanitized workflows are public: [n8n-automation-workflows, case pipeline](https://github.com/juan-camilo-martinez/n8n-automation-workflows#1-case-pipeline-trello--google-docs--zoho-invoice).

## Architecture

```mermaid
flowchart TD
    F["Tally intake form"] --> A["Intake workflow, 25 nodes"]
    A --> CARD["Trello card with 9 custom fields"]
    A -->|"match by email, ID number, name"| Z["Zoho Invoice contact and estimate"]
    CARD -->|"card moved"| B["Orchestrator, 15 nodes"]
    B -->|"illegal move"| ERR["Error comment on the card"]
    B -->|"moved to Generate Documents"| C["Documents workflow, 13 nodes"]
    C --> DOCS["Contract, SARLAFT, one power of attorney per creditor"]
    B -->|"moved to Generate Documents"| INV["Zoho invoice"]
    B -->|"moved to Approved"| D["Email workflow, 22 nodes"]
    D --> MAIL["Gmail with all PDFs, card moves to Sent"]
```

There is no language model anywhere in this pipeline.

## Key decisions and why

1. **Trello lists are the states.** New cases, Generate Documents, Approved and send, Sent. The orchestrator listens to the board webhook and acts only on legal transitions. Any other move writes an error comment on the card explaining where the card may go.
2. **Three-step client matching.** Before creating a Zoho Invoice contact, the intake workflow searches by email, then by national ID number, then by name verified against the ID. This keeps one contact per client and updates the email when it changed.
3. **Fees computed in code.** A Code node sums up to 10 reported debts with an amount parser that handles both "1.500.000,75" and "1,500,000". It applies the firm's fee scale with a minimum fee, and builds the Zoho estimate in the firm's commercial format (debt as the rate, the difference as a discount).
4. **Documents from templates, one per creditor.** The documents workflow copies Google Docs templates, fills them, and attaches PDF links to the card. It expands the creditor list so each creditor gets its own power of attorney.
5. **Invoices follow the agreed payment mode.** Cash, 3 or 6 instalments map to payment terms of 0, 90 or 180 days, with a case reference on each invoice.
6. **Deterministic by design.** Every input is structured form data and every output is a legal or billing document, so plain business rules were the right tool.

## Numbers

- 4 workflows, 75 nodes (25, 15, 13 and 22)
- Up to 10 debts per intake; 9 Trello custom fields mapped
- 3 document templates, with the power of attorney repeated per creditor
- 3 payment modes

## What broke and what I changed

No production incident is documented for this pipeline. These are the failure modes I built guards for, plus two issues I found when I reviewed the export later.

- **Sending without documents.** A card could be dragged straight to "Approved". The email workflow first searches for the generated contract. If it is missing, nothing is sent and the card gets an error comment.
- **Bad or missing data.** The workflows throw explicit, actionable errors: list not found, no Zoho customer, zero creditors in the form, an invalid amount, a missing agreed total or email field. Reading Trello custom fields soft-fails so one missing field does not block the whole flow.
- **Review findings for the next version.** The orchestrator compares one list name case-sensitively while the intake searches case-insensitively, so the wrong-move guard could miss. The email sub-workflow's error branch reads a card field that only exists in the parent workflow's input. Both are small fixes.

## Stack

n8n, Tally, Trello (webhook trigger and REST API), Zoho Invoice API with OAuth2, Google Drive, Google Docs, Gmail, JavaScript Code nodes.

## Status

Built from April 8 to 12, 2026. All four workflows were active in the May 29, 2026 export.
