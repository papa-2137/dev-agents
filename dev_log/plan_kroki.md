# Dev-Agents: kroki planu (od kroku 60)

Wymagania (W1-W13), nowy układ przewodnika, ustalenia, struktura, zasady wykonania, szkic `config.yaml`, otwarte sprawy i **skąd te zmiany** (uwagi zespołu z 2026-12-01): **`dev_log/plan.md`** - przeczytaj przed krokiem 60. Postęp i notatki: `dev_log/raport_wykonania.md`. Kroki zrealizowane: `plan_kroki_fazy_A-D.md` (1-39) i `plan_kroki_fazy_E-F.md` (40-59).

Każdy krok: **Funkcja** (co i po co), **Robimy**, **Sprawdzamy**. Krok oznaczony **`[zgoda]`**: najpierw propozycja (warianty, pliki), potem czekasz na decyzję użytkownika. Pozostałe kroki: wariant rekomendowany, opis po fakcie w raporcie (tryb mieszany, `AGENTS.md`, sposób pracy pkt 2).

Roboty testowe (poza repo, w `C:\Users\jankiwoj_box\Documents\projects\claude\tests\`): **01** = `01_rpa_challange_roboforge` (Roboforge, tylko do odczytu - bez przebiegów zapisujących w jego katalogu), **02** = `02_robot_bez_frameworku`, **03** = `03_robot_hardcore` (powstaje w krokach 63-65).

Zasada dla wszystkich faz: **po każdym kroku program działa** - zmiany schematów i danych przechodzą tak, żeby pełny przebieg i `--render-only` działały po każdym kroku (stare i nowe pole mogą żyć obok siebie do kroku, który robi przejście).

---

Kamienie milowe: M1-M5 osiągnięte (krok 59) · **M6** makieta v2 zaakceptowana (krok 74) · **M7** robot 03 przechodzi pełny przebieg, a zmiana sekcji nie wymaga zmiany kodu (krok 82) · **M8** przepływ dwupoziomowy na robotach 02 i 03 (krok 99) · **M9** nowy przewodnik oceniony przez zespół (krok 104) · **M10** działa na mieście (krok 111).

Fazy: G Stabilność dużych robotów (60-70) · H Makieta v2 (71-74) · I Szablon steruje wszystkim (75-82) · J Treść deweloperska i wiarygodność (83-89) · K Przepływ dwupoziomowy (90-99) · L Opis biznesowy i jakość (100-104) · N Ergonomia (105-106) · O Miasto (107-111). Litery M nie używamy, żeby nie myliła się z kamieniami milowymi.

Dawne kroki 60-68: 60 (opisy w drzewie) - zrealizowany w krokach 35 i 55 (`writer_adds` drzewa); 61 (licznik kosztów) → krok 62; 62 (przebieg kontrolny) → 106; 63 (README) → 105; 64-68 (miasto) → 107-111.

### Faza G - Stabilność dużych robotów

Cel: robot z co najmniej dwoma skryptami po 2000+ linii nie wywraca przebiegu, a każda awaria zostawia ślad do diagnozy.

**Krok 60. Porządki po fazie F i start nowego planu**
- **Funkcja:** raport i plan odpowiadają stanowi repo, zanim zaczną się nowe prace.
- **Robimy:** wpis kroku 59 w `raport_wykonania.md` (commit „Krok 59: pętla recenzji…”), M5 ✅; wpisy kroków 57-59 do archiwum `raport_wykonania_fazy_F_57-59.md` (jak poprzednie); nowa tabela faz G-O i kamieni M6-M10 w podsumowaniu raportu; sprawdzenie, że archiwa `plan_kroki_fazy_A-D.md` i `plan_kroki_fazy_E-F.md` zawierają kroki 1-59 bez zmian; przeczytanie sekcji 9 `plan.md` („Skąd te zmiany”) i zapisanie w raporcie pytań do planu, jeśli są.
- **Sprawdzamy:** podsumowanie raportu: fazy A-F ✅, G-O ⬜; użytkownik potwierdza.

**Krok 61. Log przebiegu do pliku**
- **Funkcja:** każda awaria (także na mieście) zostawia ślad: który etap, które wywołanie modelu, ile weszło i wyszło, jaki błąd. Bez tego problemy dużych robotów to zgadywanie.
- **Robimy:** `RunContext` dostaje funkcję `log`; każda linia postępu trafia także do `dev_agents_doc/run_log.txt` (dopisywanie z opróżnieniem bufora po każdej linii - przerwany przebieg zostawia plik); `invoke_structured` przyjmuje opcjonalną funkcję `log` i dla każdego wywołania zapisuje: agenta, cel (jednostka, kawałek, ścieżka, zakładka), liczbę znaków promptu, tokeny wejścia i wyjścia z `usage_metadata`, `finish_reason`, numer próby i czas; błąd węzła z pełnym tracebackiem; linia podsumowania na końcu. Zwykły zapis do pliku, bez konfiguracji modułu `logging`.
- **Sprawdzamy:** przebieg robota 02 → `run_log.txt` z liniami wszystkich etapów i wywołań; test z udawanym modelem, który rzuca wyjątek w analityku → plik istnieje, zawiera ostatnie wywołanie i traceback.

**Krok 62. Zużycie tokenów i koszt (dawny krok 61)**
- **Funkcja:** wiadomo, ile kosztuje i ile trwa przebieg dużego robota - podstawa decyzji w kroku 70.
- **Robimy:** suma tokenów i czasu per agent i per wywołanie z danych zbieranych w kroku 61; sekcja `pricing` w `config.yaml` (szkic w `plan.md`); `usage.json` w `dev_agents_doc/` (agent, liczba wywołań, tokeny wejścia i wyjścia, koszt, czas, największy prompt) i podsumowanie na końcu przebiegu w konsoli.
- **Sprawdzamy:** przebieg robota 02 - koszt z grubsza zgodny z Claude Console; `usage.json` czytelny.

**Krok 63. Robot testowy 03, część 1: szkielet, moduły wspólne, atrapy systemów**
- **Funkcja:** materiał do stress testu, odwzorowujący „hardcorowego” robota zespołu: wiele systemów, długie skrypty, bez porządku. Reguły stylu z `AGENTS.md` go **nie dotyczą** - to materiał testowy, nie kod narzędzia (jak robot 02).
- **Robimy:** `tests\03_robot_hardcore\`: `run.bat` (dwa skrypty po kolei), `config.yaml` robota (adresy, ścieżki, nazwy zmiennych, przełącznik raportowania online/offline), `common\omni_page.py` (klasa `OmniPage`, GUI), `common\crm_fix_actions.py` (klasa `CRMFixActions`, GUI), `common\crm_mobile.py` (GUI), `common\campus_api.py` (klient REST z adresem `https://...`), `common\rtpo.py` (raport do RTPO przez `pyodbc` i tryb offline do lokalnego SQLite z tą samą tabelą), ścieżki do udziału sieciowego (`\\serwer\...`) i OneDrive; **tryb symulacji** (`ROBOT03_SYMULACJA=1`): klasy GUI, API i bazy to atrapy, które wypisują każdą czynność do `symulacja.log` i pracują na danych przykładowych w `dane\`.
- **Sprawdzamy:** import modułów bez błędów; krótki skrypt próbny w trybie symulacji zapisuje czynności do `symulacja.log`.

**Krok 64. Robot 03, część 2: skrypt `obsluga_zgloszen.py` (2000+ linii)**
- **Funkcja:** pierwszy z dwóch długich skryptów - realistyczny proces z wieloma wariantami spraw.
- **Robimy:** skrypt co najmniej 2000 linii i ponad 100 KB: funkcja główna na kilkaset linii z warunkami zagnieżdżonymi na 5 poziomów, kilkanaście rodzajów spraw z osobnymi gałęziami, pętle po rekordach, `try/except` z ponowieniami, zmienne globalne, nazwy mieszane PL/EN, bez docstringów; korzysta z `OmniPage`, `CRMFixActions` i RTPO; **działa w trybie symulacji** na danych przykładowych. Pisany w kilku częściach (jeden plik), każda część sprawdzona uruchomieniem.
- **Sprawdzamy:** liczba linii i rozmiar pliku (polecenie PowerShell w raporcie); symulacja kończy się bez błędu, `symulacja.log` zawiera czynności z kilku gałęzi.

**Krok 65. Robot 03, część 3: skrypt `rozliczenia.py` (2000+ linii) i przebieg całego robota**
- **Funkcja:** drugi długi skrypt i cały robot uruchamiany tak jak u zespołu.
- **Robimy:** `rozliczenia.py` co najmniej 2000 linii, w tym samym stylu: Campus API, CRM Mobile, odczyt z udziału sieciowego, zapis na OneDrive, raport RTPO albo offline SQLite; `run.bat` uruchamia oba skrypty; `symulacja.log` z całego przebiegu zachowany jako `symulacja_wzorzec.log` - **wzorzec czynności** do sprawdzania ścieżek i opisu biznesowego (fazy K i L).
- **Sprawdzamy:** `run.bat` w trybie symulacji przechodzi oba skrypty; wzorzec zapisany; liczby linii obu skryptów w raporcie.

**Krok 66. Diagnoza na robocie 03** `[zgoda]`
- **Funkcja:** wiadomo dokładnie, co i gdzie psuje się na dużym robocie, zanim cokolwiek naprawimy.
- **Robimy:** pełny przebieg `main.py --project <robot 03>` na Kwadracie; analiza `run_log.txt` i `usage.json`; w raporcie lista awarii i wąskich gardeł (etap, przyczyna, rozmiary promptów, czasy) z oceną, które usuwają kroki 67-69, a które wymagają kroków dodatkowych. Znani podejrzani: twardy limit `analysis.max_file_size_kb` (plik ponad 100 KB nie jest czytany, a jedna nieudana jednostka przerywa przebieg - decyzja z kroku 52), rozmiar promptu autora diagramu (notatki wszystkich jednostek naraz), rozmiar promptu pisarzy (pełne notatki wszystkich jednostek w każdej zakładce), ucięcie odpowiedzi na `max_tokens`, czas odpowiedzi bramki.
- **Sprawdzamy:** wpis diagnozy w raporcie; użytkownik zatwierdza listę kroków naprawczych. Kroki spoza 67-69 dopisujemy jako 70a, 70b… po jego decyzji.

**Krok 67. Duży plik idzie do kawałków zamiast błędu**
- **Funkcja:** skrypt na tysiące linii jest analizowany po kawałkach jak każdy długi plik (mechanizm z kroku 51), zamiast przerywać przebieg.
- **Robimy:** `read_unit_files` nie odrzuca pliku tylko dlatego, że jest długi - o podziale decyduje `analysis.chunk_lines`; `analysis.max_file_size_kb` staje się bezpiecznikiem dla plików absurdalnych (domyślnie 2048 KB) - plik powyżej bezpiecznika daje ostrzeżenie (krok 69) zamiast błędu; komentarz w `config.yaml`.
- **Sprawdzamy:** robot 03: oba skrypty analizowane w kawałkach (linie postępu „kawałek n/N”, log); sztuczny plik 3 MB w kopii robota 02 → ostrzeżenie (po kroku 69), przebieg idzie dalej.

**Krok 68. Kawałek, który się nie udał, dzielony na pół**
- **Funkcja:** gdy kawałek jest za duży dla modelu (odpowiedź ucięta na limicie tokenów, odpowiedź niezgodna ze schematem po ponowieniu, przekroczony kontekst), narzędzie samo zmniejsza problem i analizuje go sekwencyjnie, zamiast się poddawać.
- **Robimy:** przy porażce kawałka - podział na dwie połowy (cięcie na granicy jednostki, gdy leży w środkowej części kawałka, jak w kroku 51), analiza obu połówek po kolei z podsumowaniem poprzednich, rekurencyjnie aż do `analysis.min_chunk_lines` (np. 60); notatki połówek składa istniejące `merge_chunk_notes`; każdy podział widoczny w linii postępu i w logu. Około 30 linii prostego kodu w `agents/chunks.py` i `agents/analyst.py`.
- **Sprawdzamy:** test z udawanym modelem, który „ucina” odpowiedź dla kawałków dłuższych niż N linii → podziały w logu, złożona notatka kompletna; robot 03 na prawdziwym modelu, jeśli diagnoza wykazała ucięcia.

**Krok 69. Nieudana jednostka nie przerywa przebiegu**
- **Funkcja:** ostateczność - gdy nawet najmniejszy kawałek się nie uda albo bramka po ponowieniach nie odpowiada, przebieg kończy się przewodnikiem z wyraźnym ostrzeżeniem, a nie niczym.
- **Robimy:** analityk po wyczerpaniu podziałów i ponowień zwraca notatkę zastępczą (jednostka, zakres linii, powód) zamiast wyjątku; pole stanu `warnings` (reducer listy) i `warnings.json`; autor diagramu i pisarze dostają listę nieprzeanalizowanych fragmentów; podsumowanie ostrzeżeń na końcu przebiegu i w logu. Wyświetlenie w przewodniku - krok 88. Błędy konfiguracji, braku kluczy i zapisu nadal przerywają przebieg od razu.
- **Sprawdzamy:** test z udawanym modelem, który zawsze zawodzi dla jednej jednostki → przebieg kończy się `guide.html`, `warnings.json` zawiera jednostkę i powód, pozostałe jednostki opisane.

**Krok 70. Koszty i limity: pomiar i decyzje** `[zgoda]`
- **Funkcja:** decyzje odłożone na koniec fazy F (raport, 2026-11-26) zapadają na liczbach z dużego robota.
- **Robimy:** z `usage.json` robotów 02 i 03: koszt i czas analityka w dwóch wywołaniach (`NoteFlow` + `NoteDetails`), rozmiar promptów pisarzy i autora diagramu; `scripts/probe_schema.py` na profilu `medium` (limit pól zmierzony dotąd tylko na `small`); w raporcie tabela z liczbami i rekomendacja (zostawić albo zmienić).
- **Sprawdzamy:** tabela w raporcie; decyzje użytkownika zapisane jako kroki 70a… albo uwagi do faz I-K.

### Faza H - Makieta v2

Cel: nowy układ przewodnika (`plan.md`, sekcja 2) oceniony przez użytkownika i zespół, **zanim** powstanie kod. Plik `dev_log/guide_mockup_v2.html` (v1 zostaje jako wzorzec stylu). Styl bez zmian: biały papier, czarne linie, czerwień tylko dla decyzji, pętli i ostrzeżeń, szarości dla opisów. Dane przykładowe z robotów 02 i 03, oznaczone jako przykład.

**Krok 71. Makieta v2, część 1: układ, menu, Opis biznesowy** `[zgoda]`
- **Funkcja:** nowy szkielet przewodnika do obejrzenia: sześć zakładek, hierarchiczne menu i zakładka biznesowa.
- **Robimy:** `guide_mockup_v2.html` z makiety v1; zakładki: Opis biznesowy, Przegląd deweloperski, Przepływ główny, Ścieżki procesu, Zmiany i rozszerzenia, Błędy i naprawa; menu po lewej z podpunktami (grupy i sekcje aktywnej zakładki, kliknięcie przewija); nazwa robota w nagłówku raz; zakładka Opis biznesowy: W skrócie, Jak czytać ten przewodnik (karty sześciu zakładek), Proces krok po kroku (etapy odpowiadające ścieżkom, każdy z odnośnikiem „szczegóły techniczne → ścieżka”, punkty z konkretnymi czynnościami bez technikaliów, np. „kliknięcie Start”, „odczyt całej tabeli i wybór numerów stacjonarnych”), Co powstaje, Sytuacje wyjątkowe, Pojęcia.
- **Sprawdzamy:** makieta otwiera się offline; użytkownik przegląda, poprawki w tym kroku.

**Krok 72. Makieta v2, część 2: Przegląd deweloperski** `[zgoda]`
- **Funkcja:** deweloper widzi w jednej zakładce wszystko do uruchomienia robota.
- **Robimy:** grupy: **Uruchomienie** (instalacja i uruchomienie, zależności do skopiowania, jak sprawdzić, że działa), **Struktura projektu** (drzewo, graf zależności, kolejność czytania, konwencje), **Systemy i dostępy** (tabela: System | Sposób | Do czego | Podstawa w kodzie | Wymagany dostęp - przykłady: Omni i CRM FIX (GUI), Campus (API), RTPO (baza standardowa, tryb offline SQLite), udział sieciowy, OneDrive, system spoza listy z oznaczeniem; tabela Środowisko: Python, przeglądarka i sterowniki, zmienne środowiskowe, uprawnienia, dyski; Wejście i wyjście), **Konfiguracja** (metryczka jak w v1).
- **Sprawdzamy:** użytkownik przegląda, poprawki w tym kroku.

**Krok 73. Makieta v2, część 3: Przepływ główny i Ścieżki procesu** `[zgoda]`
- **Funkcja:** dwupoziomowy przepływ do oceny: orientacja w diagramie głównym, szczegóły w ścieżkach.
- **Robimy:** Przepływ główny: diagram ścieżek z warunkami (klocek-ścieżka o odrębnym kształcie, kliknięcie przenosi do ścieżki), ścieżka wspólna, pod diagramem lista ścieżek z „kiedy występuje”; legenda w panelu bocznym, przyklejona przy przewijaniu i zwijana. Ścieżki procesu: dla każdej ścieżki nagłówek (nazwa, rodzaj, kiedy występuje, skąd wchodzi i dokąd wychodzi w diagramie głównym, odnośnik do etapu Opisu biznesowego), mały diagram, krok po kroku (czyta - co się dzieje - zapisuje) z przyciskami poprzedni/następny krok, poprzednia/następna ścieżka, „↑ diagram główny”; najechanie na strzałkę albo jej opis podświetla oba, najechanie na klocek - jego strzałki; wyraźne rozgałęzienia.
- **Sprawdzamy:** użytkownik przegląda (najlepiej z zespołem), poprawki w tym kroku.

**Krok 74. Makieta v2, część 4: Zmiany, Błędy i akceptacja** `[zgoda]`
- **Funkcja:** komplet makiety i decyzja, że według niej budujemy.
- **Robimy:** Zmiany i rozszerzenia: gdzie co zmienić, przepisy - w tym „Nowy scenariusz biznesowy” (pliki do zmiany, zależności, co przetestować); Błędy i naprawa: typowe awarie, ryzykowne miejsca, znane ograniczenia, **Uwagi do kodu** (jedyne miejsce zaleceń, wyraźnie oznaczone), **Ostrzeżenia przebiegu** (widoczne tylko, gdy są); poprawki po przeglądzie całości.
- **Sprawdzamy:** użytkownik akceptuje makietę v2; wpis w raporcie i w `plan.md` (otwarte sprawy). ✅ **M6**

### Faza I - Szablon steruje wszystkim (fundament zmian)

Cel: każda zmiana sekcji (przeniesienie, tytuł, polecenie, kolejność, grupa) to edycja `guide_template.yaml`, a jej efekt widać bez pełnego przebiegu. Ta faza poprzedza przebudowę treści, żeby fazy J-L korzystały już z nowych mechanizmów.

**Krok 75. Dane dla pisarza deklarowane w szablonie (`inputs`)** `[zgoda]`
- **Funkcja:** pisarz dostaje tylko dane potrzebne jego sekcjom; przeniesienie sekcji do innej zakładki przenosi też jej dane, a prompty dużego robota maleją.
- **Robimy:** nowy moduł `dev_agents/writer_inputs.py` - **katalog danych**: zwykły słownik nazwa → funkcja zwracająca tekst do promptu (np. `notatki.przebieg`, `notatki.ustawienia`, `notatki.wymagania`, `notatki.ryzyka`, `notatki.awarie`, `notatki.rozszerzenia`, `notatki.konwencje`, `notatki.pojecia`, `diagram`, `pliki.tekstowe`, `fakty.dlugie_jednostki`); wejście „notatki.*” wybiera wskazane pola `ModuleNote` każdej jednostki. Pole sekcji `inputs` w `guide_template.yaml` (wymagane dla sekcji pisanych przez model i `writer_adds`), sprawdzane przy wczytaniu (nieznana nazwa → błąd z listą znanych). `build_writer_variables` składa część `<dane>` promptu z sumy wejść sekcji zakładki (każde wejście we własnym znaczniku) zamiast stałych `notes`, `flow`, `text_files`, `risky_facts`. Dotychczasowe ukryte reguły („pliki robota tylko dla zakładki z sekcją config”, „fakty kodu tylko dla tabeli writer_adds”) zapisane jawnie w YAML.
- **Sprawdzamy:** test bez modelu: dla każdej zakładki wydruk nazw wejść i rozmiarów promptu; sekcja z nieznanym wejściem → błąd przy starcie; przebieg robota 02 - treść zakładek nie gorsza niż przed zmianą (porównanie z poprzednim `guide.html`), mniejsze prompty w `usage.json`.

**Krok 76. Fakty z kodu wskazywane w szablonie (`provider`)** `[zgoda]`
- **Funkcja:** sekcja z faktami z kodu mówi wprost, skąd bierze dane - koniec reguł typu „tabela ze źródłem code to zawsze ryzykowne miejsca”.
- **Robimy:** nowy moduł `dev_agents/guide_providers.py` - katalog nazwa → funkcja faktów (z istniejących funkcji `guide_facts.py`: `drzewo_projektu`, `pliki_zaleznosci`, `kolejnosc_czytania`, `graf_zaleznosci`, `ryzykowne_miejsca`, `karty_zakladek`) razem z typem sekcji, który obsługuje; pole `provider` wymagane dla sekcji `scanner` i `code`, sprawdzane przy wczytaniu (nazwa i zgodność typu); renderer i zaślepki biorą fakty po nazwie dostawcy zamiast po kombinacji typu i źródła.
- **Sprawdzamy:** `--render-only` robota 02 przed i po zmianie daje ten sam HTML (porównanie plików); sekcja z nieznanym dostawcą albo złym typem → błąd przy starcie.

**Krok 77. Jawny nagłówek zakładki i poprawka powtórzonego tytułu**
- **Funkcja:** koniec ukrytej reguły „pierwsza sekcja tekstowa zakładki bez `lead` staje się nagłówkiem” i podwójnej nazwy robota w tytule (renderer skleja „nazwa: pierwszy akapit”, a polecenie każe modelowi pisać „nazwa robota: jedno zdanie”).
- **Robimy:** pole zakładki `heading`: `title` (tytuł zakładki, domyślnie) albo `project` (nazwa robota); żadna sekcja nie zamienia się w nagłówek - opis robota to zwykła sekcja z własnym tytułem; polecenie sekcji i prompt pisarza: opis nie zaczyna się od nazwy robota; `check_tab`: akapit zaczynający się od nazwy robota → problem i ponowienie (istniejący mechanizm).
- **Sprawdzamy:** przewodnik robota 02: nazwa w nagłówku raz, opis bez nazwy na początku; test `check_tab` z takim akapitem → problem.

**Krok 78. Grupy sekcji i menu z podpunktami** `[zgoda]`
- **Funkcja:** hierarchia zakładka → grupa → sekcja zamiast długiej płaskiej listy (uwaga 1 zespołu) i szybkie przejście do sekcji z menu.
- **Robimy:** opcjonalne pole sekcji `group` (tytuł grupy); kolejne sekcje z tą samą grupą pod wspólnym nagłówkiem grupy, sekcje o poziom niżej; szablon sprawdza, że sekcje grupy stoją obok siebie; menu po lewej: pod aktywną zakładką jej grupy i sekcje jako odnośniki przewijające (wygląd z makiety v2); kotwice sekcji z ich `id`.
- **Sprawdzamy:** kopia szablonu z grupą „Uruchomienie” (instalacja, zależności, jak sprawdzić) renderuje się jak w makiecie v2; grupa rozdzielona inną sekcją → błąd przy starcie.

**Krok 79. `--rerender`: nowy wygląd bez wywołań modelu**
- **Funkcja:** zmiana szablonu HTML, CSS, tytułów, kolejności czy grup widoczna w kilka sekund, bez kosztów.
- **Robimy:** `main.py --rerender`: wczytuje `project_map.json` i `guide_content.json` z `dev_agents_doc/` bez czyszczenia katalogu (`create_run_store(clear=False)`) i renderuje `guide.html` z bieżącym szablonem; sekcja bez treści (np. dodana po przebiegu) pokazuje zaślepkę „[brak treści - przepisz zakładkę: --reuse-notes --tabs …]”; brak plików z poprzedniego przebiegu → czytelny błąd.
- **Sprawdzamy:** po pełnym przebiegu robota 02 zmiana tytułu i kolejności sekcji w YAML + `--rerender` → zmiana widoczna, reszta treści bez zmian, zero wywołań modelu w logu.

**Krok 80. `--reuse-notes` i `--tabs`: przepisanie wybranych zakładek** `[zgoda]`
- **Funkcja:** po zmianie sekcji (nowe polecenie, przeniesienie) przepisujemy tylko dotknięte zakładki, bez ponownej analizy kodu - najdroższej części przebiegu.
- **Robimy:** `--reuse-notes`: wczytuje `project_map.json`, `plan.json` i `notes/*.json`, pomija skan i analityków, uruchamia resztę przebiegu (diagramy, pisarze, recenzja, finalize); `--tabs a,b` (tylko z `--reuse-notes`): wczytuje też diagramy i pozostałe zakładki (`tabs/*.json`), przepisuje tylko wskazane zakładki, składa treść i renderuje, bez recenzji; w obu trybach katalog wyników nie jest czyszczony. `--tabs` to proste wywołania czystych funkcji agentów (reguła 2 `AGENTS.md`), bez osobnego grafu.
- **Sprawdzamy:** robot 02: `--reuse-notes` - w logu brak wywołań analityka; zmiana polecenia jednej sekcji + `--reuse-notes --tabs bledy` → zmieniona tylko ta zakładka (porównanie `tabs/*.json`); brak notatek → czytelny błąd.

**Krok 81. Instrukcja „Jak zmieniać przewodnik” i próba na żywo**
- **Funkcja:** zmiana sekcji po konsultacji z zespołem to rutyna - dla użytkownika, inżyniera i każdego asystenta AI, który dostanie repo.
- **Robimy:** `dev_log/jak_zmieniac_przewodnik.md` - przepisy krok po kroku, każdy z listą plików i poleceniem testu: (1) tytuł, kolejność, grupa, przeniesienie sekcji - YAML + `--rerender` albo `--reuse-notes --tabs`; (2) nowe polecenie dla sekcji; (3) nowa sekcja istniejącego typu z istniejącymi danymi; (4) nowa sekcja z nowymi faktami z kodu - funkcja w `guide_providers.py`; (5) nowa informacja od analityka - pole w notatce, wejście w `writer_inputs.py`, pełny przebieg (uwaga na limit pól bramki); (6) nowy typ wyświetlania - typ w `guide_template.py`, makro w `guide.html.j2`, widok w `render.py`, pola w `guide_content.py`, zaślepka w `guide_placeholders.py`; (7) zmiana zakładek (nowa, usunięta, kolejność). Próba: użytkownik wymyśla zmianę, inżynier wykonuje ją według instrukcji.
- **Sprawdzamy:** próba kończy się edycją tylko YAML i jednym przebiegiem `--reuse-notes --tabs`; luki w instrukcji poprawione.

**Krok 82. Pełny przebieg robota 03**
- **Funkcja:** potwierdzenie, że duży robot przechodzi cały przebieg po zmianach fazy G i zawężeniu danych pisarzy.
- **Robimy:** `main.py --project <robot 03>`; w raporcie czas, koszt, największe prompty, ostrzeżenia; ewentualne poprawki jako kroki 82a….
- **Sprawdzamy:** `guide.html` robota 03 powstaje bez przerwania; ostrzeżenia (jeśli są) uzasadnione w logu. ✅ **M7**

### Faza J - Treść deweloperska i wiarygodność

Cel: zakładka Przegląd deweloperski z tabelą systemów (makieta v2), zasady wiarygodności z uwag zespołu, przepis na nowy scenariusz i ostrzeżenia przebiegu w przewodniku.

**Krok 83. Lista systemów firmy w bazie wiedzy (`systems.md`)**
- **Funkcja:** agenci nazywają systemy tak, jak zna je zespół, a RTPO rozpoznają jako standard.
- **Robimy:** `knowledge_base/knowledge/systems.md` - sekcja na system: Omni, CRM FIX, CRM Mobile, Campus (nazwa, rodzaj, „po czym poznać” - na start nazwy w kodzie, np. klasa `OmniPage`; do uzupełnienia na mieście), RTPO jako standardowa baza raportowa z trybem offline do lokalnego SQLite o tej samej strukturze (ten sam system, nie osobna baza); nowa opcja configu `knowledge.always: [systems.md]` - pliki dołączane zawsze, jak pliki technologii i frameworków (`collect_knowledge_files`); w `frameworks/roboforge.md` akapit o raportowaniu do RTPO i trybie offline, jeśli framework go ma.
- **Sprawdzamy:** wiedza analityka i pisarza zawiera `systems.md`; nieistniejący plik w `knowledge.always` → błąd przy starcie.

**Krok 84. Analityk rozpoznaje systemy** `[zgoda]`
- **Funkcja:** każdy kontakt robota z systemem zewnętrznym jest zanotowany: jaki system, jak, do czego i na jakiej podstawie.
- **Robimy:** `NoteSystem` w notatce analityka: `name` (z `systems.md` albo wywnioskowana), `on_list`, `channel` (gui | api | database | file_share | onedrive | internet | other), `purpose`, `evidence` (klasa, moduł, adres albo import - z plikiem i linią), `access` (wymagany dostęp), `certain`; zasada w prompcie: zgadywanie nazwy dozwolone tylko z podstawą w kodzie, **nie ma systemu bez śladu w kodzie**; pomiar schematu (`probe_schema`) - przy przekroczeniu limitu pól `NoteDetails` dzielone na dwie odpowiedzi (wzorzec kroku 50).
- **Sprawdzamy:** notatki robota 03: Omni, CRM FIX, CRM Mobile (z listy, GUI), Campus (API), RTPO (baza, tryb offline), udział sieciowy, OneDrive - każdy z podstawą; robot 02: tylko pliki lokalne, bez wymyślonych systemów.

**Krok 85. Szablon v2, część 1: Przegląd deweloperski (W2, W8, W10, W11)**
- **Funkcja:** deweloper ma w jednej zakładce uruchomienie, strukturę, systemy i dostępy oraz konfigurację, jak w makiecie v2.
- **Robimy:** w `guide_template.yaml` (kod tylko dla nowego wejścia `notatki.systemy` w katalogu): zakładka „Przegląd deweloperski” z grupami Uruchomienie, Struktura projektu, Systemy i dostępy, Konfiguracja; sekcje `systemy` (tabela pięciu kolumn), `srodowisko` (tabela), `wejscie_wyjscie`, metryczka jako „Konfiguracja”; zakładka „Dla dewelopera” znika (kolejność czytania, konwencje, zależności zewnętrzne → grupa Struktura; „Całość w pięciu zdaniach” i „Warstwy” usunięte - dublują opis biznesowy i graf zależności); w zakładce Błędy nowa sekcja `uwagi_do_kodu`; opis robota, jak czytać i pojęcia zostają tymczasowo w zakładce „Opis” do kroku 101.
- **Sprawdzamy:** robot 03 (`--reuse-notes`, notatki z kroku 84): tabela systemów kompletna i zgodna z notatkami, systemy spoza listy oznaczone; robot 02 bez wymyślonych systemów; wygląd zgodny z makietą v2.

**Krok 86. Wiarygodność: stan faktyczny, zalecenia osobno (W12)**
- **Funkcja:** przewodnik opisuje, jak jest, a nie jak powinno być (uwagi 2 i 10 zespołu).
- **Robimy:** `guide_goals.md`: tylko fakty z notatek; brak danych → „nie wynika z kodu”; zalecenia wyłącznie w „Uwagach do kodu”; instalacja i uruchomienie tylko z plików robota (README, pliki zależności, uruchamiające, konfiguracja) - bez kroków „jak powinno być”; lista słów-zaleceń (np. „warto”, „należy”, „zaleca się”, „powinien”) w configu `quality.advice_words` i w promptach jako zmienna; prompt analityka: wskazówki opiekuna rozdzielone na fakty („żeby zmienić X, zmień Y”) i zalecenia (oznaczone, trafiają tylko do `uwagi_do_kodu` przez wejście `notatki.zalecenia`); te same zasady w promptach pisarza i recenzenta.
- **Sprawdzamy:** przewodniki robotów 02 i 03: wyszukanie słów-zaleceń poza „Uwagami do kodu” - zero trafień; wyrywkowa weryfikacja 5 stwierdzeń z kodem.

**Krok 87. Przepis „Nowy scenariusz biznesowy” (W4)**
- **Funkcja:** gotowa instrukcja dodania nowego scenariusza (uwaga 9 zespołu): które pliki zmienić, co od zmiany zależy, co przetestować.
- **Robimy:** `Recipe` z polami `dependencies` i `checks` (schemat, makro, zaślepka); polecenie sekcji `przepisy`: przepis „Nowy scenariusz biznesowy” obowiązkowy, gdy robot rozgałęzia się po rodzaju sprawy albo rekordu (inaczej krótki opis, czego by wymagał); wejścia `notatki.rozszerzenia`, `notatki.przebieg`, `diagram`; `check_tab`: brak tego przepisu przy niepustych punktach rozszerzeń → problem.
- **Sprawdzamy:** robot 03: przepis wskazuje konkretne funkcje i gałęzie, zależności (np. raport RTPO, wpisy konfiguracji) i testy; robot 02: przepis nowego formatu pliku.

**Krok 88. Ostrzeżenia przebiegu w przewodniku (W6, W13)**
- **Funkcja:** czytelnik widzi, które fragmenty kodu nie zostały przeanalizowane i dlaczego - przewodnik nie udaje kompletności.
- **Robimy:** dostawca `ostrzezenia_przebiegu` w `guide_providers.py` (ostrzeżenia z kroku 69, zapisane w `GuideContent`); sekcja w zakładce Błędy, widoczna tylko przy ostrzeżeniach, i czerwony znacznik w nagłówku przewodnika z odnośnikiem.
- **Sprawdzamy:** przebieg z wymuszoną porażką jednostki (test z kroku 69) → sekcja i znacznik widoczne; przebieg bez ostrzeżeń → brak sekcji i znacznika.

**Krok 89. Przebieg kontrolny fazy J**
- **Funkcja:** ocena treści deweloperskiej przed przebudową przepływu.
- **Robimy:** pełne przebiegi robotów 02 i 03; obserwacje w raporcie; uwagi użytkownika jako kroki 89a….
- **Sprawdzamy:** użytkownik ocenia zakładki Przegląd deweloperski, Zmiany i Błędy.

### Faza K - Przepływ dwupoziomowy

Cel: diagram główny pokazuje ścieżki i warunki ich uruchomienia, a każda ścieżka ma własny mały diagram i krok po kroku (uwagi 3-6 i 8 zespołu). Ścieżka = spójny fragment procesu; część wspólna kilku ścieżek to osobna ścieżka „wspólna”. Model danych jest rekurencyjny (ścieżka może wołać ścieżkę wspólną), generujemy dwa poziomy.

**Krok 90. Schemat dwóch poziomów i jego sprawdzanie** `[zgoda]`
- **Funkcja:** dane diagramu głównego i diagramów ścieżek z odwołaniami między nimi, sprawdzane kodem.
- **Robimy:** w `guide_content.py`: rodzaj klocka `path` i pole `path_id`; `PathFlow` (`id`, `name`, `kind`: main | alternative | error | shared, `when` - kiedy występuje, `summary`, `graph: FlowGraph`); `ProcessFlows` (`main: FlowGraph`, `paths: list[PathFlow]`). W `flow.py`: sprawdzenie diagramu głównego (klocki-ścieżki wskazują istniejące ścieżki, każda ścieżka osiągalna z głównego albo wołana z innej), brak cyklu odwołań, każdy diagram ścieżki przez istniejące `validate_flow`; układ liczony osobno dla każdego diagramu. Stare pole `GuideContent.flow` zostaje do kroku 97 (przejście w jednym miejscu).
- **Sprawdzamy:** dane przykładowe robota 02 (ścieżki: Inicjalizacja - wspólna, Obsługa pliku, Odrzucenie pliku, Raport) - zero problemów; zepsute przypadki (odwołanie do nieistniejącej ścieżki, cykl, ścieżka nieosiągalna) → czytelne problemy.

**Krok 91. Wiele diagramów na stronie (`guide.js`)**
- **Funkcja:** skrypt rysuje dowolną liczbę diagramów, każdy z własnymi danymi i wierszami „krok po kroku” - warunek zakładki Ścieżki.
- **Robimy:** przebudowa rysowania i wierszy z jednego diagramu (`#flow`, `#flow-data`, `#flowrows`) na kontenery z własnymi danymi; klocek-ścieżka (kształt, kliknięcie → kotwica ścieżki); bez zmian wyglądu pojedynczego diagramu.
- **Sprawdzamy:** obecny przewodnik robota 02 (`--rerender`) wygląda identycznie; strona testowa z trzema diagramami - każdy rysuje się i podświetla niezależnie; konsola przeglądarki bez błędów.

**Krok 92. Zakładki Przepływ główny i Ścieżki procesu w rendererze (W1, W3, W7)** `[zgoda]`
- **Funkcja:** wygląd z makiety v2 na danych przykładowych, zanim powstaną nowi agenci.
- **Robimy:** typ `flow` rysuje diagram główny (klocki-ścieżki z odnośnikami, lista ścieżek z „kiedy”); typ `paths` w nowej postaci: dla każdej ścieżki nagłówek (nazwa, rodzaj, kiedy, wejście i wyjście wyliczone z diagramu głównego, odnośnik do etapu Opisu biznesowego), diagram, krok po kroku z poprzedni/następny, poprzednia/następna ścieżka, „↑ diagram główny”; legenda w panelu bocznym, przyklejona i zwijana; nowe źródło sekcji `flow` (treść od autorów diagramów) w `guide_template.py`; zaślepki dwupoziomowe w `guide_placeholders.py`.
- **Sprawdzamy:** `--render-only` robotów 02 i 03 - zgodność z makietą v2, odnośniki i nawigacja działają, także w wąskim oknie.

**Krok 93. Czytelność diagramów: podświetlanie i rozgałęzienia (uwaga 4 zespołu)**
- **Funkcja:** po najechaniu na strzałkę albo jej opis podświetlają się oba, po najechaniu na klocek - jego strzałki; rozgałęzienia i nakładające się połączenia łatwo odróżnić.
- **Robimy:** w `guide.js`: strzałka i etykieta w jednej grupie SVG ze wspólnym podświetleniem; klocek podświetla strzałki wchodzące i wychodzące; etykieta gałęzi przy wyjściu z decyzji; równoległe strzałki między tymi samymi wierszami rozsunięte.
- **Sprawdzamy:** diagram testowy z trzema gałęziami i pętlą - podświetlenia działają, etykiety nie nachodzą na siebie; zrzut w raporcie.

**Krok 94. Autor diagramu głównego (bez grafu)** `[zgoda]`
- **Funkcja:** diagram wysokopoziomowy: jakie ścieżki ma proces i kiedy która się uruchamia, oraz specyfikacja każdej ścieżki dla jej autora.
- **Robimy:** w `agents/flow_writer.py` funkcja `write_main_flow()`: wejście - zwarte notatki (cel, rola w przepływie, kroki procesu, obsługa błędów, tytuły czynności z funkcją i linią, bez pełnych `reads`/`writes`) i `diagram_rules.md`; odpowiedź: diagram główny (start, koniec, decyzje, klocki-ścieżki) i lista `PathSpec` (id, nazwa, rodzaj, kiedy, opis, **zakres**: jednostki i funkcje ścieżki); sprawdzenie kodem (krok 90), jedno ponowienie z problemami; zasady w `diagram_rules.md`: ścieżka = spójny fragment, część wspólna = ścieżka `shared`, każda jednostka w zakresie jakiejś ścieżki; prompty `flow_main/*` (model z profilu `flow_writer`).
- **Sprawdzamy:** roboty 02 i 03 z zapisanych notatek: diagram główny spójny, ścieżki pokrywają wszystkie jednostki (lista niepokrytych pusta albo uzasadniona), nazwy ścieżek zrozumiałe biznesowo (ocena użytkownika).

**Krok 95. Autor ścieżki (bez grafu)** `[zgoda]`
- **Funkcja:** szczegółowy diagram jednej ścieżki z krokami „czyta - co się dzieje - zapisuje”, z małego, skupionego promptu.
- **Robimy:** nowy moduł `agents/path_writer.py`, funkcja `write_path_flow()`: wejście - specyfikacja ścieżki, czynności z notatek ograniczone do jej zakresu (filtr po jednostce i funkcji - zwykły kod), lista innych ścieżek do odwołań; odpowiedź: `FlowGraph` ścieżki (klocek `path` dla wywołania ścieżki wspólnej); `validate_flow` i jedno ponowienie; prompty `flow_path/*` (model z profilu `flow_writer`).
- **Sprawdzamy:** robot 03, ścieżka z długiego skryptu: diagram mieści się w `flow.max_nodes`, 5 losowych klocków zgodnych z kodem (linie), prompt kilkukrotnie mniejszy niż prompt autora całego diagramu (log).

**Krok 96. Graf: diagram główny, ścieżki równolegle, sprawdzenie całości**
- **Funkcja:** dwupoziomowy przepływ jako etap przebiegu.
- **Robimy:** węzły `flow_main` → `Send` na każdą ścieżkę → `flow_path` → `flow_check` (kod: sprawdzenie całości z kroku 90, problemy do logu i ostrzeżeń) → `plan_tabs`; pole stanu `flows` (diagramy ścieżek przez reducer listy); zapis `flows/main.json` i `flows/<id>.json`; podgląd postępu „ścieżka n/N”.
- **Sprawdzamy:** test grafu z udawanymi modelami, bez sieci; przebieg robota 02 - pliki w `flows/` i linie postępu.

**Krok 97. Pisarze, składanie i zaślepki na nowych danych**
- **Funkcja:** wszystkie zakładki korzystają z przepływu dwupoziomowego; stary pojedynczy diagram znika.
- **Robimy:** wejścia katalogu `diagram.glowny` i `diagram.sciezki` zamiast `diagram`; odwołania pisarzy do klocków w postaci `ścieżka/klocek` i czyszczenie błędnych odwołań dla tej postaci; `assemble` składa `GuideContent.flows`; usunięcie starego pola `flow`, pliku `flow.json` i dawnego typu `paths` (zakładka Ścieżki powstaje z diagramów); `guide_template.yaml`: zakładki Przepływ główny i Ścieżki procesu według makiety v2.
- **Sprawdzamy:** pełny przebieg robota 02 - przewodnik z obiema zakładkami; odnośniki z Błędów i Zmian prowadzą do właściwych klocków; wyszukanie w kodzie: brak użyć starego pola `flow`.

**Krok 98. Pętla recenzji na wielu diagramach**
- **Funkcja:** recenzent wskazuje problem w diagramie głównym albo w konkretnej ścieżce i poprawiany jest tylko wskazany diagram.
- **Robimy:** adresaci uwag: `flow:main`, `flow:<id ścieżki>`, id zakładki; `review_loop.py`: uwaga do diagramu głównego → nowy diagram główny i wszystkie ścieżki od nowa (zmieniają się specyfikacje), uwaga do ścieżki → tylko ta ścieżka, potem zakładki odwołujące się do zmienionych diagramów; recenzent dostaje diagramy w zwartej postaci.
- **Sprawdzamy:** test z udawanym recenzentem: uwaga do jednej ścieżki → przepisana tylko ona i zakładki z odwołaniami (log); uwaga do diagramu głównego → wszystkie ścieżki.

**Krok 99. Przebieg kontrolny fazy K**
- **Funkcja:** ocena nowego przepływu i porównanie ze wzorcem czynności robota 03.
- **Robimy:** pełne przebiegi robotów 02 i 03; porównanie ścieżek robota 03 z `symulacja_wzorzec.log` (czy każda czynność z wzorca ma klocek w jakiejś ścieżce - lista w raporcie); uwagi użytkownika jako kroki 99a….
- **Sprawdzamy:** użytkownik (najlepiej z zespołem) ocenia czytelność; brakujące czynności zapisane. ✅ **M8**

### Faza L - Opis biznesowy i jakość

Cel: zakładka Opis biznesowy zbudowana na ścieżkach i zasady z uwag zespołu pilnowane kodem i recenzentem.

**Krok 100. Typ sekcji `stages` (etapy procesu)** `[zgoda]`
- **Funkcja:** opis procesu etapami powiązanymi ze ścieżkami: każdy etap ma czynności językiem biznesu i odnośnik do szczegółów technicznych.
- **Robimy:** `Stage` (`title`, `path_id`, `points`) w `guide_content.py`; typ `stages` w `guide_template.py`, makro w `guide.html.j2` (wygląd z makiety v2), widok w `render.py`, pola pisarza, zaślepka; `check_tab`: `path_id` wskazuje istniejącą ścieżkę (błędne czyszczone po ponowieniu, jak odwołania do klocków). Przy okazji sprawdzenie w praktyce przepisu „nowy typ wyświetlania” z `jak_zmieniac_przewodnik.md` (luki poprawione).
- **Sprawdzamy:** przykładowa treść - etapy z odnośnikami, kliknięcie przewija do ścieżki; błędny `path_id` → problem.

**Krok 101. Zakładka Opis biznesowy (W5, W9)**
- **Funkcja:** biznesowy opis robota: krótko na początku, potem szczegółowo i krok po kroku - tylko fakty, bez szczegółów technicznych.
- **Robimy:** w `guide_template.yaml` zakładka „Opis biznesowy” (`heading: project`): W skrócie, Jak czytać ten przewodnik, Proces krok po kroku (`stages`), Co powstaje, Sytuacje wyjątkowe, Pojęcia; usunięcie tymczasowej zakładki „Opis”; nowe wejście `notatki.biznes` (cel, czynności z tytułami i opisami, kroki procesu, obsługa błędów, wejścia, wyjścia) oraz `diagram.sciezki` i wiedza `systems.md`; polecenia: poziom szczegółów - konkretne czynności, **bez** ścieżek plików, selektorów, adresów, protokołów, nazw funkcji i modułów (lista zakazów w `guide_goals.md`); etapy w kolejności ścieżek z diagramu głównego, każda ścieżka ma etap; wnioski oznaczone „wywnioskowane”.
- **Sprawdzamy:** robot 03: każdy etap ma odpowiednik w `symulacja_wzorzec.log` i odwrotnie (lista w raporcie); wyszukanie zakazanych elementów (`\`, `.py`, `http`, `xpath`, nazwy funkcji z notatek) w zakładce - zero trafień; robot 02: opis zrozumiały dla osoby bez wiedzy technicznej (ocena użytkownika).

**Krok 102. Sprawdzenia kodem i recenzent: zasady z uwag zespołu (W12)**
- **Funkcja:** zasady z uwag zespołu pilnowane automatycznie, nie tylko proszone w promptach.
- **Robimy:** `check_tab` (zwykły kod): każda ścieżka ma etap w zakładce z sekcją `stages`; słowa z `quality.advice_words` poza „Uwagami do kodu” → problem; recenzent: treść spoza notatek, zalecenie poza „Uwagami do kodu”, szczegół techniczny w opisie biznesowym, ścieżka bez „kiedy”, krok bez pokrycia w notatkach; puste pole i „nie wynika z kodu” nadal nie są uwagą.
- **Sprawdzamy:** celowo zepsuta treść (zalecenie w instalacji, ścieżka pliku w opisie biznesowym, etap bez ścieżki) → problemy od kodu i uwagi recenzenta; poprawna treść → brak uwag.

**Krok 103. Pełny przebieg kontrolny na robotach 02 i 03**
- **Funkcja:** cały nowy przewodnik oceniony na dwóch skrajnie różnych robotach.
- **Robimy:** pełne przebiegi; czas, koszt, ostrzeżenia i liczba rund recenzji w raporcie; porównanie z wzorcem czynności robota 03.
- **Sprawdzamy:** oba przewodniki kompletne; lista uwag użytkownika.

**Krok 104. Ocena zespołu**
- **Funkcja:** zespół, który zgłosił uwagi, sprawdza, czy zostały rozwiązane.
- **Robimy:** przewodniki robotów 02 i 03 pokazane zespołowi; uwagi zapisane w `dev_log/uwagi_zespolu_02.md` (podsumowanie od użytkownika); każda uwaga przyjęta jako krok 104a… albo odrzucona z powodem.
- **Sprawdzamy:** użytkownik zamyka listę uwag. ✅ **M9**

### Faza N - Ergonomia

**Krok 105. README (dawny krok 63)**
- **Funkcja:** instrukcja dla kolejnego dewelopera.
- **Robimy:** `README.md`: instalacja, uruchomienie i tryby przebiegu (`--render-only`, `--rerender`, `--reuse-notes`, `--tabs`), przełączenie na miasto, pliki w `dev_agents_doc/` (w tym `run_log.txt`, `usage.json`, `warnings.json`, `flows/`), dodanie frameworku Pythona, dodanie technologii, dodanie systemu do `systems.md`, odnośnik do `dev_log/jak_zmieniac_przewodnik.md`.
- **Sprawdzamy:** wykonanie instrukcji od zera na świeżym klonie (na Kwadracie) kończy się działającym przebiegiem.

**Krok 106. Przebieg kontrolny na prawdziwym projekcie (dawny krok 62)**
- **Funkcja:** sprawdzenie na prawdziwym projekcie, najlepiej takim, który zespół uważa za trudny w utrzymaniu.
- **Robimy:** pełny przebieg; obserwacje (jakość diagramów, opis biznesowy, czas, koszt, ostrzeżenia) w raporcie; poprawki jako nowe kroki.
- **Sprawdzamy:** przewodnik powstaje; lista obserwacji i proponowanych kroków w raporcie.

### Faza O - Miasto

**Krok 107. Klon i środowisko na mieście (dawny krok 64)**
- **Funkcja:** narzędzie zainstalowane w środowisku firmowym.
- **Robimy:** `git clone`, `py -V:3.14 -m venv venv`, `pip install -r requirements.txt`.
- **Sprawdzamy:** `python main.py --help`.

**Krok 108. Konfiguracja miejska (dawny krok 65)**
- **Funkcja:** przełączenie na firmową bramkę bez zmian w kodzie.
- **Robimy:** zmienne użytkownika `BAZOOKA_KEY`, `BAZOOKA_URL`; w `config.yaml` zakomentowanie linii z Kwadratu i odkomentowanie miejskich.
- **Sprawdzamy:** `python -m dev_agents.config` pokazuje miejskie nazwy zmiennych i modeli; `python -m dev_agents.llm` zwraca odpowiedź firmowego modelu.

**Krok 109. `probe_llm` i `probe_schema` na mieście (dawny krok 66)**
- **Funkcja:** sprawdzenie, czy firmowa bramka obsługuje `json_schema` i ile pól schematu przyjmuje.
- **Robimy:** `python -m scripts.probe_llm --profile small` i `--profile medium`; `scripts/probe_schema.py` na obu profilach (notatka analityka, schematy zakładek, specyfikacje ścieżek); jeśli `json_schema` nie działa albo limit jest niższy - metoda z rekomendacji i ewentualny podział schematów (wzorzec kroku 50).
- **Sprawdzamy:** diagnoza w raporcie, config zgodny z rekomendacją.

**Krok 110. Przebieg `--render-only` na mieście (dawny krok 67)**
- **Funkcja:** skan, zapis w `dev_agents_doc/` i otwieranie HTML w firmowym środowisku, zanim pójdą wywołania modelu.
- **Robimy:** `python main.py --project <robot> --render-only`.
- **Sprawdzamy:** `guide.html` otwiera się w firmowej przeglądarce bez internetu; drzewo i zależności poprawne.

**Krok 111. Pełny przebieg na mieście (dawny krok 68)**
- **Funkcja:** przewodnik dla prawdziwych robotów z pracy, w tym tego, na którym narzędzie padło (skrypty po ok. 2000 linii).
- **Robimy:** `python main.py --project <robot>` na robocie, który się wywalił, i na jednym typowym; uzupełnienie „po czym poznać” w `systems.md` na podstawie prawdziwych nazw klas, okien i adresów.
- **Sprawdzamy:** `guide.html` w `<robot>\dev_agents_doc\`, przebieg bez przerwania, tabela systemów zgodna z wiedzą zespołu, diagramy pozwalają opowiedzieć proces, treść zweryfikowana wyrywkowo. ✅ **M10**

### Później (poza MVP)

- Implementacje technologii na podstawie kontraktu z `technologies/base.py`: UiPath (kolega), Robot Framework, NICE APA - każda jako osobna seria kroków według rozdziału „Dodanie technologii” z README.
- Kolejne frameworki Pythona: wpisy w `scan.frameworks` i pliki wiedzy.
- Wyniki poza katalogiem analizowanego projektu (`--output-dir`) - pozwoliłoby uruchamiać pełne przebiegi na robocie 01 bez zapisu w jego katalogu.
- Trzeci poziom diagramów (ścieżki w ścieżkach), jeśli bardzo duże roboty będą go potrzebować - model danych już na to pozwala.
- Opcjonalnie: odczyt kodu frameworku z venv (`site-packages` albo instalacja edytowalna) dla funkcji wołanych przez robota, gdy plik wiedzy nie wystarcza.
- Wznawianie przerwanego przebiegu (checkpointer).
- Testy automatyczne (pytest) dla skanera, `flow.py`, katalogów `writer_inputs` i `guide_providers` oraz renderera; `ruff` z `target-version = "py314"`.
- Eksport przewodnika do Markdown (ten sam `GuideContent`, drugi szablon).
- Batch API przy dokumentowaniu wielu projektów naraz.
