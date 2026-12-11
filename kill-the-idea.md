# AI Music Profiler — analiza „Kill the idea”

**Data analizy:** 11 grudnia 2026  
**Etap:** pomysł, bez badań z użytkownikami  
**Cel:** sprawdzić, co może doprowadzić do porzucenia projektu i jak tanio zweryfikować kluczowe założenia.

## Streszczenie i werdykt

**Werdykt: PROCEED WITH CAUTION — najpierw sprawdź problem i zasady Spotify, nie buduj jeszcze integracji.**

Pomysł odpowiada na zrozumiałą potrzebę: „wiem, czego chcę słuchać, ale nie umiem znaleźć właściwej muzyki”. Nie ma jednak jeszcze dowodu, że ten problem jest wystarczająco częsty i uciążliwy, by użytkownik zmienił przyzwyczajenia albo zapłacił za osobną aplikację. Dodatkowo Spotify ma własne funkcje tworzenia playlist na podstawie promptów, a jego opublikowana polityka dla deweloperów może ograniczać właśnie taki produkt.

| Filtr | Ocena wstępna | Co może pójść nie tak |
|---|---|---|
| **Distribution Hell** | Wysokie ryzyko | Odbiorcy są rozproszeni. Bez budżetu reklamowego trzeba znaleźć ich w społecznościach Spotify, muzyki, nauki i dobrostanu. Konkurowanie o uwagę w sklepach z aplikacjami może być trudne. |
| **Feature, Not a Product** | Wysokie ryzyko | „Napisz, czego chcesz słuchać, i otrzymaj playlistę” jest funkcją, którą Spotify już oferuje lub może łatwo rozwijać. |
| **The Support Trap** | Średnie ryzyko | Błędne lub powtarzające się rekomendacje, problemy z logowaniem i brak utworów w katalogu mogą wymagać obsługi. Rozbudowane preferencje szybko zwiększą złożoność. |
| **Nice-to-Have Vitamin** | Wysokie ryzyko | Ręczne wyszukiwanie jest irytujące, ale użytkownik może po prostu wpisać zapytanie w Spotify, wybrać gotową playlistę albo użyć funkcji rekomendacji. |
| **Zero-Moat** | Wysokie ryzyko | Sam prompt i generowanie listy utworów są łatwe do skopiowania. Trwała przewaga wymagałaby np. wyraźnie lepszych wyników dla konkretnej grupy albo wyjątkowo wygodnego przepływu. |

## Główne hipotezy do obalenia lub potwierdzenia

1. **Hipoteza problemu:** część użytkowników Spotify regularnie nie może szybko znaleźć muzyki pasującej do konkretnego nastroju lub zadania.
2. **Hipoteza częstotliwości:** problem pojawia się na tyle często, by użytkownik wracał do osobnego narzędzia, a nie używał go jednorazowo z ciekawości.
3. **Hipoteza jakości:** opis własnymi słowami pozwoli wskazać utwory trafniejsze niż obecne wyszukiwanie lub gotowe playlisty.
4. **Hipoteza dystrybucji:** da się pozyskać pierwszych użytkowników przez bezpłatne kanały, np. społeczności studentów, osób uczących się i słuchaczy playlist nastrojowych.
5. **Hipoteza płatności:** użytkownicy widzą wartość uzasadniającą zapłatę za dodatkowe narzędzie, mimo że Spotify jest już ich główną aplikacją. **Brak danych o gotowości do zapłaty.**
6. **Hipoteza platformowa:** Spotify pozwoli zbudować i udostępniać taki produkt przez swoje API i zasady dla aplikacji deweloperskich. Tę hipotezę trzeba sprawdzić przed implementacją.

## Czerwone i żółte flagi

### 🚩 Czerwone flagi

- **Ryzyko platformowe:** strona Spotify Developer Policy odczytana 11 grudnia 2026 wskazuje, że od **7 stycznia 2027** polityka zabrania m.in. tworzenia asystenta AI oraz produktu naśladującego lub zastępującego kluczowe doświadczenie Spotify bez pisemnej zgody. Zakazuje też analizowania Spotify Content/Service i wykorzystywania tych treści do trenowania AI. AI Music Profiler może wejść w obszar tych ograniczeń, zależnie od sposobu działania. Przed budową należy uzyskać jasne stanowisko Spotify lub pisemną zgodę; ta analiza nie jest opinią prawną.
- **Bezpośrednia konkurencja:** PlaylistAI już deklaruje tworzenie playlist z tekstowego opisu i zapisywanie ich do Spotify lub Apple Music. Sama funkcja nie jest więc wystarczającym wyróżnikiem.
- **Brak potwierdzonego bólu i płatnika:** nie wiadomo, czy użytkownik chce płacić za osobne narzędzie, czy wystarczy mu funkcja dostępna w Spotify.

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
| 2 | **5–10 wywiadów** | Poprosić o opis ostatniej sytuacji, w której ktoś szukał muzyki do nauki, nastroju lub innego konkretnego zadania. Pytać o faktyczne zachowanie, nie o opinię o pomyśle. | Co najmniej połowa rozmówców samodzielnie opisuje niedawny, powtarzający się problem i pokazuje, jak radzi sobie teraz. To próg roboczy, nie wynik badania rynku. |
| 3 | **Test concierge bez integracji** | Pokazać prosty formularz opisu potrzeby i ręcznie przygotować przykładową listę na bazie danych, do których użycia mamy prawo. | Użytkownicy nie tylko chwalą pomysł, ale wracają po kolejną rekomendację i wskazują konkretne różnice wobec obecnego sposobu. |
| 4 | **Test powrotu przez 7 dni** | Dać prototyp kilku osobom i zapisywać, czy używają go ponownie w prawdziwych sytuacjach. | Powroty z realnej potrzeby, nie tylko jednorazowa ciekawość. Próg liczbowy ustalić przed testem. |
| 5 | **Test ceny** | Po pokazaniu działającego przepływu zapytać o konkretną ofertę lub poprosić o zapis na płatny pilotaż. | Zachowanie świadczące o gotowości do zapłaty; sama deklaracja „brzmi ciekawie” nie wystarcza. |

\* Progi są **hipotezami walidacyjnymi**, a nie danymi o rynku. Przy małej próbie służą do podjęcia kolejnej decyzji, nie do wyciągania wniosków o całej populacji.

## [RISKS]

- **Ryzyko popytu:** problem może być sporadyczny i nie uzasadniać kolejnej aplikacji.
- **Ryzyko konkurencji:** Spotify lub PlaylistAI mogą skopiować większość łatwych do zauważenia funkcji.
- **Ryzyko platformy:** wymagane API, zakresy dostępu lub polityki Spotify mogą uniemożliwić kluczowy przepływ.
- **Ryzyko płatności:** użytkownicy mogą oczekiwać, że taka funkcja będzie bezpłatna i wbudowana w Spotify.
- **Ryzyko jakości:** błędne dopasowanie obniży zaufanie i częstotliwość powrotów.
- **Ryzyko operacyjne:** koszty modeli, obsługa błędów i prywatność mogą przewyższyć przychody z małej subskrypcji.

## Następny krok

Najpierw zweryfikuj zgodność z zasadami Spotify, a następnie przeprowadź wywiady o **ostatnim rzeczywistym przypadku szukania muzyki**. Jeśli platforma nie zaakceptuje integracji, testuj osobny, niewymagający dostępu do Spotify wariant tylko wtedy, gdy nadal rozwiązuje istotny problem.

**Pytanie kluczowe:** czy Spotify potwierdzi, że AI Music Profiler może legalnie i technicznie tworzyć rekomendacje oraz playlisty w opisanym przepływie?
