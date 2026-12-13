---
Czas stworzenia: "2026-12-11"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to [[Funkcja|równanie matematyczne]] opisujące [[System dyskretny|system dyskretny]] rzędu M o [[Sygnał|sygnale wejściowym]] x[n] i wyjściowym y[n].
$$
y[n] = f(y[n-1], y[n-2],\dots ,y[n-N], x[n],x[n-1], x[n-M], n)
$$
- Jeżeli f(x) to f.liniowa to zamienia nam sieto na sumę
$$
y[n] = -\sum^N_{i=1}a_{i}[n]y[n-i] + \sum^{M}_{j=0} b_{j}[n]x[n-j]
$$
- Co nazywane jest *Równaniem różnicowym*
- Jeżeli współczynniki a i  b nie zależą od czasu to jest to [[System]] *liniowy i stacjonarny*
- [[Odpowiedź swoboda a odpowiedź wymuszona]]