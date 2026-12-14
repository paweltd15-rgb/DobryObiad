# DobryObiad — strona sprzedażowa e-booka

Responsywna, statyczna strona sprzedażowa polskiego e-booka „Rozszerzanie diety”.

## Uruchomienie lokalne / Codespaces

```bash
npm install
npm start
```

Otwórz port 3000.

## Publikacja w Netlify

- Połącz repozytorium z Netlify.
- Build command: `npm run build`
- Publish directory: `.`

Konfiguracja znajduje się w `netlify.toml`.

## Przed uruchomieniem sprzedaży — wymagane uzupełnienia

1. Ustaw rzeczywistą cenę w sekcji „Oferta” w `index.html`.
2. Skonfiguruj produkt na Naffy, Easycart lub innej platformie, która obsługuje płatność i automatyczne dostarczenie PDF.
3. W kodzie obsługi przycisku `#buy` zastąp demonstracyjny komunikat przekierowaniem do prawdziwego linku koszyka.
4. Uzupełnij dane sprzedawcy, kontakt, regulamin, politykę prywatności oraz informacje konsumenckie.
5. Sprawdź wymagania prawne i podatkowe przed publikacją.

Pełny PDF nie znajduje się w repozytorium ani w publicznych zasobach strony. Nie umieszczaj go w katalogu witryny — dostarczaj go wyłącznie przez platformę sprzedażową po opłaceniu zamówienia.

## Zawartość

- `index.html` — kompletny landing page w języku polskim
- `assets/leaf-pattern.svg` — autorska ilustracja botaniczna
- `netlify.toml` — konfiguracja publikacji
- `.devcontainer/devcontainer.json` — środowisko Codespaces (Node.js 22)

Strona zawiera sekcje: hero, problem, rozwiązanie, spis tematów, podgląd narzędzi, korzyści, grupa docelowa, oferta, FAQ i stopkę. Nie zawiera fikcyjnych opinii ani działającej płatności.


## GitHub Pages

Dodano workflow `.github/workflows/pages.yml`, który publikuje stronę po pushu do gałęzi `main`.

Aby włączyć publikację w repozytorium: **Settings → Pages → Build and deployment → Source: GitHub Actions**. Po pierwszym uruchomieniu workflow adres strony pojawi się w sekcji Pages i w zakładce Actions.

Strona jest zbudowana z HTML i CSS; okładka e-booka jest makietą CSS, a nie wygenerowanym plikiem graficznym.
