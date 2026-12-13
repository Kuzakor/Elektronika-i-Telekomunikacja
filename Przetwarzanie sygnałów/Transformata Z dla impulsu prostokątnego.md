---
Czas stworzenia: "2026-12-13"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jeżeli zdefniujemy [[Sygnał|sygnał prostokątny]] jako [[Funkcja|funkcję]] [[Próbkowanie|dyskretną]] postaci
$$
x[n] = \begin{cases}
1; \ n \in [K, L] \\ 0; n \notin [K,L]
\end{cases}
$$
- To [[Transformata Z|tranformata Z]] takiego sygnału wygląda następująco
$$
X(z) = \sum^\infty_{n = -\infty}x[n] z^{-n} = z^{-{K}} + z^{-K-1} + \dots + z^{-L} = \frac{{z^{-K} - z^{-L-1}}}{1-z^{-1}}
$$
- Natomiast jeżeli zdefiniujemy sygnał prostokątny jako różnica dwóch [[Jedynka Heavisidea (skok jednostkowy)|skoków jednostkowych]]
$$
x[n] = u[n-K] - u[n - (L+1)]
$$
- To tranformata Z takiego sygnału wygląda następująco
$$
X(z) = z^{-K}\frac{1-z^{-(L-L +1)}}{1-z^{-1}}
$$
- Gdzie *K* to początek impulsu a *L-K+1* to jego długość