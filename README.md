# Aura Spa - Omnichannel AI Suite

An automated booking, inquiry triage, and scheduling workflow built in n8n that unifies incoming requests across Telegram, Gmail, and Webhook channels, normalizes payloads in JavaScript, routes requests through an AI Agent backed by Supabase, and sends automated replies.

## Architecture and Workflow

- Triggers: Telegram Trigger, Gmail Trigger, and authenticated Webhook (Header Auth), with WhatsApp Trigger kept deactivated in this configuration.
- Normalization (Normalize Message): Standardizes Telegram messages, Gmail threads, and Webhook payloads into a unified schema while reading staff and sender addresses from environment variables (AURA_STAFF_EMAIL and AURA_SENDER_EMAIL).
- AI Agent and Data Layer: Connects an LLM chat model, catalog lookup, customer upsert, transaction creation, and interaction logging to Supabase, followed by automated channel responses.

## Visual Walkthrough

### 1. n8n Workflow Canvas
![Aura Spa Omnichannel Workflow](workflow-published_2.png)

### 2. Automated Scheduling Response (Telegram)
![Telegram Scheduling Assistant Response](execution-and-chat.png)

### 3. Temporary Telemetry Dashboard (Sample Data Mode)
![Aura Spa Telemetry Dashboard](aura-spa-dashboard.jpg)

Note on Telemetry Figures: The dashboard screenshot above is captured in Sample Data mode for safe portfolio demonstration with no live customer PII or production database secrets exposed. Figures shown for Mon-Fri (Nov 23-27, 2026) are:
- Customers Booked: 43 confirmed Mon-Fri bookings (Mon: 6, Tue: 8, Wed: 7, Thu: 10, Fri: 12)
- Gross Revenue (Money Gained): $5,750 ($133.72 avg per booking)
- Net Profit: $4,070 (70.8% profit margin)
- Total Loss / Cost: $1,680 (29.2% cost ratio)
- Overall Net Total: $2,390 (Best day: Friday)

## Security and Sanitization Practices

- No Hardcoded PII or Credentials: Personal emails, names, OAuth tokens, and live tunnel URLs are excluded from the exported workflow JSON and screenshots.
- Webhook Authentication: The Webhook node is configured with Header Auth rather than unauthenticated public access.
- Safe Frontend Rendering: Dynamic values in aura_spa_dashboard.html are rendered safely via textContent rather than raw innerHTML injection.

## Setup Overview

1. Import the workflow JSON file into n8n.
2. Configure your own local credentials for Telegram, Gmail OAuth2, Webhook Header Auth, and Supabase.
3. Set AURA_STAFF_EMAIL and AURA_SENDER_EMAIL environment variables before activating triggers.
