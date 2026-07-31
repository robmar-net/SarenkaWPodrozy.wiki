# Funkcje

## Planowanie tras „skąd → dokąd"

<table><tr>
<td width="60%" valign="top">

Wyznaczanie tras komunikacją miejską na podstawie realnych rozkładów, z kilkoma wariantami do wyboru. Każdy wariant ma **werdykt pewności** i pokazuje czas przejazdu, przystanki, przesiadki i godziny — a zamiast jednej godziny **okno przyjazdu** (realny rozrzut). Więcej o idei: **[O projekcie](O-projekcie)**.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-wyniki.png" alt="Warianty trasy z werdyktem pewności" width="260">
</td>
</tr></table>

## Filtry podróży

<table><tr>
<td width="60%" valign="top">

Zawężanie wyników do własnych preferencji:
- **środki transportu** (np. tylko metro i SKM, bez metra, autobusy + tramwaje, linie nocne),
- **ograniczenie liczby przesiadek**,
- **limit długości dojścia pieszo**,
- **tempo marszu** (wolno / średnio / szybko),
- **omijanie korków** i **unikanie wybranej linii**,
- **„przyjazd na godzinę"** — wynik dobrany tak, by dotrzeć na zadaną godzinę.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-filtry.png" alt="Panel filtrów wyszukiwania" width="260">
</td>
</tr></table>

### „Przyjazd na godzinę"

<table><tr>
<td width="60%" valign="top">

Zamiast „Wyjazd teraz" możesz ustawić **godzinę przyjazdu** — Sarenka dobierze trasy tak, byś dotarł na czas (np. na 02:00). Przydatne, gdy liczy się bycie na miejscu o konkretnej porze — spotkanie, ostatni nocny kurs, lotnisko.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-arriveby.png" alt="Ustawienie „Przyjazd o godzinie" w planerze" width="260">
</td>
</tr></table>

## Mapa trasy

<table><tr>
<td width="60%" valign="top">

Przystanki i **realny przebieg linii na mapie** — widać, którędy faktycznie jedzie trasa, nie tylko schemat.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-mapa.png" alt="Trasa na mapie" width="260">
</td>
</tr></table>

## Mapa zatorów

<table><tr>
<td width="60%" valign="top">

Kolorowa mapa natężenia ruchu na sieci — od **płynnie** przez **umiarkowany zator** po **paraliż** — na podstawie historii czasów przejazdu (czas przejazdu / płynność, nie opóźnienie rozkładowe). Widać, gdzie o tej porze jest wolniej.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-zatory.png" alt="Mapa zatorów z legendą" width="260">
</td>
</tr></table>

## Wyszukiwarka miejsc

<table><tr>
<td width="60%" valign="top">

Szukanie punktu startu i celu po nazwie — w jednej liście **przystanki** i **adresy** (w wersji Android adresy pochodzą z geoserwera m.st. Warszawy i OSM). Podpowiedzi pojawiają się już po kilku literach.

</td>
<td width="40%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-miejsca.png" alt="Wyszukiwarka miejsc — przystanki i adresy w jednej liście" width="260">
</td>
</tr></table>

## Kursy nocne

<table><tr>
<td width="58%" valign="top">

Obsługa linii nocnych (N) — planowanie podróży również w nocy. W nocy sieć jest rzadsza, więc aplikacja jest gotowa poprowadzić Cię dłuższym dojściem — a i tak **prawie cała Warszawa ma nocny przystanek w zasięgu ~30 minut** marszu.

Zobacz **[Mapa zasięgu nocnego](Zasieg-nocny)**.

</td>
<td width="42%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-noc.png" alt="Warianty trasy w nocy — linie N z werdyktem pewności" width="260">
</td>
</tr></table>

---

Jak to wygląda w całości: **[Zrzuty ekranu](Zrzuty-ekranu)**. Źródła danych: **[Dane i atrybucja](Dane-i-atrybucja)**. Pytania: **[FAQ](FAQ)**.

## Towarzysz podróży (iOS)

Aktywny pomocnik w czasie jazdy: rozpoznaje z lokalizacji, że jedziesz jedną z wyszukanych tras, przypomina o **wyjściu z domu**, o **przesiadce** i **dojeździe**, i pokazuje na żywo **ile do celu** oraz **o której** będziesz na miejscu. Domyślnie wyłączony; wszystko liczone na urządzeniu. Na razie **tylko iOS**.

➡️ Szczegóły i jak włączyć: **[Towarzysz podróży](Towarzysz-podrozy)**.
