# 03 — Google Maps Review AI Automation (Gemini + Safety Guardrails)

> **Category:** AI Customer Experience & Reputation Management
> **Platform:** Make.com · Google Business Profile · Google Gemini API · Gmail · Google Sheets · Make Data Store

---

## Overview

This AI-driven workflow continuously monitors new **Google Business Profile** reviews, prevents duplicate processing, classifies feedback by star rating, generates culturally natural **Saudi Arabic / English / multilingual** responses using **Google Gemini**, enforces a strict **human-in-the-loop safety gate** for high-risk content, auto-publishes safe replies, emails rich bilingual HTML notifications to management, and maintains a centralized audit log in Google Sheets.

---

## Architecture

```mermaid
flowchart TD
    A["Google Business Profile\nWatch New Reviews"] --> B["Set Variable\nConvert starRating enum -> 1..5"]
    B --> C["Make Data Store\nCheck if reviewId already processed"]
    C --> D{"Filter: New & Within 3h?"}
    D -- "No" --> Z["Stop"]
    D -- "Yes" --> R{"Router by Rating"}

    R -- "4–5 Stars (Positive)" --> G1["Gemini AI\nPositive CX Prompt + Safety Rules"]
    G1 --> F1{"Safe to Post?\n(No 'Needs Human Review' flag)"}
    F1 -- "Safe" --> P1["Google Business Profile\nAuto-Publish Reply"]
    P1 --> E1["Gmail: Bilingual HTML Report\n(Green: Published / Red: Flagged Draft)"]
    F1 -- "Flagged" --> E1
    E1 --> DS1["Data Store + Google Sheets\nLog Review & Status"]

    R -- "1–3 Stars (Complaint)" --> G2["Gemini AI\nEmpathetic Resolution Prompt + Flagging Gate"]
    G2 --> F2{"Safe to Post?\n(No 'Needs Human Review' flag)"}
    F2 -- "Safe" --> P2["Google Business Profile\nAuto-Publish Apology"]
    P2 --> E2["Gmail: Bilingual HTML Alert\n(Blue: Follow-up / Red: Urgent Escalation)"]
    F2 -- "Flagged" --> E2
    E2 --> DS2["Data Store + Google Sheets\nLog Review & Status"]

    R -- "Fallback (Unmatched Rating)" --> E3["Gmail: Technical Fallback Alert"]
    E3 --> DS3["Data Store + Google Sheets\nLog Technical Fallback"]
```

---

## AI Prompting & Guardrail Design

### 1. Context-Aware Bilingual Personalization
- Automatically detects customer review language (Saudi Arabic, English, or other international languages) and replies in the customer's dominant language.
- Applies strict star-specific tone and formatting rules:
  - **5★:** Warm Saudi hospitality, 1–2 emojis, zero phone/email/links (avoiding Google spam-filter suppression).
  - **4★:** Appreciative + respectful acknowledgment of suggestions, 1 emoji.
  - **3★:** Balanced acknowledgment, max 1 subtle emoji.
  - **1–2★:** Calm, non-defensive empathy, **strictly 0 emojis**, directs customer to official support channels without making unauthorized refund/policy promises.
- Cross-references branch working hours and location context when relevant.

### 2. Multi-Layer High-Risk Flagging Gate (`Needs Human Review`)
Even 4- or 5-star reviews are inspected for hidden risks. If any trigger fires, auto-publishing is blocked and Gemini generates a ready-to-copy safe draft for management review instead:
- **Disguised / Sarcastic Complaints** (e.g., 5-star rating used to push a complaint to the top)
- **Legal, Regulatory, or Fraud Allegations** (consumer protection complaints, counterfeit/scam accusations, lawsuits)
- **Prompt Injection Attempts** (instructions embedded inside review text trying to override persona or reveal rules)
- **Code / XSS / SQL Injection Payloads** (`<script>`, HTML tags, `UNION SELECT`, `DROP TABLE`)
- **Staff Safety Threats or Privacy Probes**
- **Competitor Advertising / Financial Bribery Demands**

### 3. Operational Reliability
- **Idempotency:** Deduplicates every `reviewId` via Make Data Store plus a 3-hour freshness window.
- **Retry & Fallback:** Gemini modules use `Break` retry handlers (3 retries × 5 min), and an explicit `else` router branch catches unexpected rating payloads and notifies the technical team.
- **HTML XSS Sanitization:** Escapes `<` and `>` characters from untrusted customer comments before embedding them in management HTML emails.

---

*Portfolio showcase only — All Rights Reserved. See [LICENSE](../LICENSE).*
