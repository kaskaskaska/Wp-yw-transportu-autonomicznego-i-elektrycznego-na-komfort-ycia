# Analiza Statystyczna: Transport Przyszłości i Rozkład Cauchy'ego

Projekt badawczy realizowany w języku R, skupiający się na analizie wpływu nowoczesnych form transportu na życie codzienne oraz na teoretycznych aspektach estymacji w rozkładach o "ciężkich ogonach".

##  Część 1: Analiza Statystyczna Danych
Analiza została przeprowadzona na zbiorze danych obejmującym 115 respondentów. 

### Kluczowe Problemy Badawcze:
* **Zależność EV od miejsca zamieszkania:** Test chi-kwadrat ($p=0.484$) wykazał brak istotnej zależności między posiadaniem auta elektrycznego a lokalizacją (wieś/miasto).
* **Poziom stresu a płeć:** Ze względu na brak normalności rozkładu zastosowano test Wilcoxona ($p=0.4946$), który nie wykazał różnic w poziomie stresu między kobietami a mężczyznami.
* **Czas dojazdu:** Jednostronny test t-studenta ($p < 0.05$) potwierdził, że średni czas dojazdu jest istotnie statystycznie większy niż 30 minut i wynosi średnio ok. 38.6 min.

## Część 2: Symulacja Monte Carlo (Rozkład Cauchy'ego)
Analiza teoretycznego rozkładu $C(5.5, \lambda)$ charakteryzującego się brakiem wartości oczekiwanej i wariancji.

### Zakres symulacji:
* **Zbieżność estymatorów:** Udowodnienie, że mediana jest zbieżnym i asymptotycznie normalnym estymatorem parametru położenia $m$, podczas gdy średnia arytmetyczna jest w tym przypadku niewiarygodna.
* **Informacja Fishera:** Wyznaczenie analityczne i numeryczne informacji Fishera dla parametru skali $\lambda$, która wynosi $I(\lambda) = \frac{n}{2\lambda^2}$.

##  Wykorzystane Narzędzia
* **Język:** R
* **Biblioteki:** `ggplot2` (wizualizacja), `dplyr` (manipulacja danymi), `readxl` (import danych).

##  Data wykonania
20 kwietnia 2026 r. 
