# Plan — 001 Notatnik

Wejście: konstytucja.md, specs/001-notatnik/spec.md. Nic więcej.

## Sprawdzenie z konstytucją
- pkt 1 (dane pozostają lokalnie): spełnia — zapis odbywa się tylko do `notatki.md` na komputerze.
- pkt 2 (treść nie może być cicho usuwana ani zastępowana): spełnia — nowa notatka jest dopisywana przed dotychczasowymi wpisami, a błąd zapisu nie nadpisuje pliku.
- pkt 3 (zapis trwały i czytelny): spełnia — pojedynczy plik Markdown, UTF-8, zgodnie z decyzją 0001.
- pkt 4 (interfejs dla jednej osoby po polsku): spełnia — prosty interfejs lokalny z polskimi komunikatami.
- pkt 5 (bez zależności sieciowych i płatnych usług): spełnia — szablon aplikacji desktopowej bez usług zewnętrznych.
- pkt 6 (format decyzji): spełnia — plan respektuje istniejącą decyzję o `notatki.md`.

## Pliki
- `Notatnik.csproj`, `Program.cs`, `App.axaml(.cs)` — projekt desktopowy utworzony z szablonu, bez zmian poza niezbędną konfiguracją.
- `MainWindow.axaml` — dwa pola tekstowe, przycisk zapisu, lista notatek i podgląd treści.
- `MainWindow.axaml.cs` — obsługa zapisu, odświeżenie listy i podglądu, wyłączenie przycisku dla pustego tytułu oraz komunikat błędu po polsku.
- `NoteFile.cs` — odczyt i zapis `notatki.md`: wczytać całość, wstawić nową notatkę na początek i zapisać całość w UTF-8; obsłużyć brak pliku i niedostępność do zapisu.
- `Note.cs` — tytuł, data i godzina oraz treść notatki.

## Kolejność
1. Utworzyć projekt i pierwszy commit projektu.
2. Zaimplementować `Note.cs` i `NoteFile.cs` — odczyt, zapis, kolejność, UTF-8 i brak pliku (K1, K2, K3, K6, K8).
3. Zbudować okno — pola, przycisk, lista i podgląd (K5).
4. Połączyć okno z `NoteFile.cs` — zapis i odświeżenie listy (K1–K5).
5. Odtworzyć listę z pliku przy każdym uruchomieniu (K4).
6. Sprawdzić komunikat i brak zmiany pliku przy zablokowanym zapisie (K8).
7. Uruchomić `dotnet build` i potwierdzić wynik bez błędów (K7).

## Poza planem
- Wyszukiwanie i filtrowanie.
- Edycja i usuwanie notatek w aplikacji.
- Ustawienia, motywy i synchronizacja.
- Zmiana istniejącego formatowania lub decyzji zapisanych w repozytorium.
