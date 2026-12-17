# Sunvale Realty — AI Sales Agent + CRM Dashboard

An AI sales assistant for a real estate agency, built as an **n8n** workflow with a **Claude** agent. Clients chat with the bot on **Telegram**; it answers property questions from a Google Sheets catalog, qualifies the lead, saves it to a CRM, and books viewings in Google Calendar. A companion dashboard visualizes the resulting lead pipeline.

## What it does

- 💬 **Conversational agent on Telegram** — answers questions about listings, prices and availability (never invents data — reads only from the catalog).
- 🧠 **Lead qualification** — scores each client **Hot / Warm / Cold** and records what they're looking for.
- 🗂️ **CRM sync** — creates/updates the client row in a Google Sheets CRM (matched by Telegram ID).
- 📅 **Viewing booking** — books a 1-hour viewing in the agent's Google Calendar (Mon–Sat, 10:00–18:00, future only).
- 🔔 **Agent hand-off** — notifies the human agent on Telegram when a viewing is booked or a human is requested.
- 📊 **CRM dashboard** — a standalone front-end showing leads, sources, conversion and response time.

## Architecture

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

## Stack

- **n8n** (workflow automation / agent orchestration)
- **Claude Sonnet** via LangChain agent node (tool-calling + memory)
- **Telegram** (trigger + replies + agent notifications)
- **Google Sheets** (listings catalog, FAQ, CRM)
- **Google Calendar** (viewing bookings)
- **HTML / CSS / Chart.js** (dashboard)

## Demo

| | |
|---|---|
| ![CRM dashboard](screenshots/01-dashboard-overview.png) | ![Lead pipeline](screenshots/02-leads-table.png) |

🖥️ **Dashboard:** open [`dashboard/sunvale-dashboard.html`](dashboard/sunvale-dashboard.html) in a browser (self-contained, no build step).

### ▶️ Video walkthrough

<video src="https://github.com/protrading104/sunvale-ai-realestate-agent/raw/main/media/demo.mp4" controls muted width="100%"></video>

_(If the player doesn't load, [open the video here](media/demo.mp4).)_

## Run the workflow

1. In n8n: **Workflows → Import from File** → [`workflow/real-estate-ai-sales-agent.json`](workflow/real-estate-ai-sales-agent.json).
2. Connect your own credentials (Telegram, Google Sheets, Google Calendar, Anthropic).
3. Replace the placeholders:
   - `REPLACE_SHEET_ID` → your Google Sheet ID (tabs: `Listings`, `FAQ`, `Leads`)
   - `REPLACE_CALENDAR_EMAIL` → your Google Calendar ID
   - `REPLACE_TELEGRAM_CHAT_ID` → the human agent's Telegram chat ID
4. Activate — the Telegram trigger goes live.

> The exported JSON is **sanitized**: all real IDs, chat IDs, calendar address and credentials are replaced with placeholders.

---
_Portfolio demo. "Sunvale Realty" is fictional; all data is sample data._
