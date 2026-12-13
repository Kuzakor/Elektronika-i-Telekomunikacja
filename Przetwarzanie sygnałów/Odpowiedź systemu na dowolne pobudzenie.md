---
Czas stworzenia: "2026-12-11"
---
#Przetwarzanie_sygnałów 
# Definicja
- Odpowiedź [[System dyskretny|systemu DLS]] można zapisać następująco za pomocą [[Odpowiedź impulsowa systemu dyskretnego|odpowiedzi impulsowych]] które są opóźnione i przeskalowane.
- [[Delta Kroneckera]]
$$
x[n] = \sum^{\infty}_{k=-\infty} x[k] \delta[n-k]
$$
- Wynika z tego że aby obliczyć odpowiedź wystarczy obliczyć [[Splot|splot]] [[Sygnał|sygnału pobudzenia]] z odpowiedzią impulsową systemy.
$$
y[n] = x[n] * h[n]
$$
- Odpwiedź systemu może być *skończona* lub *nieskończona* (dośc logiczne jaki jest warunek)