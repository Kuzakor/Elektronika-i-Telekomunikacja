---
Czas stworzenia: "2026-12-12"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to [[System dyskretny|system dyskretny]] którego wynikową [[Próbkowanie|próbką]] jest suma próbki sygnału wejściowego i ważona suma poprzednich wyników (wagi zależą od specifiki [[Filtr aktywny|filtru]])
- Składa się z [[Wzmaczniacz (przetwarzanie sygnałów)|wzmacniaczy]] oraz [[Opóźnienie|układów opóżniających]] połączyonych odwrotnie niż w przypadku [[Filtr MA|filtru MA]] 
- [[Połączenie równolegle a połączenie szeregowe]]
# Wzór i przykład
$$
y[n] = x[n]
 - \sum^N_{k=1} a_{k}y[n-k]$$
$$
   y[n] = x[n] + 0,3y[n-1] + 0,25y[n-2] + 0,2y[n-3]
$$
# Właśc iwości
- Filtr ten jest *przyczynowy*
- [[Odpowiedź systemu na dowolne pobudzenie|Odpowiedź]] tego systemu na *skończone pobudzenie* jest zwykle *nieskończone* gdyż wynik zależy od poprzednich wyników tego filtra.
- Filtr ten może być [[Przyczynowość i stabilność systemu|niestabilny]]!
- Filtr ten jest *liniowy*