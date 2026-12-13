---
Czas stworzenia: "2026-12-12"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to [[System dyskretny|system dyskretny DLS]] który oblicza sumę wżoną [[Próbkowanie|próbek]] [[Sygnał|sygnału]] wejściowego wskazywanych przez przesuwające się [[Okres i częstotliwość|okno czasowe]]
$$
y[n] = \sum ^M_{m=0} b_{m}x[n-m] \\ M- \text{rząd filtru}
$$
- Składa się on z [[Wzmaczniacz (przetwarzanie sygnałów)|wzmacniaczy]] o mnożniku b połączonymi [[Połączenie równolegle a połączenie szeregowe|równolegle]] z [[Opóźnienie|opóźniaczami]]
- Kolejne pary elementów są połączone równiez równolegke
- [[Filtr aktywny]]
# Właściwości
- Filtr ten jest *przyczynowy* tzn. nie pojawi się [[Odpowiedź systemu na dowolne pobudzenie|odpowiedź]] przed pierwszą próbką.
- Odpowiedź na wymuszenie jest zawsze *skończona* ([[Odpowiedź swoboda a odpowiedź wymuszona]]) 
- Filtr jest [[Przyczynowość i stabilność systemu|stabilny]]
- Filtr ten jest *liniowy*