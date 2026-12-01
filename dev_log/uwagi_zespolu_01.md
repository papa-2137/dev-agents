# Uwagi zespołu 01 (2026-12-01)

> Podsumowanie rozmowy z zespołem po pierwszych przebiegach na prawdziwych robotach (z transkrypcji), przepisane dosłownie ze zdjęcia. Oryginał poza repo: `architecture/02_dev-agents/poprawki_01.md` w katalogu `projects/claude`. Decyzje i kroki dla każdej uwagi oraz dopiski użytkownika: `plan.md`, sekcja 9. Następna runda uwag: `uwagi_zespolu_02.md` (krok 104).

Najważniejsze rzeczy do poprawy w programie:

- **Uporządkować sekcje dokumentacji** — grupować powiązane informacje hierarchicznie, np. środowisko wraz ze zmiennymi, przeglądarką, Pythonem i uprawnieniami; ograniczyć liczbę luźnych grup.
- **Pokazywać stan faktyczny** — dokumentacja ma wiernie odzwierciedlać kod i środowisko, a nie sugerować, jak powinny wyglądać. Nie dopisywać informacji, których nie da się ustalić ze źródeł.
- **Uczytelnić diagramy przepływu** — zamiast jednego dużego diagramu generować kilka diagramów na różnych poziomach szczegółowości: ogólny przepływ oraz osobne diagramy dla poszczególnych ścieżek lub modułów. Skupić się na czytelności i poprawności, nie na ozdobnikach.
- **Poprawić powiązanie opisów ze strzałkami** — wyróżniać opis i odpowiadającą mu strzałkę jednocześnie, np. po najechaniu kursorem. Ułatwić też rozpoznawanie rozgałęzień i nakładających się połączeń.
- **Rozwinąć sekcję „krok po kroku”** — ma być czytelnym przewodnikiem po działaniu robota, możliwym do czytania od góry do dołu. Odnośniki do innych kroków powinny być klikalne i przewijać do właściwego miejsca.
- **Ułatwić nawigację między krokami** — dodać przejście do następnego i poprzedniego kroku oraz powiązania między opisami kroków a diagramami i ścieżkami procesu.
- **Utrzymać legendę w zasięgu wzroku** — powinna być stale dostępna podczas przeglądania długich opisów, np. w panelu bocznym; można ją zwijać.
- **Lepiej opisywać ścieżki procesu** — pokazywać, kiedy dana ścieżka występuje i jakie kroki obejmuje, oraz łączyć ją z odpowiednim opisem „krok po kroku”.
- **Dodać instrukcje utrzymaniowe** — szczególnie krok po kroku opisać, jak dodać nowy scenariusz biznesowy: które pliki zmienić, jakie są zależności i co przetestować.
- **Priorytetyzować treść i wiarygodność** — najpierw poprawność informacji oraz użyteczność dla osoby utrzymującej kod; dopiero później wygląd i dodatkowe efekty interfejsu.
