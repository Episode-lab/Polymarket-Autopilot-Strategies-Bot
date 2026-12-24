# Polymarket Autopilot Strategies Bot: Telegram-controlled multi-user bot for BTC Up or Down rounds

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Interface](https://img.shields.io/badge/interface-Telegram-blue)
![Language](https://img.shields.io/badge/engine-Go-00ADD8)
![Default mode](https://img.shields.io/badge/default%20mode-paper-success)
![For sale](https://img.shields.io/badge/for%20sale-not%20yet-lightgrey)

**English** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

> **This is a demonstration page.** The engine, the strategy code and the full description are in a private repository. **For access to the originals, write to [epiai.lab@gmail.com](mailto:epiai.lab@gmail.com).** We are ready to collaborate.

**Polymarket Autopilot Strategies Bot** is a Telegram bot with a trading engine for Polymarket Bitcoin "Up or Down" rounds (5 minutes and 15 minutes). One server serves many users. The administrator decides who gets access and for how long. Each user loads their own keys, picks ready-made strategies and sets their own risk rules.

> **Disclaimer.** This project is in development and is not financial advice. Nothing is sold at this stage. Results of past tests do not promise future results. Trading on prediction markets and crypto is risky and is restricted in some countries: check your local law and the Polymarket terms yourself. **Paper mode is the default. Live mode is the user's own choice and risk.** Some strategies are not validated and run in paper mode only. This project is not affiliated with Polymarket.

## Interface

Screenshots are interface examples taken on a new account with no trades yet. Numbers are zero by design.

| Main menu | Bot settings | User profile | Wallet statistics |
|---|---|---|---|
| ![Main menu](assets/bot-main-menu.png) | ![Bot settings](assets/bot-settings.png) | ![User profile](assets/bot-profile.png) | ![Wallet statistics](assets/bot-wallet-stats.png) |

The message under the main menu is the protection after a restart: bots are stopped and trading resumes only when the user presses Start in Bot Settings.

**Watchdog.** The state of every engine module, all healthy at the time of the screenshot.

![Watchdog modules](assets/bot-watchdog.png)

## How it works

| Part | What it does |
|---|---|
| Access | A new user can open the bot, but sees nothing until the administrator approves them. The administrator sets the access period. |
| Administrator | Manages access, sees service status (Watchdog) and gets emergency messages. Access terms and payment are handled through the administrator's Telegram account. |
| Keys | Each user loads their own Polymarket keys. Positions and settings are stored per user. |
| Strategies | A user can run several strategies at the same time. The number of slots depends on the role. |
| Risk | Position size, stop loss, take profit, drawdown stop, trading schedule, alerts. |
| Orders | The bot opens positions with **limit orders** and with **market orders**. |
| Testing | A user can test a strategy and the bot in Telegram, in Paper mode, before live trading. To start a test, the project owner starts the engine. |
| Modes | **Paper**: virtual trades on real-time prices, the default. **Live**: the user's real account. |
| Languages | Russian and English. The interface and the system alerts follow the language the user picks. |
| Data | The bot stores the Telegram numeric ID, role, access period, language and settings. Names and phone numbers are not collected. |

## Reliability

- **Auto-restart.** The engine restarts a failed service by itself. After 10 failed attempts trading is paused.
- **Emergency messages.** The administrator gets a Telegram message when a data stream fails or recovers.
- **Watchdog.** A status screen shows the state of every service, the server load and the response time of the Polymarket and exchange interfaces.
- **Multi-user mode** was tested by the project owner.

## Full package (private repository)

The private repository includes more than this demonstration page shows:

- the engine and the Telegram bot (Go);
- the dashboard: a price and signal chart, with data collected on the server;
- the backtester: Python scripts, configs and a Go replay tool;
- the strategy modules and deploy scripts.

API keys are not included. For access, write to epiai.lab@gmail.com.

## Technology

| Part | What is used |
|---|---|
| Engine and Telegram bot | Go |
| Control interface | Telegram bot (the administrator and the users manage everything from Telegram) |
| Users, settings and trades | SQLite database |
| Messages between the engine and the bot | Redis |
| Backtests and research tools | Python (private) |
| Deploy scripts | Shell |

## Server

| | |
|---|---|
| Minimum | 4 CPU cores and 4 GB of RAM. This is enough for about 4 clients. |
| More users | A larger server is needed. |
| Placement | Servers in the EU1 and EU2 regions are recommended: they are expected to have the lowest delay to the Polymarket CLOB, Gamma and Data interfaces. |

## Strategy results (backtests)

**Real account.** Screenshot of the real Polymarket account where different strategies were tested live with real money. The all-time profit/loss chart shows growth. Amounts are hidden. Below: results of separate backtests on historical data.

![Real Polymarket account: profit and loss chart, amounts hidden](assets/real-account.png)

These strategies were checked on historical data. Strategy code is not published and names are short codes.
**Win rate is the share of correct signals. It is not profit.** Past results do not guarantee future results.

| Strategy | Win rate | Signals | Per day | How tested |
|---|---|---|---|---|
| AF 5m | 81.3% (base 59.8%) | 75 | ~12 | out-of-sample, 7.4 days |
| AF 15m | 50.0% (base 17.0%) | 26 | ~4 | out-of-sample, 7.4 days |
| AF v5s 5m | 76.4% | 161 | ~27 | out-of-sample, 7.4 days |
| AF v5s 15m | 43.6% | 55 | ~9 | out-of-sample, 7.4 days |
| CONS3 T1 | 76% | 134 | 5.6 | same period as tuning, 23.8 days |
| CONS3 T2 | 69% | 272 | 11.4 | same period as tuning, 23.8 days |
| CONS3 T3 | 62% | 403 | 16.9 | same period as tuning, 23.8 days |
| CONS3 T4 | 66% | 529 | 22.2 | same period as tuning, 23.8 days |
| CONS3 T5 | 62% | 864 | 36.3 | same period as tuning, 23.8 days |
| CONS3+ (3 of 4 confirmations) | 72% | 162 | 6.8 | same period as tuning |
| F1 | 74% | 137 | 5.8 | same period as tuning |
| F2 | 73% | 162 | 6.9 | same period as tuning |
| F3 | 73% | 162 | 6.9 | same period as tuning |
| D0 (base, Bybit/Binance) | 53.5% / 52.6% (hold-out 56.1% / 55.7%) | 3382 / 3526 | 198.9 / 207.4 | 17 days + 7 days hold-out; negative result |
| D0C | 63.1% | 225 | not stated | 15 days; cells picked from a grid |
| D0_MACCI | 58.9% | 399 | not stated | 15 days; cells picked from a grid |
| IS20 (Go replay) | 59.57% | 47 | not stated | tick replay, 8 days |
| IS20 (Python screen) | 50.00% | 158 | not stated | snapshots, 22 days; result changes sign between runs |
| IS20 (TWAP screen) | 61.6% | 242 | not stated | 38 days with gaps |
| Atlas C1 / C2 / C3 / C5 (hold-out) | 54.9% / 48.3% / 67.4% / 82.9% | 51 / 60 / 46 / 146 | not stated | hold-out; reports call them dead |
| Market making, static grid, trend grid, two-stage entry | not applicable | not applicable | not applicable | tested; money result negative |
| SuperTrend | not included | | | tested, poor result, excluded from publication |

Part of the tests used a public 7-day quote data set from a third-party repository. Some strategies skip the US market-open hours on weekdays, when price moves are fast.

## Plans

- Roles that depend on a tariff plan.
- Open collaboration with specialists, by invitation.

Details about security and limitations are in the private description, available by invitation.
