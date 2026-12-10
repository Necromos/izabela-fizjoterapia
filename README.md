# Izabela Słowikowska-Królik – strona internetowa

Statyczna strona (HTML + CSS, bez kroku budowania) fizjoterapeutki uroginekologicznej z Wrocławia. Wygląd: wersja E „Różany łuk” (pudrowy róż z szałwiowym akcentem, Plus Jakarta Sans + Lora italic).

## Struktura

Dzięki `cleanUrls` w `vercel.json` pliki `nazwa.html` są dostępne pod adresem `/nazwa`.

| Plik | Adres | Co zawiera |
| --- | --- | --- |
| `index.html` | `/` | Strona główna: hero, „W czym Ci pomogę” (linki do podstron), pierwsza wizyta, o mnie, cennik, miejsca przyjęć |
| `fizjoterapia-w-ciazy-wroclaw.html` | `/fizjoterapia-w-ciazy-wroclaw` | Ciąża, przygotowanie do porodu, masaż kobiet w ciąży |
| `fizjoterapia-po-porodzie-wroclaw.html` | `/fizjoterapia-po-porodzie-wroclaw` | Po porodzie SN/CC, blizna, rozejście mięśni prostych brzucha |
| `nietrzymanie-moczu-wroclaw.html` | `/nietrzymanie-moczu-wroclaw` | Nietrzymanie moczu |
| `bol-miednicy-endometrioza-wroclaw.html` | `/bol-miednicy-endometrioza-wroclaw` | Ból miednicy, endometrioza, ból przy współżyciu |
| `fizjoterapia-starania-o-ciaze-wroclaw.html` | `/fizjoterapia-starania-o-ciaze-wroclaw` | Starania o ciążę / leczenie niepłodności (Invimed) |
| `obnizenie-narzadow-miednicy-wroclaw.html` | `/obnizenie-narzadow-miednicy-wroclaw` | Obniżenie narządów miednicy, okres okołomenopauzalny |
| `pierwsza-wizyta.html` | `/pierwsza-wizyta` | Przebieg wizyty, przygotowanie, zgoda |
| `cennik.html` | `/cennik` | Ceny wizyt |
| `gdzie-przyjmuje.html` | `/gdzie-przyjmuje` | Ginemedica i Invimed z linkami do Map Google |
| `o-mnie.html` | `/o-mnie` | Strona autorki (ProfilePage) – kwalifikacje, PWZ, szkolenia |
| `404.html` | – | Strona błędu w stylu marki (Vercel używa jej automatycznie) |
| `polityka-prywatnosci.html` | `/polityka-prywatnosci` | Szablon polityki prywatności (noindex) |
| `assets/style.css` | | Wszystkie style; kolory i fonty w zmiennych na górze pliku |
| `assets/og-image.png` | | Obraz 1200×630 do udostępnień (Facebook, Messenger, LinkedIn) |
| `assets/favicon.svg` | | Ikona strony |
| `sitemap.xml`, `robots.txt` | | Mapa witryny i zasady dla robotów |
| `vercel.json` | | Ładne adresy i nagłówki |

Nagłówek i stopka są skopiowane w każdym pliku HTML. Zmiana menu = ta sama zmiana we wszystkich plikach (np. przez wyszukaj-i-zamień w edytorze).

### SEO w skrócie

- Każda strona: unikalny `<title>` (≤ 60 znaków), `meta description` (≤ 155), jeden `H1`, `canonical`, Open Graph.
- Podstrony tematyczne: okruszki (breadcrumbs), ramka autorki z datą aktualizacji, FAQ, blok „Jak się zapisać”, linki wewnętrzne.
- Dane strukturalne JSON-LD (`@graph`): `Person` (z `hasCredential`, `knowsAbout`, `worksFor` – obie placówki), `WebSite`, `MedicalWebPage` z `author` i `dateModified`, `BreadcrumbList`, `FAQPage`, `ProfilePage` (`/o-mnie`), `MedicalClinic` (`/gdzie-przyjmuje`), `OfferCatalog` (`/cennik`).
- Celowo **bez** typu `Physiotherapist`/`LocalBusiness` dla Izy: nie prowadzi działalności pod tymi adresami, więc „biznesami” są placówki (`MedicalClinic`), a Iza jest `Person` z `worksFor`.
- FAQ w JSON-LD nie daje już rozszerzonych wyników w Google (wycofane w maju 2026), ale jest poprawnym schema.org i nie szkodzi. Pytania z placeholderem w odpowiedzi są pomijane w JSON-LD – po uzupełnieniu odpowiedzi warto je dopisać ręcznie.

## Domena – podmiana w jednym kroku

Wszystkie adresy kanoniczne, `og:url`, `og:image`, JSON-LD, `sitemap.xml` i `robots.txt` używają obecnie adresu `https://izabela-fizjoterapia.vercel.app`. Po podpięciu własnej domeny (np. `https://slowikowska-krolik.pl`) uruchom w katalogu repozytorium:

```
grep -rl 'https://izabela-fizjoterapia.vercel.app' --include='*.html' --include='*.xml' --include='*.txt' . \
  | xargs sed -i 's#https://izabela-fizjoterapia.vercel.app#https://slowikowska-krolik.pl#g'
```

(na macOS: `sed -i ''` zamiast `sed -i`). Podobnie Instagram: `HANDLE-INSTAGRAM` → właściwa nazwa konta:

```
grep -rl 'HANDLE-INSTAGRAM' --include='*.html' . | xargs sed -i 's#HANDLE-INSTAGRAM#nazwa_konta#g'
```

Po podmianie dodaj adres Instagrama i (opcjonalnie) strony Invimed do `sameAs` w JSON-LD `Person` (`index.html`, `o-mnie.html`).

## Wdrożenie na Vercel

1. Na [vercel.com/new](https://vercel.com/new) wybierz to repozytorium.
2. Framework Preset: **Other**. Build Command i Output Directory zostaw puste.
3. Deploy. Każdy push do `main` publikuje nową wersję, a inne gałęzie dostają podgląd.
4. Domena: Project → Settings → Domains.

## Podgląd lokalnie

```
npx serve .
```

(`serve` obsługuje adresy bez `.html`; zwykły `python3 -m http.server` wymaga dopisania `.html` w pasku adresu).

## Do uzupełnienia przed publikacją (placeholdery)

- [ ] Własna domena zamiast `izabela-fizjoterapia.vercel.app` (komenda wyżej)
- [ ] `HANDLE-INSTAGRAM` – nazwa konta na Instagramie (stopka, `/o-mnie`)
- [ ] `[CZAS WIZYTY]` – strona główna, `/pierwsza-wizyta`, `/cennik`
- [ ] `[ODPOWIEDŹ IZY]` – wizyta w czasie miesiączki (strona główna, `/pierwsza-wizyta`)
- [ ] `[TYPOWY ODSTĘP MIĘDZY WIZYTAMI]` – `/pierwsza-wizyta`
- [ ] `[CZY MOŻNA PRZYJŚĆ Z DZIECKIEM …]` – `/fizjoterapia-po-porodzie-wroclaw` (treść i FAQ)
- [ ] `[POTWIERDZIĆ: czy ceny w Ginemedica i Invimed są identyczne]` – `/cennik`
- [ ] `[DNI I GODZINY PRZYJĘĆ …]`, `[DOJAZD …]`, `[TELEFON REJESTRACJI INVIMED]` – `/gdzie-przyjmuje`
- [ ] `[Krótkie zdanie Izy własnymi słowami]` (strona główna) i `[KILKA ZDAŃ IZY …]` (`/o-mnie`) – tylko prawdziwe słowa Izy
- [ ] Zdjęcia w łukach (`[Zdjęcie: …]` na stronie głównej i w `/o-mnie`): `<img src="/assets/…webp" alt="…" width="…" height="…" loading="lazy">` (dla zdjęcia widocznego od razu bez `loading="lazy"`); dodaj też `"image"` do `Person` w JSON-LD
- [ ] Polityka prywatności: dane administratora, hosting/logi, ewentualna analityka
- [ ] Zweryfikować z Izą wszystkie teksty medyczne przed publikacją (są ostrożne i ogólne, ale to jej nazwisko jest w podpisie)
- [ ] Gdy znany będzie publiczny adres profilu ZnanyLekarz w formie `znanylekarz.pl/<slug>/fizjoterapeuta/wroclaw`, podmienić `https://www.znanylekarz.pl/profil/izabela-slowikowska-krolik` (wyszukaj-i-zamień)

## Rekomendacje poza kodem

**ZnanyLekarz (główny kanał lokalny)**
- Usunąć z profilu adres Sienkiewicza 30B (Iza tam nie przyjmuje) – niespójny adres osłabia zaufanie i dane lokalne.
- Systematycznie zbierać opinie: krótka wiadomość z linkiem po zakończonej terapii, kod QR w gabinecie. Bez nagród i rabatów. Cel: 20+ w 3 mies., 60+ w rok. Odpowiadać na opinie rzeczowo, bez danych o zdrowiu.
- Dodać na profilu link do strony.

**Google**
- Założyć Google Search Console (weryfikacja DNS), zgłosić `sitemap.xml`, sprawdzić indeksowanie podstron po 2–4 tygodniach.
- Profil Firmy w Google mają placówki. Wytyczne Google dopuszczają osobny profil praktyka w placówce, jeśli jest dostępny dla pacjentów w podanych godzinach – przy dwóch umowach zlecenia warto to najpierw uzgodnić z Ginemedica i Invimed. Prościej: poprosić placówki o wymienienie Izy w ich profilach (opis usług, posty, zdjęcia).
- Analityka (jeśli będzie): bez Meta Pixel i remarketingu; preferowana analityka bez cookies (np. Vercel Web Analytics) albo GA4 z banerem zgód.

**Linki zewnętrzne**
- Ginemedica: uzupełnić profil (kursy, doświadczenie) i dodać link do strony.
- Invimed: założyć/uzupełnić profil specjalistki z linkiem do strony (szczególnie do `/fizjoterapia-starania-o-ciaze-wroclaw`).
- Lokalnie: szkoły rodzenia, kluby biegowe, studia jogi/pilates, położne – jako materiały edukacyjne, nie reklama.

**Treści – plan 2 artykułów miesięcznie (podpisane przez Izę, z datą i źródłami)**
1. Jak wygląda badanie uroginekologiczne – odpowiedzi na pytania pacjentek
2. Popuszczanie przy bieganiu po porodzie – kiedy wrócić do biegania
3. Masaż krocza przed porodem – kiedy i jak
4. Blizna po cesarce – kiedy zacząć pracę z blizną
5. Ćwiczenia mięśni Kegla – najczęstsze błędy
6. Ból przy współżyciu – możliwe przyczyny i kiedy szukać pomocy
7. Endometrioza a ruch – jak dobrać aktywność
8. Pęcherz nadreaktywny – co to jest trening pęcherza
9. Zaparcia a dno miednicy – pozycja w toalecie
10. Menopauza a dno miednicy
11. Rozejście mięśni brzucha – mity o „zakazanych” ćwiczeniach
12. Dno miednicy przy staraniach o ciążę – co warto wiedzieć

Wolumeny fraz nie zostały zweryfikowane – do sprawdzenia w Google Keyword Planner lub Senuto przed ustaleniem kolejności artykułów.

**Prawo i etyka (przypomnienie)**: bez promocji, rabatów, superlatywów, gwarancji efektów, porównań i opinii pacjentek na stronie; bez formularzy zbierających dane o zdrowiu (art. 14 ustawy o działalności leczniczej, Zasady etyki zawodowej fizjoterapeuty §8 ust. 3).
