# Dane i atrybucja

Sarenka opiera się na otwartych danych i mapach. Poniżej to, co pokazuje ekran **„O aplikacji → Dane i podziękowania"**, w tym różnice między wersją **iOS** a **Android**.

## Rozkłady i sieć komunikacyjna (obie wersje)

- Dane komunikacyjne pochodzą z **API otwartych danych m.st. Warszawy** (ZTM / WTP) — dziękujemy za ich udostępnienie.
- Rozkłady jazdy korzystają z paczek **WarsawGTFS** autorstwa **Mikołaja Kuranowskiego** — dziękujemy za doskonałą robotę.

Stąd biorą się przystanki, linie, warianty tras, rozkłady i kursy nocne (na obu platformach tak samo).

## Mapy — skąd bierze je każda wersja

- **iOS:** mapy pochodzą z **Apple Maps** (MapKit). Podkład i jego atrybucja są dostarczane przez Apple i jej dostawców.
- **Android:** mapy renderuje **MapLibre** na wektorowych kaflach **OpenFreeMap** (styl „positron"). Atrybucja: **© OpenFreeMap · © OpenMapTiles · © OpenStreetMap** (dane na licencji **ODbL**). Rozwiązanie bezkluczowe (bez tokenów).

## Wyszukiwanie miejsc i adresów

- **iOS:** podpowiedzi adresów oparte na **Apple Maps**.
- **Android (więcej źródeł):**
  - **przystanki** — z indeksu sieci (dane GTFS),
  - **adresy** — z oficjalnego **geoserwera m.st. Warszawy (Biuro Geodezji i Katastru)**,
  - **geokodowanie** pozostałych zapytań — z **OpenStreetMap** przez **Nominatim** (licencja **ODbL**) — dziękujemy społeczności OSM.

> **Dlaczego wersja Android „ma więcej"?** Android używa map opartych na OpenStreetMap i własnej, bogatszej wyszukiwarki miejsc (przystanki + adresy z geoserwera Warszawy + OSM/Nominatim), dlatego wymienia więcej źródeł zewnętrznych niż iOS — który w tych rolach opiera się na Apple Maps. Skrót różnic: **[iOS vs Android](Porownanie-iOS-Android)**.

## Granice (ta wiki)

- **[Mapa zasięgu nocnego](Zasieg-nocny)** używa granicy administracyjnej Warszawy z **© [OpenStreetMap](https://www.openstreetmap.org/copyright)** (ODbL).

## Zastrzeżenia (jak w aplikacji)

- Sarenka jest projektem **nieoficjalnym** — nie jest aplikacją ZTM/WTP ani nie jest z nimi powiązana. Dane rozkładowe i transportowe należą do ich właścicieli (m.in. WTP/ZTM). Nazwy i znaki towarowe należą do ich właścicieli.
- Aplikacja jest w fazie testów — wyniki bywają błędne lub nieaktualne; **zawsze potwierdzaj podróż w oficjalnych źródłach** (WTP/ZTM).

Pełne warunki korzystania: **[LICENSE](https://github.com/robmar-net/SarenkaWPodrozy/blob/main/LICENSE)**. Błąd w danych lub atrybucji? Zgłoś w **[Issues](https://github.com/robmar-net/SarenkaWPodrozy/issues)**.
