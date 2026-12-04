# Local AI GTM Engine

Self-hosted automations for AI-assisted lead qualification using n8n, AnythingLLM, a local language model, and Google Sheets. The project aims to provide a customizable foundation for GTM research and scoring without paid LLM APIs.

## Available automations

| Automation | Purpose | Setup |
| --- | --- | --- |
| [Crypto contact check](automations/crypto-contact-check-local-llm.json) | Scores decision-making authority and crypto relevance, classifies department and seniority, then updates Google Sheets. | [Configuration guide](automations/README.md) |

The included workflow has 24 nodes and a 15-minute schedule. It is exported inactive and requires your own credentials, spreadsheet, and AnythingLLM workspaces before use. Company research and additional ICP automations are not included yet.

## How it works

1. Read contacts from a Google Sheets worksheet.
2. Filter rows with missing import dates or scores and pass them through the existing limit and loop.
3. Send job titles to local AnythingLLM workspaces for decision-making score, crypto relevance, department, and organizational tier.
4. Merge the results and update the matching spreadsheet row.

The crypto scoring prompt uses CoinPayments-specific rules from a RAG document you must supply. Other classification prompts are embedded in the workflow.

## Requirements

- An n8n installation supporting the node versions in the export.
- Google Sheets access and a Google Sheets OAuth2 credential in n8n.
- An AnythingLLM instance reachable from n8n, with an API credential and configured workspaces.
- A local model backend configured in AnythingLLM, such as LM Studio.
- Your RAG document `04_Qualification_Protocol_no-redirects.md` for crypto scoring; this repository does not include it.

## Quick start

1. Download [the workflow JSON](automations/crypto-contact-check-local-llm.json) and import it into n8n.
2. Follow the [automation configuration guide](automations/README.md) to set your spreadsheet, credentials, local API address, and workspace slugs.
3. Check column mappings and test against a test spreadsheet.
4. Activate the workflow when the results are verified to enable its existing 15-minute schedule.

## Repository structure

```text
automations/
  crypto-contact-check-local-llm.json  # Sanitized n8n workflow
  README.md                          # Setup, sanitization details, validation
README.md
```

## Privacy and configuration

The shared export uses placeholders for spreadsheet and workspace identifiers. Credential bindings, instance metadata, workflow/version identifiers, and exported Wait webhook identifiers have been removed. Configure secrets through n8n credentials. The original local export is excluded from Git.

All workflow connections, prompts, expressions, column mappings, waits, retries, and schedule settings were preserved during sanitization. See the [full change disclosure](automations/README.md#sanitization-disclosure).

## Validation status

The JSON parses successfully, and structural comparison confirmed that sanitization preserved workflow logic. The workflow has not been executed against live n8n, Google Sheets, or AnythingLLM services as part of this contribution.
