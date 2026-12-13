---
Czas stworzenia: "2026-10-06"
---
#Przetwarzanie_sygnałów 
# Definicja
- Jest to sposób na przedstawienie [[Sygnał|sygnału]] za pomocą sumy wyskalowanych [[Jedynka Heavisidea (skok jednostkowy)|jedynek heavisidea]]
# Przykład
$$
x[n]  = 4,3,5,7,1
$$
$$
n = 0,1,2,3,4,5
$$
$$
x[n] = 4[u] -u[n-1] + 2u[n-2] +2u[n-3]-6u[n-4]-u[n-5]
$$