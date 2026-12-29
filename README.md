# Trading Signal Dropper

TypeScript research system for rule-based market signals, historical backtesting and Telegram notifications. It does not execute trades or establish profitability.

## Architecture

```mermaid
flowchart LR
  A[Binance historical candles] --> B[Rule-based strategy]
  B --> C[Signal scheduler]
  C --> D[Telegram notifier]
  B --> E[Backtest and metrics]
```

The source includes EMA-breakout and ATR-based logic, historical data loading, simulated execution and evaluation, and signal scheduling. Backtest results are hypothetical, not guarantees of future performance.

## Development

```bash
npm install
npm run typecheck
npm test
```

Running `npm run dev` starts the Telegram bot and automatic scheduler. Use only your own test bot and chat, with `TELEGRAM_BOT_TOKEN`, `TSD_SIGNAL_SYMBOL`, and `TELEGRAM_SIGNAL_CHAT_ID` set in the environment. Optional configuration includes `TSD_SIGNAL_TIMEFRAME` and `TSD_SIGNAL_POLL_INTERVAL_MS`. Never commit tokens.

[License](LICENSE)
