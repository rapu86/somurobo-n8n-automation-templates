# SOMUROBO n8n Workflow Automation Catalog (`somurobo-n8n-automation-templates`)

**Production-grade n8n workflow blueprints, validation patterns, and B2B automation engineering by SOMUROBO.**

This public documentation repository catalogs SOMUROBO's sanitized, QA-validated n8n automation patterns built for operational reliability—featuring deterministic input validation, deduplication, conditional routing, 3x retry safeguards, and structured error alerts.

## Featured Workflow Blueprints

| # | Workflow Blueprint | Core Stack & Nodes | Operational Use Case |
|---|---|---|---|
| 1 | **Gmail Lead Triage, Sheets & Telegram** | Gmail Trigger, Code Validation, Google Sheets, Telegram Alert | Ingests inbound B2B leads, deduplicates contacts, classifies priority, logs to CRM sheet, and sends real-time alerts |
| 2 | **Daily KPI Revenue Digest** | Schedule Trigger, HTTP/Sheets Aggregation, Summary Formatter, Email/Telegram | Compiles daily revenue, conversion, and operational KPIs with anomaly flags and zero-division guards |
| 3 | **Price & Availability Threshold Monitor** | Schedule Trigger, HTTP Polling, Delta/Threshold Guard, Retry & Alerting | Monitors supplier or catalog price/stock thresholds and fires deduplicated alerts only on verified state changes |
| 4 | **Order Support Tracker** | Webhook/Email Intake, Status Classifier, Sheet/CRM Sync, Escalation Branch | Tracks customer order inquiries, enforces SLA routing, and logs resolution audit trails |
| 5 | **Content Calendar & Social Dispatcher** | Schedule Trigger, Queue Validator, Multi-Channel Formatter, Status Logger | Validates scheduled content rows, checks asset completeness, and dispatches or stages posts with failure recovery |

## Engineering Standards Built Into Every Workflow
- **Deterministic Validation & Deduplication:** Explicit schema and duplicate checks before downstream writes.
- **Resilient Error Handling:** Bounded retry logic and explicit error-branch notifications rather than silent failures.
- **Zero Hardcoded Credentials:** All credentials and webhooks remain isolated in the client's own n8n credentials vault.
- **Clean Self-Hosted & Cloud Compatibility:** Designed for self-hosted Docker/VPS n8n instances as well as n8n Cloud.

## Custom B2B Automation & Engineering Services
Need custom n8n workflows, Python/FastAPI microservices, webhook/CRM integrations, or deterministic MCP servers built for your business?

- **B2B Automation & Engineering Services Overview:** https://payhip.com/somurobo/blog/news/somurobo-b2b-engineering-automation-services-python-fastapi-n8n-workflows-mcp-servers-parametric-3d-cad
- **SOMUROBO Storefront (Payhip):** https://payhip.com/SOMUROBO
- **LinkedIn Services Page:** https://www.linkedin.com/services/page/194a703498006a5329/
- **Fiverr Profile:** https://www.fiverr.com/rapu86/
- **Live Hosted MCP Server (MCPize, $29/mo):** https://mcpize.com/mcp/somurobo-crypto-calc-mcp

## Maintainer
**Ripunjay Prakash Bajpai** — Founder, SOMUROBO ([GitHub Profile](https://github.com/rapu86))
