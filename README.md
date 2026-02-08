# Alpaca Trading Skill

An OpenClaw skill for trading stocks and crypto via [Alpaca](https://alpaca.markets) API.

## Features

- **Market Data**: Real-time quotes, historical bars, news
- **Trading**: Market, limit, stop, and stop-limit orders
- **Portfolio**: Positions, account info, buying power
- **Watchlists**: Create and manage watchlists
- **Live Streaming**: Real-time trades, quotes, and bars via WebSocket
- **Price Alerts**: Set alerts for price targets, get notified when triggered

## Order Guardrails

Built-in safety checks to prevent costly mistakes:

1. **Symbol validation** — Rejects invalid tickers
2. **Buying power check** — Blocks orders exceeding available funds
3. **Duplicate detection** — Warns about existing orders for same symbol
4. **Price validation** — Warns if limit price is worse than market
5. **Market hours check** — Detects pre-market, after-hours, closed sessions
6. **Cost confirmation** — Shows total cost before executing

## Installation

### Via ClawHub
```bash
clawhub install alpaca
```

### Manual
Clone this repo into your OpenClaw skills directory.

## Setup

Set environment variables:
```bash
export ALPACA_API_KEY="your-api-key"
export ALPACA_SECRET_KEY="your-secret-key"
export ALPACA_PAPER="true"  # "true" for paper, "false" for live
```

Or create `~/.openclaw/credentials/alpaca.json`:
```json
{
  "apiKey": "your-api-key",
  "secretKey": "your-secret-key",
  "paper": true
}
```

## Requirements

- Python 3.10+
- `alpaca-py` package (`pip install alpaca-py`)

## Quick Reference

```bash
# Account & Positions
python3 scripts/alpaca_cli.py account
python3 scripts/alpaca_cli.py positions

# Quotes & Data
python3 scripts/alpaca_cli.py quote AAPL,TSLA
python3 scripts/alpaca_cli.py bars AAPL --timeframe 1Day --limit 10

# Orders
python3 scripts/alpaca_cli.py order buy AAPL 10 --limit 150.00
python3 scripts/alpaca_cli.py orders
python3 scripts/alpaca_cli.py cancel ORDER_ID

# Streaming
python3 scripts/alpaca_cli.py stream AAPL --type trades

# Alerts
python3 scripts/alpaca_cli.py alert add --symbol AAPL --price 200 --condition above
python3 scripts/alpaca_cli.py alert list
```

## License

MIT

## Contributing

PRs welcome! Please open an issue first to discuss major changes.
