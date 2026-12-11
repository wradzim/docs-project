# AI Music Profiler — zakres MVP

**Data analizy:** 11 grudnia 2026  
**Cel MVP:** sprawdzić, czy opis sytuacji, obecnego samopoczucia i pożądanego efektu — z możliwością dopracowania rekomendacji — pomaga znaleźć muzykę, której użytkownik chce słuchać w realnym momencie.

## Decyzja przed zakresem

**Nie buduj jeszcze integracji Spotify.** Spotify Developer Policy wskazuje datę wejścia w życie 7 stycznia 2027 i ograniczenia dotyczące m.in. asystentów AI, odtwarzania kluczowego doświadczenia Spotify oraz analizy Spotify Content. Najpierw trzeba uzyskać potwierdzenie, że planowany przepływ jest dozwolony. Istnienie Web API nie jest zgodą na dowolny przypadek użycia.

Dlatego zakres dzieli się na:

1. **MVP walidacyjne bez integracji** — tanio testuje problem i jakość koncepcji, nie korzysta z danych ani treści Spotify bez uprawnienia.
2. **MVP produktu po zgodzie** — wąski, działający przepływ; uruchamiać go dopiero po weryfikacji zasad, dostępów i sposobu użycia danych.

## Hipotezy i metryki

| Hipoteza | Sposób pomiaru | Wstępny cel testowy |
|---|---|---|
| Deklarowana potrzeba odpowiada realnemu problemowi | Uczestnik opisuje ostatni konkretny przypadek i pokazuje obecny sposób dobierania muzyki | Najpierw zbierz bazowy opis; nie traktuj ogólnej deklaracji jako potwierdzenia |
| Użytkownik potrafi opisać stan i pożądany efekt | Ukończenie opisu bez pomocy, np. „jestem zmęczona, chcę czegoś pogodnego, ale spokojnego” | ≥ 8 z 10 testerów — próg roboczy |
| Korekta poprawia dopasowanie | Czy użytkownik potrafi zmienić wynik komunikatem typu „trochę spokojniej” i ocenia listę jako gotową | Ustal próg przed testem; raportuj także liczbę korekt |
| Lista ogranicza ręczną obsługę telefonu | Test odsłuchu w realnej sytuacji: liczba pominięć, ponownych wyborów i sięgnięć po telefon | Ustal bazę porównawczą; cel „odłożyć telefon” wymaga testu zachowania |
| Użytkownik chce zapisać gotową listę | Kliknięcie prototypowego przycisku „Zapisz jako playlistę” i reakcja na prośbę o autoryzację | Mierz rzeczywiste kliknięcie w teście, nie tylko opinię |

To **progi robocze dla małej próby**, a nie wiarygodne szacunki rynku. Zapisz je przed testem. Projekt nie zakłada obecnie opłat od użytkowników, więc gotowość do zapłaty nie jest metryką MVP; trzeba natomiast oszacować koszty.

## Podstawowy przepływ użytkownika

### Etap A — walidacja bez integracji

1. Użytkownik opisuje sytuację, jak się teraz czuje i jak chce się poczuć, np. „wracam po ciężkim dniu i chcę czegoś pogodnego, ale spokojnego”.
2. Prototyp pokazuje krótką listę demonstracyjną z linkami tylko wtedy, gdy ich użycie jest dozwolone; nie sugeruje integracji ze Spotify, której nie ma.
3. Użytkownik ocenia listę i może doprecyzować ją własnymi słowami, np. „trochę spokojniej”.
4. Prototyp pokazuje opcję „Zapisz jako playlistę”, ale nie zapisuje niczego bez zgody ani faktycznej integracji. Mierzymy, czy użytkownik wybiera tę opcję i jak reaguje na konieczność połączenia konta.
5. Badacz zapisuje ukończenie zadania, czas, liczbę korekt, dopasowanie i — w późniejszym teście odsłuchu — zachowanie w realnej sytuacji.

Może to być formularz i ręcznie obsługiwany „concierge MVP”. Celem nie jest automatyzacja ani udawanie gotowej integracji, tylko sprawdzenie problemu.

### Etap B — produkt po potwierdzeniu zgodności

1. Użytkownik opisuje kontekst, obecne samopoczucie, pożądany efekt i ograniczenia.
2. Aplikacja zwraca krótką listę utworów z linkami do Spotify i prostym uzasadnieniem dopasowania, jeśli taki sposób użycia jest dozwolony.
3. Użytkownik dopracowuje listę naturalnym komunikatem; aplikacja zachowuje wcześniejsze ograniczenia.
4. Użytkownik może słuchać propozycji w Spotify bez łączenia konta z AI Music Profiler.
5. Jeśli użytkownik wybierze „Zapisz jako playlistę”, dopiero wtedy łączy konto i autoryzuje tę czynność — wyłącznie jeśli Spotify dopuści taki przepływ.
6. Odtwarzanie pozostaje w Spotify: AI Music Profiler nie uruchamia muzyki, nie zmienia kolejki i nie modyfikuje istniejących playlist.

Cel czasu do pierwszej wartości: **poniżej 2 minut — hipoteza do testu**.

## Tier 1 — niezbędne

### W walidacji bez integracji

- Jedno pole tekstowe pozwalające opisać sytuację, obecny nastrój i oczekiwany efekt.
- Co najmniej dwa scenariusze do porównania w teście (np. skupienie podczas nauki i spokojna poprawa nastroju); badanie nie wskazało jeszcze, który jest najczęstszy.
- Krótki, jawnie demonstracyjny zestaw propozycji przygotowany bez użycia niedozwolonych danych.
- Możliwość iteracyjnej korekty listy, np. „trochę spokojniej”.
- Prototypowa opcja „Zapisz jako playlistę” do zbadania intencji i obaw związanych z autoryzacją; żadna playlista nie jest faktycznie tworzona w makiecie.
- Pomiar ukończenia, czasu, korekt, dopasowania i zachowania w odsłuchu; bez zbierania zbędnych danych osobowych.
- Informacja, że to prototyp, a nie usługa Spotify.

### W produkcie po uzyskaniu zgody

- Przyjęcie opisu użytkownika i obsługa pustego/niezrozumiałego wejścia.
- Prezentacja krótkiej listy z linkami do Spotify, bez wymagania połączenia konta przy przeglądaniu.
- Iteracyjna korekta w języku naturalnym przed zapisaniem listy.
- Opcjonalne zapisanie playlisty po wyraźnym działaniu użytkownika i autoryzacji — **tylko jeśli** jest dozwolone i wspierane przyznanym dostępem.
- Odtwarzanie w Spotify; bez sterowania nim z AI Music Profiler.
- Podstawowa informacja o prywatności i możliwość odłączenia/usunięcia danych, jeśli aplikacja uzyska dostęp do konta.

## Tier 2 — dopiero po potwierdzeniu wartości

- Rozszerzone łączenie konta lub personalizacja poza jednorazową autoryzacją potrzebną do zapisu playlisty.
- Zapisywanie, ponowne otwieranie i udostępnianie poprzednich rekomendacji.
- Więcej kontekstów: nastrój, ćwiczenia, dojazd, relaks.
- Dłuższa personalizacja na podstawie jawnych preferencji podanych przez użytkownika.
- Długoterminowy model finansowania dopiero po ustaleniu, czy projekt ma pozostać niekomercyjny i jakie są koszty utrzymania.
- Podstawowe analizy lejka: ukończenie pierwszego zadania, ponowne użycie, koszt wygenerowania wyniku.

## Odrzucone na start

- Aplikacja mobilna natywna na wiele platform.
- Zaawansowany profil muzyczny lub wnioskowanie o osobowości/nastroju.
- Analiza historii słuchania, playlist lub innych treści Spotify przez model AI bez potwierdzonego uprawnienia.
- Pełny system rekomendacji dla wszystkich gatunków i sytuacji.
- Feed społecznościowy, obserwowanie znajomych i współtworzenie playlist.
- Chatbot bez ograniczonego celu, voice assistant i sterowanie odtwarzaniem.
- Płatności, plany subskrypcji i system poleceń; projekt obecnie nie zakłada pobierania opłat od użytkowników.
- Panel administracyjny, system ról, rozbudowane raporty i personalizacja marki.

## Kryteria decyzji po teście

- **Kontynuuj wąski test**, jeśli użytkownicy kończą przepływ, wynik oceniają jako użyteczny i wracają w realnej sytuacji.
- **Zmień segment lub przypadek użycia**, jeśli obserwowane realne sytuacje skupiają się na innym kontekście niż te sprawdzone w teście.
- **Nie buduj produktu Spotify**, jeśli nie da się uzyskać jasnej zgody/zgodności dla kluczowej integracji.
- **Zatrzymaj pomysł lub zmień zakres**, jeśli użytkownicy nie używają list w realnych sytuacjach, wynik nie oszczędza czasu albo nie poprawia sposobu, w jaki dobierają muzykę. Dopasuj koszty do niekomercyjnego założenia projektu.
- Podejmując decyzję, oddziel wynik małej próby od pewności co do całego rynku.

## [RISKS]

- **Ryzyko podstawowej wartości:** prototyp może być ciekawy, lecz nie na tyle użyteczny, by użytkownik wracał.
- **Ryzyko platformowe:** bez zgody Spotify kluczowe obietnice produktu mogą być niewykonalne.
- **Ryzyko mylącego testu:** ręczne przygotowanie wyników może zawyżyć jakość, jeśli użytkownik nie wie, że to prototyp. Oznacz demo uczciwie.
- **Ryzyko kosztów AI:** koszt pojedynczego wyniku może być nie do utrzymania w niekomercyjnym projekcie przy częstym użyciu; mierz go przed skalowaniem.
- **Ryzyko danych:** nie zbieraj historii słuchania, danych konta ani wrażliwych wniosków o nastroju bez niezbędności, zgody i zgodnej podstawy.
- **Ryzyko zakresu:** dodawanie kolejnych gatunków i funkcji może ukryć brak trafności w jednym podstawowym scenariuszu.
- **Ryzyko trwałości:** brak opłat od użytkowników nie usuwa kosztów API, modeli i utrzymania; na etapie MVP trzeba je ograniczyć i jasno określić cel projektu.

## Najbliższy krok

Najpierw uzupełnij dokumentację dotychczasowych rozmów (liczba, rekrutacja, pytania), a potem sprawdź rzeczywiste zachowania w ostatnim przypadku dobierania muzyki. Równolegle uzyskaj stanowisko Spotify w sprawie planowanego przypadku użycia. Makietę i test concierge prowadź bez pobierania danych ze Spotify i bez obiecywania faktycznego zapisu playlisty.

**Pytanie kluczowe:** czy użytkownik potrafi dopracować listę do oczekiwanego nastroju, zapisze ją jako playlistę i rzeczywiście posłucha jej bez częstego sięgania po telefon?
