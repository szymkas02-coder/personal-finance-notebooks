# TER Analysis — How Fund Fees Silently Eat Your Savings

## Overview

TER (Total Expense Ratio) is the annual management fee of an ETF or mutual fund, expressed as a percentage of assets. It is deducted daily from the unit value — invisible on your account statement. This project quantifies exactly how much damage TER causes over a long investment horizon using parametric simulation and compound interest mathematics.

## Key Findings

The terminal wealth formula is: `value(t) = capital × (1 + gross_return − TER)^t`

At a gross return of 7% over 30 years with 10,000 PLN starting capital:

| TER | Terminal Value | Loss vs. TER=0% | Net CAGR |
|---|---|---|---|
| 0.00% | 76,123 PLN | — | 7.00% |
| 0.20% | 69,760 PLN | −6,363 PLN | 6.80% |
| 1.00% | 48,450 PLN | −27,673 PLN | 5.98% |
| 2.00% | 32,434 PLN | −43,689 PLN | 4.95% |

A TER of 2% (common in actively managed Polish mutual funds) at a 7% gross return means losing **57% of potential gains** — not 2% per year of capital, but 57% of the terminal portfolio value after 30 years. The difference between a low-cost ETF (TER 0.20%) and a high-cost active fund (TER 2.00%) is 37,326 PLN per every 10,000 PLN invested, without any additional contributions.

## Methodology

Parametric simulation sweeping across a grid of gross returns (4%–12%) and TER levels (0%–2.5%), producing equity curves, cumulative loss curves, and a heatmap of the percentage of terminal portfolio value consumed by fees.

## Files

- `TER_analysis.ipynb` — simulation notebook with all charts and tables
- `TER_article.md` — written article summarizing the analysis
