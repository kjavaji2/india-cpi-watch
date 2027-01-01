# India CPI Watch

**December 2026 · 5.89% year on year · Published 1 January 2027**

I expect India's headline inflation to fall from 6.17% in November to **5.89%** in December. The forecast is for the first provisional all-India combined general Consumer Price Index rate, base 2024 = 100. [MoSPI's November release](https://www.mospi.gov.in/uploads/latestReleases/latest_release_1797244360891_8394876e-f412-48b4-b0b5-0ebbf643aa45_Press_Release_of_CPI_for_November_2026.pdf#page=4) schedules the result for 12 January 2027, subject to its working-day rule.

[Dated release](https://github.com/kjavaji2/india-cpi-watch/releases/tag/india-cpi-2026-12) · [Forecast JSON](india-cpi-2026-12.json) · [Scorecard CSV](scorecard.csv) · [Retail prices CSV](retail-prices-december-2026.csv)

## Why below 6%?

Between 14 and 31 December the national average retail price of onions fell 14.5% and tomatoes fell 10.2%. Prices fell for 25 of 41 items, but the declines were concentrated in a few vegetables. Excluding onions, tomatoes and potatoes, the median change across the other 38 tracked items was just −0.11%. The daily prices are a check on the direction of the forecast. They cover only part of the monthly CPI basket.

| All-India average retail price, ₹ per kg | 14 Dec | 22 Dec | 31 Dec |
|---|---:|---:|---:|
| Onion | 47.95 | 44.33 | 41.01 |
| Tomato | 35.50 | 33.51 | 31.89 |
| Potato | 22.89 | 22.67 | 22.29 |

Source · [Department of Consumer Affairs, Price Monitoring System](https://fcainfoweb.nic.in/Default.aspx). The live page changes daily. This issue includes the three observations for each item.

## How widespread were the declines?

The [retail price indices](retail-indices-december-2026.csv) cover 41 items on the same three dates. Each series starts at 100 on 14 December. Compare the final column with 100 to count the items that fell. For the median excluding the three vegetables, remove Onion, Tomato and Potato and subtract 100 from the median of the 38 remaining final values.

The source is the Department of Consumer Affairs’ [Price Monitoring System](https://fcainfoweb.nic.in/Default.aspx), captured on 15 December, 23 December and 1 January respectively. I calculated each index as 100 times the national average quote divided by that item’s 14 December quote. The table uses equal weight by item for counts and medians. It cannot reproduce the CPI, which covers more items, uses expenditure weights and measures prices across the month.

## Scoring rules

- This first public forecast appeared after the target month ended. Score it separately from any future forecasts issued during the target month. No earlier private or simulated calls count towards the public record.
- Use 5.89 exactly. Subtract MoSPI's first published annual rate. The absolute value of the difference is the error in percentage points. Keep the first result after revisions.
- Compare separately with the Reuters and Mint poll medians where available. Retain poll dates and compare on identical target months. Measure forecast lead from actual publication. Preserve original files and record corrections separately.
- No completed public forecasts have been scored at launch. The JSON is the forecast of record. The CSV holds outcomes as they become available.

## Archive note

The first [GitHub release](https://github.com/kjavaji2/india-cpi-watch/releases/tag/india-cpi-2026-12) appeared on 1 January at 10:17 IST. This research edition updates the links and adds the 41-item data table for verification. The forecast, issue date, target and scoring rule are unchanged. The files contain no model code or parameters.

## Citation

Karan Javaji (2027). *India CPI Watch. December 2026 inflation forecast.* First public issue, 1 January 2027. [Forecast record](https://github.com/kjavaji2/india-cpi-watch/releases/tag/india-cpi-2026-12).

Independent research. AI assisted with research, analysis and writing. The forecasting method remains proprietary.
