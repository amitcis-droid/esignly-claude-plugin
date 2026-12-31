# eSignly Plugin for Claude

Prepare, track, and govern electronic signature workflows, reusable templates, API webhooks, and AI Contract Intelligence directly from Claude.

## What This Plugin Does

This plugin pairs the official remote eSignly MCP connector (`https://acc.esignly.com/mcp`) with dedicated workflow skills and slash commands for legal, sales, operations, and engineering teams. It guides Claude through read-first workspace discovery, safe confirmation before live signature sends, structured contract risk analysis across 11 supported languages (including Arabic and Hebrew RTL), and webhook/API troubleshooting.

## How to Use It

1. Install the plugin and connect your eSignly account under **Connectors** via OAuth 2.1 PKCE sign-in.
2. Ask Claude to check your reusable templates, inspect signing request status, verify account entitlements, review webhook health, or preflight a contract risk check.
3. Run `/esignly:signing-status` for a quick workspace overview, or `/esignly:review-agreement` to analyze clauses, obligations, and risks before sending a document for signature.

## Data and Privacy

When you connect the bundled eSignly connector and call its tools, Claude sends your authorized requests to your eSignly account at `https://acc.esignly.com/mcp` over HTTPS with per-tool OAuth 2.1 scopes. This plugin contains only Markdown instructions and connector metadata; it stores no user data locally and transmits nothing to third-party services outside your connected eSignly workspace. Review the [eSignly Privacy Policy](https://www.esignly.com/privacy-policy.html) and [MCP Guide](https://www.esignly.com/mcp-guide.html) for details.
