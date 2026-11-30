# Personal Income & Expense Tracker (Excel)

A structured Excel workbook for tracking monthly income and categorized expenses across a full 12-month calendar year ('Jan'–Dec'), calculating Year-to-Date (YTD) totals, and monitoring monthly and cumulative **Savings/Deficit** against a configurable monthly savings target.

## Workbook Structure

- **Index**: Overview and navigation guide explaining how to enter monthly income and expenses, how YTD rollups update automatically, and how monthly savings compare against the savings target.
- **Personal Income-Expense Tracker**: Main tracker sheet containing:
  - **Monthly Savings Target** ('D3')
  - **Income_Tracker Table**: Monthly entries ('Jan'–'Dec') and automatic 'Year-To-Date' totals across **Salary**, **Rental Income**, **Dividend, Stock Gain**, and **Freelancing**, plus a dynamic total row.
  - **Expense_tracker Table**: Monthly entries ('Jan'–'Dec') and automatic 'Year-To-Date' totals organized across **Housing** (*Mortgage or Rent*, *Phone*, *Electricity*, *Gas*, *Other Maintenance*), **Food** (*Groceries*, *Dining Out*), and **Transportation** (*Fuel Expenses*, *Bus/Train/Taxi/Flight*, *Vehicle Maintenance*), plus a dynamic total row.
  - **Savings/Deficit Summary Row**: Calculates monthly and YTD net cash flow ('Total Income - Total Expenses').

## Key Formulas & Excel Features

- **Structured Table References**: Uses Excel tables ('Income_Tracker' and 'Expense_tracker') for clean, readable formulas and consistent 'Jan'–'Dec' + 'Year-To-Date' columns.
