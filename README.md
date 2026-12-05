# 🦠 Gram-Survivor: Szalka Petriego

Zręcznościowa gra survival 2,5D (widok izometryczny) w stylu **Frutiger Aero**, osadzona na szalce Petriego.
Jako bakteria zbierasz glukozę, dzielisz się, wybierasz plazmidy i przetrwasz kolejne pasaże:
strefy antybiotyków, bakteriofagi, makrofagi i barwienie metodą Grama.

> Jeden plik `index.html`, czysty HTML5 Canvas, bez zależności. Działa offline, także na telefonie.

https://nonahex-4.github.io/gram-surviror/

<img width="1464" height="880" alt="image" src="https://github.com/user-attachments/assets/6a7d28f8-c3cf-47bc-8923-891e373bf217" />

## ▶️ Uruchomienie

1. Pobierz `index.html`.
2. Otwórz go w przeglądarce (Chrome, Firefox, Edge, Safari).
3. Wybierz szczep i graj.

## 🎮 Sterowanie

| Akcja | Komputer | Telefon |
|---|---|---|
| Ruch | `W` `A` `S` `D` / strzałki | joystick po lewej |
| Umiejętność szczepu | `Spacja` | przycisk ✦ |
| Cięcie CRISPR-Cas (infekcja fagowa) | `E` | przycisk **E** |
| Pauza | `P` / `Esc` | przycisk **II** |
| Pełny ekran | – | przycisk ⛶ |

Atak jest automatyczny (najbliższy wróg), a glukoza przyciąga się i zbiera z niewielkiej odległości.
Wybór szczepu i plazmidu: klik lub klawisze `1`–`3`.

## 🧫 Szczepy

| Szczep | Typ | Umiejętność |
|---|---|---|
| *Staphylococcus aureus* | ziarniak Gram-dodatni | gruba mureina, tarcza ze zgrubiałej ściany komórkowej |
| *Escherichia coli* | pałeczka Gram-ujemna | chemotaksja (unik), szok endotoksyczny LPS po lizie komórki |
| *Pseudomonas aeruginosa* | pałeczka Gram-ujemna | biofilm (quorum sensing), słabsze działanie antybiotyków |

## ⚔️ Mechaniki

- **Podziały komórkowe:** glukoza prowadzi do podziału, a po nim wybierasz plazmid.
- **Plazmidy i mutacje:** beta-laktamaza, otoczka śluzowa, pompa efflux, szybsze rzęski,
  CRISPR-Cas, chemoreceptory, enzymy litystyczne, wielostrzał i inne.
- **Antybiotyki:** krążki dyfuzyjne (penicylina, wankomycyna, cyprofloksacyna) tworzą rosnące strefy zahamowania.
  W strefie MIC obrażenia są największe, a zbieranie glukozy jest zablokowane.
- **Bakteriofagi:** po trafieniu masz kilka sekund na wycięcie wirusa (CRISPR-Cas), zanim dojdzie do lizy.
- **Makrofagi i neutrofile:** pościg za graczem, makrofagi są wolne, wytrzymałe i spowalniają.
- **Barwienie metodą Grama (co 4. pasaż):** fiolet krystaliczny, płyn Lugola, alkohol, safranina.
  Szczepy Gram-dodatnie i Gram-ujemne reagują inaczej. Schowaj się w biofilmie, żeby nie zostać wybarwionym.

## 🛠️ Technologie

- HTML5 Canvas 2D z własnym rzutem izometrycznym
- Czysty JavaScript, bez bibliotek i bez kroku budowania
- Sterowanie dotykowe (Pointer Events) i Fullscreen API

## ⚠️ Zastrzeżenie

Gram-Survivor: Szalka Petriego to projekt rozrywkowo-edukacyjny i **nie jest w pełni zgodny z wiedzą naukową**.
Mechaniki są uproszczone i przerysowane na potrzeby rozgrywki, np. bakterie „strzelają”,
antybiotyki działają w strefach wzorowanych na teście Kirby-Bauera, a plazmid zdobywa się po każdym podziale.
Gra nie nadaje się jako materiał do nauki na egzamin ani do podejmowania decyzji medycznych.
Rzetelną wiedzę znajdziesz w podręcznikach mikrobiologii.

## 📄 Licencja

Dodaj wybraną licencję (np. MIT) w pliku `LICENSE`.
