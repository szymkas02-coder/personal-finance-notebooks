# TER: The Silent Fee That Devours Your Savings

*2% per year sounds harmless. After 30 years it can mean losing half your portfolio.*

---

## What Is TER?

TER (Total Expense Ratio) is the annual management fee of an ETF or mutual fund, expressed as a percentage of assets. You do not pay it by wire transfer — it is deducted daily from the unit value, invisible on your account statement.

The problem lies in compound interest. A fee charged on a growing portfolio grows with it. After 30 years the effect is devastating.

---

## The Mathematics of TER

```
value(t) = capital × (1 + gross_return − TER)^t
```

One small change in the base of the exponent, compounded over decades.

[CHART: ter_plot1_equity_curves.png]

| Gross | TER | After 30 years | Loss vs TER=0% | Net CAGR |
|---|---|---|---|---|
| 7% | 0.00% | 76,123 PLN | — | 7.00% |
| 7% | 0.20% | 69,760 PLN | −6,363 PLN | 6.80% |
| 7% | 0.40% | 63,904 PLN | −12,219 PLN | 6.60% |
| 7% | 1.00% | 48,450 PLN | −27,673 PLN | 5.98% |
| 7% | **2.00%** | **32,434 PLN** | **−43,689 PLN** | 4.95% |
| 10% | 2.00% | 97,469 PLN | −77,451 PLN | 7.93% |

TER of 2% at a 7% gross return means losing **57% of potential gains**. Not 2% per year of capital. 57% of gains after 30 years.

---

## Cumulative Loss in PLN

[CHART: ter_plot2_loss_over_time.png]

In the first years the difference is barely noticeable — a few hundred PLN. After 15 years: a few thousand. After 30 years: tens of thousands. Compound interest amplifies every difference exponentially.

---

## Heatmap: What Percentage of Your Portfolio Vanishes?

[CHART: ter_plot3_heatmap.png]

Each cell: the percentage of terminal portfolio value consumed by TER, as a function of gross return and fee level.

- **TER 0.20%** (iShares Core MSCI World, Vanguard): 5–8% of terminal value — acceptable
- **TER 0.50%** (some lower-cost funds): 12–18% — noticeable
- **TER 1–2%** (actively managed funds, most Polish TFI mutual funds): 25–57% of terminal value — devastating

---

## Practical Conclusions

**The difference between a 0.2% ETF and a 2.0% fund** at 7% gross over 30 years is **37,326 PLN per every 10,000 PLN invested** — without any additional contributions. With regular contributions this difference grows even faster.

TER should be the first criterion when selecting an investment product, not the last.

---

*Code: `TER_analysis.ipynb` | Parametric simulation | Not investment advice.*
