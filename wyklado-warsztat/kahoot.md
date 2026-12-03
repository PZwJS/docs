# Kahoot: CI z GitHub Actions

8 pytań, jedna poprawna odpowiedź. Import: Kahoot → Create → Quiz → **Import spreadsheet** → `kahoot.xlsx`.
Jeśli import odrzuci plik, pobierz oficjalny szablon z okna importu i wklej wiersze z `kahoot.xlsx`.

## 1. Czym jest Ciągła Integracja (CI)?

1. Automatyczne wdrażanie na produkcję
2. Częste scalanie zmian, każda automatycznie budowana i testowana ✅
3. Code review przez dwie osoby
4. Jedno duże scalenie na koniec sprintu

Czas: 20 s

## 2. W jakim katalogu GitHub szuka plików workflow?

1. .github/workflows/ ✅
2. .actions/
3. workflows/ w katalogu głównym
4. .ci/github/

Czas: 20 s

## 3. Kiedy uruchamia się nasz workflow CI?

1. Tylko po kliknięciu „Run”
2. Raz dziennie o północy
3. Tylko przy tworzeniu tagu
4. Przy pushu do main i przy każdym pull requeście ✅

Czas: 20 s

## 4. Kiedy step kończy job na czerwono?

1. Gdy wypisze ostrzeżenie
2. Gdy trwa dłużej niż minutę
3. Gdy komenda zwróci kod wyjścia różny od 0 ✅
4. Nigdy, step tylko loguje

Czas: 20 s

## 5. Po co actions/checkout jako pierwszy krok joba?

1. Żeby zrobić commit wyników
2. Runner startuje bez kodu repozytorium ✅
3. Żeby utworzyć nową gałąź
4. Żeby wyczyścić cache

Czas: 20 s

## 6. Co sprawia, że czerwonego PR nie da się scalić?

1. Ruleset z wymaganymi status checkami ✅
2. Sam plik ci.yml
3. Plik README.md
4. Plik .gitignore

Czas: 20 s

## 7. Dlaczego krok lint (Ruff) stoi w jobie przed testami?

1. Testy nie działają bez lintera
2. Ruff naprawia testy
3. Kolejność kroków nie ma znaczenia
4. Jest szybszy, więc błąd wychodzi wcześniej (fail fast) ✅

Czas: 20 s

## 8. Po dodaniu macierzy wersji merge wisi na „Expected — waiting”. Dlaczego?

1. Awaria GitHuba
2. Brak testów w repozytorium
3. Zmieniły się nazwy checków, np. backend (3.12) ✅
4. Za stara wersja Node

Czas: 30 s
