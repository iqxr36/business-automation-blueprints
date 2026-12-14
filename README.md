# Business Automation Portfolio — ERP, E-Commerce & AI Workflows (Make.com)

> **⚠️ All Rights Reserved — View-Only Portfolio Showcase**
> This repository showcases real-world production automation architectures built on **Make.com** for a multi-branch retail & e-commerce operation. All proprietary identifiers, credentials, company data, and raw importable blueprint files have been stripped or withheld. **No permission is granted to copy, download, redistribute, or deploy these workflows.** See [LICENSE](./LICENSE).

---

## Overview

This portfolio documents **7 production-grade automation systems** connecting **Odoo ERP**, **Salla E-Commerce**, **Microsoft 365 / Excel (Graph API)**, **Google Business Profile**, **Gemini AI**, **Google Sheets**, and **WhatsApp Business API**.

Rather than simple point-to-point no-code zaps, these workflows combine Make.com orchestration with **embedded JavaScript & Python processing**, **batch Graph API writes**, **circuit-breaker safety guards**, **rate limiting**, **deduplication data stores**, and **human-in-the-loop AI guardrails**.

---

## Automation Catalog

| # | Workflow | Systems Integrated | Key Engineering Patterns | Documentation |
| :-: | :--- | :--- | :--- | :--- |
| **01** | **Odoo Read-Only Query Gateway** | Make Sub-scenario, Make Data Store, Odoo XML-RPC/API | Daily rate limiter (100 req/day), domain auto-normalization, caller vs. infra error separation | [View Architecture →](./workflows/01-odoo-readonly-query-gateway.md) |
| **02** | **Regional Inventory, Sales & Purchasing Analytics** | Odoo ERP, OneDrive, Microsoft Excel (`$batch` Graph API), JS | Multi-warehouse aggregation across 4 regions, `read_group` + `search_read`, atomic `$batch` Excel updates with `dependsOn` chaining | [View Architecture →](./workflows/02-odoo-to-excel-regional-analytics.md) |
| **03** | **Google Maps Review AI Automation** | Google Business Profile, Gemini AI, Gmail, Google Sheets, Make Data Store | Star-rating routing, bilingual Saudi Arabic/English prompting, prompt-injection & legal-risk flagging (`Needs Human Review`), fallback alerting | [View Architecture →](./workflows/03-google-maps-review-ai-automation.md) |
| **04** | **Salla Weekly Product Catalog Snapshot** | Salla REST API v2, Make Data Store, JS | Dynamic pagination via Repeater + Aggregator, completeness validation gate, parent/variant/simple product normalization | [View Architecture →](./workflows/04-salla-weekly-catalog-snapshot.md) |
| **05** | **Odoo → Salla Daily Inventory Sync & Reporting** | Odoo ERP, Salla REST API v2, Gmail, Make Data Store, JS + Python | Dry-run toggle, >30% missing-SKU circuit breaker, pure-Python OpenXML `.xlsx` generation (audit report + Salla import template), 500-item bulk chunking | [View Architecture →](./workflows/05-odoo-to-salla-daily-inventory-sync.md) |
| **06** | **Salla → Odoo Automatic Sales Quotation** | Salla REST API v2, Odoo ERP, JS | Idempotent order deduplication, automatic accessory bundling, 9-digit phone partner lookup/creation, 15% VAT extraction & total reconciliation | [View Architecture →](./workflows/06-salla-to-odoo-auto-quotation.md) |
| **07** | **Delayed Order Diagnostics & Multi-Channel Alerts** | Microsoft Excel (`$batch`), Odoo ERP, Salla REST API v2, Outlook, WhatsApp API | Real-time 4-warehouse stock root-cause classification, live order re-verification, automated Outlook + WhatsApp outreach with safety toggles | [View Architecture →](./workflows/07-salla-delayed-orders-monitoring.md) |

---

## System Landscape

```mermaid
flowchart LR
    subgraph ERP["ERP & Operations"]
        Odoo[("Odoo ERP\nInventory · Invoices · Orders · Stock Moves")]
        Excel["Microsoft Excel / OneDrive\nGraph API $batch"]
    end

    subgraph Commerce["E-Commerce & CX"]
        Salla["Salla Store\nREST API v2"]
        GBP["Google Business Profile\nCustomer Reviews"]
        WA["WhatsApp Business API\nTemplate Messaging"]
        Mail["Outlook / Gmail\nHTML Reports & Alerts"]
        Sheets["Google Sheets\nCentral Audit Log"]
    end

    subgraph Orchestration["Make.com Automation Layer"]
        W1["01. Read-Only Odoo Gateway"]
        W2["02. Regional Analytics Sync"]
        W3["03. Review AI & Guardrails\n(Gemini)"]
        W4["04. Weekly Catalog Snapshot"]
        W5["05. Daily Inventory Sync\n(JS + Python XLSX)"]
        W6["06. Auto Quotation Engine"]
        W7["07. Delayed Order Monitor"]
        DS[("Make Data Stores\nCounters · Cache · Dedupe")]
    end

    W1 --> DS
    W1 --> Odoo
    Excel <--> W2 <--> Odoo
    GBP --> W3 --> DS
    W3 --> Mail
    W3 --> Sheets
    Salla --> W4 --> DS
    DS --> W5
    Odoo --> W5 --> Salla
    W5 --> Mail
    Salla --> W6 --> Odoo
    Excel <--> W7
    Odoo --> W7
    Salla --> W7
    W7 --> Mail
    W7 --> WA
```

---

## Core Engineering Practices Demonstrated

- **Defense-in-Depth Safety Controls:** Dry-run switches (`WRITE = false`, `SEND_CUSTOMERS = false`, `TEST = false`), anomaly circuit breakers (aborting inventory overwrites if >30% of SKUs fail lookup), and pagination completeness assertions before overwriting caches.
- **Resilient Error Handling:** `Break` retry directives with configurable backoff across external API calls, dead-letter queues (`dlq: true`), and selective error routing (returning user/query errors gracefully while escalating infrastructure outages).
- **API & Operation Optimization:** Microsoft Graph `$batch` requests with `dependsOn` sequencing, Odoo `read_group` server-side aggregations, weekly catalog caching to avoid daily full-catalog pagination, and 500-item chunked bulk writes.
- **Hybrid Code + Low-Code Architecture:** Embedded JavaScript for complex financial/VAT reconciliation, SKU normalization, and Arabic/English text processing, plus embedded Python generating styled multi-sheet `.xlsx` files directly via OpenXML (`zipfile` + XML) with zero third-party dependencies.
- **Production AI Guardrails:** Multi-layered prompt engineering with prompt-injection defense, SQL/HTML payload detection, legal/regulatory escalation rules, and automated human-in-the-loop review routing.

---

## Tech Stack

- **Orchestration:** Make.com (Sub-scenarios, Routers, Iterators/Aggregators, Data Stores, Error Handlers)
- **ERP & Commerce APIs:** Odoo (`search_read`, `read_group`, `create`), Salla REST API v2
- **Microsoft & Google Ecosystems:** Microsoft Graph API (OneDrive, Excel Workbook `$batch`, Outlook), Google Business Profile, Google Sheets, Gmail
- **AI & Messaging:** Google Gemini API, WhatsApp Business Template API
- **Scripting:** JavaScript (ES6+), Python 3 (OpenXML spreadsheet synthesis)

---

## Confidentiality & Usage Notice

All workflows presented here were sanitized to remove company identities, internal IDs, customer data, and API credentials. Raw `.blueprint.json` files are intentionally excluded from public download.

© 2026 Faisal — **All Rights Reserved.** For hiring inquiries or a live walkthrough of these architectures, feel free to connect directly.
