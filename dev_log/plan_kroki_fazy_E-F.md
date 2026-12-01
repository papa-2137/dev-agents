# Dev-Agents: kroki planu - archiwum faz E-F (kroki 40-59)

Kroki zrealizowane (2026-11-26 - 2026-11-27), przeniesione bez zmian z `plan_kroki.md`. Aktualne kroki: **`dev_log/plan_kroki.md`**. Wpisy wykonania: `raport_wykonania_fazy_E.md`, `raport_wykonania_fazy_F_*.md`, `raport_wykonania.md`.

Roboty testowe: **01** = `tests\01_rpa_challange_roboforge`, **02** = `tests\02_robot_bez_frameworku`.

---

### Faza E - Prompty i baza wiedzy

**Krok 40. Przenieś z doc-agents: `prompts.py`**
- **Funkcja:** prompty poza kodem - zmiana polecenia dla agenta bez programowania.
- **Robimy:** `render_prompt(prompts_dir, agent, variables)` → `(system, user)`, Jinja2 ze `StrictUndefined`.
- **Sprawdzamy:** wyrenderowanie przykładowego promptu; brak zmiennej → błąd.

**Krok 41. Przenieś z doc-agents: `knowledge.py`**
- **Funkcja:** spis bazy wiedzy, z którego planner wybiera pliki, i bezpieczny odczyt tylko wewnątrz bazy.
- **Robimy:** parser `index.md` (plik, „Kiedy użyć:”, „Tagi:”), `read_kb_file` z blokadą ścieżek spoza bazy.
- **Sprawdzamy:** wydruk wpisów; próba odczytu `..\config.yaml` → odrzucona.

**Krok 42. Treść bazy wiedzy**
- **Funkcja:** wiedza, której nie ma w kodzie: dla kogo piszemy przewodnik, poziom szczegółów diagramu, konwencje zespołu, cykl życia frameworku.
- **Robimy:** `guide_goals.md` (nowy: odbiorca, ton, poziom szczegółów, oznaczanie informacji wywnioskowanych i braków, sekrety wpisane wprost dosłownie i oznaczone, ryzykowne miejsca, ścieżki procesu); `diagram_rules.md` (osobny plik dla autora diagramu: **zasady diagramu** - jeden klocek na czynność widoczną dla biznesu, każdy kontakt z systemem zewnętrznym jako osobny klocek, pętle i decyzje jawnie, nazwy klocków czasownikiem, **na diagramie tylko decyzje widoczne dla biznesu - warunki techniczne i zagnieżdżone schodzą do opisu kroku**, limit ok. 30 klocków); `technologies/python.md` (z `python_conventions.md` z doc-agents) i `frameworks/roboforge.md` (z `rpa_framework.md` z doc-agents, z cyklem życia Roboforge) - po jednym pliku na technologię i framework, żeby dodanie kolejnych było dopisaniem pliku; metoda opcjonalna `Technology.knowledge_file()` wskazuje plik technologii; pliki technologii i wykrytych frameworków trafiają do agentów zawsze, niezależnie od wyboru plannera, dlatego `index.md` zawiera tylko pliki do wyboru (`guide_goals.md`, `diagram_rules.md`).
- **Sprawdzamy:** `python -m dev_agents.knowledge` wypisuje wszystkie wpisy indeksu.

### Faza F - Graf i agenci

**Krok 43. Pierwszy graf: tylko skan**
- **Funkcja:** szkielet przepływu LangGraph, do którego kolejno dołączamy agentów.
- **Robimy:** `pip install langgraph` (+ `requirements.txt`); `context.py` (`RunContext`: config, `RunStore`, modele agentów, spis bazy wiedzy, szablon przewodnika); `state.py` (ścieżka projektu, mapa, graf zależności); `graph.py`: `START → scan → END`.
- **Sprawdzamy:** `python -m dev_agents.graph` wypisuje stan końcowy z mapą projektu.
- **Uczymy się:** `StateGraph`, węzeł jako funkcja, częściowa aktualizacja stanu, `Runtime[RunContext]`.

**Krok 44. `main.py` uruchamia graf**
- **Funkcja:** jeden sposób uruchamiania narzędzia - przez graf.
- **Robimy:** zamiana bezpośredniego skanu na wywołanie grafu (zostaje `--render-only`).
- **Sprawdzamy:** wynik taki sam jak w kroku 29.

**Krok 45. Podgląd postępu**
- **Funkcja:** na ekranie widać, który etap trwa i ile trwał - kilkuminutowy przebieg nie wygląda jak zawieszenie.
- **Decyzje użytkownika (1C, 2A):** postęp raportują same węzły przez funkcję `report` w `RunContext`, a nie strumień LangGraph (tryb `tasks` wymaga checkpointera, tryb `updates` nie ma zdarzenia startu); linie tylko na ekran, bez pliku.
- **Robimy:** nowy `dev_agents/progress.py`: `format_line` (`[GG:MM:SS] etap: tekst`), `format_seconds` (`0,4 s`), `print_line` (z natychmiastowym opróżnieniem bufora) i menedżer kontekstu `Stage` (start, `note()` w trakcie pracy, koniec `gotowe w X s - wynik` albo `BŁĄD po X s - Typ: komunikat` z puszczeniem wyjątku dalej); `RunContext.report` i `build_context(app_config, store, report)`; węzeł `scan` owinięty w `Stage`; `main.py` podaje `print_line` i po grafie wypisuje `razem: X s`. Każdy kolejny węzeł owija pracę w `Stage` i dopisuje `note()` tam, gdzie praca jest długa.
- **Sprawdzamy:** `python -m dev_agents.progress` (etap udany, z postępem, bez wyniku, z błędem, format czasu); test grafu sprawdza dwie linie postępu węzła `scan`; przebieg `main.py` wypisuje start i koniec węzła `scan` z czasem i `razem`.

**Krok 46. `schemas.py` - plan**
- **Funkcja:** wynik pracy plannera: kolejność i wskazówki dla analityków oraz wiedza dla agentów.
- **Decyzje (rekomendowane, tryb pracy fazy F: 1A, 2A, 3A):** analizujemy wszystkie jednostki z mapy (planner ustala kolejność i wskazówki, brakujące jednostki dopisze kod w kroku 47; bez pola `skipped`); pliki wiedzy w trzech listach (analitycy, autor diagramu, pisarze); bez pola `optional_sections` (opcjonalną sekcję pisarz pomija sam, gdy nie ma treści - zasada szablonu).
- **Robimy:** w `schemas.py` `AnalysisTask` (`unit` - nazwa jednostki z mapy, `hint` - wskazówka) i `Plan` (`summary`, `tasks`, `analyst_knowledge`, `flow_knowledge`, `writer_knowledge`); `Field(description=...)`, schemat płaski bez `anyOf`.
- **Sprawdzamy:** ręcznie złożony plan robota 02, wydruk JSON i zgodność po odczycie; schemat JSON klasy `Plan` bez `anyOf` i z opisem przy każdym polu; plan bez `summary` i `tasks` odrzucony przy odczycie.

**Krok 47. Agent planner (bez grafu)**
- **Funkcja:** podsumowanie robota, kolejność i wskazówki dla analityków oraz wiedza dla kolejnych agentów.
- **Decyzje (rekomendowane, tryb pracy fazy F):** poprawki planu zwykłym kodem po odpowiedzi modelu (`complete_plan`): zadanie z nieznaną jednostką usuwane, powtórzone usuwane, jednostka pominięta przez plannera dopisywana na końcu z pustą wskazówką (analizujemy wszystko), plik wiedzy spoza spisu albo powtórzony usuwany; każda poprawka to uwaga w linii postępu; mapa projektu w prompcie bez pola `root` (ścieżka dysku niepotrzebna modelowi), z dosłowną treścią plików zależności, konfiguracji i uruchamiających, bez kodu źródłowego.
- **Robimy:** `dev_agents/agents/planner.py` (`build_planner_variables`, `complete_plan`, `create_plan`, `planner_node` w `Stage`, `print_plan`), prompty `prompts/planner/system.md` i `user.md`, pole `plan` w `RunState`; węzeł dołącza do grafu krok 48.
- **Sprawdzamy:** `python -m dev_agents.agents.planner` bez modelu (prompt bez kodu i bez ścieżki, z treścią konfiguracji i spisem wiedzy; poprawianie planu z pięcioma błędami; węzeł z udawanym modelem: `plan.json`, linie postępu); `python -m dev_agents.agents.planner <katalog robota>` z prawdziwym modelem czyta `dev_agents_doc/project_map.json` i wypisuje plan - dla robota 02 zadania `przetwarzanie.py`, potem `raport.py`, `run.bat` w podsumowaniu jako start, wiedza: `diagram_rules.md` dla autora diagramu i `guide_goals.md` dla pisarzy.

**Krok 48. Graf: scan → planner**
- **Funkcja:** planner jako etap przepływu.
- **Robimy:** węzeł planner w grafie (START → scan → planner → END), zapis `plan.json`; wspólny udawany model `dev_agents/fakes.py` (`FakeStructuredModel`) do testów agentów bez sieci; `main.py` wypisuje linię o planie (liczba zadań, pliki wiedzy).
- **Sprawdzamy:** przebieg tworzy `plan.json`; podgląd postępu pokazuje liczbę zadań; test grafu na udawanym modelu sprawdza pełność planu, zapis `plan.json` i linie postępu.

**Krok 49. `schemas.py` - notatka analityka (W1-W7)**
- **Funkcja:** ustrukturyzowana wiedza o jednej jednostce kodu - surowiec dla wszystkich zakładek.
- **Robimy:** `ModuleNote` przeniesiony z doc-agents (przeznaczenie, automatyzowana aplikacja, kroki procesu, obsługa błędów, wejścia/wyjścia, konfiguracja, zależności, pułapki, wskazówki) i rozszerzony o: **czynności z odwołaniem do funkcji i linii, z danymi czytanymi i zapisywanymi** (surowiec diagramu), **ustawienia z konfiguracji i ze stałych w kodzie z miejscami użycia (plik:linia)** (surowiec metryczki), **trudne miejsca z uzasadnieniem** (surowiec „Ryzykownych miejsc”), **rolę w przepływie** (np. metoda wołana przez framework), **dostęp sieciowy** (adresy, porty, systemy), **wymagania uruchomieniowe** (aplikacje, sterowniki, konta, nazwy zmiennych), **punkty rozszerzeń**, **możliwe błędy z objawem i naprawą**, **konwencje**, **kandydatów do słowniczka**; przy wnioskach flaga pewności. Wszystkie listy mogą być puste, a pola tekstowe przyjmują „nie wynika z kodu” - schemat nie zmusza modelu do wymyślania. Dodatkowo `part`/`parts` dla notatek z kawałków długiej funkcji (krok 51).
- **Decyzje (krok zrobiony, poprawione w kroku 50):** pierwsza wersja schematu (z polami domyślnymi i `ge=1`) nie przeszła na bramce Kwadratu przy pierwszym prawdziwym wywołaniu analityka: najpierw 400 `property 'minimum' is not supported` (ograniczenia liczbowe), potem 400 `The compiled grammar is too large`. Pierwsza hipoteza (koszt rośnie z liczbą pól opcjonalnych) była błędna - biblioteka openai i tak wysyła wszystkie pola jako wymagane. **Limit zmierzony** skryptem `scripts/probe_schema.py` na prawdziwej bramce (model small, `json_schema`): przechodzi schemat do **48 pól po rozwinięciu klas zagnieżdżonych** (pole klasy użytej dwa razy liczy się dwa razy), 49 już nie (płaski obiekt: 40 OK, 80 odpada; `ModuleNote` od 16. pola, 49 pól); osobny limit: najwyżej **16 pól typu `tekst albo null`**; brak ograniczeń liczbowych. Bez znaczenia: głębokość zagnieżdżenia (5 poziomów OK), enumy `Literal` (40 pól OK), wielokrotne użycie tej samej klasy (16 razy OK), pola z wartością domyślną. Wersja końcowa: schemat notatki rozbity na dwie odpowiedzi modelu - `NoteFlow` (przebieg: 22 pola) i `NoteDetails` (ustawienia, wymagania, ryzyka: 32 pola) - a `ModuleNote(NoteDetails, NoteFlow)` to ich złożenie (54 pola, nie jest wysyłany do modelu); wszystkie pola wymagane (model zwraca `[]` albo `""`), bez ograniczeń liczbowych i długościowych, bez `part`/`parts` (notatki kawałków z kroku 51 składa kod), ustawienia w klasie `NoteSetting`, dostęp sieciowy w `NoteRequirement` (rodzaj `network`), flaga `certain` tylko przy czynnościach i ustawieniach (w tabelach niepewność to tekst `[wywnioskowane]`); dane czynności to `DataRef` z `guide_content.py`; `process_steps` obok `actions`. Test pilnuje: schematy dla modelu (`Plan`, `NoteFlow`, `NoteDetails`) mają najwyżej `MAX_MODEL_SCHEMA_PROPERTIES` = 40 pól (`count_schema_properties()`, zapas względem 48), brak `anyOf`, brak ograniczeń, opis przy każdym polu, części dają razem dokładnie pola `ModuleNote`.
- **Uwaga na kroki 53-56 (zmierzone):** liczba pól po rozwinięciu klas: `FlowGraph` 19 (mieści się), `GuideBlock` 45 i `GuideTab` 47 (tuż pod limitem 48 bramki, ponad limitem testu 40), `GuideContent` 69 (nie idzie do modelu). Przed pierwszym prawdziwym wywołaniem pisarzy (krok 55) schemat odpowiedzi musi mieć najwyżej 40 pól: osobny, wąski schemat na typ sekcji zamiast jednego `GuideBlock` ze wszystkimi typami, albo kilka wywołań na zakładkę; test grafu/pisarza dodaje `count_schema_properties()` dla każdego schematu wysyłanego do modelu. Test `python -m dev_agents.schemas` już wypisuje UWAGĘ dla schematów ponad limitem.
- **Sprawdzamy:** ręcznie złożona notatka, wydruk JSON; notatka z pustymi punktami rozszerzeń przechodzi walidację; notatka minimalna; schemat bez `anyOf` i z opisem przy każdym polu; odrzucenie błędnych danych.

**Krok 50. Agent analityk (bez grafu)**
- **Funkcja:** zrozumienie jednej jednostki kodu: pełny kod z numerami linii + jednostki z zakresami + konfiguracja i pliki uruchamiające + wybrana wiedza → notatka.
- **Robimy:** `agents/analyst.py` przeniesiony z doc-agents i dostosowany do nowej notatki; kod podawany z numerami linii (żeby odwołania w notatce były dokładne); limit `analysis.max_file_size_kb` (większy plik - analiza po kawałkach z kroku 51); prompty `analyst/*`.
- **Decyzje (krok zrobiony):** `analysis.max_file_size_kb: 100` w `config.yaml` (plik większy - `ValueError` z nazwą pliku, po kawałkach dopiero krok 51); wspólne `agents/common.py` (wybór i skład plików wiedzy: technologia, frameworki, pliki plannera; numerowanie linii) zamiast kopii w każdym agencie; kod i pliki tekstowe z numerami linii `   12| kod`; pliki `secret` nigdy nie są czytane; kod poprawia odpowiedź modelu (nazwa jednostki z zadania, linia czynności spoza pliku → 0, `part`/`parts` = 1) i zgłasza uwagi; test z argumentami `<katalog robota> <jednostka>` woła prawdziwy model, niczego nie zapisuje (można podać robota 01 - czytany jest tylko kod jednostki i pliki tekstowe). **Notatka w dwóch wywołaniach modelu na jednostkę** (`NoteFlow` i `NoteDetails`, ten sam kod, opis części w `prompts/analyst/part_flow.md` i `part_details.md`, składanie `merge_note()`), bo cała notatka ma więcej pól niż przyjmuje bramka; koszt: kod jednostki wysyłany dwa razy.
- **Sprawdzamy:** notatka dla `main.py` robota 01: cykl życia Roboforge jako przepływ wołany przez framework, adresy stron w dostępie sieciowym, sensowne punkty rozszerzeń i błędy, odwołania do linii zgodne z kodem, niepewność oznaczona.

**Krok 51. Analityk: długie pliki po kawałkach**
- **Funkcja:** plik na setki linii jest przeczytany w całości, w porcjach - opis robota „spaghetti” opiera się na kodzie, nie na domysłach.
- **Robimy:** w `agents/analyst.py`: plik dłuższy niż `analysis.chunk_lines` dzielony zwykłym kodem po granicach jednostek z `units()`; jednostka dłuższa niż limit dzielona po liczbie linii (z małym zakładem); kawałki analizowane **po kolei**, każdy z: listą jednostek pliku (gdzie jest), krótkim podsumowaniem poprzednich kawałków i swoim kodem z numerami linii; notatki kawałków (`part`/`parts`) składane zwykłym kodem w jedną notatkę (czynności w kolejności linii, błędy, wejścia i wyjścia bez duplikatów). Podgląd postępu pokazuje „kawałek 3/7”.
- **Decyzje (krok zrobiony):** logika podziału i składania w osobnym module `agents/chunks.py` (bez modelu, własny test): `split_ranges` tnie po końcach jednostek z `units()` leżących w drugiej połowie kawałka, a bez takiej granicy w środku z zakładem `analysis.chunk_overlap_lines` (10); `plan_chunks` pakuje krótkie pliki jednostki razem, długi plik tnie (jednostka krótsza niż `analysis.chunk_lines` = 300 to jeden kawałek, jak dotąd); każdy kawałek to dwa wywołania modelu (`NoteFlow`, `NoteDetails`) z tym samym kodem z **bezwzględnymi numerami linii**, listą jednostek pliku z kontekstu projektu i podsumowaniem poprzednich kawałków składanym przez kod z ich notatek (cel i tytuły pierwszych 8 czynności); sekcja `<kawalek>` w `prompts/analyst/user.md` (warunkowa, tylko gdy kawałków więcej niż jeden); `merge_chunk_notes`: cele połączone, rola w przepływie z pierwszego niepustego kawałka, listy bez powtórzeń (czynności po tytule, funkcji i linii - zakład nie dubluje), ustawienia z tym samym kluczem łączą `used_in`; `analyze_unit` dostaje funkcję `note` do linii postępu "kawałek 3/7: zakres" (węzeł z kroku 52 poda `Stage.note`); `analysis.max_file_size_kb` zostaje twardym limitem pliku (błąd z nazwą pliku), a o podziale decyduje `analysis.chunk_lines`; test configu sprawdza dwa nowe pola. Koszt: kod jednostki idzie do modelu dwa razy na kawałek.
- **Sprawdzamy:** robot 02: `run()` analizowana w kilku kawałkach; złożona notatka zawiera czynności z całego zakresu linii (porównanie ręczne z kodem); krótkie pliki robota 01 analizowane jednym wywołaniem.

**Krok 52. Graf: równolegli analitycy**
- **Funkcja:** analiza wszystkich jednostek naraz.
- **Robimy:** krawędź warunkowa `dispatch_analysts` za plannerem: `Send("analyst", {project_map, plan, task})` na każde zadanie; węzeł `analyst_node` (w `agents/analyst.py`) woła `analyze_unit` z `Stage.note` i zapisuje `notes/<jednostka>.json`; w stanie pola `task` i `notes` (reducer `operator.add`); `analysis.max_concurrency` (4) w configu, przekazane jako `config={"max_concurrency": n}` przez `graph.run_config()` (main.py i test); test na udawanym analitykach (dwa wywołania na kawałek).
- **Sprawdzamy:** liczba notatek = liczba zadań; podgląd postępu pokazuje analityków z czasami.
- **Uczymy się:** `Send`, reducery, równoległe węzły.

**Krok 53. Agent autor diagramu (bez grafu) (W1)**
- **Funkcja:** diagram całego procesu od startu do końca, z notatek wszystkich analityków - kręgosłup przewodnika.
- **Robimy:** `agents/flow_writer.py` (czysta funkcja `write_flow()` + węzeł); odpowiedź jako `FlowGraph`; po odpowiedzi `flow.validate_flow()` - przy problemach albo ostrzeżeniu o rozmiarze jedno ponowne wywołanie z listą problemów w prompcie; prompty `flow_writer/*`; zasady diagramu (`diagram_rules.md`) i wiedza technologii/frameworka idą w `<baza_wiedzy>`; do promptu tylko pola przebiegu notatek (`NoteFlow`), w kolejności zadań planu; ponowienie wybiera lepszą z dwóch wersji (mniej problemów), niespójny diagram jest zwracany z listą problemów, nie przerywa przebiegu; `state.flow`; bez podpinania do grafu (krok 54).
- **Sprawdzamy:** diagram robota 02 z notatek z `dev_agents_doc/notes/` (bez ponownej analizy; robot 01 dopiero, gdy będzie sposób zapisu wyników poza jego katalogiem - notatki zawierają hasła dosłownie): spójne według `validate_flow`, diagram robota 02 mieści się w limicie mimo funkcji spaghetti, podgląd HTML zakładki Przepływ; z samego diagramu da się opowiedzieć proces (ocena użytkownika).

**Krok 54. Graf: autor diagramu po analitykach**
- **Funkcja:** diagram jako etap przepływu, zanim powstaną pozostałe zakładki.
- **Robimy:** węzeł `flow_writer` (z kroku 53) po analitykach (krawędź `analyst -> flow_writer` czeka na wszystkich), zapis `flow.json`, diagram w stanie; test grafu z udawanym autorem diagramu; `main.py` wypisuje liczbę klocków.
- **Sprawdzamy:** przebieg tworzy `flow.json`; podgląd postępu pokazuje liczbę klocków i wynik sprawdzenia spójności.

**Krok 55. Agent pisarz zakładki (bez grafu) (W2, W4, W6, W7)**
- **Funkcja:** treść jednej zakładki: sekcje z `guide_template.yaml`, napisane z notatek, mapy projektu, konfiguracji i **gotowego diagramu** (ścieżki, błędy i przepisy odwołują się do numerów klocków).
- **Robimy:** `agents/writer.py` (czysta funkcja `write_tab()` + węzeł `writer_node`, pola stanu `tab_id`, `tabs`); odpowiedź modelu w schemacie zakładki budowanym z sekcji zakładki (`tab_response_model`, tylko pola potrzebne sekcjom, ≤40 pól) i zamienianym na `GuideTab`; pole szablonu `writer_adds` dla sekcji `scanner`/`code`, do których pisarz dokłada wiersze lub zdania (drzewo, ryzykowne miejsca, kolejność czytania); kod sprawdza wynik (`check_tab`: brak wymaganej sekcji, liczba komórek wiersza, wpis metryczki bez znaczenia, ścieżka główna, odwołania do klocków) i raz ponawia; sekcje `scanner`/`code` wypełnia kod, model tylko sekcje `llm`; pisarz zakładki Przegląd dostaje pliki konfiguracyjne i ustawienia z notatek i zwraca `config_items` (metryczkę) - znaczenie po jednym zdaniu na klucz, z oznaczeniem „wywnioskowane”, gdy nie wynika wprost z kodu lub komentarza; pisarz zakładki Błędy - komentarze do „Ryzykownych miejsc” z trudnych miejsc w notatkach; prompty `writer/*`.
- **Sprawdzamy:** zakładki „Przegląd i uruchomienie” i „Ścieżki procesu” z istniejących notatek i `flow.json` - wydruk JSON i podgląd HTML; ścieżki odwołują się do istniejących klocków; każdy klucz metryczki ma znaczenie.

**Krok 56. Graf: równolegli pisarze + składanie treści**
- **Funkcja:** wszystkie pozostałe zakładki pisane naraz, potem złożone w jedną treść ze sprawdzeniem kompletności.
- **Robimy:** węzeł `plan_tabs` (kod: `tab_ids` ze stanu = zakładki szablonu z sekcjami dla pisarza) i drugi `Send` (`dispatch_writers`, po jednym pisarzu na zakładkę poza Przepływem), zapis `tabs/<zakładka>.json`; węzeł `assemble` (`assemble.py`, kod): `GuideContent` z diagramem i zakładkami w kolejności szablonu (bez bloków skanera - sekcje scanner/code wypełnia renderer z mapy projektu), braki wymaganych sekcji, odwołania do nieistniejących klocków, wpisy metryczki bez znaczenia, problemy diagramu, `guide_content.json`; braki nie przerywają przebiegu.
- **Sprawdzamy:** wszystkie zakładki w `tabs/`, `guide_content.json` kompletny, braki (jeśli są) wypisane.

**Krok 57. Graf: render i finalize**
- **Funkcja:** gotowy przewodnik HTML na końcu przebiegu.
- **Robimy:** węzeł `finalize`: render `guide_content.json` → `dev_agents_doc/guide.html`.
- **Sprawdzamy:** pełne przebiegi na robotach 01 i 02 tworzą `guide.html` z treścią we wszystkich zakładkach; w robocie 02 przepływ funkcji spaghetti opisany kawałek po kawałku, bez zgadywania.

**Krok 58. Agent recenzent (bez grafu)**
- **Funkcja:** kontrola jakości: braki i spójność sprawdza kod, prawdziwość i konkretność ocenia model.
- **Robimy:** `ReviewResult` (`approved`, `issues`, `suggestions`) i `ReviewIssue` (`target`: `flow` albo id zakładki pisarza, `section_id`, `description`) w `schemas.py`; `agents/reviewer.py` (`review_guide`, `reviewer_node` zapisujący `review.json`, pole stanu `review`; kod sprawdza adresata, sekcję i opis uwagi, ponawia raz, odrzuca uwagi bez adresata, ustawia `approved`; wiedza: pliki plannera dla pisarzy i autora diagramu; węzeł niepodpięty do grafu - to krok 59); prompty `prompts/reviewer/`; prompt: `issues` = zdanie niepoparte notatkami, sprzeczność, brak kroku lub ścieżki, **diagram zbyt ogólny** (czynność widoczna w notatkach bez klocka), ogólnik zamiast wskazówki, sekret, **treść wymyślona tam, gdzie notatki mówią „nie wynika z kodu”**, diagram przeładowany szczegółami technicznymi; `suggestions` = powtórzenia, sformułowania, styl. **Puste pole albo „nie wynika z kodu” nie jest uwagą.**
- **Sprawdzamy:** recenzja `guide_content.json` z poprzedniego przebiegu, wydruk uwag z przypisaniem do zakładek.

**Krok 59. Graf: pętla recenzji tylko dla części z uwagami**
- **Funkcja:** poprawki celowane: przepisywany jest diagram lub tylko zakładki, których dotyczą uwagi.
- **Robimy:** graf assemble -> reviewer -> krawędź warunkowa `dispatch_review` (koniec albo `flow_fix`, albo `Send` do pisarzy zakładek z uwagami); `flow_fix_node` poprawia diagram z uwagami recenzenta, potem `dispatch_rewrites` wysyła `Send` do zakładek z uwagami i zakładek odwołujących się do klocków (ścieżki z `node_id`); pisarz i autor diagramu dostają poprzednią wersję i uwagi (`previous_tab`, `review_issues`) już w pierwszym wywołaniu; nowa wersja zakładki dochodzi na koniec `tabs` (assemble bierze ostatnią); `limits.max_review_rounds: 2` w `config.yaml` (liczba recenzji; decyzję `fixes_pending` liczy reviewer, bo krawędź widzi tylko stan); historia `review_NN.json`; logika wyboru w `review_loop.py`; `main.py` wypisuje podsumowanie recenzji.
- **Sprawdzamy:** przy limicie 2 widać jedną rundę poprawek, przepisane tylko części z uwagami, końcowy `guide.html`; ręczna weryfikacja kilku stwierdzeń z kodem i ocena diagramów obu robotów przez użytkownika. ✅ **M5**
- **Uczymy się:** krawędzie warunkowe, cykl w grafie, `Send` z krawędzi warunkowej.
