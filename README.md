# High-Frequency GDP Forecasting and Macro Tracking

Weekly estimates of real GDP, nominal GDP, and related macroeconomic indicators, compiled into summary workbooks and research reports. Coverage includes growth, inflation, industrial production, consumption, and services.

## Project Contents

- Update weekly and monthly data, summary tables, and historical revision records.
- Compile estimates of real GDP, nominal GDP, the GDP deflator, CPI, PPI, industrial production, and retail sales.
- Refresh charts, prepare weekly reports, and archive each reporting period's workbooks and reports.
- Organize data mapping, formula checks, chart updates, and report generation into reusable automated workflows.

## Historical Backtests

### CPI

Historical year-on-year and month-on-month CPI forecasts are shown below. Blue lines represent actual values; red lines represent model predictions.

![CPI year-on-year backtest, 2019-01-19 to 2026-05-30](assets/cpi-yoy-history.jpg)

*Year-on-year: January 19, 2019 to May 30, 2026.*

![CPI month-on-month backtest, 2018-03-17 to 2026-05-30](assets/cpi-mom-history.jpg)

*Month-on-month: March 17, 2018 to May 30, 2026.*

The July 25 CPI forecast report also records the following rolling backtest results:

| Final forecast series | Valid observations | MAE (percentage points) | RMSE (percentage points) | Correlation |
|---|---:|---:|---:|---:|
| CPI month-on-month | 487 weeks | 0.3005 | 0.4107 | 0.5199 |
| CPI year-on-year | 435 weeks | 0.3324 | 0.4686 | 0.9393 |

The table is taken from the July 25 Weekly CPI Forecast Report. The month-on-month sample covers March 4, 2017 to June 27, 2026. Evaluation uses rolling backtests and includes forecast weeks with available actual reference values. The charts above are historical versions ending May 30 and cover different periods from the table.

### PPI

Full-history results include both month-on-month and year-on-year forecasts. Results for the most recent 104 weeks also show weekly forecast errors.

![Full-history PPI month-on-month and year-on-year backtests](assets/ppi-full-history.jpg)

![Recent 104-week PPI backtests and forecast errors](assets/ppi-recent-104-weeks.jpg)

These results cover the CPI and PPI price modules within the macro tracking project.

## Weekly Report Example

Fourth week of July 2026: reporting period July 20–26, with observations through July 25. The table shows that report's year-on-year estimates for July.

| Indicator | July year-on-year estimate |
|---|---|
| Real GDP | 4.59% |
| Nominal GDP | 6.17% |
| GDP deflator | 1.54% |
| CPI | 0.94% |
| PPI | 3.82% |
| Industrial production | 5.19% |
| Retail sales | 1.31% |
| Services production index | 5.42% |

![July 2026 macroeconomic estimates](assets/weekly-brief.png)

Real GDP is estimated at 4.59%, nominal GDP at 6.17%, and the GDP deflator at 1.54%. Industrial production and services production are estimated at 5.19% and 5.42%, respectively, with retail sales at 1.31%.

CPI is estimated at 0.94% year-on-year and 0.35% month-on-month; PPI at 3.82% year-on-year and -0.47% month-on-month.

[Weekly report summary and estimates](docs/results.md)

## Update Workflow

Source data update → period and definition checks → summary workbook update → chart refresh → weekly report → period archive.

Checks cover missing inputs, formula errors, and chart end dates. Historical revisions are saved with each reporting period's results.

## Data Notes

Figures are model estimates from the fourth-week-of-July 2026 report. Weekly and monthly estimates follow their respective reporting periods, with historical revisions archived alongside each report.

## Public Materials

This repository presents research topics, historical results charts, and summary statistics. Source code, signal formulas, strategy parameters, rebalancing rules, and raw data files are not published here.
