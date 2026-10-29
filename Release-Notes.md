# Release Notes

Newest first. Numbers below were measured on the live account at the stated capture time, not estimated.

---

## `v1.6.2` — 2026-10-29

**The confidence gate is held at the p95 of the scores the model actually emits.**

`v1.6.1` clamped the gate below the *structural* ceiling — the score the model would output if every feature hit its cap at the same instant. That vector never occurs on a real tape. At `2026-10-29T04:46Z`:

| Measurement | Value |
| :--- | ---: |
| Structural ceiling at live weights | `0.633405` |
| Gate held by `v1.6.1` | `0.623405` |
| Judge scores over `60` live candidates | `0.505358 → 0.618466` |
| Live p50 / p95 | `0.573550` / `0.601365` |
| All `111` settled entries re-scored | p50 `0.568892`, p90 `0.602268`, p95 `0.608630`, max `0.617128` |
| Candidates scoring ≥ gate | **`0`** |

The engine was armed, flat and scanning: `59` consecutive AI Club vetoes, all the same sentence. The fee hurdle was not the blocker — `121` candidates were refused for cost coverage in the same window, but only failures are logged, and the `59` that reached the judge had already cleared it.

The loop could not repair itself. Both learners consume closed trades; a gate above the output distribution produces zero trades, zero post-mortems and zero parameter movement.

**Change.** `EmpiricalScoreWindow` keeps the last `240` scores the judge produced. Once it holds `40`, `resolveReachableThreshold()` also clamps the gate to their p95 — the top 5% of what the market is currently offering — with a hard floor of `0.55`. The clamp only ever lowers the configured value, disappears when the configured gate is inside the observed range, and is seeded at boot by re-scoring the closed-trade history under the live weights.

**Tests.** Self-test group 4 pins the arithmetic: `0.609525` from a known 60-sample distribution, the `0.55` floor, the `12`-sample warm-up that must not move the gate, a mid-range candidate that passes only because the window exists, and a below-quintile candidate that is still refused.

---

## `v1.6.1` — 2026-10-29

**Structural reachability clamp.** `attainableSystem1Score()` computes the sigmoid ceiling implied by the current weights and feature caps; `resolveReachableThreshold()` holds the effective gate at `ceiling − 0.01` when the configured value crosses it, and every verdict logs the clamp. The configured threshold stays authoritative while it is reachable. The next hour showed the structural bound was still optimistic; see `v1.6.2`.

Also in this release: the README was rewritten to the measured state of the app, and the two live defects — papi refusing `STOP_MARKET` with `-1116`, and the empty `aggTrade` tape under REST fallback — were documented rather than hidden.

---

## `v1.6.0` — 2026-10-28

**Order-flow layer.** A live gate built from the top-20 depth book (`@depth20@500ms`) and the executed tape, scoring every 15s trigger against six checks: fee-plus-spread cost, order-book imbalance, cumulative volume delta level and slope, aggressor ratio, price location in its own range, and absorption. Ships in `shadow` mode: every verdict is scored and logged; nothing is blocked until the vault setting is switched to `enforce` by the operator.

**DSEG7 readout.** The hand-drawn segment glyphs were replaced with the self-hosted **DSEG7 Classic Bold** seven-segment typeface; the two headline balances and each open-trade ROI now render as a real LED face.

---

## `v1.5.0` — 2026-10-27

**Fee hurdle.** Every candidate must clear `minFeeHurdleMultiple × (2 × taker × leverage × 100)` on margin ROI. Leverage cancels out of the ratio, so a move too small to pay for its own exit cannot be rescued by climbing the ladder.

**Exit precedence.** The `-6.0%` software guard now outranks a loose trailing stop, so a position that has armed its trail can still be cut at the guard instead of giving back the whole move.

**Ladder safety.** Every leverage attempt carries its own `clientOrderId`; an ambiguous outcome is resolved by querying the order instead of re-sending, eliminating the double-order risk.

---

## `v1.4.0` — 2026-10-26

**Typed loss autopsy.** Every settled loss is classified into one of eight causes — `ENTRY_TOO_EARLY`, `MOVE_TOO_SMALL_FOR_FEES`, `EXIT_SLIPPAGE`, `TREND_EXHAUSTED`, among others — with an avoidance rule that feeds the next entry decision. A trailing exit that still lost money to fees is named for what it is instead of being reported as a stop.
