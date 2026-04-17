# Procent składany: czas, dopłaty i obligacje IKE

*Najważniejsza zasada finansów osobistych nie wymaga żadnych skomplikowanych strategii.*

---

## Trzy zmienne, jeden wynik

Procent składany zależy od trzech rzeczy: **czasu, kwoty startowej i miesięcznych dopłat**. Większość ludzi przecenia dwie pierwsze i niedocenia trzeciej.

Założenia: stopa zwrotu 7%/rok (typowe dla zdywersyfikowanego portfela globalnego), kapitał startowy 10 000 PLN, dopłaty 500 PLN/miesiąc.

---

## 1. Czas — najważniejsza zmienna

[WYKRES: ps_plot1_time_dependency.png]

| Horyzont | Wpłacono łącznie | Wartość końcowa | Udział zysku |
|---|---|---|---|
| 10 lat | 70 000 PLN | 107 000 PLN | 35% |
| 20 lat | 130 000 PLN | 273 000 PLN | 52% |
| 30 lat | 190 000 PLN | 567 000 PLN | **67%** |
| 40 lat | 250 000 PLN | 1 243 000 PLN | **80%** |

Po 30 latach 67% końcowej wartości to zysk z odsetek — nie wpłacony kapitał. Po 40 latach: 80%. Właśnie tu "eksploduje" procent składany — w ostatniej dekadzie.

Portfel po 30 latach jest **5.3× większy** niż po 10 latach, mimo że wpłacono tylko 2.7× więcej. Różnicę robi czas, nie dodatkowy kapitał.

---

## 2. Kwota startowa — ważna, ale mniej niż myślisz

[WYKRES: ps_plot2_initial_capital.png]

| Kwota startowa | Wartość po 30 latach |
|---|---|
| 0 PLN | 534 000 PLN |
| 10 000 PLN | 567 000 PLN |
| 25 000 PLN | 617 000 PLN |
| 50 000 PLN | 693 000 PLN |
| 100 000 PLN | 846 000 PLN |

Różnica między startem z 0 PLN a startem z 50 000 PLN po 30 latach: 159 000 PLN. Brzmi dużo. Ale 500 PLN/miesiąc przez 30 lat to 180 000 PLN wpłaconego kapitału — i daje łącznie ponad 534 000 PLN nawet bez grosza startowego.

**Wniosek:** jeśli nie masz dużego kapitału startowego — to nie jest powód żeby nie zaczynać. Regularne dopłaty robią większą robotę.

---

## 3. Miesięczne dopłaty — największa dźwignia

[WYKRES: ps_plot3_monthly_heatmap.png]

| Dopłata/mies. | Wartość po 30 latach |
|---|---|
| 0 PLN | 76 000 PLN |
| 200 PLN | 303 000 PLN |
| 500 PLN | 567 000 PLN |
| 1 000 PLN | 1 057 000 PLN |
| 2 000 PLN | 2 038 000 PLN |

Zwiększenie dopłaty z 0 do 500 PLN/miesiąc dodaje **491 000 PLN** do końcowego wyniku. Zwiększenie kapitału startowego z 0 do 50 000 PLN — 159 000 PLN.

Heatmapa pokazuje to jeszcze wyraźniej: przy krótkim horyzoncie (5–10 lat) kwota startowa ma duże znaczenie. Przy długim (25–40 lat) miesięczna dopłata dominuje.

---

## 4. IKE i podatek Belka

[WYKRES: ps_plot4_rate_and_tax.png]

Belka (19% od zysku) obniża efektywny zwrot. Dla portfela z 7% brutto po 30 latach:

- **IKE (bez Belki):** 567 000 PLN
- **Zwykłe konto + Belka na końcu:** ok. 500 000 PLN
- **Różnica: ~67 000 PLN** — samo zwolnienie podatkowe

IKE to nie tylko obligacje — możesz na nim trzymać ETF-y. Limit roczny 2025: ok. 24 000 PLN.

---

## 5. IKE Obligacje Skarbowe

[WYKRES: ps_plot5_ike_bonds.png]

Na IKE możesz kupować obligacje detaliczne Skarbu Państwa — i nie płacić Belki przy wykupie.

| Obligacja | Po 30 latach (start 10k + 500/mies.) |
|---|---|
| 1Y ROR 5.00% | ~350 000 PLN |
| 10Y EDO 6.00%+inf | ~430 000 PLN |

Obligacje nie biją ETF przy wysokich zwrotach brutto — ale są **wolne od ryzyka rynkowego**. Jako bezpieczna część portfela, szczególnie EDO w środowisku inflacyjnym, mają sens.

---

## Trzy wnioski

1. **Zacznij wcześnie** — portfel po 40 latach jest 11× większy niż po 20, mimo że wpłacono tylko 2× więcej
2. **Dopłacaj regularnie** — 200 PLN/miesiąc po 30 latach robi więcej niż 10 000 PLN wpłacone jednorazowo
3. **Użyj IKE** — 67 000 PLN zysku tylko z tytułu zwolnienia z Belki, bez żadnej zmiany strategii

---

*Kod: `procent_skladany_obligacje.ipynb` | Symulacja parametryczna | Nie jest to porada inwestycyjna.*
