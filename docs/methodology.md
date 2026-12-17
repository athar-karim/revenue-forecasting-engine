# Methodology and Validation

## Decision This Demo Supports

Set the line-level revenue forecast for the rest of the fiscal year (FY27, Nov-26 to Sep-27), and decide which lines to challenge before a forecast review. Every client × price item line is forecast on its own, and every forecast can be traced back to the rule that produced it.

## How the Forecast Is Built

Two methods are built in; the switch at the top of the page changes which one it shows.

- **Run-Rate Method (default).** Each client × price item is held at its latest billed month. When the latest two months cancel out (opposite signs, within 5% of each other), both are treated as one-offs and the median of the three months before them is used instead.
- **Client Growth Allowance.** For each client and each month ahead, the allowance is the median ratio of what the client actually billed (all items) to its flat forecast, over the last 12 forecast dates whose results are known. It is blended 50/50 with the same ratio for the whole portfolio and capped at ±25% for the client part. It shows as its own Growth Allowance line per account, so price-item lines stay at their run rate.
- **Expected Range.** The range on the FY chart comes from how far the method's total MRR landed from all billed MRR in the replay, at each distance ahead.
- **Statistical Selection.** Eight candidate forecasts per line: 3M, 6M and 12M averages, Seasonal Naïve, Linear Trend (3, 6 or 12 months by history), Holt, Holt-Winters Additive and HWM (Holt-Winters on the log of absolute revenue). Each uses up to 36 months before the forecast is made. Last Month is not a candidate by default; it is the flat-at-last-month reference.

## Statistical Selection Rules

- **Backtests at the Same Distance.** For a forecast h months ahead, each method's backtest forecasts were also made h months ahead. Effective backtest months = MIN(desired for the product line, history − method minimum − h + 1).
- **Metrics and Classes.** WAPE, Bias, RMSE, MAPE and supporting diagnostics, then eligibility, WAPE, Bias, RMSE concentration and MAPE divergence classes, the diagnostic conclusion and the tier.
- **Bias Calibration.** For a method with at least six backtest months, the bias in the earlier backtest months is tested on the latest three. If it is material (5%+), systematic (DER 0.6+), consistent in direction (75%+) and the correction improves test WAPE by 1pp without worsening bias or RMSE, the forecast is corrected by 75% of the mean error, capped at 25% of average backtest revenue. Linear Trend is not calibrated by default.
- **Pattern Benchmark.** Current level = median of the last 3 months; prior level = median of months 4–6 back. A trend rate beyond ±5% adds a third of it as one month of trend. With 24+ months of history and seasonality strength of 0.1 or more, the target month's seasonal effect is applied.
- **Scores.** Pattern fit = 1 within 5% of the benchmark, 0 at 30% or more, linear between. Performance = backtest reliability × (0.5 WAPE + 0.2 bias + 0.2 RMSE + 0.1 MAPE class scores). Evidence = 0.55 × pattern fit + 0.45 × performance.
- **Selection.** Pool: backtested methods with evidence 0.40+, else forecast-only methods with 0.40+, else any eligible method (fallback). Near-best = within 0.05 of the best evidence. In the backtested pool, if the top near-best methods (up to three) agree in sign and spread within 10% of the benchmark scale, their calibrated forecasts are averaged; otherwise the simplest near-best method is used.

## Walkthrough

1. On **FY27 Forecast**, read the monthly MRR, the expected range and the lines that move most away from the run rate.
2. Open **Jumps to Confirm**: lines whose Oct-26 bill moved by $5K or more (and by half or more) against the median of the three months before. Confirm whether each is the new run rate.
3. Check the usage-spike watch list. Spikes are flagged for review only and do not change the forecast.
4. Open a line in **Client Review** to see the run-rate forecast, the statistical selection beside it and each method's backtest.
5. On **Backtest Accuracy**, compare realized WAPE at each distance ahead (1 to 12 months) with holding the last month flat.
6. Change one setting at a time in **Engine Settings** so the effect is traceable.

## Checks

The Backtest Accuracy view checks rules from the method's control list on every forecast in the replay, such as duplicate replay IDs, backtest months exceeding history, scores outside 0 to 1, a selection from the wrong pool, a broken blend rule, or a selected forecast not matching the method or blend. A failure means a calculation or selection rule broke, not that a forecast was inaccurate. Every forecast and backtest reads only months before its origin, so a target's actual is never used as history. The page reports the checks on 24,361 forecasts: the replay at every distance ahead, plus the FY27 forecast.

## Data and Limits

- **Synthetic data only.** The data is made up for this demo by a small generator with a fixed random seed: 40 invented clients on 43 accounts, billing months Jan-24 to Oct-26, about $1.5M to $2.1M a month. It builds in steady lines, ramps after launch, declining and churned clients, seasonal usage, price steps, one-off reversals, a usage spike and a step change in the latest month.
- **Lines.** 176 account × price item lines; 162 billed in the last three months and are forecast. A month with no billing inside an item's life counts as genuine zero revenue.
- **Statistical baseline only.** No contract minimums, price increases, new deals or manual overrides are mixed in.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.

## Technical Notes

Start a local static server as shown in the README. The entry point is `index.html`, with no back-end service. The smoothing models are fitted in the browser when the page opens, on background threads; changing settings re-runs the selection only. The page may request the Google Fonts stylesheet. No data is sent anywhere, and settings changed in the browser stay local to it.
