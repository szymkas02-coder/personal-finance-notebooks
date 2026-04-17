# Compound Interest: Time, Contributions, and IKE Bonds

*The most important rule of personal finance requires no complex strategies.*

---

## Three Variables, One Outcome

Compound interest depends on three things: **time, starting capital, and monthly contributions**. Most people overestimate the first two and underestimate the third.

Assumptions: 7% annual return (typical for a diversified global portfolio), starting capital 10,000 PLN, monthly contributions of 500 PLN.

---

## 1. Time — The Most Important Variable

[CHART: ps_plot1_time_dependency.png]

| Horizon | Total deposited | Terminal value | Profit share |
|---|---|---|---|
| 10 years | 70,000 PLN | 107,000 PLN | 35% |
| 20 years | 130,000 PLN | 273,000 PLN | 52% |
| 30 years | 190,000 PLN | 567,000 PLN | **67%** |
| 40 years | 250,000 PLN | 1,243,000 PLN | **80%** |

After 30 years, 67% of the terminal value is investment gain — not deposited capital. After 40 years: 80%. This is precisely where compound interest "explodes" — in the final decade.

The portfolio after 30 years is **5.3× larger** than after 10 years, even though only 2.7× more capital was deposited. The difference is made by time, not by additional deposits.

---

## 2. Starting Capital — Important, But Less Than You Think

[CHART: ps_plot2_initial_capital.png]

| Starting capital | Value after 30 years |
|---|---|
| 0 PLN | 534,000 PLN |
| 10,000 PLN | 567,000 PLN |
| 25,000 PLN | 617,000 PLN |
| 50,000 PLN | 693,000 PLN |
| 100,000 PLN | 846,000 PLN |

The difference between starting with 0 PLN and starting with 50,000 PLN after 30 years is 159,000 PLN. That sounds like a lot. But 500 PLN/month over 30 years is 180,000 PLN of deposited capital — and yields over 534,000 PLN in total value even with zero starting capital.

**Conclusion:** if you don't have a large starting capital — that is not a reason to wait. Regular contributions do more of the work.

---

## 3. Monthly Contributions — The Greatest Lever

[CHART: ps_plot3_monthly_heatmap.png]

| Monthly contribution | Value after 30 years |
|---|---|
| 0 PLN | 76,000 PLN |
| 200 PLN | 303,000 PLN |
| 500 PLN | 567,000 PLN |
| 1,000 PLN | 1,057,000 PLN |
| 2,000 PLN | 2,038,000 PLN |

Increasing contributions from 0 to 500 PLN/month adds **491,000 PLN** to the final result. Increasing starting capital from 0 to 50,000 PLN adds 159,000 PLN.

The heatmap makes this even clearer: at a short horizon (5–10 years), starting capital matters more. At a long horizon (25–40 years), monthly contributions dominate.

---

## 4. IKE Account and Belka Tax

[CHART: ps_plot4_rate_and_tax.png]

Belka (19% tax on investment gains) reduces the effective return. For a portfolio with 7% gross return after 30 years:

- **IKE (no Belka):** 567,000 PLN
- **Regular account + Belka at end:** ~500,000 PLN
- **Difference: ~67,000 PLN** — just from the tax exemption

An IKE (Individual Retirement Account in Poland) is not limited to bonds — you can hold ETFs in it. 2025 annual contribution limit: approximately 24,000 PLN.

---

## 5. IKE Treasury Bonds

[CHART: ps_plot5_ike_bonds.png]

Through an IKE account you can buy Polish retail Treasury bonds — and pay no Belka tax at redemption.

| Bond | After 30 years (start 10k + 500/month) |
|---|---|
| 1Y ROR 5.00% | ~350,000 PLN |
| 10Y EDO 6.00%+inflation | ~430,000 PLN |

Bonds do not beat ETFs at high gross returns — but they carry **no market risk**. As the safe component of a portfolio, especially EDO in an inflationary environment, they make sense.

---

## Three Conclusions

1. **Start early** — a portfolio after 40 years is 11× larger than after 20, even though only 2× more was deposited
2. **Contribute regularly** — 200 PLN/month over 30 years adds more than a one-time 10,000 PLN deposit
3. **Use an IKE** — 67,000 PLN of extra gain purely from Belka tax exemption, with no change in strategy

---

*Code: `procent_skladany_obligacje.ipynb` | Parametric simulation | Not investment advice.*
