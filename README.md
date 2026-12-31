# Fox Cornerstone Equity, Fox Defensive Equity and Fox International Equity

These are my three simulated portfolios, Fox Cornerstone Equity (FCE), Fox Defensive Equity (FDE) and Fox International Equity (FIE). Treat every number here as hypothetical and not investment advice. Results are shown as percent returns only.

Both records start November 11, 2026. Each portfolio starts at what it was worth going into that day (its November 10 closing value), and returns are measured from there against SPY over the same period. Nothing before November 11 is included.

Fox International Equity starts December 16, 2026, measured from the December 15, 2026 close, and is compared with SPY over the same period. Nothing before that is included.

![Fox Cornerstone Equity, Fox Defensive Equity and Fox International Equity vs SPY](performance.png)

Simulated portfolios. FCE and FDE: percent return since November 11, 2026. FIE: percent return since its own start, the December 15, 2026 close. Each is compared with SPY over the same period.

| Portfolio | Measured from | Latest close | Return | SPY, same period |
|---|---|---|---|---|
| Fox Cornerstone Equity (FCE) | Nov 10, 2026 close | Dec 31, 2026 | -2.20% | -3.54% |
| Fox Defensive Equity (FDE) | Nov 10, 2026 close | Dec 31, 2026 | -3.97% | -3.54% |
| Fox International Equity (FIE) | Dec 15, 2026 close | Dec 31, 2026 | +6.19% | +5.06% |

**Fox Cornerstone Equity (FCE)** is a concentrated growth portfolio of high-conviction U.S. holdings plus a few defensive ETFs, built to compete against the S&P 500. It pairs leaders in fast-growing themes like technology with a core of high-quality companies, and shifts weight toward what is working. Risk is managed with strict position and sector limits and a disciplined drawdown process. I do not trade it on a fixed schedule; I only make changes when my risk and position triggers fire.

**Fox Defensive Equity (FDE)** is my steadier, defensive portfolio. It holds a mix of established companies and defensive ETFs, and aims to hold up better than the market when it falls while still growing over time. Its record runs continuously from November 11, 2026; it changed its defensive mix on December 14, 2026 and again on December 31, 2026.

**Fox International Equity (FIE)** is an international portfolio of companies whose main business is outside the U.S., built to add exposure outside the U.S. Its record starts December 16, 2026, measured from the December 15, 2026 close.

Each portfolio's folder (`fce/`, `fde/` and `fie/`) lists what it held at the start, every trade since (ticker, side, share count and reason), its daily percent return next to SPY's, and its recorded holdings by share count. Each day's files are timestamped in `proofs/` so the record can't be changed later without it showing.

## December 31, 2026 rebalance

- **Fox Cornerstone Equity (FCE):** On December 31, 2026, I submitted target weights that trim ANT to 3.00% and increase SCHD and NVDA, leaving the other 12 holdings at their drifted weights. These are target weights; the share counts and trade history will reflect the change once the trades are recorded. See [FCE target weights](fce/weights.csv).
- **Fox Defensive Equity (FDE):** At the December 31, 2026 close, I moved to 70% ETFs and 30% other holdings, with 10 other holdings at 3% each, to reduce volatility. See [FDE weights](fde/weights.csv).
- **Fox International Equity (FIE):** At the December 31, 2026 close, I exited FRO, DHT and SGHC and added GRMN, SAP and WSE, leaving the other 12 holdings unchanged. See [FIE weights](fie/weights.csv).

The weights files are the percentage allocations for the December 31, 2026 rebalance. Later price movements and trades will cause holdings to differ from them.
