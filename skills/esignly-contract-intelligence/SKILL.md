---
name: esignly-contract-intelligence
description: "Run structured agreement reviews and eSignly AI Contract Intelligence preflight checks. Use when the user asks to review an NDA, MSA, vendor contract, renewal clause, liability cap, or check Contract Intelligence entitlements in eSignly."
---

# eSignly Contract Intelligence & Agreement Review

Use this workflow when the user asks to analyze an agreement before signing or check eSignly Contract Intelligence readiness.

## 1. Check Entitlements and Preflight First

- If the eSignly MCP connector is connected, check `get_contract_intelligence_usage_status` and `estimate_contract_intelligence_usage` before running `analyze_contract_intelligence`.
- Explain clearly if the workspace needs the AI Contract Intelligence add-on or Legal Center terms acceptance, and link to `https://acc.esignly.com/?pane=contract-intelligence`.

## 2. Structured Contract Review Checklist

When reviewing pasted or attached contract text (NDAs, MSAs, SaaS subscriptions, SOWs, employment or vendor agreements), organize findings into:
1. **Agreement Snapshot:** Parties, effective date, term length, governing law, and renewal mechanism.
2. **High-Risk Clauses:** Unlimited liability, unilateral amendment rights, broad IP assignment, non-compete/exclusivity, or silent auto-renewal traps.
3. **Key Obligations & Deadlines:** Payment terms, notice windows, confidentiality duration, SLA remedies, and audit/compliance duties (e.g., HIPAA, SOC 2, GDPR, CCPA, 21 CFR Part 11 where relevant).
4. **Proposed Redlines:** Specific, balanced fallback language for each flagged clause.
5. **Pre-Send Readiness:** Confirm signer roles, initials/date fields, and attachment completeness before sending through eSignly.

Always include a brief note that automated contract analysis assists review and does not replace qualified legal counsel.
