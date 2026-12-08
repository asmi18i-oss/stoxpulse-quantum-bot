# STOXPULSE AI — Hybrid Quantum-Classical Automated Trading Engine

A pure Python algorithmic trading engine integrating **NSE Technical Analysis (RSI, EMA, MACD, ATR)**, **IBM Quantum QAOA Portfolio Risk Optimization**, and **Angel One SmartAPI Execution**.

## Regulatory Restrictions & Usage Policy
1. **Personal Account Execution Only (SEBI Compliance):** Designed strictly for self-directed execution on the user's own Angel One Demat account. Do not use this software to manage third-party client funds or distribute guaranteed return signals without valid SEBI registration.
2. **Broker API Rate-Limit Protection:** Enforces a mandatory `1.2s` pacing delay between SmartAPI requests to comply with Angel One per-second rate limits and prevent temporary IP/token throttling.
3. **Market Data Redistribution Restriction:** Live NSE feeds retrieved via SmartAPI are processed strictly in-memory for local indicator computation and must not be redistributed publicly.
4. **Paper-First Validation Mandate:** Defaults to `PAPER_TRADING = True` and `QPU_MODE = "SIMULATOR_0_RU"`. Validate performance for at least 15 trading sessions before enabling live capital.

## Privacy & Credential Security Architecture
- **Zero Hardcoded Secrets:** API keys (`ANGEL_API_KEY`, `ANGEL_TOTP_SECRET`, `IBM_API_KEY`, `IBM_CRN`) are loaded exclusively via OS environment variables or local `.env` files excluded from Git via `.gitignore`.
- **IBM Quantum Zero-RU Guard:** Connecting your IBM API Key uses `FakeBackend` hardware-noise cloning by default (`0.00 RU` spent) unless explicitly unlocked with a manual confirmation code (`RUN`) and capped at 1 production run per day.
