# 02 — Odoo → Microsoft Excel Regional Inventory, Sales, Purchases & Delivery Analytics

> **Category:** ERP Business Intelligence & Automated Reporting
> **Platform:** Make.com · Odoo ERP · Microsoft Graph API (OneDrive / Excel `$batch`) · Embedded JavaScript

---

## Overview

This workflow automates the end-to-end generation of a **regional executive analytics workbook** in Microsoft Excel (hosted on OneDrive). It reads a curated allocation SKU list from Excel, pulls live multi-region inventory, invoiced sales, vendor purchases, and completed customer deliveries/returns from **Odoo ERP**, aggregates both SKU-level and company-wide monthly KPIs in JavaScript, and writes all sheets back atomically via a single **Microsoft Graph `$batch`** call.

---

## Architecture

```mermaid
flowchart TD
    A["OneDrive Graph API\nLocate 2026 Analytics Workbook"] --> B["Excel Graph API\nRead target SKU & model list\n(allocation!B5:C3000)"]
    B --> C["JavaScript Module\nDeduplicate SKUs & derive\npurchasing SKU variants (+B)"]
    C --> D["Odoo search_read (x4)\nTarget SKU Stock by Region\n(Riyadh · Jeddah · Dammam · South)"]
    D --> E["Odoo search_read\nPosted Sales Invoices & Credit Notes\n(account.invoice.report)"]
    E --> F["Odoo search_read (x4)\nTotal Company Stock by Region"]
    F --> G["Odoo read_group\nMonthly Company Sales by Journal"]
    G --> H["Odoo search_read & read_group\nVendor Purchases (SKU + Company)"]
    H --> I["Odoo search_read & read_group\nDelivered Quantities & Customer Returns\n(stock.move)"]
    I --> J["JavaScript Aggregation Engine\nBuild SKU summary, Monthly rows,\nCompany matrix & Graph $batch payload"]
    J --> K["Excel Graph API: POST /v1.0/$batch\nClear + Write 3 worksheets sequentially\nvia dependsOn chaining"]
```

---

## Data Sources & Metrics Computed

| Metric | Odoo Model & Method | Scope |
| :--- | :--- | :--- |
| **On-Hand & Forecasted Stock** | `product.product` (`search_read` with warehouse context) | Per-SKU & Total Company across 4 regions |
| **Invoiced Sales (Qty & Revenue)** | `account.invoice.report` (`search_read` + `read_group`) | Posted `out_invoice` & `out_refund`, mapped to regions by journal ID |
| **Vendor Purchases (Qty & Value)** | `account.invoice.report` (`search_read` + `read_group`) | Posted `in_invoice` & `in_refund` (sign-inverted from Odoo negatives), matching base + `B`-suffixed purchasing SKUs |
| **Net Delivered Units** | `stock.move` (`search_read` + `read_group`) | `state = done` customer deliveries minus customer returns, mapped by warehouse prefix |

---

## Engineering Highlights

- **Server-Side Aggregation (`read_group`):** Uses Odoo's `read_group` RPC for company-wide monthly rollups instead of downloading tens of thousands of raw invoice lines into Make.
- **Atomic Chained `$batch` Writes:** Consolidates range clears (`POST .../clear`) and range writes (`PATCH .../range`) across 3 Excel worksheets (`SKU Data`, `Monthly Sales`, `Company Overview`) into a single Graph `$batch` request using `dependsOn` to guarantee clear-before-write ordering.
- **Resilient Retry Policy:** Every Odoo and Microsoft Graph API module is protected with a `Break` directive (3 automatic retries at 5-minute intervals) plus Dead Letter Queue (`dlq: true`).
- **Purchasing SKU Reconciliation:** Automatically normalizes purchasing-only SKUs (`SKU + "B"`) back to their canonical sales SKU so sales, inventory, and procurement align on one row.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
