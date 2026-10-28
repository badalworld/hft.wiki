`# HFT — Automation Trading Bot Wiki

> **Trade Smarter • Grow Faster**  
> **Copyright © & Developed by Trading Lifestyle Quant.**

Welcome to the official Wiki for **HFT**, a real-money production **Binance USDⓈ-M Futures (`fapi.binance.com` & `fstream.binance.com`)** automated High-Frequency Trading platform powered by a **15-second candle microstructure engine**, a **1-second position & trailing-stop monitor**, and a **$0.00 zero-cost LangGraph + System-1 Self-Learning AI Agent Club**.

---

## 1. Platform Overview

- **Bot Name**: `HFT`
- **Developer & Copyright**: **Trading Lifestyle Quant.**
- **Target Market**: Live Production **Binance USDⓈ-M Perpetuals (`USDT`)** — *not a simulation and not Testnet*.
- **Design System**: **Lotus Garden Luxury Skeuomorphism** (`#ADEBB3` Mint Jade, `#FF857A` Coral Petal, `#EBAEE6` Orchid Blossom, `#6B403C` Rich Rosewood).
- **Numeric Precision**: Strict **`0.000000`** (6 decimal places) across every balance, price, fee, ROI, PNL, and telemetry metric.

---

## 2. Core Trading & Execution Rules

| Rule | Specification | Behavior |
| :--- | :--- | :--- |
| **Scanned Universe** | **40 Assets** (`20` Max Positive + `20` Max Negative) | Continuously ranks active `USDT` Perpetuals by 24h `priceChangePercent`. |
| **Long Entries** | Top 20 Positive 24h Movers | Waits for a **15-second pullback** + **bullish confirmation candle** + aggressive buyer `aggTrade` delta → executes **Market LONG**. |
| **Short Entries** | Top 20 Negative 24h Movers | Waits for a **15-second relief bounce** + **bearish confirmation candle** + aggressive seller `aggTrade` delta → executes **Market SHORT**. |
| **Execution Timeframe** | **15-Second (`15s`) Candles** | Built in real time from `<symbol>@aggTrade` WebSocket streams + `/fapi/v1/aggTrades` historical warmup. |
| **Base Margin** | **`$2.000000` USDT** | Fixed base margin per trade entry. |
| **Leverage Ladder** | **`10x → 11x → 12x → 13x → 14x → 15x`** | Attempts `10x` first; if order execution, `MIN_NOTIONAL`, or `LOT_SIZE` validation fails, automatically escalates step-by-step up to `15x`. |
| **Position Check** | **Every `1.000000` Second** | Polls `/fapi/v2/positionRisk` + streams `!markPrice@arr@1s` every second to update Entry, Mark, ROI %, Gross PNL, Binance Fees, Net PNL, and Running Time. |
| **Trailing Stop** | **Arms at `+5.000000%` ROI** | Locks a fee-positive profit floor above round-trip Binance commissions and dynamically trails peak ROI to capture maximum profit. |
| **95% Balance Cap** | **`95.000000%` of Equity** | When remaining deployable margin in the 95% pool drops below `$2.000000`, the **Market Scanner automatically pauses** and focuses 100% on open running positions. |
| **Start Balance** | **Locked on 1st API Connection** | Captures your initial Binance USDT balance on 1st connect and keeps it permanently fixed until you click **Reset Start Balance** in Settings. |

---

## 3. $0.00 Self-Learning AI Agent Club

Orchestrated locally via **`@langchain/langgraph`** (`StateGraph`) + **System-1 Typed Decision Primitives (`Nimble` / `Laya` / `Kev` / RLCD)** with zero paid API keys:

1. **Alpha Scout**: Screens 24h momentum regime quality and overextension risk.
2. **MicroStructure Sniper**: Evaluates 15s `RSI(7)`, `EMA(9)/EMA(21)`, pullback depth, candle body/wick conviction, and `aggTrade` buyer/seller delta.
3. **System-1 Decision Gate**: Produces single-pass calibrated `noul` (yes/no) and probability `score` decisions in `<0.3ms` locally.
4. **Leverage & Margin Architect**: Enforces the `$2.000000` base margin, `95.000000%` capital ceiling, and `10x→15x` escalation sequence.
5. **Hermes Post-Mortem Evolver**: Automatically audits **every closed trade (Win or Loss)** — analyzing MFE vs MAE excursion and Binance fee drag — to adjust live trading style parameters and update System-1 weights via **Brier Score RLCD**, while curating `./data/nimble_kev_training_pairs.jsonl`.

Optional zero-fee local model connectors can be selected in **AI Club**:
- **Built-in Quant System-1 RLCD** *(Default — `0.2ms`, `$0.00`)*
- **Local Ollama** (`ollama pull nimble` or `hermes3` at `http://127.0.0.1:11434`)
- **Local Laya HTTP Server** (`laya serve` at `http://127.0.0.1:8000`)
- **Local Kev System-One Server** (`http://127.0.0.1:8080`)

---

## 4. First-Time Setup & Binance IPv4 Whitelisting

### A. Run on Localhost PC
```bash
git clone https://github.com/badalworld/hft.git
cd hft
npm install
npm run dev
```
1. Open `http://localhost:3000` and click **Settings & IPs**.
2. Click **Copy All Whitelist IPv4s** and paste the IPv4 address(es) into **Binance API Management → Restrict access to trusted IPs only**.
3. Ensure **Enable Futures** is checked on your Binance API key (*never enable Withdrawals*).
4. Paste your **Binance API Key** and **Secret Key** into Vault Settings → click **Save & Connect Live API**.
5. Click **ARM ENGINE** in the top header to begin automated trading.

### B. Deploy 24/7 on an Online VPS / Dedicated Server
```bash
npm install
npm run build
npm install -g pm2
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup
```
- **Multi-IP Servers**: If your VPS or dedicated server has multiple public IPv4 addresses or secondary NICs, **Settings & IPs** automatically probes every interface and lists **all outbound IPv4s** so you can whitelist all of them in Binance (or optionally pin Binance sockets to one primary NIC IPv4).

---

## 5. Troubleshooting & Error Diagnostics

Open the **Logs** console in the top header to filter real-time events by `EXEC`, `ERROR`, `WARN`, `AI_CLUB`, or export `.LOG` files:

- **`Binance Error [-2015]: Invalid API-key, IP, or permissions for action`**
  - Verify your server's current IPv4(s) from **Settings & IPs** are added to your Binance API Key IP Whitelist and that **Enable Futures** is turned ON.
- **`Order notional < Binance MIN_NOTIONAL` across `10x→15x`**
  - Certain high-denomination contracts (such as `BTCUSDT` with a `$100` `MIN_NOTIONAL` filter) exceed `$2.000000 × 15x = $30.000000`. HFT automatically places those symbols on a 5-minute skip cooldown to preserve your API rate limit while continuing to trade eligible Top-40 contracts.
- **`Binance Error [-1021]: Timestamp outside recvWindow`**
  - HFT automatically resynchronizes with `/fapi/v1/time` and retries the signed request transparently.`