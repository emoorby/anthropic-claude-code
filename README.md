# OrderFlow VWAP EA (v3.10)

A MetaTrader 5 Expert Advisor that combines Volume Profile analysis, VWAP, and Delta Volume (order flow) into a confluence-based trading system. Designed for index CFDs (primarily USTEC) on IC Markets.

## Strategy Overview

The EA builds intraday volume profiles from real tick data, identifies High Volume Nodes (HVN), Low Volume Nodes (LVN), Point of Control (POC), and Value Area boundaries, then combines these with VWAP alignment and delta volume momentum to find high-probability trade entries.

### Core Concept

Price tends to react at levels where significant volume has previously been traded. The EA identifies these levels in both the current and prior sessions, then waits for multiple factors to align before entering a trade.

## Signal Logic

### Prerequisites (Gates)

Three conditions must pass before any scoring begins. If any fail, no trade is considered in that direction:

1. **VWAP Alignment** — Price must be below VWAP for longs, above for shorts (buying below fair value, selling above)
2. **Delta ROC** — The rate of change of cumulative delta must be positive for longs, negative for shorts (confirms active buying/selling pressure)
3. **Prior Session HVN** — Price must be near a High Volume Node from a prior session (institutional support/resistance)

Each prerequisite can be switched from a gate to a scored contributor via inputs.

### Confluence Score

After prerequisites pass, the EA scores these factors (max ~8 depending on weights):

| Factor | Points | Description |
|--------|--------|-------------|
| At Current HVN/POC | +2 | Price is at or near today's HVN or POC |
| Near Prior POC | +1 or +2 | Price near a prior session's POC (weight configurable) |
| Near Prior VA Boundary | +1 | Price near prior Value Area Low (longs) or VAH (shorts) |
| Delta Favourable | +1 | Cumulative delta is positive for longs, negative for shorts |
| Volume Above Average | logged | Tracked but not scored (unreliable in Strategy Tester) |

A trade requires a minimum score (default 4). Both directions are scored; the higher score wins. Equal scores are skipped (conflicting signal).

## Trade Management

### Stop Loss Modes

| Mode | Behaviour |
|------|-----------|
| **Composite** (default) | Furthest of: next LVN, VA boundary, and prior POC — ensures the SL respects all nearby structure |
| **Beyond LVN** | Beyond the next LVN in the opposite direction |
| **Beyond VA** | Beyond the Value Area boundary |
| **Prior POC** | Beyond a prior session's POC |
| **Fixed** | Fixed distance in price units |

All modes enforce minimum (`InpMinSL`) and maximum (`InpMaxSL`) distances and add padding (`InpSLPadding`).

### Take Profit Modes

| Mode | Behaviour |
|------|-----------|
| **Fixed** | Fixed distance in price units |
| **Next LVN** | Next LVN in the trade direction |
| **Next HVN** | Next HVN in the trade direction |
| **Multi-Target** (default) | TP1 at next LVN (partial close), TP2 at next HVN/POC (remainder) |

Multi-Target mode closes a configurable percentage at TP1 and moves the TP to TP2 for the remainder.

### Trailing Stop

When enabled, the trailing stop scans all volume profiles (current + prior days) for HVN levels that price has cleared. As price moves through HVNs in the trade direction, the SL trails behind them with configurable padding.

Before TP1 is hit, a minimum trail distance (`InpTrailMinPct` as % of original SL) prevents the trail from tightening too early.

### ATR Breakeven

When enabled, after price moves a configurable multiple of the current ATR (`InpBE_ATR_Multi`) in the trade's favour, the SL is moved to entry price plus a small offset (`InpBE_Offset`). This fires once per trade.

## Filters

### Active Trading Window

Trades are only taken within a configurable time window (default 16:30–19:00 server time), typically the US cash session overlap.

### Day and Hour Blocks

Specific days of the week (e.g., Monday) and/or specific hours can be blocked entirely.

### Global Cooldown

A minimum number of seconds between any two trades (default 600s / 10 minutes).

### Zone Cooldown

After trading at a price zone, a cooldown period prevents re-entry at the same price level. Zone size and duration are configurable.

### Direction Loss Limit

After N consecutive losses in the same direction (default 2), that direction is blocked for the rest of the session. Wins reset the counter. Each direction is tracked independently. Resets daily at session start.

### Higher-Timeframe Trend Filter

When enabled, reads an SMA on a higher timeframe (H4 or D1). The slope of the MA over N bars determines trend direction. Longs are blocked if trend is down, shorts if trend is up.

### ADR Filter

When enabled, calculates the Average Daily Range over N days. If ADR is below the minimum threshold, the max trades per day is reduced (or trading is skipped entirely if max is set to 0).

## Volume Profile Construction

The EA builds volume profiles from raw tick data using `CopyTicksRange()`:

1. **Tick classification** — Each tick is classified as buy or sell volume using either tick flags (exchange data) or the tick rule (CFD/Forex, infers direction from price movement)
2. **Price levels** — Ticks are binned into price levels at a configurable step size
3. **Smoothing** — Volume is smoothed across adjacent levels to reduce noise
4. **Node detection** — Local peaks in smoothed volume are HVNs; local valleys are LVNs; the highest-volume level is the POC
5. **Value Area** — The 70% (configurable) of volume centred on the POC defines the Value Area, with VAH and VAL boundaries

Profiles are built for the current session (updated live every 3 seconds) and for the prior N sessions (default 5 days back).

### VWAP

Volume-Weighted Average Price is calculated from the same tick data as the profile. It represents the average price weighted by volume for the current session.

### Delta Volume

Cumulative delta tracks the net buying vs selling pressure. The rate of change of delta over a short window (default 30 seconds) measures momentum acceleration.

## Output Files

All files are written to the MT5 Common Files folder under a configurable subfolder (default `OrderFlow`). When running multiple instances with different magic numbers, each file includes the magic number to prevent conflicts.

### Profile CSV

`USTEC_2026-09-15_Live_100001_profile.csv`

Exported at session start for prior days and on demand for the current session. Contains every price level with total/buy/sell volume, delta, smoothed volume, and node classification.

### Signal Log

`SignalLog_USTEC_100001.csv`

A CSV log of every signal evaluation and trade outcome. Each row records the time, price, direction, all 8 confluence factor scores, SL/TP levels, R:R ratio, and outcome (TRADE, SKIP with reason, or CLOSE with result). Configurable to log all evaluations or only executed trades.

### Diagnostic Log

`DiagLog_USTEC_100001.log`

A plain-text log capturing operational context that the MT5 Experts tab loses when it scrolls:

- **EA START/STOP** — Full settings snapshot at startup
- **NEW SESSION** — Daily session reset with all counter states
- **Profile first_valid** — When profile builds enough data, with VWAP/POC/delta/HVN count
- **PREFILTER** — Every silent rejection reason (active window, cooldown, max trades, etc.), throttled to once per minute
- **TRADE_OPEN/CLOSE** — Entry/exit with full details
- **STOP_MOVE** — Every trailing stop or breakeven SL modification with old/new values and distance from entry
- **DIR_LOSS/DIR_WIN** — Direction loss counter updates
- **HEARTBEAT** — Periodic state snapshot (every 15 min by default)

## Installation

1. Copy `OrderFlow_VWAP_EA.mq5` into your MT5 `Experts` folder
2. Compile in MetaEditor (no external dependencies beyond the standard `Trade\Trade.mqh`)
3. Attach to an M1 chart of the target symbol
4. Configure session times to match your broker's server time
5. Set `InpEnableTrading = true` when ready to trade live

The EA requires an M1 chart and uses `CopyTicksRange()` for tick-level data. It works on any symbol but is calibrated for index CFDs (USTEC, US500) where tick volume and delta are meaningful.

## Running Multiple Instances

You can run multiple instances on the same terminal and symbol with different magic numbers. Each instance:

- Gets its own memory space (profiles, VWAP, state — no shared data conflicts)
- Filters positions by its magic number only
- Writes to separate output files (magic number in filename)

Assign a unique `InpMagic` to each instance and adjust `InpComment` so trades are identifiable in the history.

## Input Reference

### General
| Input | Default | Description |
|-------|---------|-------------|
| InpMagic | 100001 | Magic number for trade identification |
| InpComment | "OF_VWAP" | Comment attached to trades |

### Session
| Input | Default | Description |
|-------|---------|-------------|
| InpSessionStartHour/Min | 15:30 | Profile building session start (server time) |
| InpSessionEndHour/Min | 22:00 | Profile building session end |

### Trading
| Input | Default | Description |
|-------|---------|-------------|
| InpEnableTrading | false | Master switch for auto-trading |
| InpLotSize | 0.1 | Fixed lot size |
| InpRiskPercent | 0.0 | Risk % of balance per trade (0 = use fixed lot) |
| InpMaxTradesPerDay | 3 | Maximum trades per session |

### Confluence Scoring
| Input | Default | Description |
|-------|---------|-------------|
| InpMinScore | 4 | Minimum score to trigger a trade |
| InpPriorPOCWeight | 2 | Score weight for being near a prior POC (0–2) |
| InpVwapPrereq | true | VWAP alignment is a gate (true) or scored contributor (false) |
| InpDeltaRocPrereq | true | Delta ROC is a gate or contributor |
| InpPriorHvnPrereq | true | Prior HVN proximity is a gate or contributor |
| InpProximitySteps | 10.0 | How close price must be to prior levels (in price steps) |
| InpDeltaRocSeconds | 30 | Delta ROC lookback window |
| InpDeltaRocMin | 5.0 | Minimum delta ROC magnitude for the signal |
| InpMinBarVolRatio | 1.2 | Volume ratio vs average for the volume-above-average flag |

### Active Window & Filters
| Input | Default | Description |
|-------|---------|-------------|
| InpActiveStartHour/Min | 16:30 | Trading window start |
| InpActiveEndHour/Min | 19:00 | Trading window end |
| InpBlockedDays | "1" | Blocked weekdays (0=Sun..6=Sat, comma-separated) |
| InpBlockedHourStart/End | 15/15 | Blocked hour range (-1 = off) |
| InpCooldownSeconds | 600 | Zone cooldown (seconds) |
| InpCooldownZoneSize | 3.0 | Zone size in price steps |
| InpGlobalCooldown | 600 | Minimum seconds between any two trades |

### Stop Loss
| Input | Default | Description |
|-------|---------|-------------|
| InpSLMode | SL_COMPOSITE | SL placement mode |
| InpSLFallback | 30.0 | Fallback SL distance if no structural level found |
| InpSLPadding | 2.0 | Padding beyond the structural level |
| InpMaxSL | 80.0 | Maximum SL distance |
| InpMinSL | 10.0 | Minimum SL distance |

### Take Profit
| Input | Default | Description |
|-------|---------|-------------|
| InpTPMode | TP_MULTI_TARGET | TP placement mode |
| InpTPFallback | 40.0 | Fallback TP distance |
| InpMinTP | 15.0 | Minimum TP distance |
| InpMinRR | 1.0 | Minimum reward:risk ratio to accept a trade |
| InpPartialClosePct | 50.0 | Percentage to close at TP1 (multi-target mode) |

### Trailing Stop
| Input | Default | Description |
|-------|---------|-------------|
| InpUseTrailing | true | Enable trailing stop to cleared HVNs |
| InpTrailPadding | 5.0 | Padding beyond HVN for trail SL |
| InpTrailMinPct | 50.0 | Minimum trail distance as % of original SL (before TP1) |

### Breakeven
| Input | Default | Description |
|-------|---------|-------------|
| InpUseBE | true | Enable ATR-based breakeven |
| InpBE_ATR_Period | 10 | ATR period for breakeven trigger |
| InpBE_ATR_Multi | 1.0 | Price must move this x ATR before BE activates |
| InpBE_Offset | 1.0 | SL is moved to entry + this offset (price units) |

### Direction Loss Limit
| Input | Default | Description |
|-------|---------|-------------|
| InpUseDirLimit | true | Enable same-direction loss limit |
| InpMaxSameDirLosses | 2 | Block direction after this many consecutive losses |

### Trend Filter
| Input | Default | Description |
|-------|---------|-------------|
| InpUseTrendFilter | false | Enable higher-timeframe trend filter |
| InpTrendTF | PERIOD_H4 | Timeframe for the trend MA |
| InpTrendMAPeriod | 50 | MA period |
| InpTrendSlopeBars | 5 | Bars to measure MA slope |
| InpTrendSlopeMin | 0.0 | Minimum slope magnitude (0 = any direction) |

### ADR Filter
| Input | Default | Description |
|-------|---------|-------------|
| InpUseADRFilter | false | Enable Average Daily Range filter |
| InpADRPeriod | 10 | Days to average |
| InpMinADR | 200.0 | Minimum ADR to allow full trading |
| InpMaxTradesLowADR | 2 | Max trades when ADR is below minimum (0 = no trades) |

### Logging
| Input | Default | Description |
|-------|---------|-------------|
| InpSignalLog | true | Enable signal log CSV |
| InpLogTradesOnly | true | Log only executed trades (false = all evaluations) |
| InpSignalLogFolder | "OrderFlow" | Subfolder for all output files |
| InpDiagLog | true | Enable diagnostic log |
| InpDiagHeartbeatMin | 15 | Heartbeat interval in minutes (0 = off) |

## Version History

| Version | Changes |
|---------|---------|
| 3.10 | Diagnostic log file; magic number in all output filenames for multi-instance support |
| 3.00 | Same-direction loss limit, H4/D1 trend filter, ADR filter; 6 bug fixes (stale profile, VWAP corruption, direction counter cross-reset, UTC midnight reset, cooldown zone waste, session date) |
| 2.51 | Signal log CSV with trade close tracking; trailing stop to cleared HVNs; ATR breakeven; multi-target TP with partial close |
