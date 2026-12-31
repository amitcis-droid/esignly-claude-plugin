---
name: esignly-api-webhooks
description: "Inspect and troubleshoot eSignly API domains, webhook subscriptions, OpenAPI 3.1 contracts, and delivery retries via the eSignly MCP connector. Use when a developer asks about eSignly API integration, webhook setup, or failed webhook deliveries."
---

# eSignly API & Webhook Operations

Follow this guide when helping developers integrate or debug eSignly APIs and webhooks.

## Workflow

1. **Inspect Existing Configuration:** Use read-only tools (`get_api_implementation_guide`, `get_openapi_contract`, `get_client_compatibility_guide`, and webhook/domain listing tools) before proposing edits.
2. **Protect Credentials:** Never request, echo, or hardcode real API keys, webhook signing secrets, or OAuth tokens in chat or example code. Use clear placeholder strings only.
3. **Safe Webhook Diagnostics:**
   - Verify target URL uses `https://` and subscribes only to needed signing lifecycle events.
   - Recommend testing with sandbox/test deliveries first before touching production endpoints.
   - Confirm exact webhook ID, URL, and subscribed events with the user before updating, deleting, pausing, or resending deliveries.
