# FP&A Power BI — Synthetic CSV practice data

Four files with **the same column names and basic structures shown in the YouTube screenshots**. All rows are **newly generated synthetic data**, not the original creator's dataset. Numerical results and DAX calculations **will differ from the video**.

## Files
- `data/pnl_daily_2025.csv`: daily P&L transactions, 2025; Revenue positive, expenses negative; dates M/D/YYYY.
- `data/cash_flow_monthly_2025.csv`: 8 cash flow lines per month; 96 rows; 2025.
- `data/payroll_roster_2025.csv`: synthetic employee roster and payroll assumptions.
- `data/balance_sheet_monthly_2025.csv`: wide format, ready for Power Query `Unpivot Other Columns` keeping Month.

## Power BI
1. Home > Get data > Text/CSV, select each file, Transform Data.
2. Check date columns (Date, Month, HireDate, TerminationDate), decimal numeric amount/rates, and whole number IDs. **Select locale English (United States)** for M/D/YYYY if dates are misread.
3. Balance sheet: select Month > Transform > Unpivot Columns > Unpivot Other Columns; rename Attribute to Category and Value to Amount.
4. Close & Apply. Continue the tutorial for calendar, dimensions and measures.

## Financial data design
- P&L expenses are negative; income = sum of revenue and all expense rows.
- Cashflow monthly operating lines reconcile to P&L net income and depreciation, plus changes in working capital.
- Cash flow balances tie to balance sheet cash changes.
- Balance sheet assets = liabilities + equity each month.
- Figures and employees are fictional and for portfolio practice only; no personal information.
- The video may use a slightly different chart of accounts, dataset size or naming, so adjust tutorial DAX when necessary.
