---
Czas stworzenia: "2026-12-17"
---
#informatyka #mikrokontrolery
# Definicja
- Jest to architektura [[Mikroprocesor|mikroprocesora]] typu [[RISC (Reduced Instruction Set Computer)]]
- Ma historię bycia bardzo otwartą i niewłasnościową
### [[Rejestr|Rejestry]]
- 128 *!* rejestrów ogólnego przeznaczenia, 32 widoczne dla programu
	- 8 rejestrów globalnych (jeden jest stałą 0)
	- 24 rejestry tworzące *okno rejestrowe* na [[Stos|stos rejestów]]
		- 8 rejestrów wspołdzielone z poprzednim oknem
		- 8 indywidualnych
		- 8 rejestrów wspódzielonych z następnym oknem
	- Kolejne okna się na siebie nakładaja, po wykonaniu funkcji okno jest przesywane w górę i dół stosu rejestrów
