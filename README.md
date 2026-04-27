# Analiza Statystyczna: Transport Przyszłości i Rozkład Cauchy'ego

Projekt badawczy realizowany w języku R, skupiający się na analizie wpływu nowoczesnych form transportu na życie codzienne oraz na teoretycznych aspektach estymacji w rozkładach o "ciężkich ogonach".

##  Część 1: Analiza Statystyczna Danych
[cite_start]Analiza została przeprowadzona na zbiorze danych obejmującym 115 respondentów[cite: 13]. 

### Kluczowe Problemy Badawcze:
* [cite_start]**Zależność EV od miejsca zamieszkania:** Test chi-kwadrat ($p=0.484$) wykazał brak istotnej zależności między posiadaniem auta elektrycznego a lokalizacją (wieś/miasto)[cite: 83, 130].
* [cite_start]**Poziom stresu a płeć:** Ze względu na brak normalności rozkładu zastosowano test Wilcoxona ($p=0.4946$), który nie wykazał różnic w poziomie stresu między kobietami a mężczyznami[cite: 154, 162, 206].
* **Czas dojazdu:** Jednostronny test t-studenta ($p < 0.05$) potwierdził, że średni czas dojazdu jest istotnie statystycznie większy niż 30 minut i wynosi średnio ok. [cite_start]38.6 min[cite: 248, 279].

## Część 2: Symulacja Monte Carlo (Rozkład Cauchy'ego)
[cite_start]Analiza teoretycznego rozkładu $C(5.5, \lambda)$ charakteryzującego się brakiem wartości oczekiwanej i wariancji[cite: 283, 286].

### Zakres symulacji:
* [cite_start]**Zbieżność estymatorów:** Udowodnienie, że mediana jest zbieżnym i asymptotycznie normalnym estymatorem parametru położenia $m$, podczas gdy średnia arytmetyczna jest w tym przypadku niewiarygodna[cite: 397, 398].
* [cite_start]**Informacja Fishera:** Wyznaczenie analityczne i numeryczne informacji Fishera dla parametru skali $\lambda$, która wynosi $I(\lambda) = \frac{n}{2\lambda^2}$[cite: 406, 429].

##  Wykorzystane Narzędzia
* **Język:** R
* [cite_start]**Biblioteki:** `ggplot2` (wizualizacja), `dplyr` (manipulacja danymi), `readxl` (import danych)[cite: 8, 9, 10].

##  Data wykonania
[cite_start]20 kwietnia 2026 r. [cite: 5]
