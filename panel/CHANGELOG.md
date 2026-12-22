# Changelog / Historia zmian

Each release lists what is new (**Added**), what changed (**Changed**) and what was fixed (**Fixed**).
Każda wersja opisuje, co nowego wnosi (**Nowe**), co się zmieniło (**Zmiany**) i co naprawiono (**Poprawki**).

🇬🇧 [English](#english) · 🇵🇱 [Polski](#polski)

---

## English

### 1.1.2 – 2026-12-22
**Changed**
- The red “no connection” bar now appears only after about 10 seconds without a connection. Short drops (a sleeping computer, a brief Wi-Fi hiccup) recover on their own without a message.

**Fixed**
- After the Home Assistant session expired, Panel waited about a minute before reconnecting. It now retries every 3 seconds, and reconnects at once when you return to the page after the connection has gone silent.

### 1.1.1 – 2026-12-22
**Fixed**
- Pop-ups opened from a tile (e.g. a person) no longer close right away on touch screens. The tap that opened the pop-up was also counted as a tap outside it.

### 1.1.0 – 2026-12-13
**Added**
- **Heating** tile and screen (in Polish: **Ogrzewanie**). The tile shows the average temperature of the house from the room sensors, a radiator icon that pulses while the boiler is heating, and the rooms that are heating right now. Tapping it opens the Heating screen.
- Heating screen: the main thermostat as a separate tile at the top, then every room with radiator valves (TRVs): the valves with − / +, and the room temperature from the room's own sensors (average, with humidity). A room that is heating right now has its name pulsing red.
- Radiator valves are found automatically: any `climate` entity whose device has valve, calibration or open-window entities, or whose name contains “radiator”, “TRV” or “grzejnik”. A new valve shows up on its own in its room.
- Day and night temperatures per room (optional): if a room has `input_number.ogrzewanie_cel_*` (day) and `input_number.ogrzewanie_noc_*` (night) helpers assigned to it, the room gets **Day** and **Night** tiles with − / +. The active period comes from `schedule.ogrzewanie_dzien` and is marked “now”. Panel only sets the helpers – an automation in Home Assistant applies them to the valves (see the README).
- Edit mode on the Heating screen: hide or show valves, the thermostat, temperature tiles and room sensors, reorder rooms, add any `climate` entity, choose which rooms count towards the house average (an attic is left out by default) and reset everything.
- The Heating screen is also available in the app menu.

**Changed**
- The screen is laid out for every size: 4 columns on a landscape tablet, 3 on a portrait tablet, 2 on a phone (with a compact main thermostat).

**Fixed**
- A temperature changed with − / + stays on the card and in the device window until Home Assistant confirms exactly that value, so the number no longer jumps back to an older reading from a battery valve. Quick taps are combined into one change, a change that isn't confirmed within 20 s is sent once more, and a message appears if it still fails. − / + in the device window works the same way.

### 1.0.17 – 2026-11-29
**Added**
- Lights screen: a **Turn all on** button (asks to confirm), next to **Turn all off**.

### 1.0.16 – 2026-11-29
**Changed**
- Batteries: sensors and remotes are shown as tiles with a large percentage, like tablets and phones, instead of a list.

### 1.0.15 – 2026-11-29
**Added**
- Rooms: opening a room shows its temperature and humidity at the top. Panel only uses sensors that do nothing but measure (thermometers and hygrometers) and skips temperatures from door sensors, blinds, radiator valves and so on. A new or replaced sensor shows up on its own once it's assigned to the room. With several sensors, Panel shows the average. In room edit mode you can hide a sensor that doesn't measure the room temperature.
- Alarm: sensors are edited like rooms – the tiles jiggle, drag to reorder, “−” hides a sensor, tap to rename, and “＋ Add sensor” adds any sensor from Home Assistant.

**Fixed**
- Pop-ups (e.g. adding devices to a room) no longer run off the screen when Panel is zoomed. In the add pop-up the title and search stay pinned at the top and only the list scrolls.

### 1.0.14 – 2026-11-29
**Fixed**
- Person tile: phone battery, charging state and address are now found on the phone's device instead of by entity name. This works for every phone, including when the sensor names differ from the tracker name (e.g. iPhone). The person pop-up also shows whether the phone is charging.

### 1.0.13 – 2026-11-29
**Added**
- Lights that measure power (e.g. Shelly) show their current draw in watts and this month's usage on the tile while they're on – on the Lights screen and in rooms on the Home screen.
- Lights screen: total draw of the lights that are on and total usage of all lights since the start of the month, at the top.

**Fixed**
- The number of lights that are on is now the same on the tile, the Home screen, the Photos face and the Lights screen. Network device LEDs, tablet screens and light groups are no longer counted.
- The Lights tile also counts lights that aren't on its list.
- Lights screen: a light that isn't on the tile's list goes into the matching room from the tile instead of a second room with a similar name. Unavailable lights that aren't on the list are hidden.

### 1.0.12 – 2026-11-19
**Fixed**
- Tiles on screens taller than 16:10 (e.g. iPad) are no longer stretched vertically – they keep the same proportions as on a 16:10 tablet, with the spare space split evenly above and below.

### 1.0.11 – 2026-11-18
**Fixed**
- Batteries: the list shows all sensors and tablets again (batteries marked as “diagnostic” in HA were skipped) and no longer shows the car battery.

### 1.0.10 – 2026-11-18
**Added**
- **Batteries** page: **Edit** button – rename a device, hide it (hidden devices don't count on the tile or in alerts) and pick the battery replacement threshold (10–30%).
- **Tablets & phones** section – percentage, “Charging” and room. A tablet listed twice in HA (HA app and kiosk) is shown once, with the fresher reading.

**Changed**
- Sensors and remotes in two even columns, sorted from the weakest battery; one device = one entry (no more several batteries for the same car).
- Cars are left out of the battery list – they have their own pages.
- A charging tablet or phone no longer triggers the “Low battery” alert.
- Tapping the Batteries tile opens the full Batteries page.

### 1.0.9 – 2026-11-18
**Added**
- **Weather – forecast** tile (like Rehome, clear glass): current temperature, condition, high/low, hourly forecast and the next days with colour bars. It adapts to its size – on a wide, short tile it switches to two columns and only shows what fits completely.

**Fixed**
- Phone: the wallpaper now covers the whole scrolling screen (before, the lower part turned black or the wallpaper repeated).

### 1.0.8 – 2026-11-18
**Added**
- Settings → **Photos**: a Panel album in Home Assistant's media (folder Panel – it shows in HA's Media browser too). Add photos from this device, from your phone (QR code – the phone sends the photos straight away) and from Home Assistant's www folder. Thumbnails with delete, and a choice of what the Photos face shows (Panel photos, the www folder or all).
- Settings → **Wallpaper**: the same three ways to pick your own wallpaper – from this device, from your phone (QR code) and from Panel photos or the www folder.

**Changed**
- The Photos face no longer shows icons and images uploaded for tiles – only album photos and the www folder.

### 1.0.7 – 2026-11-18
**Added**
- **Alert banners** at the top of the screen – shown only when something needs attention: a door or window open too long, a low sensor battery, a car fully charged, the alarm armed away while someone is home. Tap for details, × hides the alert until the next change. Settings → Alerts.
- **Layout history** – Panel saves a copy of the layout before every change (the last 40) and lets you restore it. Settings → Layout history.
- **Wake on motion** – "Wake on motion in front of the tablet" switch: the tablet's own motion sensor hides the clock screensaver. The tablet finds its own sensor (Kiosk app). Settings → Screensaver and night clock.
- **Own wallpaper** – a photo from your phone or computer as a face's wallpaper. Settings → Wallpaper.
- **Tile glass** – a slider from "Clear" to "Frosted". Settings → Wallpaper.

**Changed**
- A bin waiting for confirmation has a light background like a tile that is on (the icon still blinks).

### 1.0.6 – 2026-11-17
**Added**
- **Photo** tile: **Your own photo** field – upload a photo from a phone or computer, pick one from the www folder or use an image from HA. Plus an optional caption and a fit option ("Fill the tile" / "Show the whole photo"). Tapping the tile shows the photo enlarged.
- **Person** tile: **Own photo** field – shown in the circle instead of the Home Assistant picture.

### 1.0.5 – 2026-11-17
**Added**
- Settings → Wallpaper: **Only on this screen** switch – a phone, tablet or computer can have its own wallpaper while other screens keep the shared one. Turn it off to go back to the shared wallpaper.

### 1.0.4 – 2026-11-17
**Added**
- Car tile: **Photo size (%)** option in the tile editor to make a car photo bigger or smaller by hand.

**Fixed**
- Car photos now look the same size: taller (less panoramic) photos are scaled down automatically, so they no longer overlap the car name.

### 1.0.3 – 2026-11-17
**Changed**
- Bins tile: the "tap when put out" reminder starts at 17:00 on put-out day (for washing, 17:00 the day before), when the confirmation is reset.
- The bin icon blinks until you confirm.

**Fixed**
- An old confirmation from the previous week no longer shows as "✓ put out".
- Bin labels ("tomorrow", "today" and so on) are translated to English.

### 1.0.2 – 2026-11-17
**Added**
- Phone: **Apps** and **Settings** buttons in the top-right corner of the home screen.
- Phone: a ⚙ button in edit mode.

**Changed**
- Phone: full-screen settings – a list of categories first, then the category with a ‹ back arrow.

**Fixed**
- On iPhone, a long press no longer opens the system copy menu.
- The edit bar no longer covers tiles on a phone.

### 1.0.1 – 2026-11-17
**Added**
- Home screen: **⇅ Order** button to set the room order with ▲ ▼ arrows. The order is saved straight away and shared by all screens.

### 1.0.0 – 2026-11-15
**Added**
- First public release: glass wall dashboard with faces, tile pages, touch editing, custom icons,
  mini apps (Music, Clock, Reminders, Weather), night clock, screensaver, full-screen doorbell,
  kiosk mode, Polish and English UI.
- Automatic starting layout based on the entities in your Home Assistant.

---

## Polski

### 1.1.2 – 22.12.2026
**Zmiany**
- Czerwony pasek o braku połączenia pojawia się dopiero po około 10 sekundach bez połączenia. Krótkie zerwania (uśpiony komputer, chwilowy zanik Wi-Fi) naprawiają się same, bez komunikatu.

**Poprawki**
- Po wygaśnięciu sesji Home Assistant Panel czekał około minuty z ponownym połączeniem. Teraz ponawia próbę co 3 sekundy, a po powrocie na stronę łączy się od razu, jeśli połączenie w tym czasie ucichło.

### 1.1.1 – 22.12.2026
**Poprawki**
- Okna otwierane z kafla (np. osoby) nie zamykają się już od razu na ekranach dotykowych. Dotknięcie, które otwierało okno, było liczone także jako stuknięcie obok niego.

### 1.1.0 – 13.12.2026
**Nowe**
- Kafel i ekran **Ogrzewanie** (po angielsku **Heating**). Kafel pokazuje średnią temperaturę w domu z czujników w pomieszczeniach, kaloryfer, który pulsuje, gdy kocioł grzeje, oraz pomieszczenia, w których teraz grzeje. Dotknięcie otwiera ekran Ogrzewanie.
- Ekran Ogrzewanie: główny termostat jako osobny kafel na górze, a pod nim każde pomieszczenie z głowicami na grzejnikach: głowice z − / + i temperatura w pokoju z jego własnych czujników (średnia, z wilgotnością). Pomieszczenie, w którym teraz grzeje, ma pulsującą na czerwono nazwę.
- Głowice wykrywane są same: każda encja `climate`, której urządzenie ma encje zaworu, kalibracji albo otwartego okna, albo której nazwa zawiera „grzejnik”, „radiator” lub „TRV”. Nowa głowica pojawia się sama w swoim pomieszczeniu.
- Temperatura dzienna i nocna dla pomieszczenia (opcjonalnie): jeśli pomieszczenie ma przypisane pomocniki `input_number.ogrzewanie_cel_*` (dzień) i `input_number.ogrzewanie_noc_*` (noc), dostaje kafle **Dzień** i **Noc** z − / +. Aktywną porę wyznacza `schedule.ogrzewanie_dzien` i jest oznaczona „teraz”. Panel ustawia tylko pomocniki – na głowice przenosi je automatyzacja w Home Assistant (opis w README).
- Tryb edycji na ekranie Ogrzewanie: ukrywanie i pokazywanie głowic, termostatu, kafli temperatury i czujników, kolejność pomieszczeń, dodawanie dowolnej encji `climate`, wybór pomieszczeń liczonych do średniej w domu (strych domyślnie pominięty) i przywracanie ustawień.
- Ekran Ogrzewanie jest też w menu aplikacji.

**Zmiany**
- Ekran dopasowuje się do urządzenia: 4 kolumny na tablecie w poziomie, 3 na tablecie w pionie, 2 na telefonie (z kompaktowym głównym termostatem).

**Poprawki**
- Temperatura zmieniona przyciskami − / + zostaje na karcie i w oknie urządzenia, aż Home Assistant potwierdzi dokładnie tę wartość, więc liczba nie wraca już do starszego odczytu z głowicy na baterie. Szybkie kliknięcia składają się w jedną zmianę, niepotwierdzona po 20 s jest wysyłana jeszcze raz, a gdy i to nie pomoże, pojawia się komunikat. − / + w oknie urządzenia działa tak samo.

### 1.0.17 – 29.11.2026
**Nowe**
- Ekran Światła: przycisk **Włącz wszystkie** (z potwierdzeniem), obok **Zgaś wszystkie**.

### 1.0.16 – 29.11.2026
**Zmiany**
- Baterie: czujniki i piloty są pokazane jako kafelki z dużym procentem, tak jak tablety i telefony, zamiast listy.

### 1.0.15 – 29.11.2026
**Nowe**
- Pomieszczenie: po wejściu w pokój na górze widać temperaturę i wilgotność. Panel bierze je tylko z czujników, które wyłącznie mierzą (termometry i higrometry), a pomija temperatury z czujników drzwi, rolet, głowic itp. Nowy albo wymieniony czujnik pojawia się sam po przypisaniu do pomieszczenia. Gdy czujników jest kilka, Panel pokazuje średnią. W trybie edycji pomieszczenia można ukryć czujnik, który nie mierzy temperatury pokoju.
- Alarm: edycja czujników jak w pomieszczeniach – kafelki się kiwają, przeciągnięcie zmienia kolejność, „−” ukrywa czujnik, dotknięcie zmienia nazwę, „＋ Dodaj czujnik” dodaje dowolny czujnik z Home Assistanta.

**Poprawki**
- Okienka (np. dodawanie urządzeń do pomieszczenia) nie wychodzą już poza ekran, gdy Panel jest powiększony. W okienku dodawania tytuł i wyszukiwarka są przypięte u góry, a przewija się tylko lista.

### 1.0.14 – 29.11.2026
**Poprawki**
- Kafel osoby: bateria telefonu, stan ładowania i adres są szukane w urządzeniu telefonu, a nie po nazwie encji. Działa to dla każdego telefonu, także gdy nazwy czujników różnią się od nazwy trackera (np. iPhone). W okienku osoby widać też, czy telefon się ładuje.

### 1.0.13 – 29.11.2026
**Nowe**
- Włączone światła z pomiarem prądu (np. Shelly) pokazują na kafelku pobór w watach i zużycie w tym miesiącu, na ekranie Światła i w pomieszczeniach na ekranie Dom.
- Ekran Światła: na górze łączny pobór włączonych świateł i zużycie wszystkich świateł od początku miesiąca.

**Poprawki**
- Liczba zapalonych świateł jest taka sama na kaflu, ekranie Dom, twarzy Zdjęcia i ekranie Światła. Nie liczą się diody LED urządzeń sieciowych, ekrany tabletów ani grupy świateł.
- Kafel Światła liczy też światła, których nie ma na jego liście.
- Ekran Światła: światło spoza listy kafla trafia do pomieszczenia z kafla zamiast tworzyć drugie o podobnej nazwie. Niedostępne światła spoza listy nie są pokazywane.

### 1.0.12 – 19.11.2026
**Poprawki**
- Kafle na ekranach wyższych niż 16:10 (np. iPad) nie są już wyciągnięte w górę – zachowują proporcje jak na tablecie 16:10, a wolne miejsce rozkłada się równo nad i pod kaflami.

### 1.0.11 – 18.11.2026
**Poprawki**
- Baterie: lista pokazuje znowu wszystkie czujniki i tablety (baterie oznaczone w HA jako „diagnostyczne” były pomijane) i nie pokazuje baterii auta.

### 1.0.10 – 18.11.2026
**Nowe**
- Strona **Baterie**: przycisk **Edytuj** – zmiana nazwy urządzenia, ukrywanie (ukryte nie liczą się na kafelku ani w alertach) i wybór progu wymiany baterii (10–30%).
- Sekcja **Tablety i telefony** – procent, „Ładuje się” i pomieszczenie. Ten sam tablet zapisany w HA dwa razy (aplikacja HA i kiosk) pokazuje się raz, ze świeższym odczytem.

**Zmiany**
- Czujniki i piloty w dwóch równych kolumnach, posortowane od najsłabszej baterii; jedno urządzenie = jedna pozycja (koniec z kilkoma bateriami tego samego auta).
- Auta nie pojawiają się na liście baterii – mają własne strony.
- Ładujący się tablet lub telefon nie wywołuje alertu „Słaba bateria”.
- Dotknięcie kafla Baterie otwiera pełną stronę Baterie.

### 1.0.9 – 18.11.2026
**Nowe**
- Kafel **Pogoda – prognoza** (jak w Rehome, przezroczyste szkło): temperatura teraz, opis, maks./min., prognoza godzinowa i na kolejne dni z kolorowymi paskami. Sam dopasowuje się do rozmiaru – na szerokim, niskim kafelku układa się w dwie kolumny i zawsze pokazuje tylko to, co mieści się w całości.

**Poprawki**
- Telefon: tapeta jest na całym przewijanym ekranie (wcześniej niżej robiło się czarne tło albo tapeta się powtarzała).

### 1.0.8 – 18.11.2026
**Nowe**
- Ustawienia → **Zdjęcia**: album Panelu w mediach Home Assistanta (folder Panel – widać go też w przeglądarce mediów HA). Dodawanie zdjęć z tego urządzenia, z telefonu (kod QR – telefon od razu wysyła zdjęcia) i z folderu www Home Assistanta. Miniatury z usuwaniem i wybór, co pokazuje twarz Zdjęcia (zdjęcia Panelu, folder www albo wszystkie).
- Ustawienia → **Tło**: te same trzy sposoby wyboru własnego tła – z tego urządzenia, z telefonu (kod QR) oraz ze zdjęć Panelu lub folderu www.

**Zmiany**
- Twarz Zdjęcia nie pokazuje już ikon i obrazków wgranych do kafli – tylko zdjęcia z albumu i folderu www.

### 1.0.7 – 18.11.2026
**Nowe**
- **Paski z alertami** na górze ekranu – pokazują się tylko, gdy coś wymaga uwagi: drzwi lub okno otwarte za długo, słaba bateria w czujniku, auto naładowane, alarm uzbrojony na „wyjście”, a ktoś jest w domu. Dotknięcie otwiera szczegóły, × chowa alert do następnej zmiany. Ustawienia → Alerty.
- **Historia układu** – Panel zapisuje kopię układu przed każdą zmianą (ostatnie 40) i pozwala ją przywrócić. Ustawienia → Historia układu.
- **Budzenie ruchem** – przełącznik „Budź ruchem przed tabletem”: czujnik ruchu tego tabletu chowa wygaszacz z zegarem. Tablet sam rozpoznaje swój czujnik (aplikacja Kiosk). Ustawienia → Wygaszacz i zegar nocny.
- **Własne tło** – zdjęcie z telefonu lub komputera jako tapeta twarzy. Ustawienia → Tło.
- **Szklaność kafli** – suwak od „Przezroczyste” do „Mleczne”. Ustawienia → Tło.

**Zmiany**
- Kosz czekający na potwierdzenie ma jasne tło jak zapalony kafel (ikona dalej miga).

### 1.0.6 – 17.11.2026
**Nowe**
- Kafel **Zdjęcie**: pole **Własne zdjęcie** – wgrywasz zdjęcie z telefonu lub komputera, wybierasz z folderu www albo zdjęcie z HA. Do tego podpis na dole kafla i dopasowanie („Wypełnij kafel” / „Pokaż całe zdjęcie”). Dotknięcie kafla otwiera zdjęcie w powiększeniu.
- Kafel **Osoba**: pole **Własne zdjęcie** – pokazuje się w kółku zamiast zdjęcia z Home Assistant.

### 1.0.5 – 17.11.2026
**Nowe**
- Ustawienia → Tło: przełącznik **Tylko na tym ekranie** – telefon, tablet czy komputer może mieć własną tapetę, a pozostałe ekrany zostają przy wspólnej. Po wyłączeniu ekran wraca do wspólnej tapety.

### 1.0.4 – 17.11.2026
**Nowe**
- Kafel auta: opcja **Wielkość zdjęcia (%)** w edytorze kafla – możesz ręcznie powiększyć lub zmniejszyć zdjęcie auta.

**Poprawki**
- Zdjęcia aut mają podobną wielkość: wyższe (mniej panoramiczne) zdjęcia są automatycznie zmniejszane, więc nie wchodzą już pod nazwę auta.

### 1.0.3 – 17.11.2026
**Zmiany**
- Kafel koszy: przypomnienie „dotknij, gdy wystawiony” pokazuje się od 17:00 w dniu wystawiania (przy myciu od 17:00 dzień wcześniej), czyli wtedy, gdy potwierdzenie jest kasowane.
- Ikona kosza miga, dopóki nie potwierdzisz.

**Poprawki**
- Stare potwierdzenie z poprzedniego tygodnia nie pokazuje się już jako „✓ wystawiony”.
- Napisy na kaflu koszy („jutro”, „dziś” itd.) są tłumaczone na angielski.

### 1.0.2 – 17.11.2026
**Nowe**
- Telefon: przyciski **Aplikacje** i **Ustawienia** w prawym górnym rogu strony głównej.
- Telefon: przycisk ⚙ w trybie edycji.

**Zmiany**
- Telefon: ustawienia na cały ekran – najpierw lista kategorii, potem kategoria ze strzałką ‹ do powrotu.

**Poprawki**
- Na iPhonie przytrzymanie palcem nie otwiera już systemowego menu kopiowania.
- Pasek edycji na telefonie nie zasłania kafli.

### 1.0.1 – 17.11.2026
**Nowe**
- Ekran Dom: przycisk **⇅ Kolejność** – ustawiasz kolejność pomieszczeń strzałkami ▲ ▼. Kolejność zapisuje się od razu i jest wspólna dla wszystkich ekranów.

### 1.0.0 – 15.11.2026
**Nowe**
- Pierwsze publiczne wydanie: szklany dashboard ścienny z twarzami, stronami kafli, edycją dotykiem, własnymi ikonami,
  mini aplikacjami (Muzyka, Zegar, Przypomnienia, Pogoda), zegarem nocnym, wygaszaczem, dzwonkiem na cały ekran,
  trybem kiosku oraz wersją polską i angielską.
- Automatyczny układ startowy na podstawie encji w Twoim Home Assistant.
