# Sunvale Realty — AI Sales Agent + CRM Dashboard

Two connected builds for a fictional real-estate agency, **Sunvale Realty**:

1. **🤖 AI Sales Agent** — a Telegram bot (n8n + Claude) that qualifies leads and books viewings.
2. **📊 CRM Dashboard** — an interactive front-end that visualizes the lead pipeline the agent produces.

> 💼 **Available for hire — [see my services on Fiverr →](https://www.fiverr.com/protrading104)**

---

# 🤖 AI Sales Agent (Telegram)

An AI sales assistant built as an **n8n** workflow with a **Claude** agent. Clients chat with the bot on **Telegram**; it answers property questions from a Google Sheets catalog, qualifies the lead, saves it to a CRM, and books viewings in Google Calendar.

### What it does
- 💬 **Conversational agent on Telegram** — answers questions about listings, prices and availability (reads only from the catalog, never invents data).
- 🧠 **Lead qualification** — scores each client **Hot / Warm / Cold** and records what they're looking for.
- 🗂️ **CRM sync** — creates/updates the client row in a Google Sheets CRM (matched by Telegram ID).
- 📅 **Viewing booking** — books a 1-hour viewing in Google Calendar (Mon–Sat, 10:00–18:00, future only).
- 🔔 **Agent hand-off** — notifies the human agent on Telegram when a viewing is booked or a human is requested.

### Architecture

```
Telegram message
      │
      ▼
   AI Agent (Claude Sonnet) ──► reply back in Telegram
      │   with tools + chat memory
      ├── search_listings   (Google Sheets · Listings)
      ├── read_faq          (Google Sheets · FAQ)
      ├── save_lead         (Google Sheets · Leads / CRM)
      ├── book_viewing      (Google Calendar)
      └── notify_agent      (Telegram → human agent)
```

The agent is tool-calling: Claude decides which tool to use per message and keeps a 20-message memory window per chat.

### The workflow in n8n

![AI sales agent workflow](screenshots/agent-workflow.png)

### ▶️ Demo

https://github.com/user-attachments/assets/2d2a8de2-729d-4f6d-936a-ad43038b6166

### Stack
**n8n** · **Claude Sonnet** (LangChain agent node) · **Telegram** · **Google Sheets** · **Google Calendar**

### Run the workflow
1. In n8n: **Workflows → Import from File** → [`workflow/real-estate-ai-sales-agent.json`](workflow/real-estate-ai-sales-agent.json).
2. Connect your own credentials (Telegram, Google Sheets, Google Calendar, Anthropic).
3. Replace the placeholders: `REPLACE_SHEET_ID` (tabs `Listings`, `FAQ`, `Leads`), `REPLACE_CALENDAR_EMAIL`, `REPLACE_TELEGRAM_CHAT_ID`.
4. Activate — the Telegram trigger goes live.

> The exported JSON is **sanitized**: all real IDs, chat IDs, calendar address and credentials are replaced with placeholders.

---

# 📊 CRM Dashboard

A standalone, interactive front-end that visualizes the leads the agent captures — total leads, viewings booked, response time, conversion, lead sources, and a sortable / filterable pipeline (Hot / Warm / Cold).

### 🔴 Live interactive demo
**→ https://protrading104.github.io/sunvale-ai-realestate-agent/dashboard/sunvale-dashboard.html**

Opens the real, running dashboard — sorting, filters and charts all work. Built as a single self-contained file, no build step.

| ![CRM dashboard](screenshots/01-dashboard-overview.png) | ![Lead pipeline](screenshots/02-leads-table.png) |
|---|---|

▶️ **Recorded walkthrough:** [`media/demo.mp4`](media/demo.mp4)

### Stack
**HTML / CSS / JavaScript** · **Chart.js** (single file, no build step)

---
_Portfolio demo. "Sunvale Realty" is fictional; all data is sample data._
_Need an AI agent or dashboard like this? → [My Fiverr profile](https://www.fiverr.com/protrading104)_
