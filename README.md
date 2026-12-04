# Local AI GTM Engine

Self-hosted automations for AI-assisted lead qualification using n8n, AnythingLLM, a local language model, and Google Sheets. The project aims to provide a customizable foundation for GTM research and scoring without paid LLM APIs.

## Project overview

[View the project post on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534572784761409537/).

[Read the five-page project case study (PDF)](docs/Local_AI_GTM_Qualification_Engine.pdf) for the business problem, technology stack, workflow screenshot, architecture and intended impact. The PDF is included unchanged, including its content provenance metadata. It is a portfolio overview; use the JSON and configuration guide for the actual implementation details.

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

## Qualification outputs

| Output column | Source and interpretation |
| --- | --- |
| `Score DM` | Job-title decision-making authority, with prompt instructions for an integer from 0 to 10. |
| `Score Crypto` | Job-title relevance to CoinPayments according to the supplied RAG qualification protocol; the prompt requests 0–10. |
| `Department` | Department classification from the general workspace response. |
| `Tier` | One of `Board`, `C-Level`, `VP`, `Heads`, `Seniors`, or `Employee`, as requested by the prompt. |
| `date import` | Current date formatted as `dd.MM.yyyy` when the sheet row is updated. |

The four outputs are combined by position before writeback. Scores are derived from model text responses; the existing expressions remove non-digit characters and do not independently enforce the requested range. Review outputs during testing.

## Architecture

```mermaid
flowchart TD
    A[Schedule: every 15 minutes] --> B[Read Google Sheets]
    B --> C[Filter missing dates or scores]
    C --> D[Limit and loop over records]
    D --> E[Crypto relevance: RAG workspace]
    D --> F[Decision-making authority]
    D --> G[Department]
    D --> H[Organizational tier]
    E --> I[Merge four outputs by position]
    F --> I
    G --> I
    H --> I
    I --> J[Update matching sheet row]
    J --> K[Wait and continue loop]
    K --> D
```

n8n controls the schedule, routing, delays and writeback. AnythingLLM receives the four HTTP requests through two logical workspaces. LM Studio is an intended local model backend, but the exported workflow does not specify or verify the model/provider configuration. Google Sheets remains the source and output store, so the complete system still uses a cloud service even when inference runs locally.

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

## Spreadsheet preparation

Use a worksheet named `main`, or change the sheet name in both Google Sheets nodes. Include a `title` column for the job title and the five output columns listed above. The workflow uses the Google Sheets node's `row_number` field to match updates to existing rows; verify it is present in the node output.

A row passes the current filter if any of `date import`, `Score DM`, or `Score Crypto` is empty. The existing Limit node and all delays are preserved. Inspect its effective limit in your n8n version before increasing batch size. The exported schema also includes optional contact/company fields; review or refresh the mapping when adapting it to your own sheet.

## Configuration checklist

| Location | What to configure |
| --- | --- |
| Both Google Sheets nodes | Replace `YOUR_SPREADSHEET_ID`, select your OAuth2 credential and confirm the worksheet. |
| Three general HTTP Request nodes | Replace `YOUR_GENERAL_WORKSPACE_SLUG` with your general classification workspace. |
| Crypto HTTP Request node | Replace `YOUR_CRYPTO_WORKSPACE_SLUG` and supply `04_Qualification_Protocol_no-redirects.md` in that workspace. |
| All four HTTP Request nodes | Set the reachable AnythingLLM host/port and select your HTTP Header Auth credential. |
| AnythingLLM | Configure the intended local model backend and confirm workspace responses. |

The example endpoint uses `127.0.0.1:3001`. In a container, that address points to the container itself; set a host reachable from the n8n runtime. Keep tokens in n8n credentials rather than in exported JSON.

## Repository structure

```text
automations/
  crypto-contact-check-local-llm.json  # Sanitized n8n workflow
  README.md                          # Setup, sanitization details, validation
docs/
  Local_AI_GTM_Qualification_Engine.pdf  # Project case study
README.md
```

## Privacy and configuration

The shared export uses placeholders for spreadsheet and workspace identifiers. Credential bindings, instance metadata, workflow/version identifiers, and exported Wait webhook identifiers have been removed. Configure secrets through n8n credentials. The original local export is excluded from Git.

All workflow connections, prompts, expressions, column mappings, waits, retries, and schedule settings were preserved during sanitization. See the [full change disclosure](automations/README.md#sanitization-disclosure).

## Validation status

The JSON parses successfully, and structural comparison confirmed that sanitization preserved workflow logic. The workflow has not been executed against live n8n, Google Sheets, or AnythingLLM services as part of this contribution.

## Runtime behavior and limitations

- HTTP nodes retain their exported retry settings: up to five tries with five seconds between tries, and continue-on-error behavior.
- The crypto and decision-making branches additionally retry empty responses through IF/Wait loops. Those loops have no explicit attempt limit in this export; monitor executions for repeated empty responses.
- The workflow does not include an independent validator for all model outputs. Test classification consistency and error handling with representative titles.
- This automation evaluates job titles. It does not perform external company research or prove company-level ICP fit or compliance eligibility.
- Local inference can avoid paid model API charges when correctly configured, but hardware, electricity and hosting still have costs.

## Recommended validation before activation

1. Run a small set of known job titles against a test sheet.
2. Confirm that all four branches return the expected output and write to the correct row.
3. Verify behavior for empty titles, missing RAG context, empty model responses and API failures.
4. Measure agreement with human reviewers, successful executions, processing time and cost per 1,000 records.
5. Enable the schedule only after reviewing the results.

These are recommended next steps, not completed benchmark results. No throughput, accuracy or cost improvement is claimed as measured in this repository.
