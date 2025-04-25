# 🛠 Dev Notes – Zasady Commitowania

W tym projekcie obowiązują **ściśle określone zasady formatowania commitów**, aby zachować spójność i czytelność historii zmian.

---

## ✅ Format commita

```
typ(scope): Temat z wielkiej litery
```

- **typ** – rodzaj zmiany (patrz niżej)
- **scope** *(opcjonalny)* – część systemu, której dotyczy zmiana (np. `api`, `generator`, `parser`)
- **Temat** – krótki opis zmiany, **zaczynający się wielką literą**, **bez kropki na końcu**

---

## 🎯 Dozwolone typy

| Typ       | Znaczenie                                  |
|-----------|---------------------------------------------|
| `feat`    | Nowa funkcjonalność                         |
| `fix`     | Naprawa błędu                               |
| `core`    | Zmiany podstawowej logiki / architektury    |
| `docs`    | Dokumentacja                                |
| `refactor`| Refaktoryzacja kodu (bez zmiany działania)  |

---

## ✅ Przykłady poprawnych commitów

```
feat: Add basic name generation
fix(generator): Handle empty name input
core(data): Switch to SQLite backend
docs(readme): Update usage section
refactor(parser): Simplify input validation
```

---

## ❌ Przykłady NIEPOPRAWNYCH commitów

```
Fix: Add new feature              ← typ z dużej litery (musi być `fix`)
fix: add new thing                ← temat z małej litery
fix(Scope): Incorrect scope case ← scope z dużej litery
fix(): Empty scope not allowed    ← pusty nawias scope
fix: Add new feature.             ← temat kończy się kropką
```
