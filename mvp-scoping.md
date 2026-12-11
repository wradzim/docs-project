# AI Music Profiler — zakres MVP

**Data analizy:** 11 grudnia 2026  
**Cel MVP:** sprawdzić, czy opis potrzeby własnymi słowami pomaga szybciej znaleźć muzykę, która rzeczywiście pasuje do danej sytuacji.

## Decyzja przed zakresem

**Nie buduj jeszcze integracji Spotify.** Spotify Developer Policy wskazuje datę wejścia w życie 7 stycznia 2027 i ograniczenia dotyczące m.in. asystentów AI, odtwarzania kluczowego doświadczenia Spotify oraz analizy Spotify Content. Najpierw trzeba uzyskać potwierdzenie, że planowany przepływ jest dozwolony. Istnienie Web API nie jest zgodą na dowolny przypadek użycia.

Dlatego zakres dzieli się na:

1. **MVP walidacyjne bez integracji** — tanio testuje problem i jakość koncepcji, nie korzysta z danych ani treści Spotify bez uprawnienia.
2. **MVP produktu po zgodzie** — wąski, działający przepływ; uruchamiać go dopiero po weryfikacji zasad, dostępów i sposobu użycia danych.

## Hipotezy i metryki

| Hipoteza | Sposób pomiaru | Wstępny cel testowy |
|---|---|---|
| Użytkownik potrafi opisać potrzebę własnymi słowami | Odsetek osób, które kończą pierwszy przepływ bez pomocy | ≥ 8 z 10 testerów |
| Wynik skraca szukanie muzyki | Czas od wpisania opisu do wybrania utworu, porównany z obecnym sposobem użytkownika | Mediana krótsza o co najmniej 30% |
| Rekomendacje są trafne | Ocena użytkownika po odsłuchu/przejrzeniu propozycji | ≥ 7/10 dla większości testerów |
| Użytkownik wraca | Ponowne użycie w ciągu 7 dni w realnej sytuacji | ≥ 4 z 10 testerów |
| Użytkownik zapłaci | Konkretna decyzja po pokazaniu ceny/pilotażu, nie sama deklaracja | Ustalić próg przed testem; brak danych o cenie |

To **progi robocze dla małej próby**, a nie wiarygodne szacunki rynku. Zapisz je przed testem, aby uniknąć dopasowywania kryteriów do wyniku.

## Podstawowy przepływ użytkownika

### Etap A — walidacja bez integracji

1. Użytkownik wpisuje sytuację, np. „spokojna muzyka do nauki, bez wokalu”.
2. Prototyp pokazuje przykładowy wynik demonstracyjny przygotowany z danych, których użycie jest dozwolone. Nie sugeruje, że propozycje pochodzą ze Spotify.
3. Użytkownik ocenia trafność i może doprecyzować oczekiwania.
4. Badacz zapisuje czas, ocenę i to, czy użytkownik wrócił do testu.

Może to być formularz i ręcznie obsługiwany „concierge MVP”. Celem nie jest automatyzacja ani udawanie gotowej integracji, tylko sprawdzenie problemu.

### Etap B — produkt po potwierdzeniu zgodności

1. Użytkownik wpisuje własny opis.
2. Aplikacja zwraca krótką listę utworów z prostym uzasadnieniem dopasowania.
3. Użytkownik wybiera wynik lub doprecyzowuje go jednym krótkim komunikatem.
4. Jeśli Spotify zatwierdzi taki przypadek użycia i przyznane uprawnienia na to pozwolą, użytkownik otwiera lub zapisuje wybraną playlistę.

Cel czasu do pierwszej wartości: **poniżej 2 minut — hipoteza do testu**.

## Tier 1 — niezbędne

### W walidacji bez integracji

- Jedno pole tekstowe na potrzebę muzyczną.
- Jeden wąski przypadek użycia na start, np. muzyka bez wokalu do nauki.
- Krótki, jawnie demonstracyjny zestaw propozycji przygotowany bez użycia niedozwolonych danych.
- Prosta ocena dopasowania i pytanie, co należałoby zmienić.
- Pomiar czasu, ukończeń, trafności i powrotów; bez zbierania zbędnych danych osobowych.
- Informacja, że to prototyp, a nie usługa Spotify.

### W produkcie po uzyskaniu zgody

- Przyjęcie opisu użytkownika i obsługa pustego/niezrozumiałego wejścia.
- Jednoznaczna prezentacja krótkiej listy rekomendacji.
- Jedna metoda korekty wyniku, np. „mniej energii” lub „bez wokalu”.
- Przejście do odsłuchu lub zapis playlisty **tylko jeśli** jest dozwolone i wspierane przyznanym dostępem.
- Podstawowa informacja o prywatności i możliwość odłączenia/usunięcia danych, jeśli aplikacja uzyska dostęp do konta.

## Tier 2 — dopiero po potwierdzeniu wartości

- Logowanie/autoryzacja Spotify, jeżeli jest niezbędna i dopuszczona.
- Zapisywanie, ponowne otwieranie i udostępnianie poprzednich rekomendacji.
- Więcej kontekstów: nastrój, ćwiczenia, dojazd, relaks.
- Dłuższa personalizacja na podstawie jawnych preferencji podanych przez użytkownika.
- Test płatnego planu po udowodnieniu powrotów i gotowości do zapłaty.
- Podstawowe analizy lejka: ukończenie pierwszego zadania, ponowne użycie, koszt wygenerowania wyniku.

## Odrzucone na start

- Aplikacja mobilna natywna na wiele platform.
- Zaawansowany profil muzyczny lub wnioskowanie o osobowości/nastroju.
- Analiza historii słuchania, playlist lub innych treści Spotify przez model AI bez potwierdzonego uprawnienia.
- Pełny system rekomendacji dla wszystkich gatunków i sytuacji.
- Feed społecznościowy, obserwowanie znajomych i współtworzenie playlist.
- Chatbot bez ograniczonego celu, voice assistant i sterowanie odtwarzaniem.
- Płatności, plany subskrypcji i system poleceń przed sprawdzeniem powrotów i gotowości do zapłaty.
- Panel administracyjny, system ról, rozbudowane raporty i personalizacja marki.

## Kryteria decyzji po teście

- **Kontynuuj wąski test**, jeśli użytkownicy kończą przepływ, wynik oceniają jako użyteczny i wracają w realnej sytuacji.
- **Zmień segment lub przypadek użycia**, jeśli zainteresowanie jest, ale wskazany kontekst różni się od „muzyki do nauki”.
- **Nie buduj produktu Spotify**, jeśli nie da się uzyskać jasnej zgody/zgodności dla kluczowej integracji.
- **Zatrzymaj pomysł lub zmień model**, jeśli użytkownicy nie wracają, wynik nie oszczędza czasu albo brak zachowań wskazujących na gotowość do zapłaty.
- Podejmując decyzję, oddziel wynik małej próby od pewności co do całego rynku.

## [RISKS]

- **Ryzyko podstawowej wartości:** prototyp może być ciekawy, lecz nie na tyle użyteczny, by użytkownik wracał.
- **Ryzyko platformowe:** bez zgody Spotify kluczowe obietnice produktu mogą być niewykonalne.
- **Ryzyko mylącego testu:** ręczne przygotowanie wyników może zawyżyć jakość, jeśli użytkownik nie wie, że to prototyp. Oznacz demo uczciwie.
- **Ryzyko kosztów AI:** koszt pojedynczego wyniku może być nieopłacalny przy niskiej cenie i częstym użyciu; mierz go przed skalowaniem.
- **Ryzyko danych:** nie zbieraj historii słuchania, danych konta ani wrażliwych wniosków o nastroju bez niezbędności, zgody i zgodnej podstawy.
- **Ryzyko zakresu:** dodawanie kolejnych gatunków i funkcji może ukryć brak trafności w jednym podstawowym scenariuszu.
- **Ryzyko monetyzacji:** nie wiadomo, czy prywatny użytkownik zapłaci za funkcję, której podobną wersję ma w swoim serwisie muzycznym.

## Najbliższy krok

Najpierw uzyskaj stanowisko Spotify w sprawie planowanego przypadku użycia. Równolegle można przeprowadzić rozmowy i prosty test concierge bez integracji, bez pobierania danych ze Spotify i bez obiecywania zapisu playlisty.

**Pytanie kluczowe:** czy po jednym udanym użyciu tester sam wróci po kolejną rekomendację — i co musiałoby się wydarzyć, żeby za nią zapłacił?
