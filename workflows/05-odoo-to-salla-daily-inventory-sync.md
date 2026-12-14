# 05 — Odoo → Salla Daily Inventory Sync & Automated Excel Reporting

> **Category:** ERP-to-E-Commerce Inventory Synchronization & Reporting
> **Platform:** Make.com · Odoo ERP · Salla REST API v2 · Make Data Store · Gmail · Embedded JavaScript & Python

---

## Overview

This daily workflow synchronizes product stock levels from **Odoo ERP** (aggregated across 4 regional warehouses) to **Salla E-Commerce**, while generating **two custom-formatted Excel workbooks on the fly in pure Python** and emailing an executive HTML summary to operations.

It includes multi-layered safety mechanisms—including a dry-run mode (`WRITE`), a missing-SKU circuit breaker (>30% N/A abort), leading-zero SKU matching, business exception rules, and 500-item bulk API chunking.

---

## Architecture

```mermaid
flowchart TD
    A["Make Data Store\nLoad Cached Salla Catalog\n(from Workflow 04)"] --> B["Odoo API: search_read\nproduct.product virtual_available\nacross 4 Warehouses"]
    B --> C["JavaScript Reconciliation Engine\nMatch SKUs, apply stock rules,\ncheck safety circuit breaker,\nbuild 500-item chunks + HTML summary"]
    C --> R{"Router"}

    R -- "Branch 1: Reporting" --> P["Python OpenXML Generator\nBuild 2 .xlsx files from scratch\n(Audit Report + Salla Import Template)"]
    P --> M["Gmail: Send HTML Report\n+ 2 Attached .xlsx Workbooks"]

    R -- "Branch 2: Live Sync\n(Filter: WRITE=1 & No Guard Trigger)" --> I["Iterator\nSplit into 500-SKU Chunks"]
    I --> S["Salla API v2\nPOST products/quantities/bulk\n(mode: overwrite)"]
```

---

## Business Rules & Safety Guards

1. **Pre-Flight Sanity Checks:**
   - Aborts immediately if the cached Salla catalog has `< 500` items or Odoo returns `< 3,000` SKUs, preventing catastrophic zero-outs during partial API outages.
2. **Smart SKU Matching:**
   - Matches SKUs verbatim first, then falls back to leading-zero-stripped lookup (`replace(/^0+/, "")`) while flagging any duplicate SKUs found in Odoo.
3. **Configurable Stock Rules:**
   - **Unlimited-quantity items & services / no-SKU items:** Preserved untouched.
   - **Parent products with variants (`P`):** Preserved in the export sheet while updates target variant IDs (`variant_id`).
   - **Fixed-quantity exception SKUs/rules:** Locked to a configured constant (e.g., `10`).
   - **Safety buffer (`MIN_QTY = 5`):** Any Odoo forecasted quantity `< 5` (or missing in Odoo) is set to `0` on Salla to prevent overselling; quantities `>= 5` are synced using `Math.floor(qty)`.
4. **Anomaly Circuit Breaker:**
   - If more than **30%** of synced SKUs are missing in Odoo (`st.na / st.synced > 0.3`), `doWrite` is forced to `false`, Salla bulk writes are halted, and a red warning banner is injected into the report.
5. **Zero-Dependency Python OpenXML `.xlsx` Synthesis:**
   - Generates two complete `.xlsx` archives in memory using only Python's standard library (`zipfile`, `io`, `xml.sax.saxutils`, `struct`, `base64`):
     1. **4-Sheet Executive Audit Workbook:** RTL layout, branded styling, embedded logo, frozen headers, auto-filters, and highlighted delta cells across *Summary*, *Changed SKUs (sorted by largest delta)*, *Missing in Odoo*, and *Full Catalog*.
     2. **Salla-Compatible Import Workbook:** Pixel-exact match of Salla's *"Update Existing Product Quantities"* Excel schema including shared strings, merged headers, and dropdown data validation (`محدود,غير محدود`) for manual fallback upload.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
