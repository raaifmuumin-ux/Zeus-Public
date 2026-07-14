# Zeus âš¡

**Zeus** is an autonomous, multi-agent AI trading system for CFD, crypto, and commodities â€” built for live trading via Exness (MetaTrader 5) with a paper-trading mode for safe experimentation.

> âš ï¸ Research / educational project. **Not financial advice.** Trading involves substantial risk of loss.

## What it does

- **6 specialized LLM agents** â€” Technical, Sentiment, NFP, Debate, Risk Manager, and Portfolio Manager â€” analyze the market, debate, and vote on **BUY / SELL / HOLD** with confidence scoring.
- **5-provider LLM failover** (OpenCode Zen â†’ OpenRouter â†’ Groq â†’ Gemini â†’ DeepSeek â†’ Ollama) for resilience.
- **Risk management** â€” circuit breaker, portfolio exposure limits, Kelly / fixed-fractional position sizing.
- **Backtesting & optimization** â€” full historical replay with grid-search parameter sweeps.
- **Live web dashboard** â€” real-time agent signals, open positions, equity curve, and circuit-breaker status (FastAPI + WebSocket).
- **374 unit tests**, strict typing (basedpyright), and CI via GitHub Actions.

## Status

Phase 3.4 complete â€” live trading is operational and was profitable on its first demo session. Next up: Docker / systemd packaging and strategy evolution (ML regime detection, adaptive sizing, A/B testing).

## Source code

The implementation lives in a **private** repository to keep broker and configuration details out of public view.

## Stack

Python 3.11+ Â· uv Â· FastAPI Â· MetaTrader5 Â· yfinance Â· Pydantic v2 Â· SQLite Â· Telegram alerts
