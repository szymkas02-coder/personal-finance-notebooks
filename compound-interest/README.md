# Compound Interest — Time, Contributions, and IKE Bonds

## Overview

This project provides a parametric simulation of compound interest to build quantitative intuitions about the three core variables: **time**, **starting capital**, and **monthly contributions**. The key insight is that most people overestimate the importance of starting capital and underestimate the power of regular contributions and time. A supplementary section models returns from Polish IKE (Individual Retirement Account) bonds.

## Key Findings

At a 7% annual return with a 10,000 PLN start and 500 PLN/month contributions:

- After **10 years**: 107,000 PLN total value; only 35% is compound gains
- After **30 years**: 567,000 PLN; **67%** is gains, not deposited capital
- After **40 years**: 1,243,000 PLN; **80%** is gains

The portfolio after 30 years is 5.3× larger than after 10 years, despite depositing only 2.7× more capital — the difference is entirely time. Monthly contributions have the greatest leverage: increasing from 500 to 1,000 PLN/month nearly doubles the 30-year terminal value from 567,000 to 1,057,000 PLN.

## Data & Methodology

Pure parametric simulation — no external market data required. The notebook sweeps across a grid of time horizons, starting capitals, and monthly contribution amounts to produce equity curves and heatmaps. IKE bond modeling uses Polish government retail bond parameters.

## Files

- `procent_skladany_obligacje.ipynb` — simulation notebook with equity curves, heatmaps, and IKE bond analysis
- `procent_skladany_article.md` — written article explaining the findings
