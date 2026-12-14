# 01 — Odoo Read-Only Query Gateway (`search_read`) with Daily Rate Limit

> **Category:** ERP API Gateway & AI Agent Tooling
> **Platform:** Make.com Sub-scenario · Odoo API · Make Data Store

---

## Overview

This reusable **Make.com Sub-scenario** acts as a safe, read-only query gateway to **Odoo ERP**, designed to be invoked by AI assistants, internal chatbots, or upstream automation workflows.

Instead of exposing direct Odoo credentials or write methods to callers, the gateway strictly limits execution to `search_read`, enforces a shared **daily quota (100 calls/day, reset at midnight Asia/Riyadh)**, auto-normalizes Odoo domain syntax, and cleanly separates caller query mistakes from infrastructure outages.

---

## Architecture

```mermaid
flowchart TD
    A["Sub-scenario Trigger\nInputs: entity, domain, kwargs"] --> B["Data Store: Get Record\nRead daily counter"]
    B --> C{"Router:\nDaily Count < 100?\n(Asia/Riyadh date)"}
    C -- "Yes (< 100)" --> D["Data Store: Update Counter\nReset to 1 on new day or increment"]
    D --> E["Odoo API: search_read\nAuto-wrap domain brackets if needed"]
    E -- "Success" --> F["Return Data\nJSON tool_output"]
    E -- "Error" --> G{"Error Router\nRegex: ^\\[[124]\\]"}
    G -- "Query/Syntax Error" --> H["Return Data\nStructured error + corrective hint"]
    G -- "Odoo/Connection Outage" --> I["Rollback\nTrigger Make alert"]
    C -- "No (>= 100)" --> J["Return Data\nDaily quota exceeded message"]
```

---

## How It Works

1. **Typed Sub-scenario Interface (`StartSubscenario`):**
   - `entity` *(required)*: Odoo model name (e.g., `sale.order`, `res.partner`, `product.product`, `stock.quant`).
   - `domain` *(required)*: JSON filter array supporting both `[[...]]` and `[[[...]]]` shapes.
   - `kwargs` *(optional)*: JSON options (`fields`, `limit`, `order`, `offset`, `context`).
2. **Timezone-Aware Daily Quota (`Make Data Store`):**
   - Reads the `counter` record and compares its stored date against `formatDate(now; "YYYY-MM-DD"; "Asia/Riyadh")`.
   - If the day rolled over, the counter resets to `1`; otherwise it increments up to `100` calls/day.
   - Calls at or above the daily limit immediately return a structured Arabic quota message without hitting Odoo.
3. **Domain Auto-Normalization:**
   - Strips whitespace and checks whether the caller passed `[[[` or `[[`; automatically wraps missing outer brackets so AI agents don't fail on minor formatting discrepancies.
4. **Differentiated Error Handling:**
   - **Caller/Syntax Errors (`^[124]`):** Caught and returned cleanly as a structured `{ error, hint }` payload so the calling AI agent or user can fix the field name or filter syntax and retry without waking up ops.
   - **Infrastructure / Auth Failures:** Routed to a `Rollback` module so Make logs a genuine scenario failure and alerts the operations team.

---

## Engineering Highlights

- **Strict Read-Only Surface:** Hardcoded `action: "search_read"` eliminates any risk of accidental `create`, `write`, or `unlink` mutations from LLM tool calls.
- **Cost & Load Governance:** Protects Odoo ERP from runaway loops or excessive agent queries using a lightweight Data Store rate limiter.
- **Agent-Friendly Diagnostics:** Extracts the final meaningful line of Odoo tracebacks (`last(split(trim(error); newline))`) and pairs it with an actionable hint.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
