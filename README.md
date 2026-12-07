# XAU HYBRID — Android PWA

## Install on Redmi 13C (no Termux)
1. Extract this ZIP.
2. Publish the folder to an HTTPS static host (for example GitHub Pages or another static web host).
3. Open the HTTPS URL in Chrome on your Redmi 13C.
4. Chrome menu → Install app / Add to Home screen.
5. After the first successful load, the app shell is cached for offline use.

PWA installation and service workers require HTTPS (or localhost). Opening index.html directly from a file manager does not enable PWA installation.

## CSV format
Use a header containing `time,open,high,low,close`; import at least 60 valid candles. The app stores data and settings in browser local storage.

## Included
Mobile dashboard, candlestick chart, EMA20/EMA50, RSI14, ATR14, hybrid signal scanner, configurable historical backtest, equity curve, trade log and CSV export.

## Limitations
- Demo candles are synthetic, not actual gold history.
- No live prices, MT5 connection, broker login, order placement or background auto-trading.
- Backtest is simplified and bar-based; stop is assumed first if stop and target are both touched in one candle. Commissions, variable spread, slippage, swaps, latency and broker contract specifications are not fully modeled.
- Results do not predict future performance.
- Android MT5 does not run desktop Expert Advisors. Actual MT5 automation requires a desktop MT5 terminal with an EA, or a supported broker API and secure execution service. Do not share broker passwords with this app.
