# Izabela Słowikowska-Królik – strona internetowa

Statyczna strona (HTML + CSS, bez kroku budowania) fizjoterapeutki uroginekologicznej z Wrocławia. Wygląd: wersja E „Różany łuk” (pudrowy róż z szałwiowym akcentem).

## Struktura

| Plik | Co zawiera |
| --- | --- |
| `index.html` | Strona główna: hero, „W czym Ci pomogę”, pierwsza wizyta, o mnie, cennik, miejsca przyjęć |
| `polityka-prywatnosci.html` | Szablon polityki prywatności (do uzupełnienia) |
| `assets/style.css` | Wszystkie style; kolory i fonty w zmiennych na górze pliku |
| `assets/favicon.svg` | Ikona strony |
| `vercel.json` | Ładne adresy (`/polityka-prywatnosci`) i nagłówki cache |
| `robots.txt` | Zasady dla wyszukiwarek |

## Wdrożenie na Vercel

1. Na [vercel.com/new](https://vercel.com/new) wybierz to repozytorium.
2. Framework Preset: **Other**. Build Command i Output Directory zostaw puste.
3. Deploy. Każdy push do `main` publikuje nową wersję, a inne gałęzie dostają podgląd.
4. Domena: Project → Settings → Domains.

## Podgląd lokalnie

```
npx serve .
```

## Do uzupełnienia przed publikacją

- [ ] Zdjęcia w trzech łukach (`index.html`, sekcja `arches`): wstaw `<img src="/assets/…" alt="…">` zamiast opisów w nawiasach
- [ ] Czas trwania wizyty i odpowiedź o wizycie w czasie miesiączki (sekcja „Pierwsza wizyta”)
- [ ] Zdanie Izy jej własnymi słowami (sekcja „O mnie”)
- [ ] Link do Instagrama w stopce
- [ ] Sprawdzić publiczny adres profilu ZnanyLekarz w przycisku „Zobacz wolne terminy”
- [ ] Usunąć adres Sienkiewicza 30B z profilu ZnanyLekarz
- [ ] Polityka prywatności: dane administratora i opis cookies
- [ ] Po podpięciu domeny: `canonical`, `og:url`, `sitemap.xml` i wpis w `robots.txt`, Google Search Console
- [ ] Przejrzeć treści pod kątem zasad etyki zawodowej fizjoterapeuty (bez promocji i opinii pacjentek)
