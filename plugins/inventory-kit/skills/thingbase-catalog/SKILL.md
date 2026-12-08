---
name: thingbase-catalog
description: Use when cataloguing, labelling or looking up physical things and samples in thingbase (Astrolayers), choosing between a new code and a sub-code, placing a thing in the location tree, or linking a sample to its InfluxDB measurements.
---

# thingbase: oznaczanie i katalogowanie rzeczy

Zakres: **fizyczne rzeczy i próbki** Astrolayers. Dane pomiarowe i szeregi czasowe są w
**InfluxDB**, nie w thingbase; baza trzyma tylko odnośnik do nich. Plan i uzasadnienia:
`baza-rzeczy-qr/docs/PLAN.md` w repo `krzyszur/websites`.

## Kod rzeczy

- 6 liter: **5 spółgłosek rdzenia** (`BCDFGHJKLMNPQRSTVWXZ`) + **litera odnogi** `A–Z`.
  Wzorzec `^[BCDFGHJKLMNPQRSTVWXZ]{5}[A-Z]$`. Bez cyfr i myślników.
- `A` = cała rzecz i jej pierwsza płaszczyzna; `B`, `C`… = kolejne płaszczyzny tej samej rzeczy.
  Ten sam rdzeń = ten sam obiekt (widać to bez komputera).
- QR: `HTTPS://I.ASTROLAYERS.COM/D/BKTWQA` (wielkimi literami). Pod QR zawsze czytelny tekst kodu.
  Bardzo małe elementy: grawer Data Matrix z tym samym adresem plus tekst.
- **Kodów nie wymyślasz.** Nowe generuje thingbase (narzędzie `new_codes` lub import). W
  dokumentach roboczych używaj znacznika `{{ITEM:krótka-nazwa}}` do czasu nadania kodu.

## Nowy kod czy odnoga?

| Sytuacja | Rozwiązanie |
|---|---|
| Część, która nie istnieje osobno (płaszczyzna, punkt pomiaru, strona płytki) | **odnoga** (ostatnia litera) |
| Fizycznie oddzielony kawałek (wycinek z próbki, odcięty fragment pręta) | **nowy kod** + powiązanie `derived_from` |
| Wiele identycznych rzeczy | osobne kody, wspólny **model** („Add N copies”) |

Odnoga zawsze dziedziczy lokalizację rodzica. Kolejnej odnogi nie zakładaj „na zapas”, chyba
że użytkownik drukuje etykiety z wyprzedzeniem.

## Katalog

- Najpierw **szukaj** (`search`, `lookup`), potem twórz; nie duplikuj rzeczy.
- Rodzaj: `place` (pokój, regał, strefa), `asset` (rzecz), pojemnik to rzecz z `can_contain`
  (pudełko bywa jednocześnie rzeczą i miejscem). Próbki i materiały: według schematu bazy.
- Drzewo: pokój > regał > pudełko > rzecz. Rzecz zamontowana w projekcie lub w układzie
  badawczym: przypisanie do projektu (współdzielone lub wyłączne); jej miejsce macierzyste
  zostaje, a lokalizacja bieżąca jest wyliczana.
- Przyrządy pomiarowe: `calibration_required`, certyfikat jako dokument, ważność liczona z
  ostatniego wzorcowania.
- Dokumenty (faktura, atest, instrukcja) przypinaj do rzeczy; jeden dokument może dotyczyć wielu.
- Nazwy w tym samym języku co reszta bazy; w nazwie rodzaj, producent, model. Numery seryjne,
  partie i numery wytopu w osobnych polach, nie w nazwie.
- Stany (`ok`, `needs_attention`, `damaged`, `in_service`, `lent`, `stored`, `sold`, `disposed`)
  zmieniaj wpisem z opisem i zdjęciem, nie nadpisuj historii.

## Badania próbek a InfluxDB

- Wpis „badanie” (`tests`): próbka (i płaszczyzna), data, metoda, norma i wersja procedury,
  operator, użyte przyrządy, **odnośnik do InfluxDB** (bucket, zakres czasu, tagi), krótkie
  podsumowanie, raport i zdjęcia w załącznikach. **Bez wartości pomiarowych.**
- W InfluxDB oznaczaj dane tagiem kodu rzeczy (propozycja: `thing=<KOD>`; do potwierdzenia przy
  wdrożeniu InfluxDB), żeby oba systemy łączył ten sam kod.
- Wpisów i załączników nie edytuj; poprawka to nowy wpis z odnośnikiem do poprzedniego.

## Czego agent nie robi

- Nie generuje ani nie zgaduje kodów, nie drukuje etykiet bez polecenia.
- Nie usuwa rzeczy ani wpisów; archiwizuje i pyta użytkownika.
- Nie zapisuje haseł, tokenów ani danych osobowych w bazie.
- Przy niejednoznaczności (czy to nowa rzecz, czy odnoga?) pyta jednym krótkim pytaniem.
