# Zero-Conflict AI Appointment Booking & No-Show Reminder System (n8n)

> **44-node Pro architecture (`21`-node Free Lite included directly in repo)** where **Gemini 3.8** parses chat intent only while pure JavaScript + **Google Calendar** + **Google Sheets** lock slots with `0%` double-booking risk, auto-suggest `3` open alternatives, free cancelled/rescheduled events, and sweep `24h` + `1h` no-show reminders every `15` minutes.

![OpsFlow HQ — Zero-Conflict AI Appointment Booking](https://raw.githubusercontent.com/yogirana5557/n8n-meta-lead-ads-ai-qualification/main/assets/booking-pro-cover.png)

[![Free 21-Node Lite ($0 — Direct JSON)](https://img.shields.io/badge/Free_21--Node_Lite_%240-Direct_JSON-0ea5e9?style=for-the-badge)](free-lite/)
[![Get Full Pro Pack ($29)](https://img.shields.io/badge/Get_Pro_Pack_%2429-OpsFlow_HQ-10b981?style=for-the-badge)](https://opsflowhq.gumroad.com/l/zero-conflict-booking-n8n?utm_source=github&utm_medium=booking_readme&utm_campaign=booking_pro_v1)
[![2-in-1 Agency Bundle ($49)](https://img.shields.io/badge/Agency_Bundle_%2449-Save_%249-9333ea?style=for-the-badge)](https://opsflowhq.gumroad.com/l/opsflow-agency-bundle-n8n?utm_source=github&utm_medium=booking_readme&utm_campaign=agency_bundle_v1)

---

## Free Included Starter & 17-Column Bookings CSV

Grab the free `21`-node starter directly—zero checkout wall, Telegram token, or LLM key needed to run the `60`-second test:

- **Starter Workflow JSON (`21` nodes):** [`free-lite/workflow-lite.json`](free-lite/workflow-lite.json) ([Raw 1-Click Import](https://raw.githubusercontent.com/yogirana5557/n8n-meta-lead-ads-ai-qualification/main/booking/free-lite/workflow-lite.json)) · [Setup Guide](free-lite/README.md)
- **Bookings Sheet Schema (`17` columns):** [`bookings-sheet-template.csv`](bookings-sheet-template.csv)

`booking_id` · `request_id` · `created_at` · `source` · `action` · `status` · `customer_name` · `email` · `phone_e164` · `service_type` · `start_iso` · `end_iso` · `timezone` · `calendar_event_id` · `reminder_24h_sent` · `reminder_1h_sent` · `notes`

---

## Choose Your Option

- 🆓 **[Free Lite Starter ($0 — Direct GitHub JSON)](free-lite/)** — Clean `21`-node workflow (Webhook + 60s test → Google Calendar + Sheets interval guard + 3 open alternatives → Slack).
- 👉 **[Full Pro Booking System ($29)](https://opsflowhq.gumroad.com/l/zero-conflict-booking-n8n?utm_source=github&utm_medium=booking_readme&utm_campaign=booking_pro_v1)** — Adds Gemini 3.8 / OpenAI intent parsing + fallback, Telegram Bot intake, Cancel/Reschedule event cleanup, crash-safe `15m` `24h` + `1h` reminders, gated Gmail confirmations & Slack error monitor.
- 📦 **[2-in-1 Agency Suite Bundle ($49 — Save $9)](https://opsflowhq.gumroad.com/l/opsflow-agency-bundle-n8n?utm_source=github&utm_medium=booking_readme&utm_campaign=agency_bundle_v1)** — Both Product #1 (Meta Lead Ads AI Qualifier) + Product #2 (Zero-Conflict Booking System), `84` nodes total.
