---
Czas stworzenia: "2026-12-13"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to [[Widmo sygnału (dziedzina częstotliwości)|widmo]] [[Tranformata DTFT|DTFT]] [[Odpowiedź impulsowa systemu dyskretnego|odpowiedzi impulosowej]] [[System dyskretny|systemu DLS]]
$$
H(\Omega) = DTFT\{h[n]\}
$$
- W praktyce jest to niepraktycznie, zwłascza jeśli odpowiedż impulsowa jest *nieskończona*. 
- Można obliczyć tą charakteryzstykę korzystając z [[Transmitancja systemu DLS|transmitnacji systemu DLS]] stosując podstawienie z = e^jOmega
- Jest to po prostu wycinek po [[Postać trygonometryczna liczb zespolonych|okręgu]] jednostkowym z transmitacji.
# Wzór
$$
H_{C}(\Omega) = H_{T}(e^{j\Omega}) = H_{T}(z)
$$