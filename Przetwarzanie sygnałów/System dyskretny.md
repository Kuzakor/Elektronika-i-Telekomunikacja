---
Czas stworzenia: "2026-12-11"
---
#Przetwarzanie_sygnałów 
# Definicja
- [[System]], w którym przynajmniej jeden [[Sygnał|sygnał]] ma chatakter [[Próbkowanie|dyskretny]]
- [[Funkcja]]
- [[Równanie różnicowe]]
- [[Transformata Z]]
- [[Transmitancja systemu DLS]]
- [[Algebraiczne kryterium stabliności systemów DLS]]
- [[Odpowiedź swoboda a odpowiedź wymuszona]]
- [[Odpowiedź impulsowa systemu dyskretnego]]
- [[Odpowiedź skokowa systemu dyskrentego]]
- [[Odpowiedź systemu na dowolne pobudzenie]]
- [[Krztałtowanie widma przez system liniowy]]
- [[Charakterystyka częstoliwościowa DLS]]
- [[Stan przejściowy a stan ustalony]]
- [[Filtr MA]]
- [[Filtr AR]]
- [[Filtr ARMA]]
- [[Dyferator]]
- [[Akumulator]]
- 
- Podstawowe elementy systemów dyskretnych to:
	- [[Węzeł]]
	- [[Wzmaczniacz (przetwarzanie sygnałów)]]
	- [[Opóźnienie]]
	- [[Sumator]]
	- [[Układ mnożący]]
## Klasyfikacja
- *[[System]] bez pamięci* - Wyjście jest zależne tylko i wyłącnzie od obecnego [[Próbkowanie|próbki]]
- *[[System]] dynamiczy* - odwrotnośc systemu bez pamięci
- *[[System]] przyczynowy/nieprzyczyowy* - taka sama definicja jak  w przypadku sygnałów
- *[[System]] liniowy* - Operacja jest *jednorodna* (skalowanie) i *addytywna* (rozdzielnośc dodawania), podobne do własności [[Transformata FT|transformaty FT]]. Można też powiedzieć że taki [[System]] spełnia zasadę superpozycji.
- *[[System]] stacjonarny* - Wynik zależy tylo i wyłącznie od wartości próbki a nie jej *indeksu*
- *[[System]] niestacjonarny* - Wynik zależey zarówno od wartości próbki jak i jej indeksu
- *[[System]] stabilny* - Opiera się na relacji[[Ograniczenie funkcji|ograniczone]] wejście -> ograniczone wyjście. Inna nazwa: BIBO - Bounded Input Bounded Output
	- [[Przyczynowość i stabilność systemu]]
- *[[System]] nierekerurencyjjny  (nierekursywny)* to taki którego odpowiedź nie zalezy od poprzednich odpowiedzi
- *[[System]] rekurencyjny* - dość oczywiste

### WAŻNE: SYSTEM DLS (LTI) to system który jest
- Dyskretny, Liniowy i Stacjonarny
- Prawie zawsze gdy mówimy o systemach dyskretnych to mówimy o systemach DLS.