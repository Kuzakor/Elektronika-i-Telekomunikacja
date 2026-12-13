---
Czas stworzenia: "2026-12-12"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to odpowiednik [[Transformata Laplaca|transformaty laplaca]] dla [[Sygnał|sygnałów]] [[Próbkowanie|dyskretnych]]
- Pozwala to na rozwiązywanie [[Metoda operatorowa|metodą operatorową]] [[Równania rózniczkowe|równań rożniczkowych]] dla [[System dyskretny|systemów DLS]]
- Za pomocą tej trasnformacji jest definiowane
	- [[Transmitancja systemu DLS]]
	- [[Algebraiczne kryterium stabliności systemów DLS]]
- [[Liczby zespolone]]
- [[Funkcja zespolona]]
- [[Jednostronne przekrztałcenie Z]]
- [[Zbieżność tranformaty Z (zera i bieguny)]]
- [[Transformata Z w postaci wielomianu]]
- [[Szereg]]
- [[Odwrotna tranformata Z]]
# Wzór
$$
X(z) = \sum^{\infty}_{n=-\infty} x[n]z^{-n} \\ z\in \mathrm{Im}
$$
# Dla podstawowych sygnałów
- [[Moduł liczby zespolonej]]
- [[Delta Diraca]]
$$
\delta[n] \Leftrightarrow 1
$$
- [[Jedynka Heavisidea (skok jednostkowy)]]
$$
u[n] \Leftrightarrow \frac{z}{z-1} \ |z| > 1
$$
- [[Funkcja wykładniczna|Sygnał wykładniczny]]
$$
a^n u[n] = \frac{z}{z-a} \ |z| > |a|
$$
- [[Funkcje trygonometryczne]] / [[Postać trygonometryczna liczb zespolonych]]
- [[Jednostka urojona (i)]]
- [[Pulsacja unormowana (Omega)]]
$$
e^{j \Omega_{0}n} = \cos(\Omega_{0}n) + j\sin(\Omega_{0}n) \Leftrightarrow \frac{z}{z-e^{j\Omega_{0}}} = \frac{z^{-1}\sin(\Omega_{0})}{1-2z^{-1} \cos(\Omega_{0} ) + z^{-2}} \ |z| > 1
$$
- [[Transformata Z dla impulsu prostokątnego]] 
# Właściwości (po przecinku obszar [[Zbieżność tranformaty Z (zera i bieguny)|zbieżności]])
### Liniowosć
### Przesunięcie w czasie
- Opóżnnienie sygnału o jedną próbkę skutukuje więc przemnożeniem transformaty przez 1/z, stąd takie oznaczanie na [[Opóźnienie|opóźniaczach]].
$$
x[n-n_{0}] \Leftrightarrow z^{-n_{0}} X(z), \ R, \text{ ewentualie z początkiem układu wspołrzędnych lub bez}
$$
### Odwrócenie osi czasu
$$
x[-n] \Leftrightarrow X(z^{-1}), \ R^{-1} 
$$
### Ekspancja w dziedzinie czasu o k
$$
x_{{(k)}} [n] = x[r];\ n =rk \Leftrightarrow X(z^k), \ R^{1/k}
$$
### [[Sprzężenie liczby zespolonej]]
$$
x^*[n] \Leftrightarrow X^*(z^*), \ R
$$
### [[Splot]]
$$
x_{1}[n] * x_{2}[n] \Leftrightarrow X_{1}(z) \cdot X_{2}(z), \ \text{Conajmniej wspólny obszar obu ROC}
$$
### Iloczyn
- [[Całka Cauchyego]]
- [[Całka]]
$$
x[n] \cdot y[n] \Leftrightarrow \frac{1}{2\pi j} \oint_{C} X(v)Y\left( \frac{z}{v}\right)v^{-1}dv, \ |z| > R_{1}R_{2}
$$
### Pierwsza różnica wstecz ([[Pochodna]])
$$
x[n] -x[n-1] \Leftrightarrow (1-z^{-1}) X(z), \ \text{Conajmniej obszar wspólny R i |z| > 0}
$$
### Akumulanta
$$
\sum^n_{k=-\infty}x[k] \Leftrightarrow \frac{1}{1-z^{-1}}X(z), \ \text{Conajmniej obszar wspołny R i |z| > 1}
$$
### [[Różniczki|Różniczkowanie]] w [[Dziedzina|dziedzinie]] z
$$
nx[n] \Leftrightarrow -z \frac{dX(z)}{dz}
$$
### Twierdzenie o wartości początkowej
- Jeżeli sygnał jest prawostronny i istnieje watość x[0] to jest ona równa
- [[Granica]]
- *Identycznie jak przy tranformacie laplaca.*
$$
x[0] = \lim_{ z \to \infty } X(z)
$$
### Twiedzenie o wartości końcowej
- Jeżeli sygnał jest prawostronny i istnienie wartośc końcowa to
- *Podobnie do transformaty laplaca ale dalikatnie innaczej*
$$
\lim_{ n \to \infty } x[n] = \lim_{ z \to 1 }(z-1) X(z)  
$$
### [[Wartość średnia sygnału]] [[Okresowość funkcji|okresowego]]
- W przypadku sygnałów okresowych nie istnieje wartość końcowa ale tym samym wzorem można policzyć wartość średnią sygnału.
$$
x_{śr} = \lim_{ z \to 1 } (z-1) X(z)
$$
### Suma próbek
- Suma [[Próbkowanie|próbek]] sygnału jest równa tranformacie Z w punkcie Z = 1

# Uwagi
- Różne sygnały mogą mieć *taką samą tranformatę!* ale mieć *różne* [[Zbieżność tranformaty Z (zera i bieguny)|obszary zbieżnosći]]
- Wynika z tego że unikatową reprezentajcą sygnału jest tranformata i *ROC* a nie sama tranformata!