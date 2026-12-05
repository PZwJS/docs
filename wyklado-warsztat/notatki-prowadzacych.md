# Notatki prowadzących: CI z GitHub Actions

Materiały:

| Co | Gdzie |
|---|---|
| Prezentacja | `wyklado-warsztat/prezentacja.html`. Strzałki lub klik zmieniają slajd, `f` włącza pełny ekran, `n` pokazuje notatki prelegenta, `#7` w adresie otwiera slajd 7 |
| Szablon dla uczestników (publiczny) | <https://github.com/Juhasen/ci-workshop-starter> |
| Repo demo (prywatne) | <https://github.com/Juhasen/ci-workshop-demo> |
| Czerwony PR do demo | <https://github.com/Juhasen/ci-workshop-demo/pull/1> |
| Rozwiązanie wzorcowe | gałąź `solution` w repo demo (job `frontend`, krok `Lint`, poprawki) |
| Quiz | slajdy 13–29, ściąga z pytaniami w `wyklado-warsztat/quiz.md` |

## Role

| Osoba | Teoria i demo (15 min) | Zadanie (36 min) | Podsumowanie (9 min) |
|---|---|---|---|
| **A** | Slajdy 1–9 | Facylitacja, stolik 1 | Quiz (slajdy 13–29) |
| **B** | Demo, slajd 10 | Facylitacja, stolik 2 | Rozwiązanie wzorcowe (slajd 12) |
| **C** | Slajd 11 (instrukcja zadania) | **Pilnuje czasu**, ogłasza checkpointy, pomaga przy rulesetach | Slajdy 30–31 (transfer do sprintu) |
| **D** | Obsługuje laptop z demo, przełącza okna | Facylitacja, „lotny” do trudnych przypadków | Zbiera linki do PR, sprawdza artefakty |

## Harmonogram

| Czas | Co | Kto |
|---|---|---|
| 0:00–0:01 | Slajd 1–2: temat, plan, cel | A |
| 0:01–0:02:30 | Slajd 3: problem, integracja raz w tygodniu | A |
| 0:02:30–0:05:30 | Slajd 4–5: CI i bramki jakości (lint, typy, testy) | A |
| 0:05:30–0:08:30 | Slajd 6–8: GitHub Actions, anatomia, YAML | A |
| 0:08:30–0:09:30 | Slajd 9: ruleset i wymagane checki | A |
| 0:09:30–0:13:30 | Slajd 10: **demo na żywo** | B + D |
| 0:13:30–0:15 | Slajd 11: zadanie i checkpointy | C |
| 0:15–0:25 | Zadanie 1, job `frontend` | wszyscy |
| 0:25–0:29 | Zadanie 2, ruleset. C ogłasza start o 0:25 | wszyscy |
| 0:29–0:41 | Zadanie 3, czerwony PR i naprawa. C ogłasza start o 0:29 | wszyscy |
| 0:41–0:50 | Zadanie 4, linter Ruff. C ogłasza start o 0:41 | wszyscy |
| 0:50–0:51 | Zadania dodatkowe. C: „za minutę podsumowanie” | wszyscy |
| 0:51–0:53 | Slajd 12: rozwiązanie wzorcowe | B |
| 0:53–0:58 | Slajdy 13–29: quiz, 8 pytań, odpowiedzi ustnie | A |
| 0:58–1:00 | Slajdy 30–31: transfer do sprintu, podziękowanie | C |

### Czy 36 minut to nie za dużo?

Szacunek dla przeciętnego uczestnika:

- Zadanie 1: 6–10 min. Pisanie YAML i pierwszy run CI trwa około 1 min.
- Zadanie 2: 3–4 min.
- Zadanie 3: 8–12 min. Dwa runy CI, odczyt logu i poprawka.
- Zadanie 4: 6–9 min. Gałąź, PR, dwa runy CI i dwie poprawki.

Razem 23–35 min. Szybsze osoby mają zadania dodatkowe, więc nikt nie czeka bezczynnie.
Gdy grupa jest wolna, C o 0:45 ogłasza: „kto nie zaczął Zadania 4, kończy na Zadaniu 3”.
Zadanie 4 jest wtedy opcjonalne, a artefakt minimum to PR z Zadania 3.

## Scenariusz demo (B, 4 min)

Przed zajęciami otwórz w przeglądarce:

1. Kartę z PR #1 w repo demo.
2. Kartę z plikiem `backend/app/average.py` na gałęzi `bug/average`.

Przebieg:

1. Pokaż PR #1. Widać czerwony check `backend` i komunikat o zablokowanym merge.
2. Kliknij **Details** przy `backend` i rozwiń krok `Run tests`. Wskaż linię `assert 18.0 == 4.5`.
3. Powiedz: „Dzielimy przez 2 przedmioty zamiast przez 8 ECTS”.
4. Na drugiej karcie kliknij ✏️ i zamień ostatnią linię na:
   ```python
       return round(total_points / sum(ects for _, ects in courses), 2)
   ```
   Wybierz **Commit directly to the `bug/average` branch**.
5. Wróć do PR. Check ruszył sam i trwa około 30 s. W tym czasie powiedz, że każdy push do gałęzi z PR uruchamia CI od nowa.
6. Zielono, merge odblokowany. Kliknij **Merge pull request**.

### Przywrócenie demo do stanu wyjściowego (po próbie generalnej)

Ruleset blokuje push na `main`, a w demo nie ma wyjątków. Na czas resetu wyłącz go i włącz z powrotem:

```bash
cd ../ci-workshop-demo
RS=$(gh api repos/Juhasen/ci-workshop-demo/rulesets --jq '.[0].id')
gh api -X PUT repos/Juhasen/ci-workshop-demo/rulesets/$RS -f enforcement=disabled
git fetch origin && git switch main
git reset --hard b8655ca && git push -f origin main
git push -f origin demo-bug-average:bug/average   # gałąź z błędem
gh api -X PUT repos/Juhasen/ci-workshop-demo/rulesets/$RS -f enforcement=active
gh pr create -R Juhasen/ci-workshop-demo --base main --head bug/average \
  --title "Uprość liczenie średniej" --body "Usuwam zbędną zmienną pomocniczą w \`weighted_average\`."
```

Lokalna gałąź `demo-bug-average` w `ci-workshop-demo` zawiera commit z błędem.

## Najczęstsze problemy uczestników

| Objaw | Przyczyna | Rozwiązanie |
|---|---|---|
| „Invalid workflow file” | Wcięcia w YAML albo tabulatory | `frontend:` musi mieć to samo wcięcie co `backend:` |
| Job `frontend` nie startuje | Job wklejony pod komentarzem z `#` albo poza `jobs:` | Sprawdź, czy jest wcięty o 2 spacje względem `jobs:` |
| `npm ci` daje błąd o braku lockfile | Brak `working-directory: frontend` | Dodaj `defaults.run.working-directory` |
| Checków nie ma na liście w rulesecie | Workflow nie wykonał się jeszcze ani razu | Najpierw Zadanie 1. Nazwę checka można też wpisać ręcznie |
| PR jest czerwony, a merge nadal możliwy | Ruleset w trybie „Evaluate”/„Disabled” albo repo prywatne | `Enforcement status: Active`, repo publiczne |
| Uczestnik jest adminem i widzi „Bypass rules” | Ktoś dodał się do bypass list | Usuń go z **Bypass list** |
| Brak zakładki Actions albo workflow się nie uruchamia | Repo powstało jako fork, nie z template'u | Utworzyć repo przez **Use this template** |
| Krok `Lint` zgłasza błędy w `.venv` | Ktoś zacommitował `.venv` albo uruchamia ruff z katalogu głównego | `.venv` jest w `.gitignore`; krok ma działać w `backend` (`working-directory`) |
| `ruff: command not found` w CI | Krok `Lint` dodany przed `pip install` | Krok `Lint` ma być po instalacji zależności |
| Po dodaniu macierzy merge wisi na „Expected — waiting” | Checki zmieniły nazwę na `backend (3.12)` itd. | Zaktualizować nazwy checków w rulesecie |

## Weryfikacja artefaktów (D)

Każdy uczestnik podaje linki do scalonych PR z Zadania 3 i 4. Sprawdzamy w każdym PR:

1. Zakładka **Commits**: min. 2 commity. Przy pierwszym czerwony ❌, przy ostatnim zielony ✅.
2. W **Checks** widać oba joby: `backend` i `frontend`.
3. Status **Merged**.

## Rozwiązania zadań dodatkowych

**Macierz wersji Pythona:**

```yaml
  backend:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.12", "3.13"]
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip
          cache-dependency-path: backend/requirements.txt
      - run: pip install -r requirements.txt
      - run: pytest
```

W rulesecie trzeba zamienić `backend` na `backend (3.10)`, `backend (3.12)` i `backend (3.13)`.

**Cache npm** jest już w rozwiązaniu wzorcowym: `cache: npm` + `cache-dependency-path`.

**Badge:**

```markdown
![CI](https://github.com/<login>/ci-workshop-starter/actions/workflows/ci.yml/badge.svg)
```

**Błąd na froncie (`bug/format`):** dopisanie `6` do `ALLOWED_GRADES` daje czerwony job `frontend`. Pada test
`rejects a grade outside the scale` z komunikatem `expected null not to be null`. Job `backend` zostaje zielony.
Wniosek: osobne joby od razu pokazują, która część systemu się zepsuła.
