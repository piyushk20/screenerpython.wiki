# NSE Pro Screener — Developer Wiki

> **Institutional-grade NSE/BSE stock screener** — FastAPI backend + React/Vite frontend, powered by live TradingView indicators, multi-session historical crossover detection, 15-minute ORB, Option Chain Greeks, Alerts, and Paper Trading.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Stable State & Launch Commands](#2-stable-state--launch-commands)
3. [Backend Modules](#3-backend-modules)
4. [Frontend Components](#4-frontend-components)
5. [Scanner Engine — How Scans Work](#5-scanner-engine--how-scans-work)
6. [Indicator Calculation Engine](#6-indicator-calculation-engine)
7. [Crossover Logic & Historical Lookback](#7-crossover-logic--historical-lookback)
8. [ORB (Opening Range Breakout) Module](#8-orb-opening-range-breakout-module)
9. [Live Movers (NSE F&O Open=Low / Open=High)](#9-live-movers-nse-fo-openlow--openhigh)
10. [Option Chain & Greeks](#10-option-chain--greeks)
11. [Alerts & Webhooks](#11-alerts--webhooks)
12. [Paper Trading & Broker Desk](#12-paper-trading--broker-desk)
13. [Scanner Validation Agent](#13-scanner-validation-agent)
14. [Symbol Sync & Database](#14-symbol-sync--database)
15. [Known Issues & Anti-Patterns](#15-known-issues--anti-patterns)
16. [API Reference Quick Map](#16-api-reference-quick-map)

---

## 1. Architecture Overview

```
Browser (React 19 + Vite 8) — http://localhost:5180
        │  /api/* proxy (vite.config.js)
        ▼
FastAPI Backend — http://127.0.0.1:8009
        ├── tvscreener       → Live TradingView screener (primary scan path)
        ├── yfinance         → Historical OHLCV, backtests, crossover scans
        ├── ta library       → RSI, EMA, MACD, ADX, Supertrend, BBands, ATR
        └── SQLite           → scanner.db (symbols, scan results, OHLCV cache)
```

| Layer | Tech | Purpose |
|-------|------|---------|
| Frontend | React 19, Vite 8, Lucide Icons | UI, charting, tab routing |
| API | FastAPI 0.111, Uvicorn | REST endpoints, async wrappers |
| Live Data | `tvscreener` (TradingView API) | Real-time indicator values for all NSE/BSE |
| Historical | `yfinance` | OHLCV bars for charts, crossovers, backtests |
| Indicators | `ta` (Bukosabino) | Pure-Python TA-Lib–validated calculations |
| Database | SQLite via `database.py` | Symbol registry, scan logs, OHLCV cache |

---

## 2. Stable State & Launch Commands

**Last verified: 2026-09-15**

### Backend
```powershell
# From repo root
.venv\Scripts\python -m uvicorn backend.main:app --host 127.0.0.1 --port 8009
```

### Frontend
```powershell
cd frontend
npm run dev          # Vite dev server → http://localhost:5180
```

### Health Checks
```bash
curl http://127.0.0.1:8009/health          # → {"status":"ok","timestamp":"..."}
curl http://127.0.0.1:8009/api/scanners    # → list of all saved scanners
```

### Port Map
| Service | Port | URL |
|---------|------|-----|
| FastAPI Backend | 8009 | http://127.0.0.1:8009 |
| Vite Frontend | 5180 | http://localhost:5180 |
| Swagger Docs | 8009 | http://127.0.0.1:8009/docs |

---

## 3. Backend Modules

| File | Responsibility | Rules |
|------|---------------|-------|
| `backend/main.py` | FastAPI routes only | No business logic here |
| `backend/scanner_engine.py` | Scanner rule evaluation, TV→yfinance routing | Primary execution hub |
| `backend/tvscreener_service.py` | TradingView live API wrapper | Contains `NSE_FNO_SYMBOLS` list |
| `backend/ohlcv_service.py` | yfinance OHLCV fetch, cache, symbol normalization | All chart data |
| `backend/indicators.py` | `ta`-powered RSI, EMA, MACD, ADX, Supertrend, BBands | Pure-Python, no custom math |
| `backend/orb_service.py` | 15-min Opening Range Breakout scan | Uses yfinance 15m data |
| `backend/nse_live_service.py` | Open=Low / Open=High live movers via tvscreener | F&O only |
| `backend/database.py` | SQLite connection manager (`@contextmanager`) | Always use `get_connection()` |
| `backend/symbol_sync.py` | Periodic 24h NSE symbol refresh | Don't call per-request |
| `backend/validate_scanners.py` | Automated scanner validation agent | Run standalone: `python backend/validate_scanners.py` |
| `backend/vcp_service.py` | Minervini VCP pattern detection | Multi-stage contraction |
| `backend/backtest/engine.py` | VectorBT simulation + QuantStats tearsheets | |

---

## 4. Frontend Components

| File | Responsibility |
|------|---------------|
| `frontend/src/App.jsx` | Top-level layout, tab routing, global state |
| `frontend/src/api.js` | **All API calls** — typed wrappers only, no raw `fetch` elsewhere |
| `frontend/src/index.css` | Design tokens (`--color-*` CSS variables), no hardcoded hex in components |
| `frontend/src/components/ScannerPanel.jsx` | Scanner dropdown, live results table |
| `frontend/src/components/ChartPanel.jsx` | Multi-pane Lightweight Charts v5, ADR bar |
| `frontend/src/components/OrbTab.jsx` | ORB breakout/breakdown tables, universe/filter dropdowns |
| `frontend/src/components/NseLiveTab.jsx` | Live Movers (Open=Low / Open=High) with stacked price display |
| `frontend/src/components/BacktestTab.jsx` | Backtest Lab UI |
| `frontend/src/components/OptionChainTab.jsx` | Option chain ladder, Greeks, PCR |

### Lightweight Charts v5 API — IMPORTANT

```js
// ✅ CORRECT (v5)
chart.addSeries(CandlestickSeries, options)

// ❌ WRONG (removed in v5)
chart.addCandlestickSeries(options)
```

---

## 5. Scanner Engine — How Scans Work

`scanner_engine.py` implements a two-path dispatch:

```
run_scanner(id)
    │
    ├── has_local_rule?   (Supertrend OR crosses_above/crosses_below)
    │       │
    │       └── YES → _run_local_fallback()
    │                   └── yfinance OHLCV + ta library
    │                       5-session crossover lookback window
    │
    └── NO  → run_tvscreener_scan()
                └── TradingView live screener API
                    Single call for all 500 stocks
                    ~1-2s total
```

### Scanner Rule JSON Format

**Simple numeric rule:**
```json
{
  "indicator": "RSI",
  "params": { "length": 14 },
  "operator": ">",
  "value_type": "number",
  "value": 55
}
```

**Indicator vs. Indicator (crossover):**
```json
{
  "indicator": "EMA",
  "params": { "length": 20 },
  "operator": "crosses_above",
  "value_type": "indicator",
  "value": { "indicator": "EMA", "params": { "length": 50 } }
}
```

### Supported Operators

| Operator | Notes |
|----------|-------|
| `>`, `<`, `>=`, `<=`, `==` | Point-in-time comparison (TV path OR local) |
| `crosses_above` | **Requires local fallback** — checks last 5 sessions for an actual cross |
| `crosses_below` | **Requires local fallback** — same as above |

---

## 6. Indicator Calculation Engine

**Library:** [`ta`](https://github.com/bukosabino/ta) (pure-Python, TA-Lib–validated formulas)  
**Why not pandas-ta?** `pandas-ta` v0.4.x requires `numba==0.61.2`, incompatible with Python 3.11+.

### Supported Indicators (`indicators.py`)

| Indicator | Function | Key Params |
|-----------|----------|-----------|
| RSI | `calc_rsi` | `length=14` |
| EMA | `calc_ema` | `length=20` |
| SMA | `calc_sma` | `length=50` |
| MACD | `calc_macd` | `fast=12, slow=26, signal=9` |
| ADX | `calc_adx` | `length=14` |
| BBands | `calc_bbands` | `length=20, std=2.0` |
| VWAP | `calc_vwap` | cumulative daily approximation |
| ATR | `calc_atr` | `length=14` |
| Supertrend | `calc_supertrend` | `length=10, multiplier=3.0` |
| Volume | direct `df["Volume"]` | — |

### MACD Return

`compute_indicator_series(df, "MACD", params)` returns the **MACD line** (`MACD` column, not signal, not histogram).

### Supertrend Direction Convention

| `SUPERTd` value | Meaning |
|-----------------|---------|
| `-1` | Bullish (uptrend) |
| `+1` | Bearish (downtrend) |

---

## 7. Crossover Logic & Historical Lookback

**Problem:** TradingView Screener API returns only the latest bar per stock — no previous-bar data, so `crosses_above` can't be detected directly.

**Solution (implemented in `scanner_engine._apply_local_operator`):**

1. For each stock, fetch `yfinance` daily OHLCV (period=1y)
2. Calculate both indicator series locally using the `ta` library
3. Look at the **last 5 valid candles** of both series
4. A cross is confirmed if:
   - At candle `i`: `LHS > RHS` (or `<` for crosses_below)
   - At candle `i-1`: `LHS <= RHS`
   - **AND** the current latest bar still satisfies the direction (hasn't reversed)
5. This means Golden Cross results show stocks where EMA20 crossed above EMA50 **within the past 5 trading sessions**, not just stocks currently above.

```python
# Simplified crossover detection
for i in range(1, len(valid_idx)):
    idx, prev_idx = valid_idx[i], valid_idx[i-1]
    if lhs.loc[idx] > rhs.loc[idx] and lhs.loc[prev_idx] <= rhs.loc[prev_idx]:
        if curr_l >= curr_r:   # Still holding above
            return True
```

---

## 8. ORB (Opening Range Breakout) Module

**File:** `backend/orb_service.py`  
**Endpoint:** `GET /api/scanners/orb?universe={universe}`

### How It Works

1. Fetches 15-minute OHLCV data for all symbols in the selected universe via yfinance
2. Calculates the **Opening Range** = High and Low of the first candle of the trading session (9:15–9:30 AM IST)
3. Identifies:
   - **Breakouts**: Any subsequent 15m candle closes **above** the Opening Range High
   - **Breakdowns**: Any subsequent 15m candle closes **below** the Opening Range Low

### Universe Dropdown Options

| Value | Symbols |
|-------|---------|
| `fno` | ~218 NSE F&O eligible stocks |
| `nse50` | NIFTY 50 constituents |
| `nse200` | NSE 200 stocks |
| `indexes` | NIFTY, BANK NIFTY, SENSEX, BANKEX |

### Frontend (OrbTab.jsx)

The ORB tab provides:
- **Universe dropdown** — select F&O, NSE 50, NSE 200, or Indexes
- **Filter dropdown** — Breakouts only / Breakdowns only / Show Both
- Two aligned tables with symbol, ORB High/Low, breakout price, and % move

---

## 9. Live Movers (NSE F&O Open=Low / Open=High)

**File:** `backend/nse_live_service.py`  
**Endpoint:** `GET /api/nse/open-low-high`

### Logic

- Fetches live daily OHLCV for all F&O stocks via TradingView screener (`timeframe="1D"`)
- **Gainers (Open = Low):** Bullish signal — the stock opened at the day's low, suggesting buying pressure from the open
- **Losers (Open = High):** Bearish signal — the stock opened at the day's high, suggesting selling pressure from the open

### Frontend Display (NseLiveTab.jsx)

Each row in the table now shows a **stacked two-line price cell**:

```
Open / Low column:
  O: ₹2,345.50    ← Open price
  L: ₹2,345.50    ← Low price (green, matches open)

Open / High column:
  O: ₹1,890.00    ← Open price
  H: ₹1,890.00    ← High price (red, matches open)
```

---

## 10. Option Chain & Greeks

**Endpoint:** `GET /api/options/{symbol}?expiry={date}`

- Pure-Python Black-Scholes Greeks: Δ, Γ, Θ, ν
- Max Pain solver + Put-Call Ratio (PCR)
- Implied Volatility via Newton-Raphson, 30-day HV, IVR, IVP
- Strike ladder with Call/Put OI bars, ATM highlight

### Indian Expiry Calendar

- **Weekly:** Thursday (except monthly expiry week)
- **Monthly:** Last Thursday of the month
- If last Thursday is a holiday, expiry moves to the previous trading day

---

## 11. Alerts & Webhooks

**Background scheduler** runs during market hours (IST 9:15–15:30), checking every 5 minutes.

| Channel | Config |
|---------|--------|
| Telegram | `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` env vars |
| Discord | `DISCORD_WEBHOOK_URL` env var |
| Desktop | HTML5 Notifications API (browser permission required) |

Anti-spam: 15-minute cooldown per symbol per alert rule.

---

## 12. Paper Trading & Broker Desk

- Simulated ₹10,00,000 portfolio
- 0.05% slippage + 0.05% exchange fees applied to all paper trades
- Live MTM P&L tracking
- **Dhan HQ Open API v2** adapter for live execution (requires `DHAN_ACCESS_TOKEN` env var)

---

## 13. Scanner Validation Agent

**File:** `backend/validate_scanners.py`

Run standalone to mathematically verify all scanner outputs:

```powershell
.venv\Scripts\python backend\validate_scanners.py
```

### What It Does

1. Hits `GET /api/scanners` to list all scanners
2. Runs each scanner via `POST /api/scanners/{id}/run`
3. For the first 3 matched symbols per scanner:
   - Downloads full 1-year daily OHLCV from yfinance
   - Calculates all indicators locally using the `ta` library
   - Applies the exact same operator logic as `scanner_engine._apply_local_operator`
   - Prints `[PASS]` or `[FAIL]` with the actual vs. expected values

### Sample Output

```
[8] Validating: Bullish: MACD Crossover (Bullish) (Universe: nse500)
  -> Found 259 matches.
    [PASS] TITAN.NS perfectly matches criteria.
    [PASS] KOTAKBANK.NS perfectly matches criteria.
    [FAIL] ADANIENT.NS mismatch! Rule failed: MACD > 0. (LHS: -1.20, RHS: 0.00)
```

> **Note:** Minor `[FAIL]` cases occur for TradingView-path scans where TV uses slightly different smoothing windows than our local `ta` library. The crossover-path scans use identical logic end-to-end and should be 100% consistent.

---

## 14. Symbol Sync & Database

### Database Location

`scanner.db` in the project root directory.

### Schema

| Table | Key Columns |
|-------|-------------|
| `symbols` | `symbol`, `name`, `exchange`, `is_active`, `market_cap` |
| `scanners` | `id`, `name`, `rules` (JSON), `timeframe`, `universe` |
| `scan_runs` | `scanner_id`, `ran_at`, `match_count`, `results_json` |
| `ohlcv_cache` | `symbol`, `timeframe`, `candles_json`, `cached_at` |

### Rules

- **Always use** `database.get_connection()` — never `sqlite3.connect()` directly
- Schema is append-only: add columns only, never drop or rename
- Symbol auto-refresh runs every 24 hours via background scheduler

### Symbol Normalization

TradingView returns `NSE:RELIANCE` or `BSE:RELIANCE`.

`ohlcv_service.py` normalizes to yfinance format:
- `NSE:RELIANCE` → `RELIANCE.NS`
- `BSE:RELIANCE` → `RELIANCE.BO`

---

## 15. Known Issues & Anti-Patterns

| Issue | Why | Fix |
|-------|-----|-----|
| `nsefin` import | Hangs indefinitely on Windows | Use `yfinance` only |
| `scipy.stats.linregress` | Not installed in venv | Use numpy manual regression |
| `pandas-ta` import | Requires `numba==0.61.2`, incompatible | Use `ta` library |
| `chart.addCandlestickSeries()` | Removed in lightweight-charts v5 | Use `chart.addSeries(CandlestickSeries)` |
| Global `pip install` | Breaks the venv | `.venv\Scripts\pip install` |
| Raw `sqlite3.connect()` | Thread safety issues, file descriptor leaks | Use `database.get_connection()` |
| Hardcoded hex colors in JSX | Breaks dark/light theming | Use `var(--color-*)` CSS tokens |
| `TATAMOTORS.NS`, `M_M.NS` via yfinance | Delisted tickers; Yahoo returns 404 | Silently skip in fallback path |

### Delisted Symbol Handling

Several historical symbols in the NSE F&O list are no longer available on Yahoo Finance (they were renamed or merged):

| Old Yahoo Symbol | Reason |
|-----------------|--------|
| `TATAMOTORS.NS` | Yahoo requires `TATAMTRDVR.NS` for DVR shares |
| `M_M.NS` | Should be `MAHINDRA.NS` — Yahoo changed the ticker |
| `BAJAJ_AUTO.NS` | Intermittent Yahoo 404; retry usually works |

These symbols are silently skipped during local fallback scans — they don't affect the TradingView live scan path.

---

## 16. API Reference Quick Map

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Backend health check |
| `GET` | `/api/scanners` | List all scanners |
| `POST` | `/api/scanners/{id}/run` | Run a scanner (returns matches) |
| `GET` | `/api/live` | TradingView live screener snapshot |
| `GET` | `/api/ohlcv/{symbol}` | Historical OHLCV for chart |
| `GET` | `/api/nse/open-low-high` | Live Movers (Open=Low / Open=High) |
| `GET` | `/api/scanners/orb` | Opening Range Breakout scan |
| `GET` | `/api/options/{symbol}` | Option chain + Greeks |
| `GET` | `/api/symbols` | List all tracked symbols |
| `POST` | `/api/alerts` | Create a new price/indicator alert |
| `GET` | `/api/backtest/{id}` | Fetch backtest results |

### Query Params

```bash
# Live screener
GET /api/live?universe=fno&limit=200&timeframe=1D

# OHLCV chart
GET /api/ohlcv/RELIANCE?timeframe=1D&force_refresh=false

# ORB scan
GET /api/scanners/orb?universe=nse50

# Scanner run with overrides
POST /api/scanners/6/run?universe=fno&limit=500
```

---

*Last updated: 2026-09-15 | Maintained by [@piyushk20](https://github.com/piyushk20)*
