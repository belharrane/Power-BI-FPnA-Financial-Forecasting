# Power BI FP&A | Financial Forecasting

An interactive financial planning and analysis portfolio project integrating 2025 historical financial data with a five-year forecast (2026–2030).

## Objectives
- Integrate profit and loss, cash flow, balance sheet and payroll data.
- Model profitability, workforce, liquidity, debt and working capital.
- Evaluate financial sensitivity through 13 What-If parameters and 12 scenario tests.

## Tools and methodology
Power BI Desktop, Power Query, DAX and TMDL. Four synthetic CSV files are transformed into a relational model with a calendar and financial dimensions. Monthly forecasts feed annual reporting and integrated financial statements. End-of-period headcount is calculated separately from monthly payroll aggregation.

## Dashboard pages
1. Actuals — historical financial statements.
2. Analysis — operating expenses, payroll and workforce.
3. P&L Forecast — revenue, expenses, earnings and headcount.
4. Cash Flow and Debt — liquidity, debt schedule and balance sheet.
5. Forecast Validation — hidden technical control page.

## Base case versus combined stress case
Figures in millions of dollars, rounded; flows are cumulative for 2026–2030 and balances are as of December 2030.

| Metric | Base case | Stress case |
|---|---:|---:|
| Revenue | 244.22 | 204.85 |
| EBITDA | 116.09 | 64.04 |
| Net income | 91.99 | 46.66 |
| Operating cash flow | 92.20 | 46.86 |
| Ending cash | 111.43 | 66.13 |
| Ending debt | 0.90 | 1.41 |

Displayed annual balance sheet checks were zero in both cases. These are illustrative model outputs, not real company performance or an independent audit.

## Base case assumptions
Revenue growth 12%; COGS growth 12%; Opex growth 10%; salary growth 4%; headcount growth 8%; tax 20%; depreciation 5 years; new debt $2M; interest 8%; debt term 8 years; Capex change -20%; AR 8%; AP 8%.

## Repository structure
- `data/` — four synthetic CSV files and their original data README.
- `powerbi/` — final PBIX model, if redistribution is permitted.
- `scripts/` — historical TMDL development and correction scripts; not a standalone final model.
- `screenshots/` — five report pages and data model view.
- `documentation/` — French technical report and English portfolio summary.

## Getting started
Open the PBIX in Power BI Desktop. Update CSV source paths in Power Query if needed, refresh the data, and restore the base case assumptions above. Review the Forecast Validation page before testing scenarios. Do not apply historical TMDL scripts indiscriminately to the final model.

## Data and attribution
The four CSV datasets contain fictional practice data, not the original tutorial dataset. This educational project follows Jacek Polewski (ChallengeJP), *How to Build a Financial Planning and Analysis Dashboard in Microsoft Power BI*, with implementation corrections, scenario testing and documentation. No affiliation or endorsement is implied. Verify redistribution permissions before publishing third-party materials.

## Dashboard previews

### 1. Historical Financial Statements
![Actuals](screenshots/01_Actuals.png)

### 2. Operating Expenses and Payroll Analysis
![Analysis](screenshots/02_Analysis.png)

### 3. Profit and Loss Forecast (2026–2030)
![P&L Forecast](screenshots/03_PL_Forecast.png)

### 4. Cash Flow, Debt and Balance Sheet Forecast
![Cash Flow and Debt](screenshots/04_Cash_Flow_and_Debt.png)

### 5. Financial Model Validation
![Forecast Validation](screenshots/05_Forecast_Validation.png)

### 6. Power BI Data Model
![Data Model](screenshots/06_Data_Model.jpg)
