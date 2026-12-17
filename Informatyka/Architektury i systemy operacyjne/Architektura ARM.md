---
Czas stworzenia: "2026-11-11"
---
#informatyka #architektury_systemy
# Definicja
- Architektura ARM charakteruzuje się niskim poborem mocy jak na [[Moc]] obliczeniową
- Skrót to Advanced [[RISC (Reduced Instruction Set Computer)]] Machine.
- 32-biotwy [[Barrel shifter]]
- Wydajne i indkesowane [[Rodzaje adresowania|tryby adresowania]]
- NIE ma [[Branch predication (predykacja instrukcji)]]
# Różnice
- Rozkazy na architekturze ARM w typowyh przypadkach zawierają 3 argumenty a nie 2 jak w x86.
```asm
ADD R1, R2, R3
```
- Posiada specjalne *przedrostki* które wykonują się tylko jeśli dany warunek jest prawdziwy (sprawdza [[Rejestr flagowy]])
```
EQADD R1, R2, R3 ;Wykona się tylko jeśli ZF = 1
```
### Przedrostki
- EQ - Equal
- NE - Not Equal
- HS/CS - Unsigned higher or same
- LO/CC - Unsigned lower
- GE - Greater or equal
- LT - Lower
- GT - Greater
- AL - Always