# Dev-Agents: raport wykonania

> Postęp względem `dev_log/plan_kroki.md` (kroki) i `dev_log/plan.md` (wymagania i ustalenia). Uzupełniany przez inżyniera po każdym kroku.
> Legenda: ✅ zrobione · 🟡 w toku / częściowo · ⬜ nie zaczęte

## Podsumowanie

| Faza | Status |
|---|---|
| A - Fundament (kroki 1-5) | ✅ zakończona (M1) |
| B - Dostęp do modelu (6-8) | ✅ zakończona (M2) |
| C - Mapa projektu bez modelu (9-29) | ✅ zakończona (M3) |
| D - Szablon przewodnika i HTML bez modelu (30-39) | ✅ zakończona (M4) |
| E - Prompty i baza wiedzy (40-42) | ✅ zakończona |
| F - Graf i agenci (43-59) | ✅ zakończona (M5) |
| G - Stabilność dużych robotów (60-70) | 🟡 w toku |
| H - Makieta v2 (71-74) | ⬜ |
| I - Szablon steruje wszystkim (75-82) | ⬜ |
| J - Treść deweloperska i wiarygodność (83-89) | ⬜ |
| K - Przepływ dwupoziomowy (90-99) | ⬜ |
| L - Opis biznesowy i jakość (100-104) | ⬜ |
| N - Ergonomia (105-106) | ⬜ |
| O - Miasto (107-111) | ⬜ |

Kamienie milowe: M1 (krok 5) ✅ 2026-11-24 · M2 (8) ✅ 2026-11-24 · M3 (29) ✅ 2026-11-26 · M4 (39) ✅ 2026-11-26 · M5 (59) ✅ 2026-11-27 · M6 makieta v2 (74) ⬜ · M7 robot 03 i zmiana sekcji bez kodu (82) ⬜ · M8 przepływ dwupoziomowy (99) ⬜ · M9 ocena zespołu (104) ⬜ · M10 miasto (111) ⬜

Wymagania produktu W1-W13 (plan, sekcja 1; przebudowa 2026-12-01 po uwagach zespołu - `plan.md`, sekcja 9): makieta v1 `dev_log/guide_mockup.html` ✅ zaakceptowana 2026-11-26 (wzorzec stylu) · makieta v2 `dev_log/guide_mockup_v2.html` ⬜ (kroki 71-74, wzorzec układu od fazy H)

---

## Kroki

<!-- Wzór wpisu:
### Krok N. Tytuł - ✅
- Co zrobione (pliki, najważniejsze funkcje).
- Odstępstwa od planu i powód.
- Test użytkownika: wynik.
-->

Wpisy kroków 1-29 (fazy A-C) są w archiwum: `dev_log/raport_wykonania_fazy_A-C.md`; wpisy kroków 30-39a (faza D) w archiwum: `dev_log/raport_wykonania_fazy_D.md`; wpisy kroków 40-42 (faza E) w archiwum: `dev_log/raport_wykonania_fazy_E.md`; wpisy kroków 43-49 (faza F, część 1) w archiwum: `dev_log/raport_wykonania_fazy_F_43-49.md`.

Wpisy kroków 50-54 (faza F) w archiwum: `dev_log/raport_wykonania_fazy_F_50-54.md`.
Wpisy kroków 55-56 (faza F) w archiwum: `dev_log/raport_wykonania_fazy_F_55-56.md`.
Wpisy kroków 57-59 (faza F) w archiwum: `dev_log/raport_wykonania_fazy_F_57-59.md`.

Od kroku 60 obowiązuje nowy plan (`plan.md` i `plan_kroki.md`, commit `242eebe`) i tryb mieszany (`AGENTS.md`, sposób pracy pkt 2).

### Krok 60. Porządki po fazie F i start nowego planu - ✅
- Wpis kroku 59 (commit `487798a`) dopisany; wpisy kroków 57-59 przeniesione bez zmian do `raport_wykonania_fazy_F_57-59.md`. Raport po dopisaniu miał 49 KB, więc tabela decyzji faz A-F (wiersze do 2026-11-27, w tym wiersz kroku 59) przeszła bez zmian do `raport_wykonania_decyzje_fazy_A-F.md`. Podsumowanie: fazy A-F ✅, nowe fazy G-O, kamienie M5 ✅ i M6-M10, wymagania W1-W13.
- Archiwa planu sprawdzone skryptem: `plan_kroki_fazy_A-D.md` i `plan_kroki_fazy_E-F.md` zawierają wszystkie 59 kroków z `plan_kroki.md` z commita `487798a`, każdy identyczny, bez brakujących i dodatkowych.
- Sprawy „do omówienia na koniec fazy F” (wiersz tabeli decyzji z 2026-11-26) mają w nowym planie miejsce: koszt analityka w dwóch wywołaniach, pełne notatki u pisarzy, limit pól na `medium`, `max_concurrency` - krok 70 (na liczbach z kroków 61-62 i robota 03); zawężenie danych pisarzy - krok 75; robot 01 bez zapisu w jego katalogu - „Później” (`--output-dir`); ścieżki robotów testowych - stała lista w `plan.md`.
- Pytania do planu po przeczytaniu (zgłoszone 2026-12-01, odpowiedź użytkownika: „dobra jedziemy” - przyjęte propozycje inżyniera):
  1. Krok 66: przy `analysis.max_file_size_kb: 100` przebieg robota 03 padnie w analityku (skrypty ponad 100 KB), zanim zmierzymy autora diagramu i pisarzy. Ustalenie: dwa przebiegi diagnozy - bez zmian (potwierdza podejrzanego nr 1) i z limitem tymczasowo podniesionym w `config.yaml` (bez zmian w kodzie).
  2. Kroki 92 i 97: krok 92 mówi „typ `paths` w nowej postaci”, krok 97 „usunięcie dawnego typu `paths`”, a obecny `paths` musi działać do kroku 97. Ustalenie: w kroku 92 nowy typ pod inną nazwą (roboczo `path_flows`), w kroku 97 usunięcie starego `paths`.
  3. Krok 79: treść w `guide_content.json` jest zapisana per zakładka, więc po przeniesieniu sekcji `--rerender` pokazałby zaślepkę. W kroku 79: id sekcji unikalne w całym szablonie (sprawdzane przy starcie) i szukanie treści po id sekcji.
  4. Krok 76: dostawca `karty_zakladek` powstanie z kodu kart w `render.py` (w `guide_facts.py` go nie ma).
  5. Krok 61: zapis do `run_log.txt` z równoległych analityków pod blokadą (`threading.Lock`).
  6. Krok 84: `NoteDetails` ma 32 pola po rozwinięciu klas, lista `NoteSystem` (ok. 7 pól) dałaby 39-40 przy limicie 40. Propozycja do kroku 84 (`[zgoda]`): systemy w `NoteFlow` (22 pola), zamiast pola `automated_application`.
  7. Krok 68: rozpoznanie „kawałek za duży” (ucięta odpowiedź, zły schemat po ponowieniu, przekroczony kontekst - błąd 400 o innej treści na mieście) - jeden rodzaj błędu z `llm.py`, pozostałe błędy przerywają przebieg jak dotąd.
  8. Dokumentacja dla dewelopera `docs/dev-agents-dokumentacja.html` (commit `6d5a0bc`, stan po kroku 59) będzie się starzała - aktualizacja razem z README w kroku 105.
- Test użytkownika: do potwierdzenia.

---

## Odstępstwa i decyzje poza planem

Decyzje faz A-F (do 2026-11-27): archiwum `dev_log/raport_wykonania_decyzje_fazy_A-F.md`.

| Data | Decyzja | Powód |
|---|---|---|
| 2026-12-01 | Plan przebudowany przez użytkownika po uwagach zespołu (`uwagi_zespolu_01.md`, `plan.md` sekcja 9): kroki 60-111 w fazach G-O, tryb mieszany, reguła 15 w `AGENTS.md`; kroki 1-59 w archiwach `plan_kroki_fazy_A-D.md` i `plan_kroki_fazy_E-F.md` (commit `242eebe`) | Decyzja użytkownika |
| 2026-12-01 | Krok 60: (1) archiwum wpisów 57-59 jak poprzednie, a tabela decyzji faz A-F w osobnym archiwum `raport_wykonania_decyzje_fazy_A-F.md`; (2) ustalenia do kroków 66, 79, 92 i pozostałe uwagi zapisane we wpisie kroku 60, bez zmian w `plan_kroki.md` (szczegóły wykonania, nie zmiana kierunku) | (1) limit rozmiaru raportu; (2) plan zmienia tylko użytkownik, a ustalenia nie zmieniają zakresu kroków; wybór: rekomendowane (tryb mieszany), propozycje przyjęte przez użytkownika |
