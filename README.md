# Strona Molinkelus

Statyczna strona firmy (PL/EN) z polityką prywatności, hostowana na GitHub Pages:
**https://molinkelus.github.io/**

- `index.html` – strona główna (gry, narzędzia, testowanie oprogramowania, kontakt)
- `polityka-prywatnosci.html` – polityka prywatności gier i strony (link w Google Play Console):
  https://molinkelus.github.io/polityka-prywatnosci.html
- `app-ads.txt` – autoryzacja sprzedawców reklam dla AdMob; musi leżeć w katalogu głównym domeny:
  https://molinkelus.github.io/app-ads.txt
- `?lang=pl` / `?lang=en` w adresie wymusza język

## Nie usuwać

- znacznika `google-site-verification` w `index.html` – Google okresowo sprawdza weryfikację strony (Search Console / Play Console),
- pliku `app-ads.txt`.

## Publikacja

Każdy `git push` do gałęzi `main` publikuje stronę (GitHub Pages: *Deploy from a branch*, `main`, `/ (root)`). Zmiana pojawia się po około minucie.
