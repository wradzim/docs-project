# AI Music Profiler — audyt konkurencji

**Data przeglądu źródeł:** 11 grudnia 2026  
**Zakres:** publiczne strony produktów i dokumentacja; bez testów kont, zakupów ani niezależnego pomiaru jakości rekomendacji.

## Podsumowanie

- **Założony problem (do walidacji):** użytkownik umie opisać, jakiej muzyki potrzebuje, ale trudno mu znaleźć odpowiedni utwór lub playlistę.
- **Docelowy odbiorca (hipoteza):** użytkownik Spotify szukający muzyki do konkretnej sytuacji lub nastroju.
- **Najważniejszy wniosek:** pomysł „wpisz opis i wygeneruj playlistę” ma już bezpośrednią konkurencję w PlaylistAI oraz funkcjach Spotify. AI Music Profiler nie powinien konkurować samym promptem; musi udowodnić lepsze dopasowanie do konkretnego segmentu i najpierw rozwiązać ryzyko zasad Spotify.

## Dostępne informacje od potencjalnych użytkowników

Wstępne rozmowy ankietowe ze studentami przyniosły deklarację, że chcą dobierać muzykę do konkretnej sytuacji. Nie znamy liczby rozmów ani nie mamy udokumentowanych cytatów, przykładów rzeczywistego wyszukiwania czy częstotliwości problemu. Nie sprawdzono też konkurentów razem z uczestnikami. To słaby, jakościowy sygnał potrzeby, a nie potwierdzenie przewagi AI Music Profiler.

Projektowany przepływ różni się naciskiem na opis obecnego samopoczucia i pożądanego efektu (np. „pogodnie, ale spokojnie”), iteracyjne dopasowanie („trochę spokojniej”), brak logowania do przeglądania propozycji i opcjonalny zapis playlisty dopiero po połączeniu konta. **To założenia projektowe, nie przewagi potwierdzone w badaniu.** Odtwarzanie ma pozostać w Spotify; aplikacja nie ma sterować odtwarzaniem ani modyfikować istniejących playlist.

## Główni konkurenci i substytuty

### 1. Spotify — Prompted Playlists i funkcje wbudowane

- **Oferta:** PlaylistAI opisuje Prompted Playlists jako wbudowaną funkcję Spotify Premium w obsługiwanych krajach. Ta wzmianka pochodzi ze strony konkurenta, a nie z bezpośrednio dostępnej w tym przeglądzie strony pomocy Spotify; dostępność i szczegóły należy sprawdzić w kraju docelowym.
- **Cena i model:** część usługi Spotify; dostęp zależy od planu i rynku. Szczegółowej ceny nie porównuję, bo jest zależna od lokalnego planu Spotify.
- **Czas do wartości:** potencjalnie niski, jeśli użytkownik już ma konto i funkcja jest dostępna w jego aplikacji. To ocena przepływu, nie pomiar.
- **Integracje i zaufanie:** działa w ekosystemie Spotify; użytkownik nie musi instalować oddzielnej aplikacji.
- **Słabość dla AI Music Profiler:** konkurencja kontroluje katalog, playlisty i relację z użytkownikiem. Nie należy zakładać, że funkcja Spotify ma gorsze rekomendacje — trzeba to porównać w testach.

### 2. PlaylistAI

- **Oferta:** aplikacja opisuje playlisty promptem tekstowym, tworzenie list z plakatów festiwalowych lub nagrań wideo oraz funkcje oparte na historii słuchania. Deklaruje obsługę Spotify i Apple Music.
- **Cena i model:** strona produktu podaje bezpłatne pobranie i PlaylistAI Pro za 29,99 USD rocznie z 7-dniowym okresem próbnym; App Store pokazuje zakupy w aplikacji w różnych cenach. Ceny mogą się różnić zależnie od rynku i kanału zakupu.
- **Czas do wartości:** firma prezentuje tworzenie playlisty w ciągu sekund; jest to deklaracja dostawcy, nie niezależny pomiar.
- **Platforma:** strona przedstawia aplikację na iPhone/iPad oraz użycie w ChatGPT; App Store wskazuje wymaganie iOS 26 lub nowszego w sprawdzonej wersji/listingu. Dostępność platform może się zmieniać.
- **Widoczny zasięg:** strona PlaylistAI deklaruje ponad 100 tys. użytkowników oraz prezentuje oceny App Store. Są to dane własne/wyświetlane przez produkt, nie niezależny audyt adopcji.
- **Słabość / możliwa luka:** funkcje są szerokie, ale z samej strony nie da się ocenić trafności rekomendacji dla polskich promptów ani jakości każdego scenariusza. To możliwa hipoteza, nie potwierdzona wada.

### 3. Wyszukiwanie, gotowe playlisty i rekomendacje w Spotify

- **Oferta:** użytkownik może pozostać w aplikacji Spotify i znaleźć utwory lub playlisty przy użyciu dostępnych funkcji. Spotify Web API opisuje możliwości wyszukiwania katalogu oraz odczytu i zapisu danych playlist, ale zakres dostępu zależy od poziomu aplikacji.
- **Cena i model:** zawarte w usłudze Spotify; brak potrzeby instalowania kolejnej aplikacji.
- **Czas do wartości:** szybki dla osób znających nazwę, artystę lub gatunek; **hipotezą do sprawdzenia** jest to, że mniej skuteczny dla opisów nastroju i nieprecyzyjnych potrzeb.
- **Słabość:** ręczne szukanie i ocenianie wielu wyników może wymagać czasu, ale skala tego problemu nie została jeszcze zmierzona.

## Macierz porównawcza

Oceny jakościowe oparte na widocznych opisach produktów, nie na testach wydajności.

| Rozwiązanie | Cena dodatkowego narzędzia | Czas do pierwszego wyniku | Prompt tekstowy | Zapis do Spotify | Zasięg / kanał | Główna przewaga |
|---|---|---|---|---|---|---|
| Spotify Prompted Playlists | Niski koszt marginalny dla użytkownika Premium | Potencjalnie krótki | Tak, według opisu PlaylistAI | Natywny w usłudze | Własna baza użytkowników Spotify | Wbudowanie w aplikację i katalog |
| PlaylistAI | Darmowe pobranie; płatne funkcje | Deklarowane sekundy | Tak | Tak, deklarowana obsługa | App Store i ChatGPT | Obsługa wielu wejść (tekst, obraz, wideo) i więcej niż jednego serwisu |
| Szukanie i gotowe playlisty Spotify | W usłudze | Zależy od znajomości hasła i jakości trafień | Częściowo / zależnie od funkcji | Natywnie | Własna baza użytkowników Spotify | Brak dodatkowego konta i aplikacji |
| **AI Music Profiler (pomysł)** | Opłat nie planuje się obecnie; koszty nieoszacowane | Cel do przetestowania: poniżej 2 minut | Tak | Niepotwierdzone i obwarowane zasadami | Nieustalony kanał dystrybucji | Potencjalne dopasowanie do konkretnych polskich opisów i sytuacji — hipoteza |

## Możliwe luki i wyróżnienie

Nie ma jeszcze potwierdzonej luki rynkowej. Warto przetestować, a nie zakładać:

1. **Polskie, naturalne opisy potrzeb:** czy działają lepiej niż krótkie hasła i czy użytkownicy faktycznie ich preferują.
2. **Jeden konkretny kontekst:** np. spokojna muzyka bez wokalu do nauki — zamiast obsługi wszystkich sytuacji od razu.
3. **Szybkie doprecyzowanie wyniku:** użytkownik może wskazać „mniej melancholijnie” lub „więcej energii”, zamiast zaczynać wyszukiwanie od początku.
4. **Przejrzyste uzasadnienie:** pokazać, dlaczego utwór pasuje do opisu. Wymaga to testu użyteczności, a nie tylko dodania kolejnej funkcji.

Nie należy budować „więcej tego samego” ani opierać wyróżnika na dostępie do historii Spotify, dopóki nie zostanie potwierdzone, że wolno jej używać w ten sposób.

## Ograniczenia i ryzyko zasad Spotify

Dokumentacja [Spotify Web API](https://developer.spotify.com/documentation/web-api) opisuje odczyt danych Spotify oraz wyszukiwanie katalogu i zarządzanie playlistami. Samo istnienie API nie oznacza jednak, że każdy pomysł na aplikację jest dozwolony.

Opublikowana [Spotify Developer Policy](https://developer.spotify.com/policy), odczytana 11 grudnia 2026, podaje datę wejścia w życie 7 stycznia 2027 i wymienia m.in. zakaz budowania asystentów AI, odtwarzania kluczowego doświadczenia Spotify bez pisemnej zgody oraz analizowania Spotify Content/Service lub wprowadzania tych treści do modeli AI. To istotne ryzyko dla produktu, którego główną obietnicą jest AI rekomendujące muzykę dla Spotify. Przed budową trzeba potwierdzić zakres polityki i uzyskać zgodę, jeśli jest wymagana.

## Rekomendacje dla projektu

1. **Najpierw bramka platformowa:** opisz Spotify działanie aplikacji, dane wejściowe/wyjściowe i rolę modelu; uzyskaj jasne potwierdzenie dopuszczalności. Nie wysyłaj Spotify Content do modelu bez potwierdzonej podstawy.
2. **Następnie test konkurencyjny:** w prototypie porównaj wynik dla tego samego promptu z aktualnie dostępnymi funkcjami Spotify i PlaylistAI.
3. **Wybierz wąski przypadek:** np. „bez wokalu do nauki” — tylko jeśli rozmowy potwierdzą, że problem występuje często.
4. **Waliduj dystrybucję razem z produktem:** landing page z konkretnym przypadkiem, zgłoszenia do testu oraz rozmowy o ostatnim realnym zachowaniu. Nie zaczynaj od płatnych reklam bez sygnału zainteresowania.
5. **Nie deklaruj przewagi jakościowej** przed testem realnego użycia. Projekt nie zakłada obecnie pobierania opłat; zamiast testu ceny oszacuj koszty prototypu i utrzymania.

## [RISKS]

- **Market risk:** Spotify może rozwiązywać potrzebę wystarczająco dobrze bez osobnej aplikacji.
- **Competitive response:** natywna funkcja może szybko skopiować drobne usprawnienia.
- **Platform risk:** polityka Spotify może wykluczyć kluczowy przepływ AI albo wymagać pisemnej zgody.
- **Execution risk:** jakość rekomendacji i katalogu może być trudna do poprawienia bez niedozwolonego dostępu do danych.
- **Sustainability risk:** projekt nie zakłada przychodów od użytkowników; zakres trzeba dopasować do dostępnego czasu i kosztów utrzymania.
- **Evidence risk:** publiczne strony marketingowe nie pozwalają uczciwie ocenić jakości, churnu ani kosztu pozyskania użytkowników.

## Źródła

Źródła sprawdzono 11 grudnia 2026. Strony marketingowe opisują deklaracje dostawców; nie są niezależnym potwierdzeniem jakości.

1. [PlaylistAI — strona produktu](https://www.playlistai.app/) — opis promptów, obsługiwanych serwisów, funkcji, ceny i własnej deklaracji adopcji.
2. [PlaylistAI — listing w App Store](https://apps.apple.com/us/app/playlistai-playlist-maker/id1631703551) — funkcje, warunki kompatybilności i zakupy w aplikacji w sprawdzonym listingu.
3. [Spotify — Web API](https://developer.spotify.com/documentation/web-api) — opis wyszukiwania katalogu i zarządzania playlistami; dostęp zależy od poziomu aplikacji.
4. [Spotify — Developer Policy](https://developer.spotify.com/policy) — zasady dostępu i użycia platformy; strona wskazuje wejście w życie 7 stycznia 2027.

**Pytanie kluczowe:** czy AI Music Profiler może zaoferować użytkownikom widocznie lepszy rezultat niż wbudowane playlisty Spotify i PlaylistAI, bez naruszania zasad platformy?
