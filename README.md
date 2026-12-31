# eSignly Claude Plugin (v1.1.0)

Official Claude plugin for **eSignly** (`https://www.esignly.com`), connected to `https://acc.esignly.com/mcp` (59 MCP 2025-03-26 annotated tools across 11 languages including native Arabic and Hebrew RTL).

## Capabilities & Governance
- **Read Tools:** Account summaries, usage balances, documents, templates, signing status/evidence, API domains, webhooks, billing overviews, and 21 CFR Part 11 validation profiles.
- **Write, Send, Delete & Access Tools (per-tool OAuth scopes + idempotency keys):** Upload documents, prepare/send/cancel standard, bulk, in-person, and public signing requests; create/edit/copy/share/delete templates; update text/theme branding; add/delete API domains and webhooks; retry/resend webhook deliveries; pause/resume API activity; set custom signing limits; generate or rotate API keys; upsert validation profiles and request exports.
- **External AI Model Disclosure:** When AI Contract Intelligence (`analyze_contract_intelligence`) is enabled with zero-retention provider proof, agreement analysis summaries are written by OpenAI API models on eSignly's behalf.
- **Explicit User Approval:** Before calling any send, cancel, delete, access change, or API key generation/rotation tool—including passing `confirm_one_time_reveal=true`—Claude must present the exact action details to the user and wait for explicit approval.
