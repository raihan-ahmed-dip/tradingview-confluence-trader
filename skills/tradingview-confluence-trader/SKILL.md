---
name: "tradingview-confluence-trader"
description: "Scans one, several or all TradingView watchlist symbols (forex, metals, oil, indices, crypto) with session check, multi-timeframe ICT/SMC confluence scoring, 1:3+ setups, drawn positions and alerts."
---

# TradingView Confluence Trader

Top-down, multi-timeframe workflow: session -> HTF trend -> mid-TF movement -> setup -> exact entry -> candle confirmation -> draw position + alerts.
Analysis only. Never place, modify or close real orders and never enter credentials. The user executes at their own broker.

## 0. Tools and start-up
- Use the local tradingview-mcp (TradingView Desktop). Prefix varies (`mcp__tradingview__*` or `mcp__remote-devices__tradingview__*`). Load all needed tools in ONE ToolSearch call.
- Core: `tv_health_check`, `watchlist_get`, `chart_set_symbol`, `chart_set_timeframe`, `chart_get_state`, `symbol_info`, `quote_get`, `data_get_ohlcv`, `chart_manage_indicator`/`indicator_add`, `indicator_set_inputs`, `data_get_study_values`, `data_get_pine_lines`/`data_get_pine_boxes`/`data_get_pine_labels`, `draw_shape`, `draw_list`, `draw_remove_one`, `capture_screenshot`, `alert_create`, `alert_list`, `pine_set_source`, `pine_smart_compile`, `pine_get_errors`.
- News: TradingView economic calendar tool if available (`mcp-tv-get-economic-calendar`), else web search.
- Run `tv_health_check` first. If it fails, tell the user to open TradingView Desktop with the debug port and stop.
- All numbers come from tool data. All maths (pivots, FVGs, Fib, volume profile, R:R, lot size) is computed in code from OHLCV, not by eye.

## 1. Inputs (ask once, only what is missing)
- Scope: one symbol, a list, or "all" in the active watchlist (`watchlist_get`).
- Account balance + currency, risk % (default 1%, allowed 0.25-2%).
- User's local time zone (IANA name, e.g. Europe/Berlin, Asia/Singapore). Detect from the system/device if possible; otherwise ask.
- Broker contract specs when not standard: oil bbl per lot, index value per point per lot, silver oz per lot.
- Mode: **Score** (default, gates + weighted score) or **Strict** (every confluence must agree; expect very few trades).
Keep answers for the whole session.

## 2. Time and session gate (do this before any chart work)
Use IANA zones (America/New_York, Europe/London, Asia/Tokyo, Australia/Sydney, plus the user's own local zone) and convert at runtime. Never hard-code UTC offsets (US/UK DST dates differ; London-NY gap is 4h for ~2 weeks in March and ~1 week in Oct/Nov).

Sessions (local time): Sydney 07:00-16:00, Tokyo 09:00-18:00, London 08:00-17:00, New York 08:00-17:00.
Killzones (New York time, keep as editable parameters):
- Asian 20:00-00:00 | London Open 02:00-05:00 | NY AM 07:00-10:00 (indices 08:30-11:00) | London Close 10:00-12:00 | NY PM 13:30-16:00
- Silver Bullet: 03:00-04:00, 10:00-11:00, 14:00-15:00 NY
- Avoid: NY lunch 11:30-13:30 NY; rollover 17:00 NY +/- 1h (wide spreads)

Market hours:
- Forex: Sun 17:00 NY -> Fri 17:00 NY.
- CME-style (US index CFDs, gold, silver, WTI): Sun 18:00 -> Fri 17:00 NY, daily break 17:00-18:00 NY.
- Brent: 01:00-23:00 London. GER40/UK100/JP225: broker-specific.
- Crypto: 24/7 (flag weekend low liquidity).
Real "open" check: last bar timestamp from `data_get_ohlcv` must be recent for the timeframe; otherwise report CLOSED. Holidays change hours, so trust the staleness check over the table.

Report per symbol: times in New York and in the user's local time zone, active session, active killzone/Silver Bullet window, OPEN/CLOSED. Closed or in rollover/lunch -> "no entry now" (analysis can still be given as a plan for the next window).

News gate: high-impact events for the symbol's currencies/assets in the next 4h. Block entries 30 min before to 30 min after. Watch 08:30 ET (CPI, NFP), 10:00 ET releases, EIA crude Wed 10:30 ET, FOMC.

## 3. Volume source
- Crypto exchange pairs: real volume.
- Spot FX, metals CFDs, index CFDs, cash indices: tick or no volume. For volume profile/VWAP prefer the futures proxy (ES1!/NQ1!/YM1! for US indices, GC1!/SI1! metals, CL1! WTI, 6E1!/6B1!/6J1! FX) and convert levels by the current spread between proxy and symbol. If no proxy, mark volume results "approximate".

## 4. Multi-timeframe analysis
Pull ~300-500 bars per timeframe. Definitions to use in code:
- **Swing pivot**: high (low) strictly above (below) N bars each side; confirmed only N bars later. N = 5 internal, larger (10-20) for HTF swing structure.
- **BOS**: candle CLOSE beyond the last confirmed swing in the trend direction.
- **CHoCH/MSS**: first close beyond the last swing AGAINST the trend. MSS = CHoCH with displacement (breaking candle body >= 1.0-1.5 x ATR14 and/or leaves an FVG).
- **Liquidity pools**: PDH/PDL, PWH/PWL, PMH/PML, Asian/London/NY session highs-lows, equal highs/lows (2+ pivots within 0.1 x ATR14), obvious swing pivots.
- **Sweep**: bearish = high > L and close < L (or close back below within 1-3 bars); bullish mirrors. Only count sweeps of meaningful pools.
- **FVG** (c1 oldest, c3 newest): bullish if low[c3] > high[c1], zone [high c1, low c3]; bearish if high[c3] < low[c1]. CE = midpoint. State: untouched -> tapped -> CE reached -> filled (close beyond far edge = invalid). Track unfilled HTF FVGs and price gaps (weekend/session gaps) as draw-on-liquidity targets.
- **Order block**: last opposite-colour candle before displacement that breaks structure and leaves an FVG. Zone = body; mean threshold = 50% of body.

### 4a. HTF bias - 1D and 4H
- Structure (HH/HL or LH/LL), last BOS/CHoCH direction.
- Dealing range of the latest leg: 0.5 = equilibrium; below = discount (longs), above = premium (shorts).
- Obvious support/resistance: strongest swing levels, PDH/PDL, PWH/PWL, round numbers; HTF FVGs/OBs as points of interest (POI).
- RSI(14) regime: bull regime holds 40-50 on pullbacks, bear regime caps 50-60. 70/30 = extreme; use fades only in ranges or with divergence at an HTF level. Never require RSI < 30 to buy in an uptrend.
- Bias = BULLISH / BEARISH / NEUTRAL. Neutral -> range plan only (fade VAH/VAL to POC) or no trade.

### 4b. Mid TF - 1H and 30m
- Is price moving toward an HTF POI or liquidity pool? Pullback or continuation?
- AMD / Power of 3 state for today: Accumulation = Asian range (20:00-00:00 NY), tight if width < ~0.5 x daily ATR; Manipulation = London (02:00-05:00 NY) runs one side of the Asian range (Judas swing); Distribution = NY move toward the opposite side. Mark NY midnight open (00:00 NY): for longs prefer price back above it after the manipulation, for shorts below. Report phase: ACCUMULATION / MANIPULATION DONE (which side) / DISTRIBUTING / NOT CLEAN.
- Volume profile: compute session (prior day + current) and fixed-range (current leg) profiles. Algorithm: rows = range / 100-200 (or tick multiple); spread each bar's volume uniformly over rows it covers; POC = max row; value area = start at POC, add the larger of next row above/below, advance that side, until 70% of volume. Report POC, VAH, VAL. Rules: open outside value then 2 x 30m closes back inside -> target opposite edge (80% rule); acceptance outside value -> trend; quick rejection -> back to POC. If TradingView's own Volume Profile study is on the chart, read its values instead.
- VWAP (session anchor intraday, hlc3) with 1/2 sigma bands; anchored VWAP from the HTF swing for context. Price above rising VWAP = long bias.
- MACD(12,26,9): histogram sign/slope as momentum filter only.

### 4c. Setup TF - 15m and 5m
Wait for this chain (the core trigger):
1. Sweep of a meaningful pool INTO or near an HTF POI, in a killzone.
2. CHoCH/MSS with displacement in the HTF-bias direction.
3. Mark the FVG and/or OB left by the displacement, and the Fib of the displacement leg (swing extreme of sweep -> MSS high/low). Levels: 0.5, 0.618, 0.705, 0.786. OTE = 0.62-0.79. Entry zone = FVG/OB overlapping OTE (deep retracement), always in discount for longs / premium for shorts.

### 4d. Entry TF - 3m and 1m
- Price returns into the entry zone. Wait for a micro CHoCH on 1-3m and/or a confirmation candle (close required):
  - Engulfing: current body fully covers prior opposite body.
  - Pin bar/hammer/shooting star: rejection wick >= 2 x body, opposite wick <= 0.25 x range, close in top/bottom third.
  - Morning/evening star: big candle, small body (<= 0.3x), third candle closes past midpoint of the first.
  - Inside bar break: close beyond mother bar in bias direction.
- Entry types: limit at FVG proximal edge/CE or OTE 0.705, or market on confirmation close.

## 5. Risk and targets
- SL: beyond the sweep extreme + buffer (0.1-0.25 x ATR14 of entry TF) + spread. Not at round numbers, not exactly at the wick.
- TP1: first internal liquidity (~1.5-2R) - take 50%, move SL to breakeven after a BOS in favour.
- TP2: opposing external liquidity / unfilled FVG / POC-VAH-VAL / prior session high-low. Must be a real level.
- **Minimum 1:3 R:R to TP2 after spread.** If the nearest logical target is < 3R, SKIP. Never stretch a target to hit 3R.
- Spread must be <= 10% of SL distance.
- Time stop: if no progress by end of the killzone/session, close or cancel.
- Correlation cap: no stacked same-direction trades in EURUSD/GBPUSD/DXY, or NAS100/SPX500/US30, or gold/silver.
- Maths: breakeven win rate = 1/(1+R) (3R -> 25%). Expectancy (R) = W x R - (1 - W).

## 6. Position size (show the maths, run in code)
Risk$ = balance x risk%. Distance includes spread. Round lots DOWN to broker step (0.01); if min lot > risk budget -> skip.
- Forex: pip 0.0001 (JPY 0.01). Pip value/lot = 10 units of quote currency -> convert (USD quote $10; USDJPY 1000/USDJPY; USDCAD 10/USDCAD; EURGBP 10 x GBPUSD). Lots = Risk$ / (SL pips x pip value).
- Gold XAUUSD: 1 lot = 100 oz -> lots = Risk$ / (SL in $ x 100).
- Silver XAGUSD: usually 5,000 oz -> lots = Risk$ / (SL in $ x 5000).
- Oil: lots = Risk$ / (SL in $ x bbl per lot) - bbl per lot from the user (1000/100/10 vary).
- Index CFDs: lots = Risk$ / (SL points x value per point per lot x FX conversion) - value from the user.
- Crypto: units = Risk$ / |entry - SL|; notional = units x entry; margin = notional / leverage; liquidation must be beyond SL.
Compute from price distance, never from broker "pips" for metals.

## 7. Decision engine
Hard gates (all must pass):
1. Market OPEN, in a session/killzone, outside news blackout, spread OK.
2. HTF bias clear, and entry in discount (long) / premium (short).
3. Sweep -> CHoCH/MSS with displacement on 15m/5m.
4. Defined SL and logical TP2 >= 3R.

Score (Score mode; trade when >= 8 of 14):
| Item | Pts |
|---|---|
| Entry in FVG/OB overlapping OTE 0.62-0.79 | 3 |
| Sweep of HTF pool (PDH/PDL, PWH/PWL, session H/L, equal H/L) | 2 |
| Silver Bullet window or AMD sequence complete | 2 |
| Volume profile aligns (entry at VAL/VAH/LVN edge, target POC/opposite edge) | 2 |
| Unfilled FVG/gap in target direction | 1 |
| Price vs session VWAP agrees | 1 |
| RSI regime-consistent or divergence at level | 1 |
| MACD histogram turning in trade direction | 1 |
| Confirmation candle / micro CHoCH on 1-3m | 1 |
Strict mode: every item must score. Report the number of failed items either way.

States: NO TRADE (gate failed, say which) / WATCH (gates pass, waiting for sweep, MSS or confirmation; give the trigger level and window) / TRADE READY.

## 8. Draw and alert (TRADE READY only)
1. Draw on the symbol's chart (entry TF): obvious S/R lines, HTF POI, FVG/OB boxes, Fib OTE, POC/VAH/VAL, sweep level, and the position with `draw_shape` (long_position / short_position if supported; else labelled horizontal lines for Entry, SL, TP1, TP2).
2. `capture_screenshot` and show it.
3. Ask once: "Create alerts at entry, SL, TP1, TP2 (+ invalidation)?" On yes, `alert_create` each with clear names (e.g. `XAUUSD LONG entry 2xxx.x`), then `alert_list` to confirm. For WATCH states, offer one alert at the trigger level.
4. If drawing/alert tools are unavailable, output a Pine Script v6 indicator with the levels and `alertcondition()` lines, compile it with `pine_smart_compile`, and tell the user how to add the alerts.

## 9. Output (keep short)
For a multi-symbol scan, first a ranked table: Symbol | Session/Open | HTF bias | AMD | State | Score | R:R | Note. Then full detail only for TRADE READY and best WATCH symbols:
1. Session line (NY + user's local time, killzone, news)
2. MTF table: TF | Trend/Structure | RSI | Key levels/POI
3. Confluence checklist with points
4. Ticket: Side | Entry type | Entry | SL | TP1 | TP2 | R:R | Lots | Risk$ | Invalidation | Valid until
5. Screenshot + alerts created

## 10. Journal
Append every candidate (including NO TRADE with the failed gate) to `trade_journal.csv` in the user's trading folder (ask once where; default: the current working folder). Create it with headers if missing:
`date_time_local,symbol,session,killzone,htf_bias,amd_phase,state,score,failed_items,side,entry,sl,tp1,tp2,rr,lots,risk_amount,status,result_r,notes`
On outcome updates set status (won/lost/BE/cancelled) and result_r. On "review journal": win rate, average R, expectancy, results by symbol/session/score bucket; after 50-100 trades suggest weight changes.

## 11. Honesty rules
- Individual tools (candles, Fib, FVG, OB) have weak standalone evidence; the edge must be proven by the user's own backtest/forward test. Suggest a demo forward test before real money.
- Session/killzone times are conventions (sources differ 30-90 min); contract specs differ by broker.
- If data is missing or a tool fails, say so. Never guess a price.
- Say once per session: analysis, not financial advice.
