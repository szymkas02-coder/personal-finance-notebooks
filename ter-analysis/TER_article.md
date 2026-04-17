# TER: cicha opłata, która pożera twoje oszczędności

*2% rocznie brzmi niegroźnie. Po 30 latach może oznaczać utratę połowy portfela.*

---

## Co to jest TER?

TER (Total Expense Ratio) to roczna opłata za zarządzanie ETF lub funduszem, wyrażona jako procent aktywów. Nie płacisz jej przelewem — jest odejmowana codziennie od wartości jednostki, niewidoczna na wyciągu.

Problem tkwi w procentu składanym. Opłata pobierana od rosnącego portfela rośnie razem z nim. Po 30 latach efekt jest druzgocący.

---

## Matematyka TER

```
wartość(t) = kapitał × (1 + gross_return − TER)^t
```

Jedna mała zmiana w podstawie potęgowania, powielana przez dekady.

[WYKRES: ter_plot1_equity_curves.png]

| Gross | TER | Po 30 latach | Strata vs TER=0% | CAGR netto |
|---|---|---|---|---|
| 7% | 0.00% | 76 123 PLN | — | 7.00% |
| 7% | 0.20% | 69 760 PLN | -6 363 PLN | 6.80% |
| 7% | 0.40% | 63 904 PLN | -12 219 PLN | 6.60% |
| 7% | 1.00% | 48 450 PLN | -27 673 PLN | 5.98% |
| 7% | **2.00%** | **32 434 PLN** | **-43 689 PLN** | 4.95% |
| 10% | 2.00% | 97 469 PLN | -77 451 PLN | 7.93% |

TER 2% przy zwrocie 7% — tracisz **57% potencjalnego zysku**. Nie 2% rocznie z kapitału. 57% zysku po 30 latach.

---

## Skumulowana strata w PLN

[WYKRES: ter_plot2_loss_over_time.png]

W pierwszych latach różnica jest niezauważalna — kilkaset złotych. Po 15 latach: kilka tysięcy. Po 30 latach: dziesiątki tysięcy. Procent składany amplifikuje każdą różnicę wykładniczo.

---

## Heatmapa: ile % portfela znika?

[WYKRES: ter_plot3_heatmap.png]

Każda komórka: procent końcowej wartości portfela pochłoniętej przez TER, zależnie od stopy zwrotu i poziomu opłaty.

- **TER 0.20%** (iShares Core MSCI World, Vanguard): 5–8% końcowej wartości — akceptowalne
- **TER 0.50%** (część tanich funduszy): 12–18% — zauważalne
- **TER 1–2%** (aktywne fundusze, większość polskich TFI): 25–57% końcowej wartości — katastrofalne

---

## Praktyczne wnioski

**Różnica między ETF 0.2% a funduszem 2.0%** przy gross 7% po 30 latach to **37 326 PLN** na każde 10 000 PLN startowe — bez dopłat. Z regularnymi dopłatami ta różnica rośnie jeszcze szybciej.

TER to pierwsze kryterium wyboru produktu inwestycyjnego, nie ostatnie.

---

*Kod: `TER_analysis.ipynb` | Symulacja parametryczna | Nie jest to porada inwestycyjna.*
