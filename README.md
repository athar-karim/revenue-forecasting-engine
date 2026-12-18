# Revenue Forecasting Engine

Forecasts every revenue line for every client, back-tests eight methods on past months, and keeps the method that would have been right, line by line.

<p align="center">
  <a href="https://athar-karim.github.io/forecasting-engine/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/FP%26A-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: FP&A">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/forecasting-engine/"><img src="https://athar-karim.github.io/img/forecasting-engine.png" alt="Revenue Forecasting Engine live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/forecasting-engine/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Top-down revenue forecasts hide where the number comes from. When a client ramps up, churns or has a one-off spike, a single total cannot show it, and nobody can say whether the forecast method has ever been accurate. This engine forecasts at the lowest level, client × price item, and proves its own track record by replaying the past before it projects the future.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Line-Level FY27 Forecast** | Every client × price item line is forecast separately for every month left in the fiscal year, with an expected range and a comparison with FY26 and with holding the last month flat. |
| **Eight Candidate Methods** | 3, 6 and 12-month averages, seasonal naïve, linear trend, Holt, Holt-Winters additive, and Holt-Winters on the log of revenue. |
| **Back-Tested Selection** | Each method is back-tested at the same distance ahead it will be used, and the best method (or a blend of near-best methods that agree) is selected per line. |
| **Run-Rate Method** | The default view: each line held at its latest month, one-off reversals removed, plus a capped client growth allowance learned from history. |
| **Backtest Accuracy** | Every past month forecast again 1 to 12 months ahead using only what was known at the time, scored by WAPE against holding the last month flat, with integrity checks. |
| **Review and Watch Lists** | Lines that move most away from the run rate, jumps to confirm before relying on the forecast, and a usage-spike watch list. |
| **Drill-Downs** | Segment → product line → price item, FY27 by account, and a client review for any account. |
| **Engine Settings** | Selection, pattern fit, bias calibration, backtesting months and WAPE classification settings, all recalculated in the browser. |

**Screens in the Demo:** FY27 Forecast · Client Review · Backtest Accuracy · Engine Settings · How It Works

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Line-Level FY27 Forecast** | Every client × price item line forecast for each month left in the fiscal year, with an expected range. |
| **Backtest WAPE** | Weighted absolute percentage error from re-forecasting every past month 1 to 12 months ahead using only what was known at the time. |
| **WAPE vs Holding the Last Month Flat** | Backtest accuracy compared with a naïve forecast that holds the last month flat. |
| **Run-Rate Forecast** | Each line held at its latest month, one-off reversals removed, plus a capped client growth allowance learned from history. |
| **Movement from Run Rate** | Lines that move most away from the run rate, flagged for review. |

## How It Works

```text
revenue-forecasting-engine/
├── index.html      # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md       # this file
├── LICENSE         # MIT licence
└── screenshot.png  # earlier static screenshot (the README hero now uses the live site thumbnail)
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/revenue-forecasting-engine.git
cd revenue-forecasting-engine
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic, generated by a script with a fixed seed. The companies, clients, people and currencies are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
