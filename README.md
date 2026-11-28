# Fund NAV Calculator

## Problem
Mutual funds publish a NAV (Net Asset Value) per unit every day.
This project shows how that number is calculated from a fund's
holdings, cash, receivables and accrued expenses.

## What I Built
An Excel model with three sheets:
- **Holdings**: securities, quantity, price, market value
- **NAV**: total assets, total liabilities, net assets, NAV per unit
- **NAV History**: 10-day NAV trend with a chart

Formula: NAV per unit = (Total Assets - Total Liabilities) / Units Outstanding

## Tools Used
Microsoft Excel (formulas, cross-sheet links, charts)

## How It Works
1. Market value of each security = quantity x price
2. Total assets = securities + cash + dividend receivable
3. Total liabilities = management, audit and custodian fees payable
4. Net assets = total assets - total liabilities
5. NAV per unit = net assets / units outstanding

## Assumptions & Risks
- All data is synthetic; no real fund or company data is used
- Prices are assumed to be closing prices on the valuation date
- Accruals (receivables and fees payable) are entered manually
- A control check on the NAV sheet confirms the arithmetic

## What I Learned
- NAV is the price of one unit of a mutual fund. It is calculated by
  subtracting liabilities from assets and dividing by the number of units.
- Accrued expenses like management and audit fees reduce the NAV even
  before they are paid, so they must be recorded every day.
- A control check helps catch errors early, which is important in
  fund accounting where accuracy matters.

