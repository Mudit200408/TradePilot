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
| `Trading-agent-opensource.json` | Sanitized 75-node n8n workflow template (uses `$env.*`, no credential IDs or secrets) |
| `.env.example` | Environment variable template for self-hosted n8n / Docker |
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

### 4. Configure Environment Variables (No Manual Node Edits)
Copy `.env.example` to `.env`, fill in your values, and pass it to your self-hosted n8n / Docker container (`env_file: .env` in `docker-compose.yml`):

```bash
cp .env.example .env
```

| Variable | Used By | Description |
|---|---|---|
| `TELEGRAM_USER_ID` | `Auth: Check User ID`, `Save Groww Token` | Your numeric Telegram User ID (owner allowlist — bot blocks everyone until set) |
| `GROWW_API_KEY` | `Fetch Groww Token` | Your Groww API key |
| `GROWW_TOTP_SECRET` | `Generate TOTP` | Your Base32 TOTP secret from Groww API Keys |
| `DRY_RUN` | `Build Groww Order` | Defaults to `true` (simulation). Set to `false` only when ready for live Groww orders |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n runtime | Set to `false` so expressions and Code nodes can read `$env.*` |

> **Using n8n Cloud?** `$env.*` is only available on self-hosted n8n. On n8n Cloud, replace those 4 `$env.*` references inside the listed nodes with your own values or n8n credentials.

---

## Groww API Notes

- Set your n8n workflow timezone to `Asia/Kolkata` (IST) so the 8:45 AM schedule triggers at the right time.
- Groww access tokens expire daily at **6:00 AM IST**. The included schedule refreshes the token at **8:45 AM IST**, and `/refresh` triggers it on demand.
- Read-only endpoints (holdings, orders, margin) work from any IP. Placing live orders (`POST /v1/order/create`) requires registering a **Static IP** in your Groww account (returns `401 GA005` otherwise).
- Live NSE quotes in `get_nse_quote` use Yahoo Finance (`SYMBOL.NS`) so you do not need Groww's paid live market data plan.

---

## Optional: Switch from Yahoo Finance to Groww Live Data API (Paid)

By default, live price lookups use **Yahoo Finance** (`SYMBOL.NS`) so the template works on Groww's free tier. If you have Groww's **Live Data** subscription, update these **5 nodes** (plus one optional prompt line):

### 1. `Fetch Live LTP` & `Fetch Live LTP (Text)` (HTTP Request)
- **URL** *(set field to **Expression** mode in n8n)*:
  ```text
  https://api.groww.in/v1/live-data/ltp?segment=CASH&exchange_symbols=NSE_{{ $json.session.symbol }}
  ```
- **Headers** (replace the `User-Agent` header):
  - `Accept`: `application/json`
  - `X-API-VERSION`: `1.0`
  - `Authorization` *(Expression mode)*:
    - In **`Fetch Live LTP`**: `Bearer {{ $('Parse Button Tap').item.json.growwToken }}`
    - In **`Fetch Live LTP (Text)`**: `Bearer {{ $('Parse Trade Command').item.json.growwToken }}`

### 2. `Apply Live LTP` & `Apply Live LTP (Text)` (Code)
Groww returns `{ "status": "SUCCESS", "payload": { "NSE_RELIANCE": 2334.20 } }` instead of Yahoo's `chart.result[0].meta`. Replace the `meta` / `rawLtp` lines with:
- In **`Apply Live LTP`**:
  ```js
  const rawLtp = $json.payload?.[`NSE_${tap.session.symbol}`] ?? null;
  ```
- In **`Apply Live LTP (Text)`**:
  ```js
  const rawLtp = $json.payload?.[`NSE_${prev.session.symbol}`] ?? null;
  ```
*(Keep the `Math.round(Number(rawLtp) * 20) / 20` tick-rounding line unchanged.)*

### 3. `get_nse_quote` (AI Agent HTTP Request Tool)
- **URL** *(Expression mode)*:
  ```text
  https://api.groww.in/v1/live-data/quote?exchange=NSE&segment=CASH&trading_symbol={{ $fromAI('symbol', 'NSE stock symbol without .NS, e.g. INFY, RELIANCE, TATAGOLD', 'string') }}
  ```
- **Headers:**
  - `Accept`: `application/json`
  - `X-API-VERSION`: `1.0`
  - `Authorization` *(Expression mode)*: `Bearer {{ $('Parse Trade Command').item.json.growwToken }}`
- **Tool Description** (and the `get_nse_quote` line in **`AI Trading Agent`** → System Message): update it from "Yahoo Finance 1-month daily candles" to "Groww live quote snapshot (LTP, OHLC, volume, depth)", since `/v1/live-data/quote` returns a snapshot rather than 1-month historical candles.

---

## License

[MIT](LICENSE)
