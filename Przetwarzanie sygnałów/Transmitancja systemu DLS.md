---
Czas stworzenia: "2026-12-13"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to odpowiednik [[Transmitacja filtra|transmitacji filtrów pasywnych]] dla [[System dyskretny|systemów DLS]]. 
- Jest to stosunek [[Transformata Z|tranformat Z]] [[Odpowiedź systemu na dowolne pobudzenie|odpowiedzi systemu]] oraz [[Sygnał|sygnału]] wejściowego przy *zerowych* warunkach początkowcyh. 
- Ważne: *stosunek TRANFORMAT Z a nie stosunek sygnałów*
$$
H(z) = \frac{Y(z)}{X(z)}
$$
- [[Odpowiedź impulsowa systemu dyskretnego]] to [[Odwrotna tranformata Z|odwrotna tranformata Z]] transmitacji:
$$
h[n] = Z^{-1} \{ H(z)\} 
$$
### Zera i bieguny
- Na podstawie transmitancji można stwierdzić ile [[Zbieżność tranformaty Z (zera i bieguny)|zer i biegunów]] ma dany system.
- W tym celu korzystamy z [[Transformata Z w postaci wielomianu|tranformaty Z w postaci wielomianu]]
- Stopień licznika M
- Stopień mianownika N
	- Jeżeli M = N to system ma M zer i M biegunów
	- Jeżeli M < N to system ma N zer i N biegunów, przy czym N - M zer znajduje się w początku układu wspołrzędnych
	- Jeżeli M > N to system ma M zer i M biegunów, przy czym M - N biegónów znajduje się w początku układu wspołrzędnych.