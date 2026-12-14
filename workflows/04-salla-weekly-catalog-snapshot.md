# 04 — Salla Weekly Product Catalog Snapshot

> **Category:** E-Commerce Caching & Data Pipeline
> **Platform:** Make.com · Salla REST API v2 · Embedded JavaScript · Make Data Store

---

## Overview

This scheduled weekly workflow extracts the entire product & variant catalog from **Salla E-Commerce** (`GET /v2/products/quantities`), validates that every page was retrieved without loss, normalizes parent products, variants, and simple products into a compact JSON array, and stores the snapshot in a **Make Data Store**.

Caching the catalog weekly dramatically reduces API calls and Make operation consumption for the downstream **Daily Inventory Sync** ([Workflow 05](./05-odoo-to-salla-daily-inventory-sync.md)).

---

## Architecture

```mermaid
flowchart LR
    A["Salla API v2\nGET products/quantities\n(page=1, per_page=60)"] --> B["Basic Repeater\nPages 2 .. totalPages"]
    B --> C["Salla API v2\nGET products/quantities\n(page=i, per_page=60)"]
    C --> D["Array Aggregator\nCollect pages 2..N"]
    D --> E["JavaScript Module\nMerge, verify completeness,\nclassify p / P / v items"]
    E --> F["Make Data Store\nOverwrite 'catalog' key\nwith JSON + count + Riyadh timestamp"]
```

---

## Key Processing Logic

1. **Dynamic Pagination:** Page 1 returns `pagination.totalPages` and `pagination.total`. A `BasicRepeater` iterates pages `2` through `totalPages`, and a `BasicAggregator` reassembles all pages.
2. **Completeness Assertion Gate:**
   - Before saving, JavaScript compares `rows.length` against `pagination.total`.
   - If a partial read occurred (`rows.length < total`), the script **throws an error and aborts**, preserving the last known good catalog snapshot in the Data Store rather than overwriting it with incomplete data.
3. **Parent / Variant / Simple Product Normalization:**
   - Salla's quantities endpoint omits parent header rows when a product has variants.
   - The script synthesizes parent rows (`P`) ahead of their variants (`v`) while marking standalone items as `p`, producing compact tuples `[type, id, sku, unlimitedFlag, qty, fullName]` that match both Salla's bulk update API and Salla's native Excel import template.
4. **Resilience:** All Salla API calls use `Break` retry handlers (5 retries × 10-minute intervals) with DLQ enabled.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
