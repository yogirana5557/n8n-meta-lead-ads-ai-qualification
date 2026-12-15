# Zero-Conflict Appointment Booking Router (Free 21-Node Lite)

**By OpsFlow HQ** — Clean, production-tested 21-node (`16` functional + `5` sticky notes) n8n booking starter with zero LLM or Telegram/WhatsApp API keys required.

---

## What It Does
- Captures booking requests via **Webhook (`POST /book-appointment-lite`)** or the **built-in 60-second test trigger** (`Manual Test Booking`).
- Checks live **Google Calendar** events + your **Google Sheets `Bookings` log** using pure deterministic interval math (`workdayStartHour`–`workdayEndHour`, `slotDurationMin`, `bufferMin`) + `request_id` idempotency.
- **If the slot is open:** creates the Google Calendar event, logs the row in Google Sheets, alerts Slack, and responds cleanly to webhook callers (`200 JSON`).
- **If the slot overlaps or retries:** blocks the double-booking, automatically computes up to **3 open alternative slots**, and posts them to Slack / webhook JSON.

---

## Included Files
- `workflow-lite.json` — Ready-to-import 21-node n8n workflow
- `../bookings-sheet-template.csv` — 17-column header schema for your `Bookings` tab
- `README.md` — This setup guide

---

## Quick Setup (Under 2 Minutes)
1. Import `bookings-sheet-template.csv` into a Google Sheet tab named `Bookings`.
2. Open n8n → **Import from File** → select `workflow-lite.json`.
3. Update `calendarId`, `bookingsSheetUrl`, and `slackChannel` in **Booking & Calendar Settings**.
4. Connect **Google Calendar**, **Google Sheets**, and **Slack**.
5. Click **Execute workflow** on **Manual Test Booking** to run an immediate end-to-end test, then run it again on the same slot to see the double-booking guard return 3 open alternatives.

---

## Upgrade Anytime
Need natural-language chat parsing (Gemini 3.8 / OpenAI swap), Telegram Bot intake, automatic **Cancel & Reschedule** calendar freeing, crash-safe **24h + 1h No-Show Reminders**, gated Gmail confirmations, and Slack error alerts?
- **Pro Booking Concierge ($29):** https://opsflowhq.gumroad.com/l/zero-conflict-booking-n8n?utm_source=github&utm_medium=free_lite_readme&utm_campaign=booking_pro_v1
- **2-in-1 Agency Bundle ($49 — Lead Qualifier + Booking Concierge, save $9):** https://opsflowhq.gumroad.com/l/opsflow-agency-bundle-n8n?utm_source=github&utm_medium=free_lite_readme&utm_campaign=agency_bundle_v1
