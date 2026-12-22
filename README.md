# Loan Calculator CLI

## Overview

The Loan Calculator is a Python command-line application for exploring how interest rates, repayment terms, and extra payments affect the cost of a loan. It uses only the Python standard library.

## Problem Statement

A monthly payment does not tell you how much a loan will cost overall. Two offers can have similar monthly payments but different repayment terms and total interest. The calculator shows those trade-offs side by side and breaks down how each payment changes the remaining balance.

**Key Features**

- Calculate fixed monthly payments and see how each payment splits between interest and principal.
- Compare two or three offers for the same principal and identify the lowest-interest option.
- Compare flat-rate and reducing-balance interest and estimate the reducing-balance rate that gives the same payment.
- Estimate the largest loan a monthly budget can support or the time needed to repay a given principal.

**Repayment Scenarios**

- See how much time and interest a fixed extra monthly payment could save.
- Estimate the settlement amount and interest saved after a selected payment.
- View a text chart of the remaining balance, export the full schedule as CSV, or save named scenarios for later comparison.

## Getting Started

Install Python 3.10 or later. From the repository root, run:

```bash
cd loan_app
python3 main.py
```

Choose **1** for a new loan, then enter the principal, annual interest rate as a percentage, and term in months or years. The app prints a summary and the first 12 months of the schedule, then offers the full export and repayment options. Choose **0** from the main menu to exit.

## Architecture & Design Decisions

- `main.py` launches the interactive menu or the unit tests. `cli.py` validates input and renders summaries, tables, and charts.
- `models.py` defines the loan data structure and input bounds. `calculations.py` handles the financial math without terminal or file I/O.
- `storage.py` writes files to the current working directory. `loan_summaries.txt` is appended to for new calculations and direct offer comparisons; `loan_schedule.csv` is written on export; `loan_scenarios.json` stores named loan inputs.

**Reducing-Balance Calculations**

For principal `P`, term `n` in months, and monthly rate `r` (annual percentage rate divided by 1,200), the fixed payment is `P × r / (1 − (1 + r)^−n)`. At zero interest, the payment is simply `P / n`.

- For a monthly budget `M`, the maximum principal is `M × (1 − (1 + r)^−n) / r`, or `M × n` at zero interest.
- To find the term for a fixed payment `M`, round `−ln(1 − P × r / M) / ln(1 + r)` up to the next whole month. This requires `M > P × r`. At zero interest, round `P / M` up instead.

## Current Status

The interactive calculator and local file exports are implemented. The unit tests cover loan payments, schedule rounding, zero-interest loans, flat rates, affordability, extra payments, and early settlement.

Run the suite from the repository's `loan_app` directory:

```bash
python3 main.py --test
```

## Why This Project Exists

This project makes loan calculations easier to inspect and demonstrates how to separate financial logic, terminal interaction, and file storage in a testable Python application.
