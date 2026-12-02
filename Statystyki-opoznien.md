# Statystyki opóźnień — jak liczymy pewność trasy

Werdykt pewności („Pewna" / „Niepewna"), **okno przyjazdu** i **szansa złapania przesiadki** nie biorą się z samego rozkładu. Stoi za nimi statystyka **realnych czasów przejazdu** zbierana z sieci. Ta strona tłumaczy, jak to działa „pod maską" — w skrócie, bez szczegółów wdrożeniowych.

## 1. Skąd dane

Sarenka obserwuje ruch pojazdów komunikacji miejskiej i z kolejnych pozycji wylicza **realny czas przejazdu poszczególnych odcinków** trasy (od przystanku do przystanku, dla konkretnej linii i jej wariantu). To surowiec: strumień pomiarów „ile naprawdę zajął ten odcinek o tej porze".

> **Grudzień 2026 — pomiary od nowa.** Część pomiarów obejmowała tylko odstęp między kolejnymi sygnałami pozycji pojazdu zamiast pełnego przejazdu od przystanku do przystanku, więc czasy wychodziły za krótkie. Sposób liczenia jest poprawiony, a dawne pomiary usunięte. Statystyki budują się od nowa i do czasu zebrania ~30 pomiarów w danym kubełku trasa uczciwie opiera się na rozkładzie (zob. punkt 3).

## 2. Jak agregujemy — histogramy zamiast średniej

Pojedyncza średnia kłamie (jeden korek zawyża ją na długo). Dlatego dla każdego **odcinka** trzymamy **histogram** czasów przejazdu:

- **kubełki co 10 sekund** (z górnym „przepełnieniem" dla wartości skrajnych),
- osobno dla **typu dnia** (dzień roboczy / sobota / niedziela) i **pory dnia** (8 przedziałów) — bo poranny szczyt to inny świat niż noc,
- histogramy są **addytywne i łączalne**: nowe pomiary dokładają się do kubełków, a warianty tej samej linii można **zsumować** w jeden rozkład.

Z histogramu czytamy dwie rzeczy:
- **medianę (p50)** — typowy czas przejazdu,
- **rozrzut (np. p90)** — jak bardzo bywa gorzej (to jest miara „ryzyka").

Percentyle liczymy metodą **nearest-rank** (odporną i deterministyczną).

## 3. Kiedy w ogóle ufamy danym (bramka)

Cienka próbka to zgadywanie. Zanim odcinek zacznie wpływać na wynik, wymagamy **minimum ~30 pomiarów** w danym kubełku (typ dnia × pora dnia). Poniżej progu odcinek jest „nieznany" i trasa opiera się na rozkładzie — uczciwie, bez udawania precyzji.

## 4. Jak to składa się na werdykt

Dla całej trasy:
- **Oczekiwany czas** = suma median po odcinkach.
- **Rozrzut** całej podróży składamy z rozrzutów odcinków (pierwiastek sumy kwadratów — niezależne wahania nie sumują się liniowo), stąd **okno przyjazdu** „18:08–18:13" zamiast jednej godziny.
- **Pewność przesiadki** = z rozkładów czasów przyjazdu i częstotliwości następnego kursu liczymy **szansę zdążenia** (np. „złapiesz 74%") oraz „co, gdy się spóźnisz".
- **Werdykt** („Pewna"/„Niepewna") to czytelne podsumowanie tego, jak duży jest łączny rozrzut i jak napięte są przesiadki.

## 5. Zatory (mapa natężenia)

Ta sama statystyka napędza **[mapę zatorów](Funkcje#mapa-zatorów)**: dla każdego odcinka porównujemy typowy czas przejazdu (p50) z czasem „swobodnym" (freeflow). Iloraz **czas / płynność** daje kolor — od „płynnie" po „paraliż". To natężenie ruchu, **nie** opóźnienie względem rozkładu.

---

## 6. „Sygnał świeżości" (recency) — wdrożone, w fazie pomiaru

Zwykły histogram ma jedną wadę: **nigdy nie zapomina** — pomiar sprzed miesiąca waży tyle samo, co wczorajszy. To dobre na stabilność, ale **wolno adaptuje się do zmian reżimu**: początek/koniec remontu, nowy buspas, zmiana organizacji ruchu. Stare próbki ciągną medianę ku nieaktualnej rzeczywistości.

Dlatego dołożyliśmy **sygnał świeżości** (recency): drugi, „świeży" histogram, w którym starsze pomiary **wykładniczo tracą na wadze** (EWMA per kubełek) z konfigurowalnym **half-life** (rzędu 2–4 tygodni). Kluczowe założenia:

- **Wykładniczy zanik zamiast twardego „okna 7 dni".** Twarde okno wyrzuciłoby zbyt wiele próbek i bramka (~30) przestałaby się zapełniać. Zanik nie wyrzuca próbek — waży starsze mniej — więc **efektywna liczba próbek** zostaje wysoka.
- **Miękkie łączenie (blend).** Estymatę świeżą łączymy z historyczną, ważąc **efektywną liczbą próbek** (`N_eff`): mało świeżych danych → zostajemy przy historii (samo-zachowawczo); dużo → pochylamy się ku świeżym.
- **Najpierw mierz, potem włączaj (dark-ship).** Mechanizm trafił na produkcję **domyślnie wyłączony**: kod zbierający i porównujący „świeże vs historyczne" **już działa na serwerze i loguje różnicę**, ale nie zmienia jeszcze wyników tras. Włączymy wpływ na trasy dopiero, gdy pomiary pokażą, że reżimy realnie i często się zmieniają — inaczej dokładanie świeżości tylko dodałoby szum.

To zmiana **wewnętrzna** (jakość ETA), bez nowych pól w aplikacji — dopóki działa w trybie pomiaru, trasy wyglądają dokładnie tak samo jak wcześniej.

### Podstawy teoretyczne (literatura)

Projekt opiera się na klasyce strumieniowych statystyk z zanikiem i estymacji kwantyli:

- **Forward Decay** — G. Cormode, V. Shkapenyuk, D. Srivastava, B. Xu, *ICDE 2009* — [PDF](https://dimacs.rutgers.edu/~graham/pubs/papers/fwddecay.pdf)
- **Exponentially Decayed Aggregates over Data Streams** — G. Cormode, S. Tirthapura, B. Xu, *ICDE 2008* — [PDF](https://dimacs.rutgers.edu/~graham/pubs/papers/expdecay.pdf)
- **Maintaining Stream Statistics over Sliding Windows (DGIM)** — M. Datar, A. Gionis, P. Indyk, R. Motwani, *SODA 2002 / SICOMP* — [PDF](http://www-cs-students.stanford.edu/~datar/papers/sicomp_streams.pdf)
- **Exponentially Weighted Moving Models (EWMM)** — E. Luxenberg, S. Boyd, 2024 — [PDF](https://web.stanford.edu/~boyd/papers/pdf/ewmm.pdf) · [arXiv](https://arxiv.org/abs/2404.08136)
- **DDSketch: relative-error quantile sketch** — C. Masson, J. E. Rim, H. K. Lee, *VLDB 2019* — [PDF](https://www.vldb.org/pvldb/vol12/p2195-masson.pdf) · [arXiv](https://arxiv.org/abs/1908.10693)
- **Computing Extremely Accurate Quantiles Using t-digests** — T. Dunning, O. Ertl, 2019 — [ResearchGate](https://www.researchgate.net/publication/347993280)
- Praktyka systemów: **Prometheus — histograms & quantiles** — [docs](https://prometheus.io/docs/practices/histograms/) · **HdrHistogram** — [dyskusja o zaniku](https://github.com/HdrHistogram/HdrHistogram/issues/89)

---

Jak te statystyki wyglądają dla pasażera: **[Funkcje](Funkcje)** i **[Zrzuty ekranu](Zrzuty-ekranu)**. Skąd dane: **[Dane i atrybucja](Dane-i-atrybucja)**.
