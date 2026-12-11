# AI Music Profiler — ICP i persona

**Data analizy:** 11 grudnia 2026  
**Etap:** wstępne rozmowy ankietowe ze studentami; konkretne zachowania i skala problemu niepotwierdzone

## ICP w trzech zdaniach

**Hipoteza ICP:** do pierwszych testów warto zaprosić studentów i inne osoby korzystające ze Spotify, które chcą dobrać muzykę do konkretnej sytuacji lub zmienić nastrój. Wstępne rozmowy ankietowe ze studentami dały deklarację, że chcą dobierać muzykę do sytuacji. Nie znamy liczby rozmów ani nie mamy potwierdzenia ich zachowań, częstotliwości problemu czy regularnego korzystania ze Spotify; przedział wieku z wcześniejszej wersji nie miał podstaw i został usunięty.

## Karta ICP

| Pole | Opis |
|---|---|
| **Kto** | Segment do sprawdzenia: student lub inna osoba, która korzysta z muzyki w określonych sytuacjach. Rozmowy dotyczyły studentów, ale ich liczba i kryteria rekrutacji nie są udokumentowane. |
| **Cel** | Opisać, jak się czuje, jak chce się poczuć lub czego potrzebuje podczas aktywności, a następnie dostać pasujące propozycje bez znajomości tytułów i gatunków. |
| **Ból** | W rozmowach pojawiła się deklarowana potrzeba dobierania muzyki do sytuacji. Nie wiemy jeszcze, czy uczestnicy napotykają trudności przy konkretnym wyszukiwaniu ani jak duża jest frustracja. |
| **Obecne rozwiązania** | Nieustalone. Gotowe playlisty, „Polubione utwory”, wyszukiwanie i pomijanie utworów były przykładami autorki, a nie zachowaniami przypisanymi rozmówcom. |
| **Kryterium wyboru** | Hipoteza: trafne połączenie obecnego nastroju, pożądanego efektu i ograniczeń (np. „pogodnie, ale spokojnie”), z możliwością doprecyzowania przed zapisaniem playlisty. |
| **Płatnik** | Projekt nie zakłada obecnie opłat od użytkowników. Nie badano modelu finansowania ani kosztów utrzymania. |

## Persona robocza: „Osoba wracająca po ciężkim dniu”

**To scenariusz hipotetyczny zaproponowany przez autorkę, nie opis rozmówcy ani wynik wywiadu.** Rozmowy potwierdzają wyłącznie ogólną deklarację chęci dopasowania muzyki do sytuacji.

Osoba wraca autobusem do domu po ciężkim dniu. Chce poprawić sobie humor, ale nie ma ochoty na głośną ani bardzo energiczną muzykę. Umie opisać pożądany efekt — „coś pogodnego, ale spokojnego” — i chciałaby dopracować rekomendacje, zanim zapisze je jako playlistę. Nie wiemy jeszcze, czy taki przypadek jest częsty ani jak ta osoba rozwiązuje go dzisiaj.

### Konkretna sytuacja użycia

1. Osoba opisuje sytuację, obecne samopoczucie i pożądany efekt, np. „wracam po ciężkim dniu i chcę czegoś pogodnego, ale spokojnego”.
2. Otrzymuje krótką listę utworów z linkami do Spotify; do samego przeglądania nie łączy konta (założenie produktu do zweryfikowania).
3. Jeśli lista jest zbyt energiczna, doprecyzowuje: „trochę spokojniej”.
4. Po zaakceptowaniu listy może wybrać opcję zapisania playlisty. Dopiero wtedy aplikacja prosi o połączenie konta, jeśli taki dostęp będzie dozwolony.
5. Odtwarzanie odbywa się w Spotify. Aplikacja nie uruchamia muzyki, nie zmienia kolejki ani nie modyfikuje istniejących playlist.

**Pożądany rezultat — hipoteza:** użytkownik słucha przygotowanej listy w realnej sytuacji, bez częstego wracania do telefonu i ręcznego wybierania następnego utworu.

## Stan dowodów

- **Zaobserwowane w rozmowach:** studentom podoba się lub odpowiada idea dobierania muzyki do konkretnej sytuacji; rozmowy miały formę ankietową.
- **Nieudokumentowane:** liczba uczestników, rekrutacja, dosłowne cytaty i powtarzalność odpowiedzi.
- **Niezweryfikowane:** rzeczywiste zachowania w Spotify, częstotliwość szukania, poświęcony czas, problem z pomijaniem utworów oraz reakcja na iteracyjne dopasowanie i opcjonalne zapisywanie playlisty.
- **Niebadane:** gotowość do płacenia; obecnie projekt nie zakłada opłat od użytkowników.

## Mapa problemów — wstępne priorytety

Skala **Impact × Confidence × Ease**, każdy wymiar 1–10. Impact = ważność problemu, Confidence = pewność oparta na danych (na razie niska), Ease = łatwość przetestowania rozwiązania. Wyniki są hipotezami do ponownej oceny po wywiadach.

| Problem | Wyzwalacz | Obecne obejście | Możliwa wartość | I | C | E | Wynik | Eksperyment |
|---|---|---|---|---:|---:|---:|---:|---|
| Trudno zamienić opis nastroju w konkretne wyszukiwane hasła | „Chcę czegoś spokojnego, ale nie smutnego” | Wpisywanie kilku haseł, próby różnych playlist | Krótsze szukanie; zmierzyć minuty do wyboru utworu | 7 | 2 | 8 | 112 | Prototyp opisu → ręcznie przygotowana lista |
| Trudno znaleźć muzykę bez wokalu do skupienia | Nauka lub praca wymagająca koncentracji | Wyszukiwanie „instrumental”, „focus”, „study” | Mniej przerw i pomijania utworów; ocena użytkownika | 6 | 2 | 8 | 96 | Test porównawczy z obecnym sposobem użytkownika |
| Pierwsza playlista nie pasuje do gustu | Po kilku pierwszych utworach | Pomijanie, ręczna zmiana playlisty | Szybsze doprecyzowanie rekomendacji | 6 | 2 | 7 | 84 | Klikalne doprecyzowanie „więcej/mniej…” |
| Nieznajomość gatunków i wykonawców utrudnia odkrywanie | Użytkownik wie, jaki efekt chce uzyskać | Prośba o rekomendacje, gotowe playlisty | Odkrywanie nowej muzyki bez znajomości terminów | 5 | 2 | 7 | 70 | Wywiad i test użyteczności |
| Możliwa obawa przed łączeniem konta z kolejną aplikacją | Zapisanie zaakceptowanej listy | Rezygnacja z zapisu lub pozostanie przy linkach | Opcjonalne logowanie dopiero przy zapisie może ograniczyć barierę — hipoteza | 5 | 1 | 7 | 35 | Makieta przepływu z linkami bez logowania oraz opcjonalnym zapisem |

Wszystkie obecne obejścia i sytuacje w tabeli są **hipotezami**, a nie zachowaniami przypisanymi rozmówcom. Wyniki służą wyłącznie do ustawienia kolejności testów. **Pewność pozostaje niska**: są wstępne deklaracje z rozmów, ale bez udokumentowanej liczebności, konkretnych zachowań i testu prototypu. Skala pewności dotyczy potwierdzenia problemu, nie atrakcyjności samej koncepcji; zaktualizuj ją po rozmowach o rzeczywistych zachowaniach.

## Pytania do wywiadu

1. Opowiedz o ostatnim razie, kiedy szukałaś/szukałeś muzyki do nauki, pracy albo poprawy nastroju.
2. Co dokładnie wpisałaś/wpisałeś lub zrobiłaś/zrobiłeś w Spotify?
3. Ile czasu zajęło znalezienie czegoś, przy czym faktycznie zostałaś/zostałeś?
4. Co było najbardziej frustrujące? Czy problem powtarza się co tydzień?
5. Jak sprawdzasz, czy muzyka pasuje do sytuacji?
6. Czy używasz już funkcji Spotify lub innej aplikacji do tworzenia playlist? Co w nich nie działa?
7. Czy po dopracowaniu listy zapisałabyś/zapisałbyś ją jako playlistę? Co mogłoby powstrzymać Cię przed połączeniem konta?

## Sugerowane eksperymenty

1. Uzupełnij notatki z już przeprowadzonych rozmów: liczba osób, sposób rekrutacji, pytania i powtarzające się odpowiedzi. Nie dopisuj liczb ani cytatów z pamięci jako faktów.
2. W kolejnej rundzie poproś **5–10 osób** o opis ostatniego rzeczywistego przypadku dobierania muzyki i obecnego rozwiązania. To próg organizacyjny dla małego testu, nie reprezentatywna próba.
3. Poproś uczestników o 7-dniowy dzienniczek: sytuacja, obecne i pożądane samopoczucie, zachowanie, czas, poprawki i ocena dopasowania.
4. Przetestuj makietę przepływu bez łączenia konta: opis potrzeby → lista → korekta → decyzja o zapisaniu playlisty. Oddziel opinie od ukończenia zadania.
5. Dopiero po potwierdzeniu zgodności platformowej sprawdź, czy opcjonalny zapis playlisty jest wart dodatkowego kroku autoryzacji.

## [RISKS]

- **Persona może być zbyt szeroka:** „każdy użytkownik Spotify” nie jest segmentem, do którego łatwo dotrzeć ani dla którego da się dopracować jedno rozwiązanie.
- **Problem może nie być częsty:** użytkownik może uznać ręczne wyszukiwanie za niewielką niedogodność.
- **Niejasny zakres dowodów:** ogólna deklaracja potrzeby może nie przekładać się na częste zachowanie ani realną zmianę sposobu słuchania.
- **Ryzyko prywatności i platformy:** personalizacja oparta na danych Spotify wymaga sprawdzenia zasad dostępu, przechowywania i użycia danych. Nie zakładaj, że historia słuchania jest dostępna lub może być użyta do AI.
- **Przykładowa persona nie jest dowodem:** scenariusz powrotu po ciężkim dniu ma wyłącznie pomóc zaplanować badania.

**Pytanie kluczowe:** w jakiej ostatniej, rzeczywistej sytuacji użytkownicy szukali muzyki, co wtedy zrobili i czy możliwość dopracowania listy zmieniłaby ich zachowanie?
