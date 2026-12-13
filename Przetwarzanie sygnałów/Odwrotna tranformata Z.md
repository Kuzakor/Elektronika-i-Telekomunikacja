---
Czas stworzenia: "2026-12-13"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to przekrztałcenie [[Transformata Z|transformaty Z]] spowrotem w [[Próbkowanie|dyskretną]] [[Funkcja|funkcję]] ([[Sygnał]])
- Definiowane jest za pomocą [[Całka Cauchyego|całki cauchyego]] 
- [[Całki krzywoliniowe skierowane po krzywej zamkniętej]]
- Tranformata Z jest zatem odwracalna jeżeli znamy [[Zbieżność tranformaty Z (zera i bieguny)|jej obszar zbieżności]]
# Wzór
- Analityczny
$$
x[n] = Z^{-1}(X(z)) = \frac{1}{2\pi j} \oint_{C}X(z)z^{n-1} dz
$$
- Aby uprościć sobie życie można skorzystać z [[Wzór Taylora|wzoru Taylora]] i rozwinąć tranforamtę w [[Szereg|szereg]]
- [[Silnia]]
$$
X(z) = \sum^{\infty}_{n=0} \frac{X^{(n)}(z^{-1} = 0)}{n!}z^{-n} = x[0] + x[1]z^{-1} + x[2]z^{-2}
+ \dots$$
  - Alternatywnie można też skorzystać z
	  - [[Dzielenie wielomianów]]
	  - Iteracji prostej
	  - Rozbicia na ułamki proste.