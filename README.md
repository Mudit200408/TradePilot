# TradePilot — Telegram & Groww Execution Agent (n8n)

An importable **n8n** workflow that turns a Telegram bot into an assistant for checking **Groww** holdings, margin, and open orders, quoting NSE prices, and staging stock orders with pre-trade safety checks.

> **Disclaimer:** For educational and personal automation use only. Not financial advice. `DRY_RUN` defaults to `true`. Review the workflow and test thoroughly before enabling live orders. You are responsible for your own API keys, broker account, and compliance with SEBI / Groww terms.

---

## Features

- **Three interaction modes in one Telegram bot**
  - **Guided inline buttons:** Send `Hi`, `/start`, or `menu` for a 2×2 menu (**Buy Stock**, **Sell Stock**, **My Holdings**, **Open Orders**), dynamic quantity/price steppers, and live order cancel buttons.
  - **Fast-text commands:** Jump straight to a Confirm / Cancel card (e.g., `buy 5 INFY at 1500` or `sell 2 RELIANCE at market`).
  - **OpenRouter AI agent:** Natural-language chat backed by `AI Trading Agent`, `Agent Memory`, and 6 tools (`get_groww_holdings`, `get_groww_orders`, `get_groww_margin`, `get_nse_quote`, `stage_trade_order`, `cancel_groww_order`).
- **Automated daily Groww auth:** Pure-JS TOTP generation scheduled for **8:45 AM IST** (plus manual `/refresh` command).
- **Live model switching:** Switch OpenRouter models from Telegram with `/model` or `/model <alias|slug>`.
- **Built-in pre-trade checks:**
  - Telegram User-ID allowlist
  - ₹50,000 per-order cap
  - Wallet margin check before order staging
  - 10-minute confirmation card expiry
  - `DRY_RUN = true` toggle by default
  - Mandatory **Confirm / Cancel** button tap before order placement

---

## Architecture

```text
Telegram User
     │
     ▼
n8n (n8n Cloud or any self-hosted instance)
     ├── Button / Stepper Router (inline keyboards, editMessageText)
     ├── Fast-Text Order Parser
     ├── AI Trading Agent (OpenRouter + Buffer Memory)
     │     ├── get_groww_holdings / get_groww_orders / get_groww_margin
     │     ├── get_nse_quote (Yahoo Finance .NS)
     │     └── stage_trade_order / cancel_groww_order
     └── Daily 8:45 AM IST TOTP Token Refresh (pure JS)
```

---

## What's Included

| Path | Description |
|---|---|
| `Trading-agent-opensource.json` | Sanitized 75-node n8n workflow template (no credential IDs or secrets) |
| `README.md` | Import, credential, and configuration guide |
| `LICENSE` | MIT License |

---

## Setup

### 1. Prerequisites
- Any working **n8n** instance (**n8n Cloud** or self-hosted with a public HTTPS URL for Telegram webhooks)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- A [Groww Trading API](https://groww.in/trade-api) key and TOTP secret
- An [OpenRouter](https://openrouter.ai/) API key (for the AI chat agent)

### 2. Import the Workflow
1. In n8n, open **Workflows** → **Import from File**.
2. Select `Trading-agent-opensource.json`.

### 3. Attach Your Credentials
The template intentionally contains no credential IDs. After importing, create and link your own credentials in n8n:
- **Telegram API** (bot token from `@BotFather`) — attach to the Telegram Trigger and Telegram nodes.
- **OpenRouter API** — attach to the **OpenRouter Chat Model** node.

### 4. Replace the 3 Placeholders
Search the imported workflow for these exact strings and replace them with your own values:

| Placeholder | Where It Appears | What to Put |
|---|---|---|
| `YOUR_GROWW_TOTP_SECRET` | `Generate TOTP` (Code node) | Your Base32 TOTP secret from Groww API Keys |
| `YOUR_GROWW_API_KEY` | `Fetch Groww Token` (HTTP Request node) | Your Groww API key |
| `YOUR_TELEGRAM_CHAT_ID` | `Save Groww Token` (Code node) | Your numeric Telegram chat/user ID |

Keep `DRY_RUN = true` in **Build Groww Order** until you have tested the full flow with your own account.

---

## Groww API Notes

- Set your n8n workflow timezone to `Asia/Kolkata` (IST) so the 8:45 AM schedule triggers at the right time.
- Groww access tokens expire daily at **6:00 AM IST**. The included schedule refreshes the token at **8:45 AM IST**, and `/refresh` triggers it on demand.
- Read-only endpoints (holdings, orders, margin) work from any IP. Placing live orders (`POST /v1/order/create`) requires registering a **Static IP** in your Groww account (returns `401 GA005` otherwise).
- Live NSE quotes in `get_nse_quote` use Yahoo Finance (`SYMBOL.NS`) so you do not need Groww's paid live market data plan.

---

## License

[MIT](LICENSE)
