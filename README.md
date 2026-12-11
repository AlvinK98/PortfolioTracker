# Portfolio Tracker

A single-file, browser-based investment portfolio tracker for monitoring stocks, ETFs, cryptocurrency and selected Malaysia mutual funds across international markets.

The application brings portfolio valuation, holdings, trade records, performance indicators, allocation analysis, portfolio history and multi-currency reporting into one browser page.

![HTML5](https://img.shields.io/badge/HTML5-Single--file-orange?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-Browser%20localStorage-blue?style=flat-square)

---

## Contents

- [Highlights](#highlights)
- [Features](#features)
- [Supported markets and data sources](#supported-markets-and-data-sources)
- [Getting started](#getting-started)
- [Data storage and backups](#data-storage-and-backups)
- [Privacy](#privacy)
- [Limitations and disclaimer](#limitations-and-disclaimer)
- [Technology](#technology)
- [Copyright](#copyright)

## Highlights

- No installation, build process, package manager or application server required.
- No user account or brokerage connection.
- Portfolio information is stored locally in the browser.
- Responsive interface with light and dark themes.
- Import and export support for portable JSON backups.

## Features

### Portfolio dashboard

- **Total assets under management (AUM):** View portfolio value, cost basis, total profit/loss, daily movement and realized profit/loss.
- **Display currency:** Consolidate portfolio values in CNY, GBP, HKD, JPY, KRW, MYR, SGD, TWD or USD.
- **Market and currency breakdowns:** Review portfolio value and performance grouped by market or quote currency.
- **Allocation chart:** Explore the portfolio's market allocation through an interactive chart.
- **Theme:** Switch between light and dark appearances.

### Holdings and market data

- **Ticker search:** Search for supported instruments using Yahoo Finance suggestions, built-in popular tickers and Binance cryptocurrency pairs.
- **Automatic prices:** Retrieve listed-stock and ETF prices from Yahoo Finance and cryptocurrency prices from Binance spot markets using USDT pairs.
- **Refresh interval:** Configure stock quote refreshes at 5, 10, 15, 30 or 60 seconds.
- **Performance metrics:** Where provider history is available, view daily movement, five-year all-time high (ATH), distance from ATH, month-over-month (MoM), quarter-over-quarter (QoQ), year-over-year (YoY) and year-to-date (YTD) performance.
- **Market sessions:** Group holdings by market and view trading-session information in Malaysia Time (MYT).
- **Table controls:** Filter by market, choose visible performance columns, group by market or currency, and sort holdings.

Historical performance depends on the coverage and availability of the relevant data provider. Manually priced mutual funds do not have the same automatic price history as exchange-traded instruments.

### Trade and holding management

The holding form supports:

- **Buy / add:** Add a position or add units to an existing holding. Additional purchases update the weighted average cost (WAC).
- **Sell:** Record a sale, calculate realized profit/loss and reduce the remaining units. A fully sold position is removed from the holdings table.
- **Stock split / reverse split:** Adjust units and WAC using the split ratio.
- **Edit / delete:** Correct or remove a holding.
- **Undo:** Undo supported recent holding and trade actions.
- **Transaction history:** Review recorded buys, sells and splits.

### Allocation and portfolio history

- **Target allocation:** Set target percentages by market and compare them with current portfolio weights.
- **Rebalancing estimates:** Estimate the value to buy or sell to move toward the configured allocation targets.
- **Portfolio history chart:** Compare portfolio value with cost basis over 4H, 1D, 5D, 1M, 3M, 6M, YTD, 1Y and 5Y ranges.
- **Local snapshots:** Save intraday and daily portfolio snapshots while the tracker is in use. Historical values from before tracking began are not reconstructed.

### Currency tools

- View consolidated portfolio values in the supported display currencies.
- Retrieve automatic exchange rates from [open.er-api.com](https://open.er-api.com/).
- Override exchange rates manually and restore automatic rates.
- Convert between currencies using the built-in converter.
- USDT follows USD by default, with a separate override available.

Currency conversion is used for consolidated reporting; currency-related gains and losses are not tracked separately.

## Supported markets and data sources

| Market | Tag | Quote currency | Price source / ticker convention |
| :--- | :--- | :--- | :--- |
| United States | US | USD | Yahoo Finance |
| Taiwan | TW | TWD | Yahoo Finance; `.TW` / `.TWO` |
| Singapore | SG | SGD | Yahoo Finance; `.SI` |
| Malaysia stocks and ETFs | MYF | MYR | Yahoo Finance; `.KL` |
| Malaysia mutual funds | MYF | MYR | Manual price entry or supported Principal Malaysia NAV CSV |
| China | CN | CNY | Yahoo Finance; `.SS` / `.SZ` |
| Japan | JP | JPY | Yahoo Finance; `.T` |
| United Kingdom | UK | GBP | Yahoo Finance; `.L` |
| South Korea | KR | KRW | Yahoo Finance; `.KS` / `.KQ` |
| Hong Kong | HK | HKD | Yahoo Finance; `.HK` |
| Cryptocurrency | CRYPTO | USDT | Binance spot API; USDT trading pairs |

For a Principal Malaysia mutual fund, the optional NAV URL must be a supported Principal Malaysia CSV download link in the `/en/nav/…_format=csv` format. Other mutual funds can be tracked by entering prices manually.

### External data services

| Service | Purpose |
| :--- | :--- |
| [Yahoo Finance](https://finance.yahoo.com/) | Listed instrument prices, ticker search and historical market data |
| [Binance](https://www.binance.com/) | Cryptocurrency prices and market pairs |
| [ExchangeRate-API](https://open.er-api.com/) | Automatic currency exchange rates |
| Configured price relay / CORS proxies | Browser access to Yahoo Finance and NAV data where required |

The application includes a **Test connection** control for checking connectivity to the FX, Binance and Yahoo Finance sources.

## Getting started

1. Clone or download this repository.
2. Open [`portfolio-tracker.html`](portfolio-tracker.html) in a modern web browser.
3. Enable JavaScript and internet access for live market prices, exchange rates, ticker search and remote NAV data.
4. Search for an instrument or enter its ticker, choose the relevant market, then record the units and purchase price.
5. Set your preferred display currency and, if desired, configure target allocations.
6. Use **Export** regularly to keep a backup of your portfolio data.

No build step, package manager, database or local server is required.

## Data storage and backups

Portfolio holdings, transactions, target allocations, settings and chart history are stored in the browser's local storage on the device where the application is used.

- **Export:** Download a timestamped JSON backup containing holdings, FX settings, display currency, history, target allocations, realized profit/loss and transaction records.
- **Import:** Restore a previously exported JSON backup. Legacy JSON arrays containing holdings only are also supported.
- **Device-specific storage:** Data is not automatically synchronized between browsers or devices.
- **Data removal:** Clearing the browser's site data permanently removes the locally stored tracker information.

Keep a separate backup before clearing browser data or moving to another device.

## Privacy

The tracker has no user accounts, analytics tracking or advertising trackers. It does not send portfolio quantities, cost basis, balances or transaction details to the developer.

To retrieve market information, the page makes requests to external services. Yahoo Finance and Binance receive requested ticker symbols, while open.er-api.com supplies exchange rates. Yahoo Finance requests may pass through the configured price relay or a public CORS proxy. These providers may receive your IP address, browser information and the ticker symbols requested, subject to their own privacy policies.

Your holdings and portfolio values remain in your browser's local storage.

## Limitations and disclaimer

- Market prices, exchange rates and historical figures may be delayed, incomplete or inaccurate.
- Quote availability depends on external providers, market sessions, ticker formats and browser connectivity.
- Mutual funds without a supported NAV source require manual price updates.
- Portfolio history begins when the tracker starts collecting snapshots; it does not recreate earlier portfolio values.
- The tracker does not connect to brokerage accounts, place orders or execute trades.

**This application is for portfolio tracking and informational purposes only. It does not provide investment or trading advice.** Verify important prices and figures with your broker or fund provider before making investment decisions.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser local storage
- External market-data and exchange-rate APIs

The application is distributed as a single HTML file.

## Copyright

© 2026 Alvin Koh. All rights reserved.

The text, design and code of this tracker may not be copied or redistributed without permission. All third-party trademarks and product names belong to their respective owners.
