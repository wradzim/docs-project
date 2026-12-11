# AI Music Profiler — ICP i persona

**Data analizy:** 11 grudnia 2026  
**Etap:** hipoteza do sprawdzenia w rozmowach z użytkownikami

## ICP w trzech zdaniach

**Hipoteza ICP:** głównym odbiorcą jest osoba w wieku około 18–35 lat, która regularnie korzysta ze Spotify podczas nauki lub pracy i często dobiera muzykę do nastroju albo zadania. Nie zna dokładnych nazw utworów, gatunków ani playlist, ale umie opisać pożądany efekt, np. „spokojnie, bez wokalu, żeby skupić się na nauce”. To użytkownik indywidualny, a nie firma; jego budżet na dodatkową aplikację jest nieznany i prawdopodobnie ograniczony.

## Karta ICP

| Pole | Opis |
|---|---|
| **Kto** | Studentka lub student, ewentualnie młody pracownik wiedzy, który słucha Spotify kilka razy w tygodniu podczas nauki lub skupionej pracy. |
| **Cel** | Szybko znaleźć muzykę odpowiadającą konkretnemu nastrojowi lub sytuacji, bez konieczności znania nazw wykonawców i gatunków. |
| **Ból** | Trudno przełożyć ogólne odczucie („potrzebuję spokoju i koncentracji”) na skuteczne wyszukiwanie muzyki. |
| **Obecne rozwiązania** | Wyszukiwanie słów kluczowych, wybór gotowej playlisty, korzystanie z rekomendacji Spotify, pytanie znajomych lub wielokrotne pomijanie utworów. To hipotezy — trzeba zapytać rozmówców o ostatni przypadek. |
| **Kryterium wyboru** | Szybki rezultat, który rzeczywiście pasuje; mało konfiguracji; możliwość poprawienia rekomendacji, jeśli pierwsza próba nie trafi. |
| **Płatnik** | Sam użytkownik. Gotowość do zapłaty niepotwierdzona. |

## Persona robocza: „Maja przed sesją”

**Persona jest przykładem do badań, nie wynikiem wywiadu.**

Maja jest studentką i używa Spotify podczas nauki w bibliotece. Włącza muzykę, kiedy trudno jej się skupić, ale nie chce słyszeć tekstu. Nie zna nazw konkretnych artystów ani podgatunków, które mogłyby jej pomóc. Zaczyna od wyszukania „muzyka do nauki”, trafia na wiele playlist o różnym charakterze i traci czas na sprawdzanie, czy któraś jej odpowiada.

### Konkretna sytuacja użycia

1. Maja siada do nauki i zauważa, że łatwo się rozprasza.
2. Potrzebuje spokojnej muzyki bez wokalu, która nie będzie zbyt monotonna.
3. Wpisuje opis własnymi słowami, zamiast wymyślać nazwę gatunku.
4. Otrzymuje krótką listę propozycji z prostym wyjaśnieniem dopasowania.
5. Odrzuca nietrafiony utwór lub doprecyzowuje: „mniej ambientu, trochę żywiej”.
6. Jeśli platforma na to pozwala, przechodzi do słuchania lub zapisuje wynik w Spotify.

**Pożądany rezultat:** w kilka minut znaleźć muzykę, przy której Maja zaczyna naukę, zamiast dalej przeszukiwać katalog.

## Mapa problemów — wstępne priorytety

Skala **Impact × Confidence × Ease**, każdy wymiar 1–10. Impact = ważność problemu, Confidence = pewność oparta na danych (na razie niska), Ease = łatwość przetestowania rozwiązania. Wyniki są hipotezami do ponownej oceny po wywiadach.

| Problem | Wyzwalacz | Obecne obejście | Możliwa wartość | I | C | E | Wynik | Eksperyment |
|---|---|---|---|---:|---:|---:|---:|---|
| Trudno zamienić opis nastroju w konkretne wyszukiwane hasła | „Chcę czegoś spokojnego, ale nie smutnego” | Wpisywanie kilku haseł, próby różnych playlist | Krótsze szukanie; zmierzyć minuty do wyboru utworu | 7 | 2 | 8 | 112 | Prototyp opisu → ręcznie przygotowana lista |
| Trudno znaleźć muzykę bez wokalu do skupienia | Nauka lub praca wymagająca koncentracji | Wyszukiwanie „instrumental”, „focus”, „study” | Mniej przerw i pomijania utworów; ocena użytkownika | 6 | 2 | 8 | 96 | Test porównawczy z obecnym sposobem użytkownika |
| Pierwsza playlista nie pasuje do gustu | Po kilku pierwszych utworach | Pomijanie, ręczna zmiana playlisty | Szybsze doprecyzowanie rekomendacji | 6 | 2 | 7 | 84 | Klikalne doprecyzowanie „więcej/mniej…” |
| Nieznajomość gatunków i wykonawców utrudnia odkrywanie | Użytkownik wie, jaki efekt chce uzyskać | Prośba o rekomendacje, gotowe playlisty | Odkrywanie nowej muzyki bez znajomości terminów | 5 | 2 | 7 | 70 | Wywiad i test użyteczności |
| Niechęć do łączenia konta z kolejną aplikacją | Pierwsze uruchomienie | Zostanie w Spotify | Brak logowania może poprawić aktywację | 5 | 3 | 7 | 105 | Makieta przepływu z i bez autoryzacji |

Wyniki są użyteczne wyłącznie do ustawienia kolejności testów. **Pewność pozostaje niska**, bo nie wykonano jeszcze 5–10 rozmów ani testów prototypu.

## Pytania do wywiadu

1. Opowiedz o ostatnim razie, kiedy szukałaś/szukałeś muzyki do nauki, pracy albo poprawy nastroju.
2. Co dokładnie wpisałaś/wpisałeś lub zrobiłaś/zrobiłeś w Spotify?
3. Ile czasu zajęło znalezienie czegoś, przy czym faktycznie zostałaś/zostałeś?
4. Co było najbardziej frustrujące? Czy problem powtarza się co tydzień?
5. Jak sprawdzasz, czy muzyka pasuje do sytuacji?
6. Czy używasz już funkcji Spotify lub innej aplikacji do tworzenia playlist? Co w nich nie działa?
7. Czy zapłaciłabyś/zapłaciłbyś za szybsze znalezienie pasującej muzyki? Za co konkretnie i ile? (Traktować jako deklarację, nie dowód zakupu).

## Sugerowane eksperymenty

1. Przeprowadź **5–10 rozmów** z aktywnymi użytkownikami Spotify, rekrutowanymi poza gronem najbliższych znajomych.
2. Poproś uczestników o 7-dniowy dzienniczek: sytuacja, obecny sposób szukania, czas i ocena dopasowania.
3. Przetestuj prototyp bez konta Spotify, używając wyłącznie materiałów i danych, których wolno używać. Porównaj wynik z metodą, której uczestnik użyłby normalnie.
4. Dopiero po potwierdzeniu zgodności platformowej sprawdź, czy autoryzacja Spotify i zapis playlisty poprawiają rezultat na tyle, by uzasadnić dodatkowy krok.

## [RISKS]

- **Persona może być zbyt szeroka:** „każdy użytkownik Spotify” nie jest segmentem, do którego łatwo dotrzeć ani dla którego da się dopracować jedno rozwiązanie.
- **Problem może nie być częsty:** użytkownik może uznać ręczne wyszukiwanie za niewielką niedogodność.
- **Brak gotowości do zapłaty:** wygoda może nie wystarczyć, by kupić osobny produkt obok Spotify.
- **Ryzyko prywatności i platformy:** personalizacja oparta na danych Spotify wymaga sprawdzenia zasad dostępu, przechowywania i użycia danych. Nie zakładaj, że historia słuchania jest dostępna lub może być użyta do AI.
- **Przykładowa persona nie jest dowodem:** historia Mai ma wyłącznie pomóc zaplanować badania.

**Pytanie kluczowe:** czy najczęstszy i najbardziej bolesny przypadek to muzyka do skupienia, czy użytkownicy wskazują inny kontekst jako ważniejszy?
