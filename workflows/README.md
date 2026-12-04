# Crypto contact check — local LLM workflow

Import `crypto-contact-check-local-llm.json` into n8n. The workflow remains inactive until you configure and activate it.

## Setup

1. In both Google Sheets nodes, replace `YOUR_SPREADSHEET_ID` with your spreadsheet ID, select your Google Sheets OAuth2 credential, and use a worksheet named `main` (or update both nodes).
2. The workflow reads `title`, `row_number`, `date import`, `Score DM`, and `Score Crypto`; it writes `Score DM`, `Score Crypto`, `Department`, `Tier`, and `date import`, matching by `row_number`. Preserve the exported column mapping or refresh it for your sheet.
3. In all four HTTP Request nodes, configure your AnythingLLM address and workspace slug. The three general classification nodes use `YOUR_GENERAL_WORKSPACE_SLUG`; the crypto scoring node uses `YOUR_CRYPTO_WORKSPACE_SLUG`. The loopback address is only suitable when AnythingLLM is reachable from n8n on that address; configure the appropriate host for containers or separate machines.
4. Select an HTTP Header Auth credential in each HTTP Request node, configured for your AnythingLLM API. Store secrets in n8n credentials, never in this JSON.
5. The crypto prompt depends on your RAG document `04_Qualification_Protocol_no-redirects.md`, which is not included. Supply it in the crypto workspace. CoinPayments-specific scoring instructions are intentionally preserved.
6. Test with a test sheet before enabling the existing 15-minute schedule. Wait-node webhook identifiers were removed from the export; verify that your n8n import/save generates any identifiers required by your version.

## Sanitization disclosure

- Replaced the personal Google Sheets URL in two nodes, including its spreadsheet ID and account query parameter, with a placeholder.
- Removed six node credential bindings (both IDs and display names): two Google Sheets and four HTTP Header Auth references.
- Removed workflow `id`, `versionId`, and `meta` (instance ID and credential-setup flag).
- Removed seven exported Wait-node `webhookId` values.
- Replaced workspace slugs in four local AnythingLLM URLs with two role-specific placeholders. The loopback host and port remain as a local example.
- Kept all 24 nodes, node IDs, connections, prompts, expressions, filters, column mappings, waits, retries, schedule, settings, and inactive state unchanged. Pinned data was already empty.
- The original local export is excluded by an exact `.gitignore` entry and is not part of this contribution.

## Validation

JSON parsing and an exact structural comparison against the original passed, allowing only the sanitization changes listed above. Original credential IDs, spreadsheet URL, webhook IDs, workflow/version IDs and instance metadata are absent from the sanitized export. No n8n execution or live Google Sheets/AnythingLLM integration test was performed.
