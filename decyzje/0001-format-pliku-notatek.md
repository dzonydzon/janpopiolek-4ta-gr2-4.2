# 0001 — Format pliku notatek

## Kontekst

Notatnik powinien zachować treść użytkownika w kolejności i umożliwiać ręczne otwarcie danych poza aplikacją. W Budowie 2 porównano format pojedynczego obiektu, prostego tekstu i Markdown. Pojedynczy plik Markdown pozwalał jasno oddzielić datę, tytuł i treść, a jednocześnie pozostawić dane czytelne w edytorze.

## Decyzja

Notatki będą zapisane w jednym pliku `notatki.md`. Każda pozycja zaczyna się nagłówkiem `##` zawierającym datę, godzinę i tytuł, pod nim znajduje się treść, a nowa notatka trafia na górę pliku.

## Odrzucone

Odrzucono JSON, ponieważ łatwiej go analizować programowo, ale gorzej czyta i poprawia ręcznie. Odrzucono osobny plik dla każdej notatki, ponieważ powtarzalne nazwy i duża liczba plików utrudniałyby wyszukiwanie i porządkowanie treści.

## Skutki

Format daje prostą kontrolę i tekstową kopię danych, lecz wymaga poprawnego dopisywania nagłówków oraz wstawiania nowej treści nad istniejącą. Każdy zapis musi zachować wcześniejsze notatki i chronić przed przypadkowym nadpisaniem, co utrudnia implementację skrótu zapisu oraz późniejszą migrację do innych formatów.
