# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static HTML/JS dashboard for analyzing and comparing XAUUSD EA (Expert Advisor) backtesting results. No build step, no package manager, no server — all files are opened directly in a browser.

## Architecture

### Pages
- [index.html](index.html) — Main multi-section dashboard for the Supertrend EA. Uses a sidebar nav that shows/hides sections via JS (`section.on` class toggle). Loads all data from `_ttdata.js`.
- [comparison.html](comparison.html) — Side-by-side strategy comparison: Martingale vs Supertrend.
- [performance.html](performance.html) / [supertrend_performance.html](supertrend_performance.html) — Performance breakdowns.
- [calmar_comparison.html](calmar_comparison.html) / [supertrend_calmar.html](supertrend_calmar.html) — Calmar ratio analysis vs Gold benchmark.

### Data
- [_ttdata.js](\_ttdata.js) — Central data file. Declares all backtesting time-series as plain JS `const` arrays (monthly equity, P&L, drawdown, trade stats, etc.) consumed by `index.html` via `<script src>`. This is the file to edit when updating backtest results.
- [data/martingale/](data/martingale/) and [data/supertrend/](data/supertrend/) — Raw MT4/MT5 Strategy Tester HTML reports and CSV equity-curve exports (`testergraph.csv`).

### Charting
All charts use **Chart.js 4.4.0** loaded from CDN (no local install). The standalone pages (comparison, calmar, performance) inline their own data as `const` arrays directly in `<script>` tags — they do not use `_ttdata.js`.

## Development Workflow

Open any `.html` file directly in a browser — no server needed. For live reload during editing, use VS Code's Live Server extension or any static file server:

```
npx serve .
```

## Data Update Process

1. Run the EA backtest in MetaTrader and export the Strategy Tester Report (`ReportTester.html`) and equity CSV (`testergraph.csv`) into the appropriate `data/<strategy>/` folder.
2. Update the monthly arrays in `_ttdata.js` (for `index.html`) or inline `<script>` blocks in the standalone pages.
3. Verify charts render correctly by refreshing in browser.

## Key Conventions

- All monetary values assume a $100,000 starting balance.
- Monthly data arrays use `MS`/`ME` (month start/end equity) naming for Martingale and `SS`/`SE` for Supertrend in `index.html`.
- Dark theme tokens are defined as CSS custom properties in `:root` in each file — keep them consistent across pages when adding new pages.
- Nav links between pages use relative `href` paths (e.g., `href="index.html"`).
