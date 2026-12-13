---
Czas stworzenia: "2026-11-19"
---
#Przetwarzanie_sygnałów 
# Definicja
- Prezycja [[Kwantyzacja|kwantyzacji]] może nie odzwierciedlać faktycznej jakości konwersji. 
- Test *ENOB* określa to dokładniej
# Wzór
- Standard [[Standardy w sieci telekomunikacyjnej|IEEE 1241-2010]]
- [[Logarytm]]
$$
ENOB = 0,5\log_{2}(SINAD) -0,5 \log_{2}(1,5)-\log_{2}\left( \frac{A}{V} \right)
$$
- V pełen zakres napięć wejściowych badanego konwertera
- A [[Napięcie]] międzyszczytowe sinusoidalnego sygnału wejściowego
- [[Moc sygnału do szumu kwantyzacji|SINAD]]