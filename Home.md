<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/sarenka-banner.png" alt="Sarenka — sarenka z teczką „PRACA” na tle Warszawy (Pałac Kultury, Stare Miasto)" width="860">
</p>

# 🦌 Sarenka w podróży — wiki

> **Czy Twoja apka do planowania dojazdu proponuje Ci minutową przesiadkę z autobusu, który od dwóch lat nigdy nie zdążył na czas, na pociąg jeżdżący raz na godzinę — i reklamuje to jako „najlepszy dojazd"?** Chowając przy okazji metro, które kursuje w tym czasie co 3 minuty? Tylko dlatego, że na całej, 30‑minutowej trasie ten domek z kart z autobusu i pociągu obiecuje być szybszy… o 30 sekund?
>
> Jeśli tak — może zechcesz zerknąć, co robimy w Sarence.
>
> Czy jest już dużo lepsza? Chyba nie. Ale **rozumiemy problem stabilności przesiadek i ryzyka** — i budujemy planer, który **SIĘ POSTARA LEPIEJ**.

Witaj w bazie wiedzy komunikatora miejskiego **Sarenka w podróży** — aplikacji do planowania podróży komunikacją miejską w Warszawie.

To miejsce tłumaczy, **co aplikacja potrafi**, **skąd bierze dane** i **jak działa planowanie tras**, oraz zbiera nowości i najczęstsze pytania.

## 🧪 Dołącz do testów

Sarenka jest w fazie testów — możesz ją wypróbować i pomóc w rozwoju.

### 📱 iOS (iPhone) — TestFlight
Dołącz od razu:

**➡️ https://testflight.apple.com/join/XYAcqgjy**

Potrzebujesz aplikacji **TestFlight** z App Store — otwarcie linku na iPhonie przeprowadzi Cię przez instalację.

### 🤖 Android — na zaproszenie
1. Napisz na **[robmar@architectureofvibes.com](mailto:robmar@architectureofvibes.com)** z prośbą o dopisanie do listy testerów (podaj adres e-mail konta Google).
2. Gdy potwierdzę dodanie, dołącz do testów przez:

**➡️ https://play.google.com/apps/testing/net.robmar.sarenka**

Link zadziała dopiero po dopisaniu Twojego konta Google do listy testerów.

### 🌐 WWW / przeglądarka — bez instalacji
Wersja przeglądarkowa jest **bardzo wstępna** — działa planowanie, wyniki, szczegóły trasy, mapa trasy i mapa zatorów, ale wiele rzeczy jeszcze się zmieni.

**➡️ https://sarenka-web.fly.dev/**

Nic nie musisz instalować — działa na telefonie i na komputerze.

## Spis treści

- **[Dołącz do testów](#-dołącz-do-testów)** — iOS (TestFlight), Android i przeglądarka.
- **[O projekcie](O-projekcie)** — czym jest Sarenka i dla kogo.
- **[Funkcje](Funkcje)** — planowanie tras, filtry, mapa zatorów, wyszukiwarka miejsc, kursy nocne.
- **[Statystyki opóźnień](Statystyki-opoznien)** — jak liczymy pewność trasy (dla dociekliwych).
- **[Zrzuty ekranu](Zrzuty-ekranu)** — jak to wygląda w aplikacji.
- **[Mapa zasięgu nocnego](Zasieg-nocny)** — jak daleko jest do nocnego przystanku.
- **[Dane i atrybucja](Dane-i-atrybucja)** — źródła danych i map (ZTM/WTP, Apple Maps / OpenStreetMap).
- **[iOS vs Android](Porownanie-iOS-Android)** — skrót różnic między wersjami.
- **[FAQ](FAQ)** — najczęstsze pytania.
- **[Historia zmian](Historia-zmian)** — co nowego.

## W skrócie

Wpisujesz **skąd** i **dokąd**, a Sarenka podpowiada trasy komunikacją miejską — z przystankami, przesiadkami, godzinami i przebiegiem na mapie. Możesz zawęzić wynik filtrami (środki transportu, liczba przesiadek, długość dojścia pieszo, „przyjazd na godzinę").

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/robmar-net/SarenkaWPodrozy/screen-szczegol.png" alt="Szczegół trasy — pewność przesiadki i okno przyjazdu" width="280"><br>
  <sub><i>Szczegół trasy: pozycja na żywo, pewność przesiadki i „co, gdy się spóźnisz". Więcej → <a href="Zrzuty-ekranu">Zrzuty ekranu</a></i></sub>
</p>

> Sarenka jest projektem **nieoficjalnym** — nie jest serwisem ZTM ani WTP Warszawa.

Masz uwagę lub pomysł? Napisz w zakładce **[Issues](https://github.com/robmar-net/SarenkaWPodrozy/issues)**.
