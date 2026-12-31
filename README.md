# Meta Lead Ads & Inbound AI Qualification Router (n8n)

> **Production 34-node n8n architecture** that qualifies Meta Lead Ads & inbound form leads in real time with **Google Gemini 3.8** (or 1-click OpenAI swap), deduplicates repeat submissions over a 30-day window, syncs **HubSpot**, alerts **Slack** with a tailored first-touch reply, logs 17 columns to **Google Sheets**, and safety-gates **Gmail / WhatsApp** auto-replies.

![OpsFlow HQ — Meta Lead Ads AI Qualification Router](assets/cover.png)

[![Free 17-Node Lite ($0 — Direct JSON)](https://img.shields.io/badge/Free_17--Node_Lite_%240-Direct_JSON-0ea5e9?style=for-the-badge)](free-lite/)
[![Get the Complete Template](https://img.shields.io/badge/Get_Production_ZIP_%2429-OpsFlow_HQ-ff6d5a?style=for-the-badge)](https://opsflowhq.gumroad.com/l/meta-lead-ads-ai-qualification-n8n?utm_source=github&utm_medium=readme&utm_campaign=meta_lead_v1)

---

## Why Basic "Meta Lead Ads → Google Sheets" Flows Break in Production

1. **Duplicate Webhook Deliveries & Repeat Prospects:** Meta retries webhooks and prospects re-submit forms—without a deduplication guard, reps get double Slack pings and prospects receive duplicate follow-ups.
2. **Silent AI Failures:** LLM rate limits or malformed JSON can drop your hottest lead of the day unless AI extraction routes into a structured `UNSCORED` fallback queue.
3. **Slow Testing Cycles:** Waiting on Meta App Review (`leads_retrieval`) stalls QA—having a built-in 60-second test payload lets you verify AI prompts, HubSpot properties, Slack formatting, and Sheets logging immediately.
4. **Unreviewed Auto-Replies:** Letting an AI email or WhatsApp paid ad leads before auditing 10–15 drafts in Slack creates brand risk.

---

## Architecture Overview (`34` Nodes)

| Stage | What Happens | Built-In Safeguards |
| :--- | :--- | :--- |
| **1. Capture & Test** | `Meta Lead Ads Trigger`, `Inbound Webhook` (`POST`), and `Manual Test Lead` (`Build Sample Lead`) | Handles both `simplifyOutput` and raw `field_data`; test end-to-end in 60s |
| **2. Normalise & Dedupe** | Formats phones to E.164, extracts custom Q&A fields, reads `Leads` sheet (`30d` window) | Drops exact `lead_id` redeliveries; flags returning leads with `repeat_count` |
| **3. AI Scoring (`Gemini 3.8`)** | `Information Extractor` scores `0–100` against your ICP + writes sales brief & reply draft | `onError: continueErrorOutput` → routes failures to `UNSCORED / Manual Review` |
| **4. CRM & Priority Routing** | Upserts HubSpot (`lead_fit_score`, `lead_verdict`, `lead_summary`), alerts Slack `#sales-leads` | Configurable `HOT` (`>=75`) & `WARM` (`>=45`) thresholds in one Config node |
| **5. Safe Follow-Up & Audit** | Optional **Gmail** & **WhatsApp** template reply + 17-column **Google Sheets** log | Both auto-reply toggles ship `false`; dedicated `Error Trigger` + Sheet-fail Slack alerts |

---

## Free Included Starter & 17-Column Google Sheets Schema

Grab the free 17-node starter directly from this repository—no email gate or checkout required:

- **Starter Workflow JSON (`17` nodes):** [`free-lite/workflow-lite.json`](free-lite/workflow-lite.json) ([Raw 1-Click Import](https://raw.githubusercontent.com/yogirana5557/n8n-meta-lead-ads-ai-qualification/main/free-lite/workflow-lite.json)) · [Setup Guide](free-lite/README.md)
- **Google Sheets Starter Schema:** [`leads-sheet-template.csv`](leads-sheet-template.csv)

`lead_id` · `received_at` · `source` · `dedupe_status` · `repeat_count` · `full_name` · `email` · `phone_e164` · `company` · `form_name` · `ad_name` · `fit_score` · `verdict` · `urgency` · `summary` · `suggested_reply` · `answers_json`

---

## HubSpot Custom Contact Properties Required

Create these 3 Contact Properties in HubSpot (`Settings → Properties → Contact properties`):
- `lead_fit_score` (Number or Single-line text)
- `lead_verdict` (Single-line text: `HOT`, `WARM`, `COLD`, `UNSCORED`)
- `lead_summary` (Multi-line text)

---

## Choose Your Option (Free Starter, Pro Pack, or Async Setup)

- 🆓 **[Free Lite Starter ($0 — Direct GitHub JSON)](free-lite/)** — Clean 17-node [`workflow-lite.json`](free-lite/workflow-lite.json) (Meta Lead Ads + Webhook + 60s test mode → E.164 & 30-day Sheets dedupe → Slack alert) + CSV + setup guide. Zero LLM/CRM keys or checkout needed.
- 👉 **[Full Pro AI Pack ($29)](https://opsflowhq.gumroad.com/l/meta-lead-ads-ai-qualification-n8n?utm_source=github&utm_medium=readme&utm_campaign=meta_lead_v1)** — Adds Gemini 3.8 / OpenAI `0–100` scoring, `UNSCORED` fallback, HubSpot 3-property sync, Gmail/WhatsApp auto-replies & Error Trigger monitor.
- 🛠️ **[100% Async Done-For-You Setup ($129)](https://opsflowhq.gumroad.com/l/meta-lead-ads-dfy-setup?utm_source=github&utm_medium=readme&utm_campaign=meta_lead_dfy_v1)** — Full Pro Pack + hands-on installation, ICP prompt tuning, HubSpot/Sheets/Slack wiring & live test QA within 24h (zero calls needed).
- 📅 **[Product #2: Zero-Conflict AI Appointment Booking (Free 21-Node Lite + $29 Pro)](booking/)** · **[2-in-1 Agency Bundle ($49, Save $9)](https://opsflowhq.gumroad.com/l/opsflow-agency-bundle-n8n?utm_source=github&utm_medium=readme&utm_campaign=agency_bundle_v1)**
- 📞 **[Product #3: US/EU AI Voice Receptionist & MCP Server Kit — Vapi + Retell + Claude (Free 20-Node MCP Lite + $39 Pro)](voice-mcp/)**

*(Built and maintained by **OpsFlow HQ** — [opsflowhq.gumroad.com](https://opsflowhq.gumroad.com/?utm_source=github&utm_medium=readme&utm_campaign=opsflowhq))*
