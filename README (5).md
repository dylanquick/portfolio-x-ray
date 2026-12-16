# Portfolio X-Ray

Upload a holdings CSV from any broker and get allocation,
concentration risk, sector exposure, fee drag, and rebalancing
trades. Everything is computed locally in your browser. Your
financial data never leaves your computer. A Content Security
Policy in the page blocks all network requests, so that is
enforceable, not a promise.

Live demo: https://dylanquick.github.io/portfolio-x-ray/

## What it does

- Parses broker holdings exports (Fidelity, Schwab, Vanguard,
  Robinhood, generic CSV) with header detection, or enter
  holdings manually. Sample portfolio included.
- Allocation by holding, asset class, and sector. Concentration
  measured with top 1/5/10 weights and the Herfindahl index,
  with a plain-language diversification score.
- Overlap warnings when a broad index fund and large positions
  in its top constituents are both held.
- Weighted expense ratio, annual fee dollars, and fee drag
  projected over 10, 20, and 30 years against a low-cost
  baseline.
- Unrealized gain and loss where cost basis is provided.
- Rebalancing to target allocations (60/40, three-fund,
  aggressive, custom), including a buys-only mode for new cash.
- Findings ranked by dollar or risk impact, phrased as
  observations, not advice.

## How it works

Plain HTML, CSS, and vanilla JavaScript in one file. No build
step, no dependencies, no tracking, no live price feed. Prices
come from your file or manual entry.

## Honest limits

Sector, expense ratio, and index constituent data are a
December 2026 snapshot, labeled in the tool, with editable
fields for anything unrecognized. Correlation is not computed
because a holdings file contains no price history. Taxes and
dividends are not modeled. Educational only, not financial
advice.
