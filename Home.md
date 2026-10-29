# HFT — Automation Trading Bot Wiki

> **Trade Smarter • Grow Faster**
> **Copyright © & Developed by Trading Lifestyle Quant.**

**HFT** is a real-money, production **Binance Portfolio Margin / USDⓈ-M Futures** trading bot. Signed requests go to `papi.binance.com` (`/papi/v1/...` and `/papi/v1/um/...`); public market data comes from `fapi.binance.com`; streams come from `fstream.binance.com`. The strategy is a 15-second micro-pullback engine with a 1-second position monitor, a fee-aware net-PNL ledger, an order-flow confirmation layer, and a $0.00 self-learning AI Agent Club.

**Live ledger, measured `2026-10-29T04:37:01Z`:** `111` settled round trips, `66W / 45L` (`59.459459%`), gross `-$0.391232`, Binance fees `-$2.225552`, funding `+$0.096482`, **net `-$2.616784`**, equity `$11.809448` against a locked start balance of `$13.972454`. Fees exceed the gross result by `5.69×`; the strategy is close to break-even before costs and the fee drag is the whole loss. This is an accounting record, not a performance claim.

---

## 1. Platform Overview

- **Bot Name**: `HFT` — version `1.6.2`
- **Developer & Copyright**: **Trading Lifestyle Quant.**
- **Target Market**: Live production **Binance USDⓈ-M Perpetuals (`USDT`)** on a **Portfolio Margin** account — not a simulation, not Testnet.
- **Design System**: **Lotus Garden Luxury Skeuomorphism** (`#ADEBB3` Mint Jade, `#FF857A` Coral Petal, `#EBAEE6` Orchid Blossom, `#6B403C` Rosewood, `#D9A441` Ledger Brass).
- **Numeric Precision**: strict `0.000000` (6 decimals) on every balance, price, fee, ROI and PNL readout. The headline balances and open-trade ROI render on a **DSEG7 Classic Bold** seven-segment face, not a typeset font.

---

## 2. Core Trading & Execution Rules

| Rule | Specification | Behavior |
| :--- | :--- | :--- |
| **Scanned universe** | **40 assets** (`20` strongest positive + `20` strongest negative) | Ranked continuously by 24h `priceChangePercent`, with cooled symbols replaced by the next-ranked mover. |
| **Long entries** | Top-20 positive movers | 15s pullback + bullish confirmation candle + aggressive buyer delta → **market LONG**. |
| **Short entries** | Top-20 negative movers | 15s relief bounce + bearish confirmation candle + aggressive seller delta → **market SHORT**. |
| **Entry timeframe** | **15-second candles** | Built live from `<symbol>@aggTrade`, with `/fapi/v1/aggTrades` warmup when the stream is unavailable. |
| **Order-flow gate** | Six checks over a rolling `60s` window | Fee-plus-spread cost, order-book imbalance, CVD level and slope, aggressor ratio, price location, absorption. Default mode `shadow` — scores and logs every verdict, blocks nothing. `enforce` turns the same verdicts into a hard veto. |
| **Fee hurdle** | `expected ROI ≥ minFeeHurdleMultiple × round-trip cost` | Round-trip taker cost is `2 × taker × leverage × 100` on margin ROI. Default multiple `2.0`. Leverage cancels out of the ratio, so climbing the ladder never rescues a move too small to pay for its own exit. |
| **Confidence gate** | System-1 calibrated score ≥ effective `minAiConfidenceScore` | The configured value is held inside the model's reachable range by two bounds — structural ceiling minus `0.01`, and the **p95 of the last 240 scores the judge emitted** once `40` exist, floored at `0.55`. The bounds only ever lower the gate. |
| **Base margin** | **`$2.000000` USDT** | Fixed margin per entry. |
| **Leverage ladder** | **`10x → 11x → 12x → 13x → 14x → 15x`** | Starts at the minimum rung that clears `MIN_NOTIONAL`; escalates only while the previous attempt provably did not fill. Every attempt carries its own `clientOrderId`; an ambiguous outcome is resolved by querying the order, never by re-sending. |
| **Position monitor** | Every **`1.000000` second** | Polls `/papi/v1/um/positionRisk` and streams `!markPrice@arr@1s`, updating entry, mark, ROI, gross, fees, net and running time. |
| **Trailing stop** | Arms at **`+5.000000%`** ROI | Trails the peak with a `1.15` point callback and a fee-positive floor. |
| **Software guard** | **`-6.000000%`** ROI | Enforced by the 1-second monitor on every open position; it is the exit that actually fires. |
| **95% capital cap** | **`95.000000%`** of equity | When the deployable pool can no longer fund a `$2.000000` entry the scanner pauses new entries and keeps managing open ones. |
| **Start balance** | Locked on first API connection | Fixed until **Reset Start Balance** is used in Settings. |

> **Exchange-side stop, stated plainly.** The bot posts a `STOP_MARKET` arm with `closePosition=true`, but papi rejects it with **`-1116 Invalid orderType`** — conditional orders belong at `/papi/v1/um/conditional/order`, not `/papi/v1/um/order`. The migration is not in this build, so the 1-second software guard is the enforced exit. It is evaluated every second and can overshoot its own level on a thin book: size positions for `guard + slippage`, not for `guard`.

---

## 3. $0.00 Self-Learning AI Agent Club

Orchestrated locally with **`@langchain/langgraph`** state graphs plus **System-1 typed decision primitives** (`Nimble` / `Laya` / `Kev` / Brier RLCD). No paid API key is used on any path.

1. **Alpha Scout** — 24h momentum regime and overextension filter.
2. **MicroStructure Sniper** — 15s RSI(7), EMA(9)/EMA(21), pullback depth, body/wick conviction and aggressor delta.
3. **System-1 Decision Gate** — single-pass calibrated `noul` (yes/no) and probability score in under a millisecond, gated by the reachability bounds in §2.
4. **Leverage & Margin Architect** — enforces `$2.000000` margin, the `95%` capital ceiling and the `10x→15x` ladder.
5. **Hermes Post-Mortem Evolver** — audits every settled trade, win or loss, writes a typed autopsy, updates the System-1 weights with a strictly proper Brier gradient, and curates `./data/nimble_kev_training_pairs.jsonl`.

**Three-seat improvement council.** Every post-mortem drafts a parameter proposal and three seats vote; `2/3` is required. A winning trade's proposal to loosen a guard has been refused four times; the only proposal that carried was a losing trade's tightening.

**Shared memory.** Lessons are keyed by `SIDE | RSI band | DELTA band`; every agent reads the relevant band before it votes, and the recall is printed on the entry tape.

**Measured so far (`2026-10-29T04:37Z`):** `111/111` closed trades carry a post-mortem, `64` persisted style mutations, `75` council ballots (`38` approved / `37` rejected), `72` lessons across `9` setup bands, `111` contrastive training pairs. System-1: Brier EMA `0.2969346`, temperature `1.372`, `111` weight updates.

### Why the confidence gate has two bounds

Both learners consume **closed trades**: RLCD updates weights at settlement, the council ratchets the threshold after losses. A gate above every score the model can emit therefore produces no trades, no post-mortems and no parameter movement — the feedback that would fix the gate is exactly what the gate blocks. `v1.6.2` holds the gate at the observed p95 of the judge's own scores (top 5% of live candidates), seeded at boot by re-scoring the closed-trade history under the live weights. The `0.55` floor is the honest stop: if the best candidates cannot beat a coin flip, the judge refuses them rather than trading noise.

Optional zero-fee local connectors are selectable in **AI Club**:

- **Built-in Quant System-1 RLCD** — default, `$0.00`, sub-millisecond.
- **Local Ollama** — `ollama pull nimble` or `hermes3` at `http://127.0.0.1:11434`.
- **Local Laya HTTP server** — `laya serve` at `http://127.0.0.1:8000`.
- **Local Kev System-One server** — `http://127.0.0.1:8080`.

---

## 4. Market Data Transport

There are three feed states, and the UI reports which one is live:

| State | What is connected | What it feeds |
| :--- | :--- | :--- |
| **WebSocket** | market stream + `aggTrade` + `@depth20@500ms` + `!markPrice@arr@1s` | Candles, tape, order-flow layer, position marks. |
| **REST fallback** | `fstream` blocked; `/fapi/v1/aggTrades` polling | **Candles only.** The order-flow tracker reads the WebSocket tape, so every verdict reads `NO_SIGNAL` while the fallback is engaged. |
| **Degraded** | both blocked | Scanner diagnostics go flat; the engine refuses to trade. |

`fstream.binance.com` resolves to several edge IPs and some ISPs blackhole a subset; the client rotates the resolved address on every reconnect attempt instead of retrying the same dead edge. On this network the depth socket works, the market stream times out its handshake, and the `aggTrade` socket completes its handshake but delivers no frames — the REST fallback engages with no operator action.

---

## 5. First-Time Setup & Binance IPv4 Whitelisting

### A. Localhost PC

```bash
git clone https://github.com/badalworld/hft.git
cd hft
npm install
npx tsx scripts/selfTest.ts   # 11 self-test groups must pass
npm run dev                   # server + UI on http://localhost:3000
```

1. Open `http://localhost:3000` and select **Settings & IPs**.
2. Click **Copy All Whitelist IPv4s** and paste them into **Binance API Management → Restrict access to trusted IPs only**.
3. Ensure **Enable Futures** is checked on the API key. **Never enable Withdrawal permission.**
4. Paste the API key and secret into Vault Settings → **Save & Connect Live API**. They are encrypted locally with AES-256-GCM in `./data/hft_vault.json`.
5. Click **ARM ENGINE** to begin automated trading.

### B. VPS / Dedicated Server

```bash
npm install
npm run build
npm install -g pm2
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup
```

Multi-IP hosts: **Settings & IPs** probes every interface and lists all outbound IPv4s, so they can all be whitelisted (or one primary NIC can be pinned for sockets).

---

## 6. Troubleshooting & Error Diagnostics

Open **Logs** in the header to filter by `EXEC`, `ERROR`, `WARN`, `AI_CLUB`, `SCANNER` or `NETWORK`, and export `.LOG` files.

- **`Binance Error [-2015]: Invalid API-key, IP, or permissions for action`** — this account is Portfolio Margin, so signed calls must go to `papi.binance.com`; `-2015` on `fapi` is not an IP problem. On either host, check the three real causes in order: IP whitelist, **Enable Futures**, and key permissions.
- **Engine armed, zero trades** — check the pipeline in order:
  1. Scanner diagnostics flat across all 40 assets → dead feed, not a picky strategy.
  2. `⛔ FEE HURDLE` on most triggers → the 15s move cannot pay the round trip; this gate is working, do not lower the multiple below `1.0`.
  3. `AI Club filtered … System-1 score X < threshold Y` on every candidate → the gate is above the model's output distribution; `v1.6.2` clamps it at the observed p95 automatically once `40` scores exist, and the log line names the bound it used.
  4. `PAUSED_MARGIN_FULL` or `MIN_NOTIONAL` / `LOT_SIZE` rejections → capital or exchange filters.
- **`Order notional < Binance MIN_NOTIONAL` across the whole ladder** — high-denomination contracts (for example `BTCUSDT` with a `$100` minimum) exceed `$2.000000 × 15x = $30.000000`. The symbol is skipped for 5 minutes instead of burning the rate limit.
- **`Binance Error [-1021]: Timestamp outside recvWindow`** — the client resynchronizes against `/fapi/v1/time` and retries the signed request.
- **`-1116 Invalid orderType` on a stop order** — see the exchange-side stop note in §2; the papi conditional-order endpoint migration is pending and the software guard is the live exit.
- **Order-flow verdicts all `NO_SIGNAL`** — the `aggTrade` tape is empty. The REST fallback feeds candles, not the flow tracker. Non-blocking in `shadow`; would refuse everything in `enforce`.

---

## 7. Release Notes

Full details on the [Release Notes](Release-Notes) page.

| Version | Headline |
| :--- | :--- |
| `1.6.2` | The confidence gate is held at the p95 of the scores the model actually emits; the closed-trade feedback loop can no longer be starved by an unreachable gate. |
| `1.6.1` | Structural reachability clamp: the gate can no longer sit above the model's attainable ceiling. |
| `1.6.0` | Order-flow layer (OBI, CVD, aggressor ratio, price location, absorption) in shadow mode; DSEG7 seven-segment readout. |
| `1.5.0` | Fee hurdle (`minFeeHurdleMultiple`); exit precedence fixed so the `-6.0%` guard outranks a loose trail; leverage-ladder double-order risk removed. |
| `1.4.0` | Typed loss autopsy (`EEXIT_SLIPPAGE`, `MOVE_TOO_SMALL_FOR_FEES`, `ENTRY_TOO_EARLY`, …). |

---

*Live cryptocurrency futures trading carries significant risk. Secure API keys with IPv4 whitelisting, disable withdrawal permission, and treat every figure in this wiki as a photograph of a moving ledger.*
