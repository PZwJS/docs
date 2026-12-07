# Notatki prowadzących: CI z GitHub Actions

Materiały:

| Co | Gdzie |
|---|---|
| Prezentacja | `wyklado-warsztat/prezentacja.html`. Strzałki lub klik zmieniają slajd, `f` włącza pełny ekran, `n` pokazuje notatki prelegenta, `#7` w adresie otwiera slajd 7 |
| Szablon dla uczestników (publiczny) | <https://github.com/Juhasen/ci-workshop-starter> |
| Rozwiązanie wzorcowe | gałąź `solution` w prywatnym repo <https://github.com/Juhasen/ci-workshop-demo> (job `frontend`, krok `Lint`, poprawki) |
| Quiz | slajdy 11–27, ściąga z pytaniami w `wyklado-warsztat/quiz.md` |

## Role

Każda osoba mówi w części teoretycznej. Kto mówi, ten sam przełącza slajdy.

| Osoba | Teoria (11 min) | Zadanie (40 min) | Podsumowanie (9 min) |
|---|---|---|---|
| **Wojtek** | Slajdy 1–2 (temat, plan, problem) i slajd 9 (instrukcja zadania) | Facylitacja, stolik 1 | Quiz (slajdy 11–27) |
| **Miłosz** | Slajdy 3–4 (CI i bramki jakości) | Facylitacja, stolik 2 | Rozwiązanie wzorcowe (slajd 10) |
| **Krystian** | Slajdy 5–6 (GitHub Actions, anatomia) | Facylitacja, „lotny” do trudnych przypadków, pomaga przy rulesetach | Slajdy 28–29 (transfer do sprintu) |
| **Mateusz** | Slajdy 7–8 (YAML, ruleset) | **Pilnuje czasu**, ogłasza checkpointy, facylituje w wolnych chwilach | Zbiera linki do PR, sprawdza artefakty |

## Harmonogram

| Czas | Co | Kto |
|---|---|---|
| 0:00–0:01 | Slajd 1: temat, plan, cel (ustnie) | Wojtek |
| 0:01–0:02:30 | Slajd 2: problem, integracja raz w tygodniu | Wojtek |
| 0:02:30–0:05:30 | Slajd 3–4: CI i bramki jakości (lint, typy, testy) | Miłosz |
| 0:05:30–0:08 | Slajd 5–6: GitHub Actions, anatomia | Krystian |
| 0:08–0:09:30 | Slajd 7–8: YAML, ruleset i wymagane checki | Mateusz |
| 0:09:30–0:11 | Slajd 9: zadanie i checkpointy | Wojtek |
| 0:11–0:21 | Zadanie 1, job `frontend` | wszyscy |
| 0:21–0:25 | Zadanie 2, ruleset. Mateusz ogłasza start o 0:21 | wszyscy |
| 0:25–0:37 | Zadanie 3, czerwony PR i naprawa. Mateusz ogłasza start o 0:25 | wszyscy |
| 0:37–0:46 | Zadanie 4, linter Ruff. Mateusz ogłasza start o 0:37 | wszyscy |
| 0:46–0:51 | Zadania dodatkowe. Mateusz o 0:48: „za 3 min podsumowanie” | wszyscy |
| 0:51–0:53 | Slajd 10: rozwiązanie wzorcowe | Miłosz |
| 0:53–0:58 | Slajdy 11–27: quiz, 8 pytań, odpowiedzi ustnie | Wojtek |
| 0:58–1:00 | Slajdy 28–29: transfer do sprintu, podziękowanie | Krystian |

### Czy 40 minut to nie za dużo?

Szacunek dla przeciętnego uczestnika:

- Zadanie 1: 6–10 min. Pisanie YAML i pierwszy run CI trwa około 1 min.
- Zadanie 2: 3–4 min.
- Zadanie 3: 8–12 min. Dwa runy CI, odczyt logu i poprawka.
- Zadanie 4: 6–9 min. Gałąź, PR, dwa runy CI i dwie poprawki.

Razem 23–35 min. Szybsze osoby mają zadania dodatkowe, więc nikt nie czeka bezczynnie.
Gdy grupa jest wolna, Mateusz o 0:41 ogłasza: „kto nie zaczął Zadania 4, kończy na Zadaniu 3”.
Zadanie 4 jest wtedy opcjonalne, a artefakt minimum to PR z Zadania 3.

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

## Weryfikacja artefaktów (Mateusz)

Każdy uczestnik podaje linki do scalonych PR z Zadania 3 i 4. Sprawdzamy w każdym PR:

1. Zakładka **Commits**: min. 2 commity. Przy pierwszym czerwony ❌, przy ostatnim zielony ✅.
2. W **Checks** widać oba joby: `backend` i `frontend`.
3. Status **Merged**.

## Rozwiązania zadań dodatkowych

**Cache npm** jest już w rozwiązaniu wzorcowym: `cache: npm` + `cache-dependency-path`.

**Badge:**

```markdown
![CI](https://github.com/<login>/ci-workshop-starter/actions/workflows/ci.yml/badge.svg)
```

**Błąd na froncie (`bug/format`):** dopisanie `6` do `ALLOWED_GRADES` daje czerwony job `frontend`. Pada test
`rejects a grade outside the scale` z komunikatem `expected null not to be null`. Job `backend` zostaje zielony.
Wniosek: osobne joby od razu pokazują, która część systemu się zepsuła.
