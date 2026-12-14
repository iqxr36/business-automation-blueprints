# 06 — Salla → Odoo Automatic Sales Quotation Generator

> **Category:** E-Commerce Order-to-ERP Automation
> **Platform:** Make.com · Salla REST API v2 · Odoo ERP · Embedded JavaScript

---

## Overview

This workflow eliminates manual order re-entry between **Salla E-Commerce** and **Odoo ERP**. It polls Salla orders in *"Under Review"* status, checks Odoo to prevent duplicate quotations, enriches orders with automatic accessory bundling, resolves or creates customer records by normalized mobile number, accurately separates **15% Saudi VAT**, discounts, shipping, and COD fees, validates line totals against the Salla order total, and creates ready-to-confirm **Odoo Sales Quotations (`sale.order`)**.

---

## Architecture

```mermaid
flowchart TD
    A["Salla API v2\nGET /orders?status[]=under_review"] --> B{"Any Orders?"}
    B -- "Yes" --> C["Odoo search_read: sale.order\nBatch-check existing client_order_ref\n(non-cancelled)"]
    C --> D["Iterator\nProcess each order"]
    D --> E{"Filter:\nunder_review & NOT yet in Odoo"}
    E --> F["Salla API v2\nGET /orders/{id} (full details)"]
    F --> G{"Filter:\nPaid & Not Canceled"}
    G --> H["JavaScript Pre-Processor\nParse items, map bundled accessories,\nnormalize 9-digit customer mobile"]
    H --> I["Odoo search_read: product.product\nResolve internal product IDs by SKU"]
    I --> J["Odoo search_read: res.partner\nMatch customer by last 9 phone digits"]
    J --> K["JavaScript Quotation Builder\nExtract 15% VAT, compute discounts,\nadd shipping/COD & reconcile totals"]
    K --> R{"Router:\nCustomer Exists?"}
    R -- "Existing Partner" --> L1["Odoo create: sale.order\nAttach existing partner_id"]
    R -- "New Customer" --> L2["Odoo create: res.partner\nCreate customer with +966 phone"]
    L2 --> L3["Odoo create: sale.order\nAttach newly created partner_id"]
```

---

## Key Engineering & Accounting Highlights

- **Batch Idempotency Check:** Instead of querying Odoo once per order, the workflow runs a single batch `search_read` using `["client_order_ref", "in", [...]]` before iterating, preventing duplicate quotations even across repeated polling intervals.
- **VAT & Discount Precision (Saudi 15% VAT):**
  - Salla item prices, shipping, and COD fees are VAT-inclusive, whereas Odoo calculates 15% tax on top of unit prices.
  - The script converts each unit price via `price_unit = round2(unit / 1.15)` and derives exact percentage discounts (`4 decimal precision`) from actual line totals so coupon codes and promotional markdowns reconcile accurately.
- **Automated Financial Audit Notes:**
  - Compares `sum(items) + shipping + COD` against Salla's grand `total`. Any discrepancy `> 0.10 SAR` is appended directly as a `line_note` warning on the Odoo quotation alongside missing-SKU or free-promo alerts so sales reviewers catch edge cases immediately.
- **Automatic Accessory Bundling & Carrier Mapping:**
  - Detects qualifying composite products and automatically appends complimentary companion accessory lines at `0.00 SAR`.
  - Inspects shipping metadata to assign the correct Odoo service product (`Aramex`, `SMSA`, or `In-house Delivery`) plus optional Cash-on-Delivery fee lines.
- **Phone Normalization for Partner Deduplication:**
  - Strips non-digits and extracts the last 9 digits (`mob9`) to match Saudi mobile numbers consistently across `+9665...`, `05...`, and `5...` formats before creating a new `res.partner`.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
