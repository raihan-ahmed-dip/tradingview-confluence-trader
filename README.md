# TradingView Confluence Trader — a Claude Skill

A Claude skill that scans one, several or all symbols in your TradingView watchlist
(forex, gold/silver, oil, indices, crypto) and builds trade plans with a top-down,
multi-timeframe ICT/SMC workflow.

> **Analysis only.** The skill never places, modifies or closes real orders.
> Not financial advice. Forward-test on a demo account before using real money.

## What it does

1. **Session gate** – active session (Sydney/Tokyo/London/New York), ICT killzones,
   Silver Bullet windows, market open/closed, high-impact news blackout. DST-safe
   (uses IANA time zones).
2. **Multi-timeframe analysis**
   - 1D / 4H: trend, structure (BOS/CHoCH), premium/discount, S/R, HTF POIs, RSI regime
   - 1H / 30m: movement toward POI, AMD / Power of 3 phase, volume profile (POC/VAH/VAL), VWAP, MACD
   - 15m / 5m: liquidity sweep → CHoCH/MSS with displacement → FVG/OB inside OTE (0.62–0.79)
   - 3m / 1m: micro CHoCH or confirmation candle (engulfing, pin bar, star, inside-bar break)
3. **Risk** – SL beyond sweep + ATR/spread buffer, TP at real liquidity, **minimum 1:3 R:R**,
   exact lot size for forex, metals, oil, index CFDs and crypto.
4. **Decision engine** – hard gates + weighted confluence score (or Strict mode where all must agree).
5. **Execution aids** – draws the long/short position, S/R, FVG/OB, Fib and profile levels on the
   chart, takes a screenshot and creates TradingView alerts (after you confirm).
6. **Journal** – logs every candidate to `trade_journal.csv` for later review.

## Requirements

- [Claude](https://claude.ai) (desktop app) or Claude Code
- TradingView Desktop
- A TradingView MCP server connected to Claude (for example the open-source `tradingview-mcp`)
  that exposes chart, data, drawing and alert tools

## Install

### Option A – Claude Code plugin (from this GitHub repo)

```
/plugin marketplace add raihan-ahmed-dip/tradingview-confluence-trader
/plugin install tradingview-confluence-trader@tradingview-confluence-trader
```

### Option B – Claude Code, manual

```bash
git clone https://github.com/raihan-ahmed-dip/tradingview-confluence-trader.git
mkdir -p ~/.claude/skills
cp -r tradingview-confluence-trader/skills/tradingview-confluence-trader ~/.claude/skills/
```

### Option C – Claude app (claude.ai / desktop)

1. Zip the skill folder:
   ```bash
   cd skills && zip -r tradingview-confluence-trader.zip tradingview-confluence-trader
   ```
2. In Claude: **Settings → Capabilities → Skills → Upload skill**, choose the zip.

## Usage examples

- `Scan all in my watchlist, $1,000 balance, 1% risk`
- `Check XAUUSD and EURUSD intraday, strict mode`
- `Is NAS100 in session? Give me a setup for the NY AM Silver Bullet`
- `Review my trade journal`

## Repository layout

```
tradingview-confluence-trader/
├── .claude-plugin/
│   ├── plugin.json        # Claude Code plugin manifest
│   └── marketplace.json   # lets others add this repo as a plugin marketplace
├── skills/
│   └── tradingview-confluence-trader/
│       └── SKILL.md       # the skill itself
├── README.md
├── LICENSE
└── .gitignore
```

## Disclaimer

Trading forex, CFDs and crypto carries a high risk of loss. Session times, killzones and
contract specs are conventions that differ by broker. Individual tools (candlesticks, Fibonacci,
FVG, order blocks) have weak standalone evidence; any edge must be proven by your own testing.
The authors accept no liability for any losses.

## License

MIT © 2026 Raihan Ahmed Dip
