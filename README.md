# nalegalu-data
machine-readable nalegalu JSON repo

**2 stycznia 2027 r.** Dodano sześć ustaw z 2026 r. po porównaniu ich treści z PDF z ELI. Zbiór zawiera 20 498 aktów. W [wykazie do weryfikacji](WERYFIKACJA-2027-01-01.csv) pozostało 3 256 pozycji.

**1 stycznia 2027 r.** Zaktualizowano [Kodeks pracy](prawo-pracy/WDU19740240141/index.json) i [Kodeks postępowania cywilnego](prawo-cywilne/WDU19640430296/index.json) na podstawie tekstów ujednoliconych Sejmu. Dodano 54 akty, dla których ELI podaje tę datę jako dzień wejścia w życie. Dodano również [nowelizację dotyczącą VAT](prawo-podatkowe/WDU20260001745/index.json) z 6 listopada 2026 r. Baza zawiera 20 492 akty. [Pozycje do sprawdzenia w ELI](WERYFIKACJA-2027-01-01.csv)

## Aktualizacja częściowa z 31 grudnia 2026 r.

Partia odpowiada [nalegalu #39](https://github.com/nalegaluorg/nalegalu/pull/39). Obejmuje 159 nowych aktów i dwie zaktualizowane ustawy. Po tej partii zbiór zawierał 20 437 plików `index.json`. Plik `METRICS.json` dotyczy poprzedniego pełnego przebiegu.

[Wykaz do weryfikacji](WERYFIKACJA-2026-12-31.csv) wskazuje pozycje pominięte w tej partii i wcześniejsze wersje, w tym akty oznaczone w ELI jako uchylone lub wygasłe. Przed użyciem sprawdź status aktu w źródle.

### Odczyt plików tej partii

- `metadata.issued_date` oznacza datę wydania, a `metadata.announced_date` datę ogłoszenia. W starszych plikach spoza tej partii pola mogą być zamienione.
- `articles` zawiera artykuły ustaw lub paragrafy rozporządzeń. Pole `label` wskazuje typ jednostki.
- Opcjonalne pole `preamble_text` zawiera tekst wprowadzający. Opcjonalna lista `annexes` zawiera obiekty z polami `number` i `markdown`. Dla załącznika bez numeru wartością `number` jest `null`. Przy odczycie formularzy i tabel sprawdź również układ w PDF.
- W siedmiu ustawach zmieniających z 2026 r. zachowano brzmienie artykułu wraz z cytowanymi przepisami w polu `text`. Pusta lista `paragraphs` oznacza tu brak podziału na ustępy. Dotyczy to art. 2 w poz. 1161 oraz art. 1 w poz. 1033, 1036, 1040, 1046, 1155 i 1668.
