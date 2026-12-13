---
Czas stworzenia: "2026-11-21"
---
#Przetwarzanie_sygnałów 
# Definicja
- Zawinięcie [[Próbkowanie|dyskretnego]] [[Sygnał|sygnału]] w czasie lub zawinięcie [[Transformata DFT|dyskretnego]] [[Widmo sygnału (dziedzina częstotliwości)|widma]] skraca go.
- Decymacja to zachowanie tylko co którejś próbki.
- Operacje dulane woboec siebie
- Sprowadza się do to dodawania wartości próbek do siebie
# Wzór
$$
N \to \text{ilośc próbek oryginalnego sygnału} \\
K \to \text{ilość próbek skróconego sygnału} \\
M \in Z= \frac{N}{K} \\
$$
### Zawinięcie
$$
x_{N}[n] = x_{K}[n] + x_{K}[n+K] + x_{K}[n+2K] + \dots \\ \text{M razy}
$$
### Decymacja
- Dość łopatologiczne - usuwamy wszystko po za M-tą próbką licząć od początku

## Dualność: [[Transformata DFT]]
$$
x_{N}[n] \Leftrightarrow X_{N}[k] \\
--- \text{decymacja w czasie} --- \\
x_{K}[n] \Leftrightarrow \frac{1}{M}(X_{N}[k] +X_{N}[k+K] + \dots)
$$
$$
x_{N}[n] \Leftrightarrow X_{N}[k] \\
--- \text{zawinięcie w czasie} --- \\
x_{K}[n] \Leftrightarrow decymacja(X_{N}[K])
$$
$$

$$