# 07 — Salla Delayed Order Monitoring, Stock Diagnostics & Multi-Channel Alerts

> **Category:** Fulfillment Operations, Root-Cause Diagnostics & Proactive Customer Care
> **Platform:** Make.com · Microsoft Excel Graph API (`$batch`) · Odoo ERP · Salla REST API v2 · Microsoft Outlook · WhatsApp Business API · Embedded JavaScript

---

## Overview

This operational monitoring workflow detects delayed e-commerce orders across **4 regional warehouse tracking tables in Microsoft Excel**, diagnoses the **exact fulfillment root cause** in real time against **Odoo ERP on-hand inventory**, batch-updates status indicators and pre-drafted customer messages back into Excel, re-verifies live order status on **Salla** before contacting customers, and dispatches coordinated **Outlook HTML Email** and **WhatsApp template** apologies.

---

## Architecture

```mermaid
flowchart TD
    A["Excel Graph API: $batch\nRead 4 Regional Warehouse Tables\n(Riyadh · Jeddah · Dammam · South)"] --> B["JavaScript Step 1\nFilter open orders (1–30 days old),\nparse SKU/qty lines, build Odoo queries"]
    B --> C{"Any Delayed Orders?"}
    C -- "Yes" --> D["Odoo search_read\nProduct types (exclude services)\n+ On-Hand Stock across 4 Warehouses"]
    D --> E["JavaScript Step 2\nRoute order to target region,\nclassify root cause (REGION / TRANSFER / OOS),\nprepare Excel $batch & customer messages"]
    E --> R{"Router"}

    R -- "Branch 1: Excel Sync" --> I1["Iterator\n20-request Graph $batch chunks"]
    I1 --> X1["Excel Graph API: $batch\nUpdate delay status, missing SKU breakdown\n& pre-drafted team follow-up messages"]

    R -- "Branch 2: Customer Outreach\n(Controlled by SEND_CUSTOMERS & TEST)" --> I2["Iterator\nEligible Orders (Day 3–5, not yet notified)"]
    I2 --> S1["Salla API v2\nRe-verify order is still\nunder_review or in_progress"]
    S1 --> R2{"Multi-Channel Router"}
    R2 -- "Email" --> M1["Microsoft Outlook\nSend Branded RTL HTML Apology"]
    R2 -- "WhatsApp (Delay)" --> W1["HTTP POST\nWhatsApp Template API\n(delayed_order_apology)"]
    R2 -- "Log Result" --> X2["Excel Graph API: PATCH\nMark order row as notified\nwith channels used & timestamp"]
```

---

## Automated Root-Cause Classification

For every delayed order, the workflow determines the customer's target regional warehouse (based on shipping carrier and normalized Arabic/English city lookup across South, East, West, and Central KSA regions) and checks live Odoo on-hand stock:

| Classification | Condition | Operational Action |
| :--- | :--- | :--- |
| **`REGION` (Packing Delay)** | All items available in the assigned regional warehouse | Flags order in Excel for immediate local dispatch; eligible for delay apology email + WhatsApp |
| **`TRANSFER` (Inter-Branch Delay)** | Short in local warehouse, but total stock across all 4 warehouses covers the order | Flags inter-warehouse transfer delay in Excel; eligible for delay apology |
| **`OOS` (Out of Stock)** | One or more SKUs short across all warehouses | Writes exact SKU shortage breakdown + ready-to-send 3-option customer message (replace / refund / wait) into Excel; suppresses standard delay WhatsApp and sends OOS-specific email |
| **`NOITEMS`** | Service-only or non-SKU items | Skips physical stock diagnostics |

---

## Operational Safety & Reliability Controls

- **Non-Destructive Spreadsheet Updates:** Never overwrites manual team notes or existing sent markers (`✅` / `🧪`), updating only auto-generated `⏳` aging badges and empty outreach columns.
- **Live Salla Re-Verification Before Messaging:** Even if an order appeared open in Excel, Branch 2 fetches the live Salla order status immediately before sending any email or WhatsApp message—preventing awkward apologies for already-shipped or canceled orders.
- **Multi-Stage Rollout Flags:** Built-in `SEND_CUSTOMERS`, `TEST`, `TEST_MAX_SENDS`, and `QUICK_TEST` toggles allow safe staging against internal test contacts before enabling live customer outreach.
- **Sequential Execution (`sequential: true`) & Isolated Channel Errors:** Runs sequentially to prevent duplicate notifications, while channel send modules use `Ignore` error handlers so a single bounced email never aborts the batch.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
