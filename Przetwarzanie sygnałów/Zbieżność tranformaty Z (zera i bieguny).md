---
Czas stworzenia: "2026-12-13"
---
#Przetwarzanie_sygnałów 
# Definicja
- [[Transformata Z]] jest [[Zbieżność szeregu|zbieżna]] jeżeli jest [[Suma bezwględna sygnału|bezględnie sumowalna]] tzn.
- [[Moduł liczby zespolonej]]
$$
\sum^{\infty}_{n = -\infty} |x[n]z^{-n}| < \infty
$$
- Zbiór wartości [[Liczby zespolone|liczby zespolonej]] z dla którego tranformata jest zbieżna nazywany jest *obszarem zbieżności*.
- *Zera tranformaty Z* to punkty w których tranformata się zeruje
$$
X(z_{0}) = 0
$$
- *Bieguny tranformaty Z* to punkty w których tranformata jest nieokreślona
$$
|X(z_{p})| = \infty
$$
- Znając bieguny tranformaty można oszacować *obszar zbieżności* tranformaty gdyż na pewno w ich okolicy nie jest zbieżna.
#### Przykład [[Jedynka Heavisidea (skok jednostkowy)|skoku jednostkowego]]
- Zbieżny dla |z| > 1 więc jest zbieżny po za okręgiem jednostkowym na [[Płaszczyzna zespolona|płaszczyźnie zespolonej]] 
- Posiada pojedyncze *zero* równe 0
- Posiada pojedynczy *biegun* równy 1

# Obszar zbieżności
- [[Transformata Z w postaci wielomianu]]
#### Obszar zbieżności wymiernej tranformaty Z sygnału o *skończonym czasie trwania*
- [[Sygnał]] przyczynowy - *ROC* to cała płaszczyzna zespolona oprócz zera
- Sygnał lewostronny - *ROC* to cała płaszczyzna za wyjątekiem z [[Granica|zmierzającego do nieskończoności]]
- Sygnał dwustronny - *ROC* to cała płaszczyzna bez 0 i nieskończoności.
#### Obszar zbieżności wymiernej tranformaty Z sygnału o *nieskończonym czasie trwania*
- Sygnał przyczynowy - *ROC* to obszar 
$$
|z| > R^+
$$
- Sygnał lewostronny - *ROC* to obszar
$$
|z| < R^-
$$
- Sygnał dwustronny - *ROC* to obszar
$$
R^+ < |z| < R^-
$$
### Obliczanie dla sygnałów przyczynowych
- Sygnał skończony - cały obszar za wyjątkiem początku układu wspołrzędnych
- Sygnał nieskończony - korzystająć z 
	- [[Kryterium dAlemberta]]
	- [[Kryterium Cauchyego]]
### Uwagi
- *ROC NIE ZAWIERA BIEGUNÓW*
- ROC prawostronnego ciągu rozciąga się na zewnątrz *najbardziej zewnętrzengo bieguna do nieskończoności*
- ROC lewostronnego ciągu rozciąga się do *wewnątrz od najbadziej wewnętrznego bieguna do zera*
- ROC dwustronny jest *pierściemiem między węwnętrznymi i zewnętrznymi biegunami* ale nie zawiera biegunów.