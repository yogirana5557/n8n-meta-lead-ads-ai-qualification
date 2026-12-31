# US/EU AI Voice Receptionist & MCP Server Starter (Free 20-Node Lite)

**By OpsFlow HQ** — Open-source 20-node (`15` functional + `5` sticky notes) n8n starter combining a **live `MCP Server Trigger`** (`3` inline JS tools for **Vapi**, **Retell AI**, **Claude**, **Cursor**) with a deterministic **Google Calendar slot check**, **EU GDPR PII redaction**, and **Slack alerts** — zero LLM or email keys required to test.

---

## Quick Setup (Under 2 Minutes)
1. Import `workflow-lite.json` into n8n (`Import from File`).
2. Update `calendarId`, `usTimezone`, `euTimezone`, and `slackChannel` in **Voice Agent Settings**.
3. Connect **Google Calendar** and **Slack**.
4. Click **Execute workflow** on **Manual Test Voice Call** to test Vapi/Retell slot checking + EU GDPR masking in 60 seconds.
5. Point Vapi, Retell, Claude, or Cursor at your **MCP Voice Server Trigger** URL (`/mcp/opsflow-voice-mcp-lite`) or webhook (`/webhook/voice-agent-lite`).

---

## Upgrade to Full Pro (`$39`)
Need auto Calendar event creation, Gemini 3.8 post-call transcript scoring + `0–100` lead qualification, 15-column Google Sheets call logging, safety-gated follow-up emails, and Error Trigger monitoring?
- **Pro US/EU Voice & MCP Kit (`$39`):** https://opsflowhq.gumroad.com/l/vapi-retell-mcp-voice-n8n?utm_source=github&utm_medium=free_lite_readme&utm_campaign=voice_mcp_v1
