---
Czas stworzenia: "2026-12-08"
---
#fizyka #obwody 
# Definicja
- Dioda półprzewodnikowa jest [[Elementy liniowe inercyjne|elementem liniowym]], który przepuszcza [[Natężęnie|prąd]] *tylko w jedną stronę (z pewnym wyjątkiem)
- Inżynierskim przybliżeniem na diodzie półprzewodnikowej odkłada się około ~0.7V
- W kierunku zaporowym pod odpowiendio dużym [[[Napięcie|napięciem]] dioda się *przebija* czyli zaczyna przewodzić również w drugą stronę. W tym kierunku jest to zależnośc [[Rezystor|liniowa]] ([[Prawo Ohma]])
- W kierunku zaporowym przybliżac za pomocą rezystora z [[Źrodło napięciowe|źródłem napięciowym o ujmenym napięciu]]
- [[Model małosygnałowy diody połprzewodnikowej]]
# Wzór
- Prąd w kierunku przwodzenia
- [[Funkcja wykładniczna]]
- Dla temperatury pokojowej V_t ~ 25mV
- Najlepiej to obliczać *metodą iteracyjną zaczynając od 0,7V*
$$
I_{d} = I_{s}\exp\left( \frac{V_{T}}{V_{D}} \right)
$$