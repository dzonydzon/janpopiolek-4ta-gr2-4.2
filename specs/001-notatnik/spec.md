# 001 — Notatnik: zapis i przegląd notatek

## Cel
Jedna osoba zapisuje krótkie notatki i wraca do nich później. Program ma być
szybszy niż otwieranie pliku w edytorze i nie może zrobić z tym plikiem nic,
czego edytor by nie zrobił.

## Dla kogo
Dla użytkownika, który pisze kilka notatek dziennie, po polsku, na jednym
komputerze.

## Co robi
1. Program pokazuje pole na tytuł, pole na treść i przycisk zapisu.
2. Program pokazuje listę zapisanych notatek, najnowszą na górze.
3. Po zapisie notatka trafia do pliku `notatki.md` w folderze programu,
   w formacie z decyzji 0001, najnowsza na górze.
4. Po ponownym uruchomieniu program pokazuje wszystkie notatki z pliku.
5. Kliknięcie notatki na liście pokazuje jej treść.

## Czego nie robi
- Nie wyszukuje i nie filtruje.
- Nie edytuje ani nie usuwa zapisanych notatek — to robi się w edytorze.
- Nie ma ustawień, motywów ani synchronizacji.

## Kryteria akceptacji
K1. Kiedy zapiszę notatkę z tytułem „Zakupy” i treścią „mleko”, to w
    `notatki.md` pojawia się wpis `## <data> <godzina> — Zakupy` z linią
    `mleko` pod nim. Sprawdzenie: otworzyć plik w edytorze.
K2. Kiedy zapiszę pięć notatek, to plik ma pięć wpisów i pierwszy od góry
    jest najnowszy. Sprawdzenie: policzyć nagłówki `##`.
K3. Kiedy zapiszę notatkę z tytułem „Żółć”, to w pliku i na liście widać
    „Żółć”, nie krzaczki. Sprawdzenie: otworzyć plik, spojrzeć na listę.
K4. Kiedy zamknę i uruchomię program ponownie, to lista pokazuje tyle samo
    notatek, ile jest wpisów w pliku. Sprawdzenie: policzyć jedno i drugie.
K5. Kiedy tytuł jest pusty, to przycisk zapisu jest nieaktywny i plik się
    nie zmienia. Sprawdzenie: kliknąć; sprawdzić datę modyfikacji pliku.
K6. Kiedy `notatki.md` nie istnieje, to program uruchamia się z pustą listą
    i tworzy plik przy pierwszym zapisie. Sprawdzenie: usunąć plik, uruchomić.
K7. `dotnet build` kończy się bez błędów. Sprawdzenie: wynik polecenia.
K8. Kiedy `notatki.md` jest w chwili zapisu zablokowany przez inny program,
    to program pokazuje po polsku komunikat o błędzie i nie zmienia pliku.
    Sprawdzenie: zablokować plik w innym programie, próbować zapisać notatkę.

## Do ustalenia
Brak niejasności wymagających decyzji przed rozpoczęciem planowania.
