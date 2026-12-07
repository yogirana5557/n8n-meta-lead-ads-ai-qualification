# Meta Lead Ads & Webhooks → Google Sheets + Slack (Free 17-Node Lite)

**By OpsFlow HQ** — Direct GitHub download (zero email gate or checkout required).

A clean, production-tested 17-node (`12` functional + `5` sticky notes) n8n starter template that captures leads from **Meta Lead Ads**, a **generic inbound webhook (`POST`)**, or a **built-in 60-second test trigger**, normalises contact fields (including E.164 phone numbers), blocks duplicate retries over a 30-day window, logs everything to Google Sheets, and alerts Slack immediately.

---

## Direct Files

- **Workflow JSON:** [`workflow-lite.json`](workflow-lite.json) ([1-click Raw Download](https://raw.githubusercontent.com/yogirana5557/n8n-meta-lead-ads-ai-qualification/main/free-lite/workflow-lite.json))
- **17-Column Google Sheet CSV:** [`../leads-sheet-template.csv`](../leads-sheet-template.csv)

---

## Quick Setup (Under 5 Minutes)

1. **Create your Google Sheet:**
   - Import [`leads-sheet-template.csv`](../leads-sheet-template.csv) into a Google Sheet and name the tab `Leads`.
2. **Import `workflow-lite.json` into n8n:**
   - Open n8n → **Import from File** (or **Import from URL** using the raw link above) → select `workflow-lite.json`.
3. **Update `Lead & Channel Settings`:**
   - Set `leadsSheetUrl` to your Google Sheet URL.
   - Set `slackChannel` (e.g., `#sales-leads`), `defaultCountryCode` (default `1`), and `dedupeWindowDays` (`30`).
4. **Connect Credentials:**
   - **Google Sheets** (`Read Existing Leads` & `Log Lead To Google Sheets`)
   - **Slack** (`Alert Team In Slack`)
   - **Meta Lead Ads** (`New Meta Lead`) — *optional while testing*
5. **Run the 60-Second Built-In Test:**
   - Click **Execute workflow** from **Manual Test Lead** (`Alex Sample` / `demo.lead@example.com` / `+10000000000`) to verify E.164 normalization, 30-day deduplication, Google Sheets logging, and Slack alerts before turning on live triggers.

---

## Need AI Scoring, HubSpot CRM Sync & Auto-Replies?

When you're ready to upgrade from basic logging to automated AI qualification:

- 👉 **[Full Pro AI Pack ($29)](https://opsflowhq.gumroad.com/l/meta-lead-ads-ai-qualification-n8n?utm_source=github&utm_medium=free_lite_readme&utm_campaign=meta_lead_v1)** — Adds **Google Gemini 3.8 / OpenAI** `0–100` ICP scoring, `UNSCORED` `onError` fallback protection, **HubSpot** 3-property CRM upsert, safety-gated **Gmail/WhatsApp** replies, and a dedicated **Error Trigger** monitor.
- 🛠️ **[100% Async Done-For-You Setup ($129)](https://opsflowhq.gumroad.com/l/meta-lead-ads-dfy-setup?utm_source=github&utm_medium=free_lite_readme&utm_campaign=meta_lead_dfy_v1)** — Zero live calls required. We install the Pro workflow on your n8n instance, tune your ICP scoring prompt, wire HubSpot/Sheets/Slack, and run live test QA within 24 hours.

*(Prefer saving a copy in your Gumroad library? [Gumroad Free Lite Mirror](https://opsflowhq.gumroad.com/l/meta-lead-ads-sheets-slack-free?utm_source=github&utm_medium=free_lite_readme&utm_campaign=meta_lead_free_v1))*
