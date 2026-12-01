# Dev-Agents: plan wytwarzania

Zespół agentów (LangGraph), który na podstawie kodu projektu RPA (głównie robota w Pythonie) tworzy **przewodnik po robocie** w postaci jednego, samowystarczalnego pliku HTML - dla biznesu (co robot robi) i dla dewelopera (jak go uruchomić, zrozumieć, zmienić i naprawić). Wzorem stylu jest przewodnik `docs/doc-agents-dokumentacja.html` z projektu doc-agents, a wzorem układu - makieta `dev_log/guide_mockup.html` (do fazy F) i **`dev_log/guide_mockup_v2.html`** (od fazy H).

Projekt jest **bliźniakiem doc-agents pisanym od zera**. Zasady pracy i kodu: `AGENTS.md` w katalogu głównym (kopia: `dev_log/zasady_pracy.md`). Kroki: **`dev_log/plan_kroki.md`** (od kroku 60); kroki zrealizowane: `plan_kroki_fazy_A-D.md`, `plan_kroki_fazy_E-F.md`. Notatki inżyniera: `dev_log/raport_wykonania.md`. Zmiany przewodnika: `dev_log/jak_zmieniac_przewodnik.md` (powstaje w kroku 81).

Gryps: **„towar”** = ten projekt (dev-agents), **„Kwadrat”** = miejsce, w którym towar powstaje, **„miasto”** = praca (środowisko firmowe, w którym towar będzie używany). Towar powstaje na Kwadracie i jest wypychany na miasto.

Stan na 2026-12-01: fazy A-F zakończone (kroki 1-59, M1-M5). Po pierwszych próbach i rozmowie z zespołem plan przebudowany - powody i decyzje w sekcji 9.

---

## 1. Wymagania produktu

Przewodnik musi pozwolić **osobie z biznesu zrozumieć, co robot robi**, a **deweloperowi zainstalować i uruchomić robota, opowiedzieć jego przebieg, wprowadzić typową zmianę i naprawić typową awarię** - bez czytania całego kodu. Nadrzędne: **najpierw poprawność i użyteczność dla osoby utrzymującej kod, potem wygląd** (W12).

| # | Wymaganie | Gdzie w przewodniku | Skąd dane | Kroki |
|---|---|---|---|---|
| W1 | **Diagram przepływu (MUST), dwa poziomy:** diagram główny - jakie ścieżki ma proces i kiedy która się uruchamia; diagram każdej ścieżki - start, strzałki, klocki do końca, decyzje, pętle, błędy. Z diagramów da się opowiedzieć proces na poziomie biznesowo-technicznym. Czytelność ważniejsza niż ozdobniki. | **Przepływ główny** i **Ścieżki procesu** | autorzy diagramów (model) + kod (sprawdzenie spójności, układ) | 32, 36, 53-54 → 90-99 |
| W2 | **Uruchomienie:** instalacja i uruchomienie krok po kroku (tylko z plików robota), pełne zależności do skopiowania, jak sprawdzić, że działa. | **Przegląd deweloperski**, grupa Uruchomienie | kod (pliki zależności dosłownie) + notatki analityków | 23, 34-35, 55 → 85 |
| W3 | **Krok po kroku dla każdej ścieżki:** dla każdego klocka co czyta, co się dzieje (moduł, funkcje), co zapisuje; przejście do poprzedniego i następnego kroku; klikalne odnośniki; szczegóły po najechaniu. | **Ścieżki procesu** | te same dane co diagram ścieżki (jedno źródło) | 37 → 91-93 |
| W4 | **Zmiany i rozszerzenia:** gdzie co zmienić, przepisy dopasowane do robota, w tym **„Nowy scenariusz biznesowy”** (pliki do zmiany, zależności, co przetestować). | **Zmiany i rozszerzenia** | notatki analityków (punkty rozszerzeń) | 34, 55 → 87 |
| W5 | **Jak czytać przewodnik** - na początku. | **Opis biznesowy**, druga sekcja | kod (karty z opisów zakładek w szablonie) | 33 → 101 |
| W6 | **Błędy i naprawa:** typowe awarie (objaw, przyczyna, gdzie szukać, jak naprawić), ryzykowne miejsca, znane ograniczenia, **Uwagi do kodu** (jedyne miejsce zaleceń), **Ostrzeżenia przebiegu** (fragmenty nieprzeanalizowane). | **Błędy i naprawa** | notatki analityków + kod (długość jednostek, ostrzeżenia) | 35, 55 → 85, 88 |
| W7 | **Ścieżki procesu:** dla każdej - kiedy występuje, jakie kroki obejmuje, skąd wchodzi i dokąd wychodzi, powiązanie z krokiem po kroku i z etapem opisu biznesowego. | **Ścieżki procesu** | autorzy diagramów | 90-99 |
| W8 | **Konfiguracja (metryczka):** plik i miejsce wczytania, systemy, pliki wejściowe i wyjściowe, logi, konta i zmienne, przełączniki; pełna konfiguracja: klucz, wartość (hasło wpisane wprost widoczne i oznaczone jako ryzykowne), znaczenie, gdzie używany; ustawienia ze stałych w kodzie z plikiem i linią. | **Przegląd deweloperski**, grupa Konfiguracja | pliki konfiguracyjne jako tekst + notatki analityków | 24, 30-31, 35, 55 → 85 |
| W9 | **Opis biznesowy:** krótki opis wysokopoziomowy, potem szczegółowo i krok po kroku wszystko, co wynika z kodu - konkretne czynności (np. „kliknięcie Start”, „odczyt całej tabeli i wybór numerów stacjonarnych”), **bez** ścieżek plików, selektorów, adresów, protokołów, nazw funkcji; etapy odpowiadają ścieżkom; tylko fakty, wnioski oznaczone. | **Opis biznesowy** | notatki analityków + ścieżki | 100-102 |
| W10 | **Systemy i dostępy:** jedna tabela systemów, z którymi robot się komunikuje: nazwa (z listy firmowej `systems.md` albo wywnioskowana, z oznaczeniem), sposób (GUI, API, baza, udział sieciowy, OneDrive, internet), do czego, **podstawa w kodzie** (klasa, moduł, adres, import), wymagany dostęp; RTPO jako baza standardowa (tryb offline SQLite to ten sam system); tabela środowiska (Python, przeglądarka i sterowniki, zmienne środowiskowe, uprawnienia, dyski). | **Przegląd deweloperski**, grupa Systemy i dostępy | notatki analityków + `systems.md` | 83-85 |
| W11 | **Struktura i nawigacja:** zakładka → grupa → sekcja, menu z podpunktami; legenda diagramów w zwijanym panelu bocznym, stale widoczna; nazwa robota w nagłówku raz. | całość | szablon (kod) | 77-78, 92 |
| W12 | **Wiarygodność (nadrzędne):** przewodnik pokazuje stan faktyczny kodu i środowiska, nie sugeruje, jak powinny wyglądać; czego nie da się ustalić ze źródeł - „nie wynika z kodu”; zalecenia tylko w „Uwagach do kodu”. | całość | prompty, `guide_goals.md`, sprawdzenia kodem, recenzent | 86, 102 |
| W13 | **Duże roboty:** robot z co najmniej dwoma skryptami po 2000+ linii przechodzi cały przebieg; nieudany fragment jest dzielony na mniejsze, a w ostateczności oznaczany ostrzeżeniem zamiast przerywać przebieg; każda awaria zostawia log. | - | kod (podział, log) | 61-70, 82 |

**Styl:** identyczny ze wzorcem - minimalizm, biały papier, czarne linie, **czerwień tylko dla decyzji, pętli i ostrzeżeń**, szarości dla opisów. Informacje wywnioskowane oznaczone znacznikiem „wywnioskowane”.

---

## 2. Układ przewodnika (od fazy H)

| # | Zakładka | Grupy i sekcje (w kolejności) |
|---|---|---|
| 1 | **Opis biznesowy** (nagłówek: nazwa robota) | W skrócie · Jak czytać ten przewodnik · Proces krok po kroku (etapy = ścieżki, z odnośnikami) · Co powstaje · Sytuacje wyjątkowe · Pojęcia |
| 2 | **Przegląd deweloperski** | **Uruchomienie:** instalacja i uruchomienie, zależności do skopiowania, jak sprawdzić · **Struktura projektu:** drzewo, graf zależności, kolejność czytania, konwencje · **Systemy i dostępy:** tabela systemów, środowisko, wejście i wyjście · **Konfiguracja:** metryczka |
| 3 | **Przepływ główny** | diagram ścieżek z warunkami uruchomienia, lista ścieżek z „kiedy występuje”, legenda w panelu bocznym |
| 4 | **Ścieżki procesu** | dla każdej ścieżki: nagłówek (rodzaj, kiedy, wejście/wyjście, etap opisu biznesowego), diagram, krok po kroku; nawigacja poprzednia/następna |
| 5 | **Zmiany i rozszerzenia** | gdzie co zmienić · przepisy (w tym „Nowy scenariusz biznesowy”) |
| 6 | **Błędy i naprawa** | typowe awarie · ryzykowne miejsca · znane ograniczenia · uwagi do kodu · ostrzeżenia przebiegu (tylko gdy są) |

Dawna zakładka „Dla dewelopera” znika: kolejność czytania, konwencje i zależności zewnętrzne przechodzą do Struktury projektu; „Całość w pięciu zdaniach” i „Warstwy” dublowały opis biznesowy i graf zależności. Układ jest zapisany wyłącznie w `guide_template.yaml` - jego zmiana nie wymaga zmiany kodu (sekcja 3, „Zmienialność przewodnika”).

---

## 3. Ustalenia (decyzje projektowe)

| Obszar | Decyzja |
|---|---|
| Python | **3.14**, venv w katalogu `venv` (bez kropki). Zależności dopisywane ręcznie do `requirements.txt`, krok po kroku. |
| Orkiestracja | **LangGraph**. Graf (od fazy K): `scan → planner → analyst × N (Send) → flow_main → flow_path × M (Send) → flow_check → plan_tabs → writer × zakładki (Send) → assemble → reviewer ⇄ (flow_fix / writer z uwagami) → finalize`. |
| Przepływ dwupoziomowy | **Diagram główny powstaje najpierw** i dzieli proces na ścieżki (spójne fragmenty; część wspólna = ścieżka `shared`) z warunkami uruchomienia i zakresem (jednostki, funkcje). Potem **każda ścieżka osobno i równolegle** - autor ścieżki dostaje tylko czynności ze swojego zakresu (mały prompt, także dla dużych robotów). Model danych rekurencyjny (klocek `path` wskazuje ścieżkę, ścieżka może wołać ścieżkę wspólną), generujemy dwa poziomy. Spójność (odwołania, osiągalność, brak cykli) i układ liczy **kod**. Pozostałe zakładki odwołują się do klocków w postaci `ścieżka/klocek`, opis biznesowy do ścieżek. |
| Modele | Biblioteka OpenAI (`ChatOpenAI` z `base_url`), jeden provider `openai_compatible`. Na Kwadracie Claude przez warstwę zgodności OpenAI, na mieście firmowa bramka. **Structured output: `json_schema`**; limit pól schematu na bramce (zmierzony 48 na `small`) - schematy powyżej ok. 40 pól dzielimy na kilka odpowiedzi. |
| Konfiguracja | Jeden `config.yaml`. Każda wartość inna na mieście ma pod spodem zakomentowaną linię z wartością miejską. |
| Wynik | `dev_agents_doc/guide.html` w **katalogu głównym analizowanego projektu**, razem z artefaktami pośrednimi i logiem. HTML samowystarczalny: CSS i JS w środku, fonty systemowe, bez zasobów z internetu. |
| Treść a forma | **Model zwraca treść, nie HTML.** Treść to structured output z ogólnych bloków; układ HTML składa kod z szablonu Jinja2, wygląd według makiety. |
| **Szablon steruje wszystkim** | `guide_template.yaml` opisuje zakładki (`id`, `title`, `heading`, karta „jak czytać”, `lead`) i sekcje: `id`, `title`, `type` (jak wyświetlić - zamknięta lista), `source` (kto pisze: `llm` - pisarz, `flow` - autorzy diagramów, `scanner`/`code` - kod), `required`, `instruction`, `columns`, `technologies`, `writer_adds`, **`inputs`** (jakie dane dostaje pisarz - nazwy z katalogu `writer_inputs.py`), **`provider`** (skąd fakty z kodu - nazwa z katalogu `guide_providers.py`), **`group`** (grupa w zakładce i w menu). **Kod nie zna żadnej sekcji ani zakładki** i nie ma ukrytych reguł (np. „pierwsza sekcja tekstowa jest nagłówkiem”, „tabela ze źródłem code to ryzykowne miejsca”) - zachowanie wynika z pól szablonu. Szablon jest sprawdzany przy starcie (nieznany typ, wejście, dostawca, rozdzielona grupa → czytelny błąd). |
| **Zmienialność przewodnika** | Typowa zmiana po konsultacji z zespołem (tytuł, kolejność, grupa, przeniesienie sekcji, nowe polecenie, nowa sekcja istniejącego typu) to **edycja YAML** i: `--rerender` (sam wygląd, bez modelu) albo `--reuse-notes --tabs …` (przepisanie wybranych zakładek z zapisanych notatek, bez ponownej analizy kodu). Nowy rodzaj danych = jedna funkcja w katalogu i nazwa; nowa informacja od analityka = pole notatki + wejście + pełny przebieg; nowy typ wyświetlania = typ, makro, widok, pola, zaślepka. Przepisy: `dev_log/jak_zmieniac_przewodnik.md`. |
| Dane dla pisarzy | Pisarz zakładki dostaje **tylko dane zadeklarowane w `inputs` sekcji tej zakładki** (np. wybrane pola notatek, diagramy, pliki tekstowe, fakty kodu), każde we własnym znaczniku promptu. Prompt jest mniejszy (duże roboty), a przeniesienie sekcji przenosi jej dane. |
| Podział pracy kod - agenci | **Kod robi tylko to, co musi być pewne i jest proste dla każdej technologii:** drzewo, role plików, sekrety (tylko metadane), punkty wejścia, jednostki z zakresami linii, odwołania między plikami, pliki zależności, konfiguracyjne i uruchamiające dosłownie, spójność i układ diagramów, składanie HTML, karty „jak czytać”, log i zużycie tokenów. **Rozumienie kodu należy do agentów:** logika, ścieżki, metryczka, systemy, opis biznesowy, ryzyka. Metoda technologii, której nie da się napisać w ok. 40 liniach prostego kodu, oznacza wiedzę dla agenta. Prostota kodu ważniejsza niż oszczędność tokenów - ale twarde limity (kontekst, `max_tokens`, liczba pól schematu) rozwiązujemy prostymi mechanizmami: podział na kawałki, zawężenie danych, osobne wywołania na ścieżkę. |
| Odporność na duże pliki | Długi plik zawsze idzie do analizy po kawałkach (`analysis.chunk_lines`); `analysis.max_file_size_kb` to tylko bezpiecznik dla plików absurdalnych. Kawałek, który się nie uda (ucięta odpowiedź, zły schemat po ponowieniu, przekroczony kontekst), jest **dzielony na pół i analizowany sekwencyjnie**, aż do `analysis.min_chunk_lines`. Dopiero gdy nawet najmniejszy kawałek zawodzi, jednostka dostaje notatkę zastępczą z ostrzeżeniem, a przebieg idzie dalej; ostrzeżenie trafia do przewodnika. Błędy konfiguracji, kluczy i zapisu nadal przerywają przebieg od razu. |
| Log i zużycie | `dev_agents_doc/run_log.txt` (każdy etap i każde wywołanie modelu: cel, rozmiar promptu, tokeny, `finish_reason`, próba, czas, traceback błędu; zapis na bieżąco) i `usage.json` (tokeny, koszt, czas per agent). |
| Systemy | Lista systemów firmy w `knowledge_base/knowledge/systems.md` (na start: Omni, CRM FIX, CRM Mobile, Campus; RTPO jako baza standardowa z trybem offline SQLite), dołączana zawsze (`knowledge.always`). Systemy rozpoznaje **analityk** (zgodnie z zasadą „kod liczy minimum”): nazwa z listy albo wywnioskowana z nazw klas i modułów (np. `OmniPage`, `CRMFixActions`), zawsze z **podstawą w kodzie**; nie ma systemu bez śladu w kodzie; system spoza listy oznaczony. Rozszerzenie listy = edycja Markdowna. |
| Wiarygodność i zalecenia | Opis stanu tylko faktami z notatek; brak danych → „nie wynika z kodu”; **zalecenia wyłącznie w sekcji „Uwagi do kodu”** (zakładka Błędy); instalacja tylko z plików robota. Słowa-zalecenia (`quality.advice_words`) poza tą sekcją wykrywa kod; recenzent sprawdza zgodność z notatkami i brak szczegółów technicznych w opisie biznesowym. Puste pole albo „nie wynika z kodu” nie jest uwagą recenzenta. |
| Konfiguracja robota a sekrety | Pliki konfiguracyjne i uruchamiające robota trafiają do modelu **dosłownie, bez maskowania** - hasło wpisane wprost to błąd dewelopera, który ma wyjść w przewodniku jako ryzykowne miejsce. Pliki sekretów (certyfikaty, klucze, `.env`) - tylko metadane. |
| Rozszerzalność technologii | Rdzeń **nie zna żadnej technologii**. Nowa technologia (UiPath, NICE, Robot Framework) = klasa na kilkadziesiąt linii + plik wiedzy + ewentualnie sekcje szablonu z filtrem `technologies`. Nowy framework Pythona (także paczka w venv) = wpis w `scan.frameworks` + plik wiedzy, **bez zmian w kodzie**. W MVP tylko Python. |
| Różne style robotów | Robot bez frameworku, uruchamiany z `.bat`/`.ps1`, z ustawieniami w stałych albo „spaghetti” (funkcje na setki linii, warunki w warunkach) ma być opisany równie rzetelnie: kod z numerami linii, długość jednostek liczona przez kod, analiza po kawałkach, limit szczegółowości diagramu, uczciwe „nie wynika z kodu”. |
| Tryby przebiegu | pełny; `--render-only` (zaślepki, bez modelu i kluczy); `--rerender` (z zapisanej treści, bez modelu); `--reuse-notes` (bez skanu i analityków); `--reuse-notes --tabs a,b` (tylko wskazane zakładki, bez recenzji). Tylko tryb pełny i `--render-only` czyszczą `dev_agents_doc/`. |
| Bezpieczeństwo zapisu | W analizowanym projekcie zapisujemy wyłącznie w `dev_agents_doc/`; czyszczenie tylko katalogu ze znacznikiem narzędzia; skaner zawsze pomija `dev_agents_doc/`. |
| Testy | Ręczne, pod `if __name__ == "__main__":` w każdym module; udawane modele (`fakes.py`) dla testów bez sieci. Biblioteka testów poza zakresem MVP. |
| Dobór modeli | Planner i analityk na `small`; autorzy diagramów (główny i ścieżek - profil agenta `flow_writer`), pisarze i recenzent na `medium`. |
| Materiał testowy | Trzy roboty poza repo, w `C:\Users\jankiwoj_box\Documents\projects\claude\tests\`: **01** `01_rpa_challange_roboforge` (Roboforge edytowalnie, `requirements.txt` w UTF-16, fałszywy `certs/client.pfx`; tylko do odczytu), **02** `02_robot_bez_frameworku` (start z `.bat`, stałe w kodzie, jedna funkcja „spaghetti”), **03** `03_robot_hardcore` (kroki 63-65: dwa skrypty po 2000+ linii, klasy `OmniPage`, `CRMFixActions`, Campus API, RTPO z trybem offline SQLite, udział sieciowy, OneDrive; **tryb symulacji** z `symulacja_wzorzec.log` - wzorcem czynności do sprawdzania ścieżek i opisu biznesowego). |

### Lekcje, które ukształtowały ten plan

- `function_calling` na małym modelu losowo psuł schemat odpowiedzi - od początku `json_schema` i jedna wspólna funkcja wywołania modelu z czytelnym błędem i ponawianiem.
- Model generujący układ dokumentu był niestabilny - układ zawsze składa kod z szablonu, a wygląd zatwierdzamy na makiecie i danych przykładowych **przed** kodem (fazy D i H).
- Kilkuminutowy przebieg bez wydruku wyglądał jak zawieszenie - podgląd postępu od pierwszego grafu; od fazy G także log do pliku.
- Recenzent wymagający zera uwag zależał od losu - powtórzenia i sformułowania to sugestie, nie problemy.
- Framework zainstalowany edytowalnie nie leży w projekcie ani w venv - rozpoznajemy go po nazwach importowanych pakietów.
- venv o niestandardowej nazwie rozpoznajemy po `pyvenv.cfg`; obce pliki mogą być w UTF-16 z BOM.
- (2026-12-01) Robot ze skryptami po ok. 2000 linii wywrócił przebieg - twardy limit rozmiaru pliku i zasada „jedna nieudana jednostka przerywa przebieg”; bez logu nie dało się ustalić przyczyny. Stąd faza G.
- (2026-12-01) Jeden duży diagram i płaska lista sekcji były dla zespołu nieczytelne, a przewodnik miejscami „sugerował” zamiast opisywać. Stąd fazy H-L.

---

## 4. Docelowa struktura projektu

```
dev-agents/
├── main.py                       # argumenty → config → tryb (pełny, render-only, rerender, reuse-notes, tabs) → wynik
├── config.yaml                   # jedyny plik konfiguracyjny
├── requirements.txt
├── README.md
├── AGENTS.md                     # zasady pracy i kodu (obowiązujące)
├── .gitignore
│
├── dev_log/
│   ├── plan.md                   # ten plik
│   ├── plan_kroki.md             # kroki od 60
│   ├── plan_kroki_fazy_A-D.md    # kroki 1-39 (zrealizowane)
│   ├── plan_kroki_fazy_E-F.md    # kroki 40-59 (zrealizowane)
│   ├── raport_wykonania.md       # notatki inżyniera (+ archiwa raport_wykonania_fazy_*.md)
│   ├── zasady_pracy.md           # kopia AGENTS.md do wglądu
│   ├── uwagi_zespolu_01.md       # uwagi zespołu z 2026-12-01 (źródło sekcji 9); kolejne: uwagi_zespolu_02.md (krok 104)
│   ├── jak_zmieniac_przewodnik.md  # przepisy zmian przewodnika (krok 81)
│   ├── wiadomosc_start_poprawki_01.md  # wiadomość startowa dla inżyniera (od kroku 60)
│   ├── guide_mockup.html         # makieta v1 (wzorzec stylu)
│   └── guide_mockup_v2.html      # makieta v2 (wzorzec układu od fazy H)
│
├── prompts/
│   ├── planner/      system.md, user.md
│   ├── analyst/      system.md, user.md, part_flow.md, part_details.md
│   ├── flow_main/    system.md, user.md   # autor diagramu głównego (od kroku 94)
│   ├── flow_path/    system.md, user.md   # autor ścieżki (od kroku 95)
│   ├── writer/       system.md, user.md
│   └── reviewer/     system.md, user.md
│
├── knowledge_base/
│   ├── knowledge/
│   │   ├── index.md              # spis plików wybieranych przez plannera
│   │   ├── guide_goals.md        # odbiorca, ton, wiarygodność, zakazy w opisie biznesowym
│   │   ├── diagram_rules.md      # zasady diagramów i ścieżek
│   │   ├── systems.md            # lista systemów firmy (dołączana zawsze, od kroku 83)
│   │   ├── technologies/         # po jednym pliku na technologię
│   │   └── frameworks/           # po jednym pliku na framework
│   └── templates/
│       ├── guide_template.yaml   # zakładki, grupy i sekcje przewodnika (jedyne miejsce układu)
│       ├── guide.html.j2         # układ HTML (makra typów sekcji)
│       ├── guide.css
│       └── guide.js              # zakładki, menu, podpowiedzi, kopiowanie, diagramy (wiele na stronie)
│
├── scripts/
│   ├── probe_llm.py              # diagnostyka endpointu modelu
│   └── probe_schema.py           # pomiar limitu pól schematu na bramce
│
├── dev_agents/
│   ├── config.py, files.py, llm.py, prompts.py, knowledge.py
│   ├── guide_template.py         # wczytanie i sprawdzenie szablonu (typy, źródła, inputs, provider, group, heading)
│   ├── writer_inputs.py          # katalog danych dla pisarzy: nazwa → funkcja (od kroku 75)
│   ├── guide_providers.py        # katalog faktów kodu dla sekcji scanner/code: nazwa → funkcja (od kroku 76)
│   ├── guide_facts.py            # fakty z mapy projektu (drzewo, linie, długości, ryzykowne miejsca)
│   ├── guide_placeholders.py     # zaślepki dla --render-only i sekcji bez treści
│   ├── schemas.py                # mapa projektu, plan, notatka (z systemami), recenzja
│   ├── guide_content.py          # treść przewodnika, diagramy (główny i ścieżek), etapy
│   ├── scanner.py, dependencies.py
│   ├── flow.py                   # sprawdzenie spójności i układ diagramów (oba poziomy, odwołania, cykle)
│   ├── output.py                 # RunStore: dev_agents_doc/ (czyszczenie tylko w trybie pełnym i render-only)
│   ├── progress.py               # postęp na ekranie i w run_log.txt
│   ├── render.py                 # treść → guide.html (widoki typów sekcji, grupy, menu)
│   ├── assemble.py, finalize.py, review_loop.py
│   ├── context.py, state.py, graph.py
│   ├── fakes.py                  # udawane modele do testów
│   ├── agents/
│   │   ├── planner.py, analyst.py, chunks.py, common.py
│   │   ├── flow_writer.py        # autor diagramu głównego (+ poprawki z recenzji)
│   │   ├── path_writer.py        # autor ścieżki (od kroku 95)
│   │   ├── writer.py             # pisarz zakładki
│   │   └── reviewer.py
│   └── technologies/
│       ├── registry.py, base.py, python.py
│       └── robotframework.py, uipath.py, nice.py   # puste klasy z kontraktem
│
└── venv/                         # (git-ignored)

<analizowany projekt>/dev_agents_doc/
    .dev_agents_output            # znacznik: katalog należy do narzędzia
    run_log.txt, usage.json, warnings.json
    project_map.json, plan.json, notes/*.json, flows/main.json, flows/<ścieżka>.json,
    tabs/*.json, guide_content.json, review_NN.json, guide.html
```

---

## 5. Zasady wykonania planu

1. Każdy krok to **jedna testowalna zmiana**: „Funkcja”, „Robimy”, „Sprawdzamy”. Nie przechodzimy dalej, dopóki test kroku nie działa. **Po każdym kroku program działa** (pełny przebieg i `--render-only`).
2. **Tryb mieszany (od kroku 60):** krok oznaczony `[zgoda]` - inżynier przedstawia warianty i pliki, czeka na decyzję użytkownika; pozostałe kroki - wariant rekomendowany, opis po fakcie w raporcie (decyzje w tabeli), użytkownik testuje, robi commit i push i może cofnąć każdą decyzję.
3. Po każdym kroku inżynier uzupełnia `dev_log/raport_wykonania.md`; raport bliski 45 KB - archiwum zamkniętych wpisów (`raport_wykonania_fazy_*.md`).
4. Moduły uruchamiamy przez `python -m dev_agents.<moduł>` z katalogu głównego repo.
5. Wygląd odtwarzamy z makiety (od fazy H: `guide_mockup_v2.html`); zmiany wyglądu względem makiety tylko po decyzji użytkownika.
6. Kroki naprawcze, których nie da się przewidzieć (diagnoza, uwagi z przebiegów kontrolnych), dopisujemy jako `Na`, `Nb`… po decyzji użytkownika - bez przenumerowania planu.
7. Zmiana sekcji przewodnika w trakcie prac (np. po konsultacji z zespołem): najpierw według `jak_zmieniac_przewodnik.md` (od kroku 81), wpis w tabeli decyzji raportu.

---

## 6. Plan krok po kroku

Kroki od 60: **`dev_log/plan_kroki.md`**. Kamienie milowe: **M1-M5** osiągnięte (kroki 5, 8, 29, 39, 59) · **M6** makieta v2 zaakceptowana (krok 74) · **M7** robot 03 przechodzi pełny przebieg, a zmiana sekcji nie wymaga zmiany kodu (krok 82) · **M8** przepływ dwupoziomowy na robotach 02 i 03 (krok 99) · **M9** nowy przewodnik oceniony przez zespół (krok 104) · **M10** działa na mieście (krok 111).

Fazy: G Stabilność dużych robotów (60-70) · H Makieta v2 (71-74) · I Szablon steruje wszystkim (75-82) · J Treść deweloperska i wiarygodność (83-89) · K Przepływ dwupoziomowy (90-99) · L Opis biznesowy i jakość (100-104) · N Ergonomia (105-106) · O Miasto (107-111).

---

## 7. Docelowy `config.yaml` (szkic - zmiany względem stanu z kroku 59)

Pokazane tylko sekcje nowe albo zmienione; reszta jak w repo.

```yaml
llm:
  agents:
    planner: small
    analyst: small
    flow_writer: medium     # autor diagramu głównego i autorzy ścieżek
    writer: medium
    reviewer: medium

knowledge:                  # od kroku 83
  always: [systems.md]      # pliki wiedzy dołączane zawsze (obok plików technologii i frameworków)

analysis:
  long_unit_lines: 100
  chunk_lines: 300
  chunk_overlap_lines: 10
  min_chunk_lines: 60       # od kroku 68: najmniejszy kawałek przy dzieleniu na pół
  max_file_size_kb: 2048    # od kroku 67: tylko bezpiecznik - większy plik daje ostrzeżenie zamiast analizy
  max_concurrency: 4

flow:
  max_nodes: 30             # na jeden diagram (główny albo ścieżki)
  max_decisions: 8

quality:                    # od kroku 86
  advice_words: ["warto", "należy", "zaleca się", "zalecamy", "powinien", "powinno", "powinna", "sugerujemy"]

limits:
  max_review_rounds: 2

pricing:                    # od kroku 62, USD za 1M tokenów
  claude-haiku-5-5:  { input: 0.10, output: 0.50 }
  claude-sonnet-5-5: { input: 2.00, output: 10.00 }
```

Przykład sekcji szablonu po fazie I (fragment `guide_template.yaml`):

```yaml
tabs:
  - id: deweloper
    title: Przegląd deweloperski
    heading: title
    card_label: "2 · uruchomienie"
    card_text: Instalacja, struktura, systemy i dostępy, konfiguracja.
    sections:
      - id: instalacja
        group: Uruchomienie
        title: Instalacja i uruchomienie
        type: steps
        source: llm
        required: true
        inputs: [pliki.tekstowe, notatki.wymagania]
        instruction: >-
          Kroki tylko z plików robota (README, pliki zależności, uruchamiające)...
      - id: zaleznosci
        group: Uruchomienie
        title: Zależności do skopiowania
        type: code
        source: scanner
        provider: pliki_zaleznosci
        required: true
      - id: systemy
        group: Systemy i dostępy
        title: Systemy, z którymi robot się komunikuje
        type: table
        source: llm
        required: true
        columns: [System, Sposób, Do czego, Podstawa w kodzie, Wymagany dostęp]
        inputs: [notatki.systemy]
        instruction: >-
          Jeden wiersz na system ze wszystkich notatek...
```

---

## 8. Otwarte sprawy

- [x] Makieta v1 zaakceptowana (2026-11-26).
- [ ] Makieta v2 - akceptacja przed fazą I (krok 74).
- [ ] Przykład „sugerowania” z wygenerowanego przewodnika (od użytkownika) - doprecyzuje zasady w kroku 86; do tego czasu obowiązuje: zalecenia tylko w „Uwagach do kodu”.
- [ ] `systems.md`: „po czym poznać” dla Omni, CRM FIX, CRM Mobile, Campus - na mieście (krok 111); kolejne systemy dopisywane w miarę wykrywania.
- [ ] Robot z miasta, na którym narzędzie padło (skrypty po ok. 2000 linii) - test potwierdzający w kroku 111.
- [ ] Prawdziwy projekt do przebiegu kontrolnego (krok 106).
- [ ] Firmowa bramka: `json_schema` i limit pól schematu (krok 109).
- [ ] Język przewodnika (domyślnie polski) - sterowany promptami i bazą wiedzy, nie kodem.
- [ ] NICE APA: jakie pliki zawiera projekt - do opisu kontraktu w `technologies/nice.py`.

---

## 9. Skąd te zmiany (2026-12-01)

Po pierwszych przebiegach na prawdziwych robotach odbyła się rozmowa z zespołem. Podsumowanie uwag (z transkrypcji; pełna treść: `dev_log/uwagi_zespolu_01.md`) i dopiski użytkownika, z decyzją i krokami:

| Uwaga | Decyzja | Kroki |
|---|---|---|
| 1. Uporządkować sekcje - grupować hierarchicznie (np. środowisko ze zmiennymi, przeglądarką, Pythonem i uprawnieniami), mniej luźnych grup. | Nowy układ sześciu zakładek (sekcja 2), grupy sekcji i menu z podpunktami; środowisko w jednej tabeli. | 71-74, 78, 85 |
| 2. Pokazywać stan faktyczny; nie dopisywać informacji, których nie da się ustalić ze źródeł. | Zasady wiarygodności w promptach, `guide_goals.md`, sprawdzenia kodem i recenzent; zalecenia tylko w „Uwagach do kodu”. | 86, 102 |
| 3. Uczytelnić diagramy - kilka diagramów na różnych poziomach zamiast jednego dużego; czytelność i poprawność, nie ozdobniki. | Przepływ dwupoziomowy: diagram główny ścieżek + diagram każdej ścieżki. | 90-99 |
| 4. Powiązać opis ze strzałką (wspólne podświetlenie), ułatwić rozpoznawanie rozgałęzień i nakładających się połączeń. | Wspólne podświetlenie strzałki i etykiety, strzałki klocka, rozsunięte równoległe strzałki; mniejsze diagramy. | 93 |
| 5. Rozwinąć „krok po kroku” - przewodnik do czytania od góry do dołu, klikalne odnośniki. | Krok po kroku dla każdej ścieżki, odnośniki przewijające. | 91-92 |
| 6. Nawigacja: następny/poprzedni krok, powiązania kroków z diagramami i ścieżkami. | Przyciski poprzedni/następny (krok i ścieżka), „↑ diagram główny”, odnośniki z opisu biznesowego do ścieżek. | 92, 100 |
| 7. Legenda w zasięgu wzroku, np. w zwijanym panelu bocznym. | Legenda w przyklejonym, zwijanym panelu bocznym zakładek z diagramami. | 73, 92 |
| 8. Ścieżki: kiedy występuje i jakie kroki obejmuje, powiązanie z „krok po kroku”. | `PathFlow` z polem „kiedy”, wejściem/wyjściem z diagramu głównego i własnym krokiem po kroku. | 90-92 |
| 9. Instrukcje utrzymaniowe - jak dodać nowy scenariusz biznesowy: pliki, zależności, testy. | Obowiązkowy przepis „Nowy scenariusz biznesowy” z polami zależności i testów. | 87 |
| 10. Najpierw treść i wiarygodność, potem wygląd. | Zasada nadrzędna W12; kolejność faz: stabilność → makieta → fundament → treść → przepływ → opis biznesowy. | cały plan |
| Użytkownik: brakuje obszernego rozdziału biznesowego. | Zakładka Opis biznesowy: skrót + etapy krok po kroku językiem biznesu, bez technikaliów, etapy = ścieżki. | 100-102 |
| Użytkownik: tytuł w Przeglądzie powtarza nazwę robota. | Jawne pole `heading`, koniec ukrytej reguły nagłówka, prompt i sprawdzenie kodem. | 77 |
| Użytkownik: druga zakładka - przegląd deweloperski (uruchomienie, struktura, dostępy, konfiguracja), kompletna tabela systemów (GUI/API), RTPO standardem. | Zakładka Przegląd deweloperski, `systems.md`, analityk rozpoznaje systemy z podstawą w kodzie. | 83-85 |
| Użytkownik: graf główny ze ścieżkami, osobne grafy ścieżek, dwie zakładki. | Przepływ główny i Ścieżki procesu jako osobne zakładki. | 90-99 |
| Użytkownik: projekt ze skryptami po ok. 2000 linii wywrócił program; potrzebny stress test. | Faza G: log, robot 03 (2×2000+ linii), diagnoza, podział nieudanych kawałków na pół, ostrzeżenia zamiast przerwania. | 60-70, 82 |
| Użytkownik: zmiany sekcji po konsultacjach z zespołem mają być proste. | Faza I: szablon steruje wszystkim (`inputs`, `provider`, `group`, `heading`), tryby `--rerender` i `--reuse-notes --tabs`, instrukcja zmian. | 75-81 |
