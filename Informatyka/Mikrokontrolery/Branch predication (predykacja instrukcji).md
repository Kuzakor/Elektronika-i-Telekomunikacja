---
Czas stworzenia: "2026-12-17"
---
#informatyka #mikrokontrolery
# Definicja
- Jest to sposób na [[Mikroprocesor|architekturę programową]] która pozwala unikać klasycznych *skoków* w [[Rozkazy ASM x86|asemblerze]] aby zaimplementować ifa.
- Architektura ta pozwala na dodanie warunku (*predykatu*) przed instrukcją która decyduje czy dany rozkaz zostanie wykonany czy nie.
- Kluczowe w [[EPIC (Explicitlt Parallel Instrucion Computing)]] gdzie jest to potrzebne, bo to kompilator decyduje o wielowątkowości a nie procesor.