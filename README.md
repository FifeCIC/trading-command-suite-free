# Trading Command Suite — Free Edition

**Pre-release — nothing is downloadable yet.**

This repository will host:

- **Releases** of the free edition (Windows desktop) — see *Releases* when the first build ships
- **Public documentation** for the free edition and the full product (wiki + pages)
- **Roadmap and release notes** for the free edition

The application source is **not** published here — releases are built from the private development
repository, and this repo is a publishing surface.

Licensing terms are not yet published.

*Status: October 2026 — the free edition is under development; documentation is being prepared.*

---

## What the free edition is

**The free edition is the foundation layer of a larger project — not a cut-down demo.**

It ships the working half of a trading workstation: market data, research, watchlists, position
monitoring, a trade journal, risk controls and planning. Everything a trader uses *around* a
decision is here, and it is meant to be used daily in its own right.

The platform is built in layers on purpose. The free edition is the base layer, and the full product
extends **the same application** rather than replacing it — so what you learn here carries forward.

| Layer | What it covers |
|---|---|
| **Foundation** *(the free edition)* | Data, research, watchlists, positions, journal, risk controls, planning |
| **Product** *(builds on the foundation)* | The decision engine — scoring, protocols, signals and automation |

## What's included

| Area | Pages |
|---|---|
| **Dashboard** | Dashboard |
| **Accounts** | Portfolio (Trading 212) |
| **Watchlists** | Active Symbols · Watchlists |
| **Research** | Symbols Browser · Screener · News Intel · Earnings Calendar · Market Correlations · Notes · Recently Analysed |
| **Trading** | Positions Monitor · MT5 Trading · Trade Journal · Trading Plans · Market Context · Trading Performance · Calculators |
| **Protocols** | Protocol Queue |
| **Planner** | Objectives · Trading Styles · Personal Finances |
| **Education** | Glossary · Education Settings |
| **Status** | Setup & Diagnostics · Scheduled Jobs |
| **Settings** | Trading · Risk Controls · Appearance · Theme Packs · User Preferences · Education |

> This list is derived from the app's own navigation and edition manifest, so it reflects what a
> build actually ships rather than a description written alongside it.

## What is built on this foundation

The full product adds the decision engine on top of the surfaces above. These are working
capabilities, not plans:

| Capability | What it does |
|---|---|
| **Automatic trade signals** | Protocols assembled from directives score the market on a scheduled cycle and emit signals, instead of waiting for a hand-built setup |
| **Bots that open *and* close positions** | A trading bot acts on a signal — placing the order, setting stop-loss and take-profit, and managing the exit when the position reaches its target, its stop, or its time limit |
| **Decision trail** | Every trade can be traced backwards — trade → dispatch → gate → score → directive → market data — so a fill can be explained rather than guessed at |
| **Multi-broker routing** | One adapter layer spanning MetaTrader 5 and a range of FX, equity, crypto and macro providers, so a strategy is not tied to a single venue |
| **A/B protocol comparison** | Two variants of a protocol run side by side with recorded lineage, so a change to the approach can be measured rather than assumed |

The free edition shows you the positions, the journal and the risk picture. The full product is what
*takes* the positions — and the two are the same application at different depths.

## 📸 See what it looks like

Screenshots from the **early alpha** are published in the gallery — the scoring and protocol views,
risk controls, watchlists, news and the research surfaces. They are deliberately from an **early
build**: the app has moved on a long way since, and seeing how far is part of the point.

**→ [Screenshots from the early alpha](https://fifecic.github.io/trading-command-suite-free/)**

## 💬 Community

| | |
|---|---|
| **Discord** | <https://discord.gg/8gRFkhbbfg> — questions, feedback, **and how to become a tester** |
| **Reddit** | <https://www.reddit.com/r/TradingCommandSuite/> — public discussion |

There is **no tester application form** — the Discord *is* the application. Say hello and mention you
would like to test. Anyone is welcome.

## ⚠️ Before you use anything here

Trading Command Suite is software for analysis and automation. It does **not** provide financial,
investment, tax or legal advice, and nothing in this repository or in the gallery is a recommendation
to trade. The free edition is **pre-release** and is not ready to be relied on with real money.