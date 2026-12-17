---
Czas stworzenia: "2026-11-11"
---
#architektury_systemy 
# Definicja
- Rejestr to [[Rodzaje pamięci|pamięć]] szybkiego dostępu zawarta w samym procesorze. 
- Najczęściej są postaci 32-[[bit]]
- Specjalnym rejestrem jest tak zwany [[Rejestr flagowy]] którego bity przechowują informacje o wyniku ostatniej operacji
- Tworzone z [[Przerzutnik|przerzutników]]
# Rejestry (32b)
### Powszechnego stosowania
- EAX/AX/RAX - obliczenia arytemtyczna
- EBX/BX/RAX - pamięć
- ECX/CX/RCX - licznik
- EDX/DX/RDX - I/O
### Indeksowe
- EDI - indeks celu
- ESI - indeks źródła, operacja na łańcuchach bajtów
### Wskaznikowe
- EBP - wskaźnik bazowy
- ESP - wskaźnik [[Stos|stosu]]
### Rozkazów
- EIP - wskaźnik instrukcji
### [[Zarządzenie pamięcią operacyjna (SO)|Segmentowe]]
- CS - rejestr segmentu kodu [[Rozkazy ASM x86|programu]]
- DS - rejestr segmentu danych
- ES, FS, GS - rejestry pomocnicze na dane
- SS - rejestr segmenu [[Stos|stosu]]
### Inne
- R8-R15