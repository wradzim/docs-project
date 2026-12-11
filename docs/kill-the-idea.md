# AI Music Profiler — analiza „Kill the idea”

**Data analizy:** 11 grudnia 2026  
**Etap:** wstępne rozmowy ankietowe ze studentami; brak testu prototypu  
**Cel:** sprawdzić, co może doprowadzić do porzucenia projektu i jak tanio zweryfikować kluczowe założenia.

## Streszczenie i werdykt

**Werdykt: PROCEED WITH CAUTION — najpierw sprawdź problem i zasady Spotify, nie buduj jeszcze integracji.**

W rozmowach ankietowych ze studentami pojawiła się deklarowana potrzeba dobierania muzyki do konkretnej sytuacji. To sygnał do dalszego sprawdzenia, nie dowód częstotliwości ani zachowania: nie znamy liczby uczestników, nie zapisano konkretnych przykładów ostatniego szukania muzyki, a przepływ nie był testowany. Projekt ma dodatkowy wyróżnik do zweryfikowania: uwzględnienie tego, jak użytkownik się czuje i jak chce się poczuć, oraz możliwość dopracowania listy przed ewentualnym zapisaniem playlisty. Spotify ma własne funkcje playlist, a jego polityka dla deweloperów może ograniczać taki produkt.

| Filtr | Ocena wstępna | Co może pójść nie tak |
|---|---|---|
| **Distribution Hell** | Wysokie ryzyko | Odbiorcy są rozproszeni. Bez budżetu reklamowego trzeba znaleźć ich w społecznościach Spotify, muzyki, nauki i dobrostanu. Konkurowanie o uwagę w sklepach z aplikacjami może być trudne. |
| **Feature, Not a Product** | Wysokie ryzyko | „Napisz, czego chcesz słuchać, i otrzymaj playlistę” jest funkcją, którą Spotify już oferuje lub może łatwo rozwijać. |
| **The Support Trap** | Średnie ryzyko | Błędne lub powtarzające się rekomendacje, problemy z logowaniem i brak utworów w katalogu mogą wymagać obsługi. Rozbudowane preferencje szybko zwiększą złożoność. |
| **Nice-to-Have Vitamin** | Wysokie ryzyko | Nie sprawdzono jeszcze, czy deklarowana potrzeba przekłada się na częste, uciążliwe szukanie. Użytkownik może pozostać przy obecnych funkcjach Spotify. |
| **Zero-Moat** | Wysokie ryzyko | Sam prompt i generowanie listy utworów są łatwe do skopiowania. Trwała przewaga wymagałaby np. wyraźnie lepszych wyników dla konkretnej grupy albo wyjątkowo wygodnego przepływu. |

## Główne hipotezy do obalenia lub potwierdzenia

1. **Sygnał problemu:** rozmowy ankietowe ze studentami wskazały deklarowaną chęć dobierania muzyki do sytuacji. Nie udokumentowano liczby rozmów ani konkretnych, niedawnych zachowań.
2. **Hipoteza częstotliwości i bólu:** problem pojawia się regularnie i na tyle przeszkadza, że użytkownik chce zmienić obecny sposób szukania.
3. **Hipoteza jakości:** uwzględnienie obecnego samopoczucia, pożądanego efektu i ograniczeń (np. „pogodnie, ale spokojnie”) da trafniejsze wyniki niż obecne rozwiązania.
4. **Hipoteza iteracji:** użytkownik skoryguje listę krótką wiadomością, a potem będzie mógł słuchać jej w Spotify bez ręcznego wybierania kolejnych utworów.
5. **Hipoteza dystrybucji:** da się pozyskać pierwszych testerów wśród studentów i innych osób, które dobierają muzykę do sytuacji.
6. **Hipoteza platformowa:** Spotify pozwoli zbudować opisany przepływ i opcjonalne zapisywanie playlisty zgodnie ze swoimi zasadami. Trzeba to sprawdzić przed implementacją.
7. **Hipoteza trwałości:** projekt nie zakłada obecnie opłat od użytkowników; nadal trzeba oszacować koszty utrzymania i ewentualne źródło ich pokrycia.

## Czerwone i żółte flagi

### 🚩 Czerwone flagi

- **Ryzyko platformowe:** strona Spotify Developer Policy odczytana 11 grudnia 2026 wskazuje, że od **7 stycznia 2027** polityka zabrania m.in. tworzenia asystenta AI oraz produktu naśladującego lub zastępującego kluczowe doświadczenie Spotify bez pisemnej zgody. Zakazuje też analizowania Spotify Content/Service i wykorzystywania tych treści do trenowania AI. AI Music Profiler może wejść w obszar tych ograniczeń, zależnie od sposobu działania. Przed budową należy uzyskać jasne stanowisko Spotify lub pisemną zgodę; ta analiza nie jest opinią prawną.
- **Bezpośrednia konkurencja:** PlaylistAI już deklaruje tworzenie playlist z tekstowego opisu i zapisywanie ich do Spotify lub Apple Music. Sama funkcja nie jest więc wystarczającym wyróżnikiem.
- **Ograniczone dowody problemu:** rozmówcy zadeklarowali potrzebę, ale nie zebrano danych o częstotliwości, faktycznym szukaniu, pomijaniu utworów ani powrotach. Nie planujemy obecnie modelu płatnego, więc ważniejsze jest oszacowanie kosztów i celu projektu niż badanie gotowości do zapłaty.

### ⚠️ Żółte flagi

- Rozpoznanie nastroju lub kontekstu może być subiektywne; użytkownicy mogą różnie rozumieć „spokojną muzykę” albo „coś na poprawę humoru”.
- Rekomendacje mogą wyglądać dobrze, a mimo to nie pasować do gustu konkretnej osoby.
- Połączenie konta Spotify tworzy dodatkowy krok i pytania o prywatność. Nie zbieraj historii słuchania, jeśli nie jest to konieczne.
- Jeśli kluczowa integracja jest niedostępna, wartość „zapisz playlistę bezpośrednio w Spotify” może zniknąć.

## Scenariusz porażki

Po kilku miesiącach powstaje aplikacja z dopracowanym generowaniem playlist, ale użytkownicy używają jej tylko raz. Spotify i istniejące narzędzia już rozwiązują podstawowe zadanie, a AI Music Profiler nie ma wyraźnie lepszej trafności ani własnego kanału pozyskiwania użytkowników. Zespół poświęca czas na problemy z autoryzacją i katalogiem, zanim potwierdzi popyt. Równolegle warunki platformy ograniczają planowaną integrację.

## Tani plan walidacji przed kodowaniem

| Kolejność | Test | Co sprawdzić | Wstępny sygnał do kontynuacji* |
|---|---|---|---|
| 1 | **Sprawdzenie zasad Spotify** | Opisać Spotify dokładny przepływ danych i funkcji; uzyskać potwierdzenie, czy taki przypadek użycia jest dozwolony. | Jasna, udokumentowana ścieżka zgodnej integracji. Bez niej nie budować połączenia z kontem ani rekomendacji opartych na Spotify Content. |
| 2 | **Uzupełniające wywiady o zachowaniu** | Najpierw ustalić liczbę i sposób przeprowadzenia dotychczasowych rozmów. Następnie poprosić studentów i innych potencjalnych użytkowników o opis ostatniego rzeczywistego przypadku: sytuacja, obecny nastrój, oczekiwany efekt, sposób szukania i rezultat. | Powtarzające się, konkretne przykłady z niedawnego życia, a nie tylko deklaracja „chcę dobierać muzykę do sytuacji”. Próg roboczy ustalić przed kolejną rundą. |
| 3 | **Test przepływu na makiecie** | Bez integracji pokazać: opis obecnego samopoczucia i pożądanego efektu → lista linków → korekta typu „trochę spokojniej” → opcjonalny zapis playlisty. Nie sugerować, że makieta faktycznie zapisuje playlistę. | Użytkownik potrafi samodzielnie dopracować listę i wskazuje, że taki wynik rozwiązuje konkretną sytuację. |
| 4 | **Test użycia w realnej sytuacji** | Po sprawdzeniu zasad i danych dozwolonych do testu dać prototyp kilku osobom; mierzyć, czy słuchają przygotowanej listy, jak często ją poprawiają i czy mogą odłożyć telefon. | Użycie i konkretne zachowanie w prawdziwej sytuacji, nie sama pochwała pomysłu. Próg ustalić przed testem. |
| 5 | **Koszt i zakres projektu** | Ponieważ projekt nie zakłada obecnie pobierania opłat, oszacować koszty prototypu i utrzymania oraz dopasować je do celu projektu. | Wykonalny zakres bez założenia, że użytkownicy zapłacą. Do gotowości do zapłaty wrócić tylko wtedy, gdy zmieni się model projektu. |

\* Progi są **hipotezami walidacyjnymi**, a nie danymi o rynku. Przy małej próbie służą do podjęcia kolejnej decyzji, nie do wyciągania wniosków o całej populacji.

## [RISKS]

- **Ryzyko popytu:** problem może być sporadyczny i nie uzasadniać kolejnej aplikacji.
- **Ryzyko konkurencji:** Spotify lub PlaylistAI mogą skopiować większość łatwych do zauważenia funkcji.
- **Ryzyko platformy:** wymagane API, zakresy dostępu lub polityki Spotify mogą uniemożliwić kluczowy przepływ.
- **Ryzyko trwałości:** bez planu płatnego trzeba ograniczyć koszty i jasno określić, czy celem jest prototyp na zajęcia, czy długotrwały produkt.
- **Ryzyko jakości:** błędne dopasowanie obniży zaufanie i częstotliwość powrotów.
- **Ryzyko operacyjne:** koszty modeli, obsługi błędów i prywatności mogą być zbyt wysokie dla niekomercyjnego projektu.

## Następny krok

Najpierw uzupełnij dokumentację dotychczasowych rozmów (liczba, rekrutacja, pytania), a w kolejnej rundzie pytaj o **ostatni rzeczywisty przypadek szukania muzyki**. Równolegle sprawdź zasady Spotify, zanim zaprojektujesz integrację. Jeśli platforma nie zaakceptuje integracji, testuj wariant bez dostępu do konta tylko wtedy, gdy nadal rozwiązuje istotny problem.

**Pytanie kluczowe:** czy użytkownicy rzeczywiście skorzystają z poprawianej rozmową listy w realnej sytuacji — i czy Spotify dopuści opcjonalny zapis takiej listy jako playlisty?
