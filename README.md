# Projekty analityczne w języku R

Repozytorium zawiera trzy skrypty w języku **R** opierające się na statystyce opisowej, testowaniu hipotez, analizie danych jakościowych oraz regresji liniowej.

## Struktura repozytorium
* `styl_zycia` - model regresji liniowej, diagnostyka, predykcja i analiza korelacji dla poziomu cholesterolu.
* `wydajnosc` - analiza czasu ładowania aplikacji mobilnej, czasu pracy baterii oraz weryfikacja hipotez statystycznych.
* `zachowania_i_preferencje` - badanie zależności między aktywnością fizyczną a jakością snu oraz test zgodności dla preferencji wakacyjnych.

## 1. Analiza wpływu stylu życia na poziom cholesterolu.

**Cel analizy:** określenie wpływu wieku, aktywności fizycznej, BMI oraz palenia wyrobów tytoniowych na poziom cholesterolu całkowitego.

**Metody i narzędzia:** wielokrotna regresja liniowa (`lm()`), współczynnik VIF (`car`), analiza reszt i wykresy diagnostyczne, test Shapiro-Wilka dla reszt, predykcja z 95% przedziałami ufności dla profili porównawczych oraz macierz korelacji (`corrplot`, `ggplot2`).

**Wnioski:** Wszystkie zmienne okazały się istotne statystycznie, a model wyjaśnia ok. **54%** zmienności poziomu cholesterolu (R^2 = 0,54).
  * Niskie wartości VIF (ok. `1,02–1,05`) wskazują na brak istotnej współliniowości między predyktorami.
  * Przy ustalonych pozostałych cechach (wiek 45 lat, aktywność 3, BMI 27) przewidywany poziom cholesterolu jest wyższy u osoby palącej (ok. `276,72 mg/dL`) niż u osoby niepalącej (ok. `261,40 mg/dL`) – różnica wynosi ok. `15,32 mg/dL`.


## 2. Analiza czasu ładowania aplikacji i wydajności baterii.

**Cel analizy:** ocena czasu ładowania aplikacji mobilnej (35 obserwacji) oraz weryfikacja deklarowanego przez producenta czasu pracy baterii (600 min, 12 obserwacji).

**Metody i narzędzia:** testy normalności (Shapiro-Wilka, Lillieforsa), 99% przedziały ufności (dla średniej, wariancji i odchylenia standardowego), test t-Studenta (wbudowany `t.test()` oraz autorska funkcja `t_test_manual` obsługująca warianty `two.sided`, `greater` i `less`), wizualizacje w `ggplot2`.

**Wnioski:**
  * Czas ładowania aplikacji nie wykazuje istotnego odchylenia od rozkładu normalnego w obu testach (p > 0,05), a 99% przedział ufności dla średniej to ok. `[1179,12; 1209,34] ms`.
  * W teście lewostronnym dla czasu pracy baterii odrzucono hipotezę zerową na rzecz hipotezy o krótszym czasie pracy niż deklarowane 600 min.


## 3. Analiza statystyczna snu i preferencji wakacyjnych.

**Cel analizy:** badanie zależności między poziomem aktywności fizycznej a subiektywną jakością snu (250 obserwacji) oraz sprawdzenie zgodności rozkładu preferowanych kierunków wakacyjnych (500 obserwacji) z założonym rozkładem teoretycznym (`30%`, `30%`, `20%`, `20%`).

**Metody i narzędzia:** tabele kontyngencji, test niezależności chi-kwadrat, test zgodności chi-kwadrat, wykresy słupkowe (`ggplot2`) oraz wykresy mozaikowe (`vcd`).

**Wnioski:**
  * W badaniu aktywności fizycznej i jakości snu nie znaleziono podstaw do stwierdzenia zależności między tymi cechami (p = 0,929 > 0,05).
  * Rozkład wyborów kierunków wakacyjnych istotnie odbiega od założonego rozkładu teoretycznego (30% Morze, 30% Góry, 20% Mazury, 20% Zagranica) (p < 0,05).


## Wymagane pakiety R
`ggplot2`, `gridExtra`, `nortest`, `vcd`, `car`, `corrplot`





