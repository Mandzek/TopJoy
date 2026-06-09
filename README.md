# TopJoy

Responsywna strona główna marki TopJoy.

## Podgląd lokalny

```bash
python3 -m http.server 4173
```

Po uruchomieniu strona jest dostępna pod adresem <http://localhost:4173>.

## Publikacja

Workflow `Deploy TopJoy to GitHub Pages` automatycznie publikuje stronę po wysłaniu zmian na branch `main` lub `work`. W ustawieniach repozytorium GitHub należy ustawić **Settings → Pages → Source** na **GitHub Actions**.

Po pierwszym poprawnym wdrożeniu publiczny adres będzie dostępny w podsumowaniu workflow oraz w sekcji **Settings → Pages**. Standardowy adres repozytorium ma format:

```text
https://NAZWA-UZYTKOWNIKA.github.io/TopJoy/
```
