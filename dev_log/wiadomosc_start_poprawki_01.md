# Wiadomość startowa dla inżyniera: poprawki po pierwszych testach (od kroku 60)

Cześć. Fazy A-F są zamknięte (kroki 1-59, M5) - dziękuję, kawał dobrej roboty. Po pierwszych przebiegach na prawdziwych robotach i rozmowie z zespołem plan został przebudowany. Ta wiadomość mówi, co się zmieniło, co przeczytać i jak zaczynamy. Szczegóły są w plikach, do których odsyłam - one są ważniejsze niż ta wiadomość.

## 1. Co się zmieniło - w pięciu zdaniach

1. **Duże roboty:** projekt ze skryptami po ok. 2000 linii wywrócił przebieg; nie mamy logu błędu, więc najpierw log do pliku, robot testowy 03 (dwa skrypty po 2000+ linii) i diagnoza, potem naprawy (faza G).
2. **Nowy układ przewodnika:** sześć zakładek - Opis biznesowy, Przegląd deweloperski, Przepływ główny, Ścieżki procesu, Zmiany i rozszerzenia, Błędy i naprawa; najpierw makieta v2 do akceptacji (faza H).
3. **Szablon steruje wszystkim:** dane dla pisarzy (`inputs`) i fakty z kodu (`provider`) deklarowane w `guide_template.yaml`, grupy sekcji i menu z podpunktami, tryby `--rerender` i `--reuse-notes --tabs` - żeby zmiana sekcji po kolejnej konsultacji z zespołem była edycją YAML, a nie programowaniem (faza I).
4. **Treść:** tabela systemów (lista firmowa w `systems.md`, analityk rozpoznaje systemy z podstawą w kodzie), wiarygodność (stan faktyczny, zalecenia tylko w „Uwagach do kodu”), przepis na nowy scenariusz biznesowy, ostrzeżenia przebiegu (faza J), a na końcu opis biznesowy zbudowany na ścieżkach (faza L).
5. **Przepływ dwupoziomowy:** diagram główny ze ścieżkami i warunkami ich uruchomienia, osobny diagram i krok po kroku dla każdej ścieżki, lepsze podświetlanie strzałek (faza K).

## 2. Przeczytaj, w tej kolejności

1. **`AGENTS.md`** - dwie zmiany: **tryb mieszany** (sposób pracy, pkt 2) i **reguła 15** „Kod nie zna sekcji ani zakładek przewodnika”. Reszta bez zmian.
2. **`dev_log/plan.md`** - nowa wersja. Najważniejsze: sekcja 1 (wymagania W1-W13), sekcja 2 (układ przewodnika), sekcja 3 (ustalenia - zwłaszcza „Szablon steruje wszystkim”, „Zmienialność przewodnika”, „Przepływ dwupoziomowy”, „Odporność na duże pliki”, „Systemy”, „Wiarygodność i zalecenia”), sekcja 9 (skąd te zmiany - uwagi zespołu i decyzje; pełna treść uwag: `dev_log/uwagi_zespolu_01.md`).
3. **`dev_log/plan_kroki.md`** - kroki 60-111 w fazach G-O. Kroki 1-59 przeniesione bez zmian do `plan_kroki_fazy_A-D.md` i `plan_kroki_fazy_E-F.md`.
4. **`dev_log/raport_wykonania.md`** - brakuje wpisu kroku 59 (commit jest); uzupełnisz go w kroku 60.

Po przeczytaniu napisz mi krótko: jak rozumiesz nowy układ przewodnika i fazę I (po co `inputs`, `provider`, `group`, tryby przebiegu), które kroki widzisz jako najbardziej ryzykowne i czy coś w planie jest niejasne albo sprzeczne z kodem, który znasz lepiej niż ja. Dopiero potem krok 60.

## 3. Jak pracujemy od kroku 60 - tryb mieszany

- Krok oznaczony **`[zgoda]`**: propozycja (co, po co, warianty z zaletami i wadami - z punktu widzenia czytelności i utrzymania, które pliki) i **czekasz na decyzję**.
- Pozostałe kroki: wybierasz wariant rekomendowany, robisz krok, podajesz polecenia PowerShell do testu i oczekiwany wynik, opisujesz po fakcie decyzje (tabela w raporcie). Ja testuję, robię commit i push; każdą decyzję mogę cofnąć.
- Zawsze pytasz przed: zmianą planu, nową biblioteką, odstępstwem od `AGENTS.md`, zapisem poza repo dev-agents i katalogami robotów testowych 02 i 03.
- Kroki, których nie da się przewidzieć (wyniki diagnozy, uwagi z przebiegów kontrolnych), dopisujemy jako `66a`, `70a`… po mojej decyzji - bez przenumerowania planu.
- **Po każdym kroku program działa** - pełny przebieg i `--render-only`. Przy zmianach schematów stare i nowe pole mogą żyć obok siebie do kroku, który robi przejście (np. `flow` → `flows` w kroku 97).

## 4. Zasady, które szczególnie pilnują tej przebudowy

- **Reguła 15 (szablon steruje treścią):** żadnych identyfikatorów sekcji i zakładek w logice, żadnych ukrytych reguł typu „pierwsza sekcja tekstowa to nagłówek”. Katalogi `writer_inputs.py` i `guide_providers.py` to zwykłe słowniki nazwa → funkcja, bez dekoratorów i automatycznego wykrywania.
- **Kod liczy minimum, rozumienie należy do agentów** (reguła 7): systemy rozpoznaje analityk z `systems.md`, nie nowy kod wyciągający adresy z plików. Twarde limity (kontekst, `max_tokens`, liczba pól schematu) rozwiązujemy prostymi mechanizmami: podział na kawałki, zawężone dane, osobne wywołania na ścieżkę.
- **Nic nie znika po cichu:** nieudany fragment dzielimy na mniejsze, a w ostateczności oznaczamy ostrzeżeniem widocznym w przewodniku; przebieg nie ginie przez jeden fragment.
- **Wiarygodność:** pole, którego nie da się wypełnić z kodu, zostaje puste albo „nie wynika z kodu”; zalecenia tylko w „Uwagach do kodu”. Zmyślona treść jest gorsza niż brak treści.
- **Wygląd z makiety:** od fazy H wzorcem układu jest `dev_log/guide_mockup_v2.html` (powstaje w krokach 71-74); styl bez zmian względem v1.

## 5. Na co uważać

- **Robot 03 (kroki 63-65) ma być naprawdę duży i nieuporządkowany** - dwa skrypty po co najmniej 2000 linii i ponad 100 KB, funkcja główna na kilkaset linii, warunki zagnieżdżone na 5 poziomów, klasy `OmniPage` i `CRMFixActions`, Campus API, RTPO z trybem offline SQLite, udział sieciowy, OneDrive. Reguły stylu z `AGENTS.md` go nie dotyczą (materiał testowy, jak robot 02). Musi działać w **trybie symulacji**, a `symulacja_wzorzec.log` będzie wzorcem czynności do sprawdzania ścieżek i opisu biznesowego - dbaj, żeby każda czynność robota trafiała do logu.
- **Diagnoza przed naprawą (krok 66):** najpierw pełny przebieg na robocie 03 z logiem i lista przyczyn; podejrzanych znamy (twardy limit `max_file_size_kb`, „jedna nieudana jednostka przerywa przebieg”, rozmiary promptów autora diagramu i pisarzy), ale naprawiamy to, co pokaże log.
- **Kroki 67-69 to mało kodu** - podział kawałka na pół to ok. 30 linii w istniejących `chunks.py` i `analyst.py`, bo składanie notatek z kawałków już jest. Jeśli wychodzi więcej, zatrzymaj się i zapytaj.
- **Faza I przed fazami J-L:** nowe sekcje dodajemy już przez `inputs` i `provider`. Po kroku 76 `--render-only` robota 02 ma dawać ten sam HTML co przed zmianą.
- **Faza K jest największa** (schemat, `guide.js`, dwóch nowych autorów, graf, recenzja). Krok 91 (wiele diagramów na stronie) ma nie zmieniać wyglądu pojedynczego diagramu - to warunek bezpiecznej przebudowy.
- **Limit pól schematu na bramce** (48 zmierzone na `small`): każdy nowy schemat odpowiedzi (`NoteSystem`, `PathSpec`, specyfikacje ścieżek) mierz `scripts/probe_schema.py`, zanim go użyjesz.
- **Robot 01 zostaje tylko do odczytu** - bez przebiegów zapisujących w jego katalogu i bez kopiowania `certs/client.pfx`.

## 6. Bez zmian

- Git (commit, push) obsługuję ja - nie wykonuj żadnych operacji git, także `git add`.
- Klucze tylko w zmiennych środowiskowych, odczyt przez `os`; config trzyma nazwy zmiennych. Pliki sekretów do modelu tylko jako metadane. W analizowanym projekcie zapis tylko do `dev_agents_doc/` ze znacznikiem.
- Komunikacja po polsku, krótko i konkretnie: co zrobione, co sprawdzić, na co czekasz. W plikach repo zwykły myślnik `-`.

Zaczynamy od punktu 2: przeczytaj pliki i napisz, jak rozumiesz plan.
