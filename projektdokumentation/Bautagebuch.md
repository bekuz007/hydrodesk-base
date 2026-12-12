# Bautagebuch – HydroDesk Base

## 09.11.2026 – Test LED-Streifen ✅

**Ziel:** Prüfen, ob der BTF-LIGHTING COB-Streifen (WS2812B, 1 m, 160 LEDs) mit dem CYD funktioniert.

**Aufbau (provisorisch, ohne 5-V-Wandler):**

| LED-Streifen | CYD-Stecker CN1 |
|---|---|
| Rot (5 V) | Rot (3V3) |
| Weiß (GND) | Schwarz (GND) |
| Grün (DIN) | Gelb (IO27) |

**Software:** PlatformIO in VS Code, Bibliothek FastLED, Testcode in `tests/led_test/`. Farbwechsel Rot, Grün, Blau alle 0,5 s.

**Ablauf und Ergebnis:**
1. Test mit den ersten 10 LEDs, Helligkeit 30/255: alle 10 LEDs leuchten in allen drei Farben.
2. Test mit dem ganzen Streifen (160 LEDs), Helligkeit 10/255: der ganze Streifen leuchtet bis zum Ende.

**Hinweis:** Im Test lief der Streifen nur mit 3,3 V vom CYD, deshalb gedimmt. Im fertigen Gerät bekommt er 5 V über den Pololu-Wandler.

## 09.11.2026 – Erste Firmware auf dem echten CYD ✅

**Ziel:** Die HydroDesk-Firmware (bisher nur in der Wokwi-Simulation) auf das echte CYD laden.

**Vorgehen:** PlatformIO-Projekt `firmware/platformio.ini` angelegt, das den Sketch `wokwi/sketch.ino` mit `HYDRO_CYD=1` (TFT_eSPI + XPT2046-Touch) und `HYDRO_BLE=1` (NimBLE) baut. Partition „Huge APP“. Speicher: RAM 18 %, Flash 41,6 %.

**Probleme und Lösungen:**
1. Die XPT2046-Bibliothek aus der PlatformIO-Registry kennt `begin(SPIClass&)` nicht → GitHub-Version eingebunden.
2. Die aktuelle pioarduino-Plattform „stable“ läuft nicht mit der installierten PlatformIO-Version → feste Version 53.03.13 (Arduino-Kern 3.1.3).
3. Ohne Akku misst der Akku-Eingang ca. 0,5–0,6 V. Die Firmware hat das als „Akku leer“ gewertet und wollte nach 60 s abschalten → neu: unter 2,0 V gilt „kein Akku angeschlossen“, dann kein Akku-Schutz (`AKKU_FEHLT_V`).

**Ergebnis (serieller Monitor):** Display und Touch bereit, Bluetooth „HydroDesk“ sucht, Zustand IDLE, nach 70 s keine Abschaltung. Erwartet und noch offen: „HX711 antwortet nicht“ (Waage noch nicht angeschlossen), kein WLAN (noch keine Zugangsdaten), LED-Streifen bleibt dunkel (die Firmware nutzt GPIO23, der Streifen hängt zum Testen noch an IO27).

## 09.11.2026 – Schritt 2: Waage (HX711) anschließen

- HX711 lag quer auf dem Steckbrett: Alle Pins einer Leiste steckten in derselben Reihe → Kurzschluss VCC–GND, CYD ging aus. Lösung: HX711 um 90° gedreht, jeder Pin in eigener Reihe.
- Danach meldet die Firmware weiterhin „HX711 antwortet nicht“. Ursache: keine Stiftleiste angelötet, die Kabel stecken lose in den Löchern → kein sicherer Kontakt.
- Nächster Schritt: Stiftleiste anlöten (Lötkolben besorgen), danach Waage testen und kalibrieren (`kalib`).
- Vorbereitet: WLAN-Zugangsdaten werden aus `secrets.h` gelesen (Vorlage `wokwi/secrets.example.h`, Datei ist in `.gitignore`). Ohne `secrets.h` bleibt „Wokwi-GUEST“ für die Simulation.
- **2026-11-09:** HX711 nach dem Löten erkannt (Rohwert 68194), reagiert auf Druck. Gramm-Anzeige noch falsch (Wokwi-Faktor). Kalibrierung mit neuen Serial-Befehlen `tara` / `eichen <gramm>` folgt.
- **2026-11-09:** Display ging aus, weil GPIO35 (Akku-ADC) offen floatete und die Firmware Unterspannung sah. Fix: `AKKU_ANGESCHLOSSEN=false` (Schutz/Warnungen aus, Anzeige „USB (kein Akku)“); unter 2,8 V gilt weiter „Messung offen“.

## 09.11.2026 – Schritt 3: Regensensor (LM393) testen

- Aufbau ohne Löten über CN1: 3V3 → VCC, GND → GND, IO27 → DO, AO frei; Sensorplatte mit 2 Kabeln am Modul (Plan: `fotos/schritt3_regensensor.png`).
- Testprogramm `tests/regensensor_test` liest IO27 (INPUT_PULLUP) alle 0,5 s und gibt „trocken“ / „NASS“ aus.
- Ergebnis: Power-LED an. Mit Wassertropfen auf der Platte geht die zweite LED am Modul an, und der ESP32 meldet „NASS“. **Test bestanden.**
- Im fertigen Gerät kommt DO an GPIO19 (SD-Slot, muss gelötet werden).

## 09.11.2026 – Lötplan

Ein Bild pro Lötschritt, alle Pins und Werte aus `gehaeuse/ANLEITUNG.md` (Abschnitt 7c) und `wokwi/README.md` (Pin-Tabelle):

1. `fotos/loeten/loeten_1_hx711.png` – HX711: Stiftleisten, Wägezelle (Rot E+, Schwarz E−, Weiß A−, Grün A+), CN1 (VCC 3V3, SCK IO22, DT IO27, GND)
2. `fotos/loeten/loeten_2_sd_slot.png` – microSD-Slot: Pin 5 CLK = GPIO18 (FET), Pin 3 CMD/MOSI = GPIO23 (LED-DIN), Pin 7 DAT0/MISO = GPIO19 (Regensensor)
3. `fotos/loeten/loeten_3_akku_lader.png` – Akku an TC4056 B+/B−, OUT+/OUT− weiter
4. `fotos/loeten/loeten_4_stromweg.png` – TC4056 → Q2 + Ein/Aus-Schalter → Pololu S13V10F5 → CYD und FET-Platine, Akku-Teiler 2 × 10 kΩ an GPIO35
   - `fotos/loeten/loeten_4b_stromweg_3d.png` – 3D-Ansicht (Blender) desselben Stromwegs, nur zum Verstehen (kein Druckteil)
5. `fotos/loeten/loeten_5_fet_platine.png` – FET-Platine H1: Q1 AO3401A, BC547B, 10 kΩ, 4,7 kΩ, 47 kΩ, Elko 470 µF/25 V
6. `fotos/loeten/loeten_6_led_regensensor.png` – LED-Streifen (470 Ω in DIN) und Regensensor (DO an GPIO19)
   - `fotos/loeten/loeten_6b_led_regen_3d.png` – 3D-Ansicht (Blender) von LED-Streifen und Regensensor, nur zum Verstehen (kein Druckteil)

Übersicht der Lötteile (gleiche Schneidematte und derselbe Stil wie `design/visualisierung/hydrodesk_teile.png`, aber nur das, was gelötet wird):

- `fotos/loeten/loeten_teileuebersicht.png` – Lötübersicht: die Teile nach Lötschritt 1 bis 6, plus das Display-Board als Anschlussziel; ohne Gehäuse, Schrauben und Füße. Unten der Hinweis auf Litzen, Schrumpfschlauch und Lötzinn. Skript: `design/visualisierung/realistisch/render_loetteile.sh` (Ansicht `v_loetteile`).

Laut Doku noch offen: an welchem CYD-Anschluss die 5 V vom Pololu ankommen und wo der Regensensor seine 3,3 V abgreift.

### Bestückungsplan FET-Platine (Lochraster 3 × 7 cm)

- `fotos/loeten/loeten_5b_lochraster_layout.png` – Bauteilseite: Q1/Q2 (AO3401A auf SOT-23-Adapter, Reihe B–E), T1 BC547B, R1 10 kΩ, R2 4,7 kΩ, R3/R4 47 kΩ (stehend), Elko C1 liegend (+ H04, − J04), Anschlusspunkte 1–10
- `fotos/loeten/loeten_5b_lochraster_unterseite.png` – Lötseite gespiegelt: Lötbrücken, 2 isolierte Drähte (B03 → F01 LED +, B08 → F05 VIN), Prüfliste
- Die 3 × 7-cm-Platine hat 10 Spalten (01–10) × 24 Reihen (A–X). Benutzt werden Reihe B–J (10 × 9 Löcher); durch Lochreihe A und K schneiden ergibt ca. 30 × 24,5 mm wie im Gehäuse (`mos_w`/`mos_l`). Der Kommentar „10 x 12 Loecher“ im .scad passt nicht zu diesem Raster (auf 30 mm liegen nur 10 Löcher).
- Adapter (am Foto des echten Adapters „SOT23 0.95MM“ geprüft: 10 Stifte in zwei Reihen à 5, Reihenabstand 3 Raster = 7,62 mm, Stift 10 gegenüber Stift 1, jedes der 2 × 5 Pads führt zum Nachbarstift): AO3401A mittig auf der 0,95-mm-Seite (G/S auf Pad 2/4, D auf dem mittleren Pad gegenüber) → G/S/D an Stift 2/4/8. Stift 1 liegt in Reihe E links (Spalte 01 bzw. 06); die Stiftnummern stehen jetzt in den Plänen 5b. Vor dem Einlöten mit dem Multimeter prüfen (Diodentest rot Stift 8, schwarz Stift 4 → ca. 0,5–0,7 V).
- Prüfung 5b/5c am 16.11.2026: Netzliste der Pläne (Skript) gegen die Schaltung in ANLEITUNG 7c abgeglichen – alle 9 Netze stimmen, 5c nutzt dieselben Daten (nicht neu gerendert, da sich am Layout nichts geändert hat). Ergänzt wurden nur Stiftnummern, weitere „nicht verbinden“-Paare (F01–F02, F05–F06, G02–G03, F02–G02, H01–H02, E02–E03–E04) und der Hinweis, dass die Chip-Beine 1/2/3 in Schritt 5 nicht die Adapter-Stifte sind.
- Akku-Teiler 2 × 10 kΩ (GPIO35) passt nicht mehr auf die Platine (im Gehäusemodell auch nur 4 Widerstände) und wird frei verdrahtet wie in Schritt 4.
- `fotos/loeten/loeten_5c_fet_3d_oben.png` / `loeten_5c_fet_3d_unten.png` – 3D-Ansicht (Blender) der fertig bestückten FET-Platine nach diesem Plan, nur zum Verstehen (kein Druckteil)
- 16.11.2026: 3D-Ansichten `loeten_4b_stromweg_3d.png` und `loeten_6b_led_regen_3d.png` in Blender ergänzt (gleicher Stil wie 5c; Skripte unter `design/loetplan/3d/`); selbstständige `.blend`-Dateien `loeten_4b_stromweg_3d.blend`, `loeten_6b_led_regen_3d.blend` und `loeten_5c_fet_3d.blend` (Texturen gepackt, Kameras gesetzt) ebenfalls dort).
- 16.11.2026: Lötübersicht `fotos/loeten/loeten_teileuebersicht.png` ergänzt (Blender Cycles, Teile nach Lötschritt auf der Schneidematte).

## 09.11.2026 – WLAN und Uhrzeit

- WLAN-Zugangsdaten in der gitignorierten `secrets.h` eingetragen (nicht im Repo), Firmware hochgeladen.
- CYD verbindet sich mit dem WLAN und holt die Uhrzeit per NTP (pool.ntp.org). Danach wird das WLAN zum Stromsparen wieder abgeschaltet.
- Beim ersten Abgleich nach dem Start kam innerhalb von 10 s keine NTP-Antwort (Ersatzuhr gelb), mit dem Befehl `sync` klappte es sofort.
- Wägezelle war bei diesem Test abgesteckt (Rohwert 0), Eichung folgt.

## 09.11.2026 – Probemontage Gehäuse: Pad-Löcher versetzt

- Problem beim Zusammenbau: Wägezelle von unten mit M5 im Boden festgeschraubt, Pad von oben mit M4 angeschraubt, Deckel drauf. Die Pad-Löcher passten nur, wenn man das Pad verschiebt. Dann lag das Pad auf einer Seite auf dem Deckelrand auf, auf der anderen Seite war ein breiter Spalt (HX711 sichtbar). So misst die Waage falsch.
- Gemessen (im Slicer, von der vorderen Pad-Kante bis zum Loch): Die Pad-Löcher sitzen ca. 3 mm zu weit von der vorderen Kante weg. Der Versatz geht **längs der Wägezelle** (Y), nicht zur Seite.
- Korrektur: Ein erster Versuch mit Langlöchern zur Seite (X, Commit a8420ac) war falsch und ist zurückgenommen.
- Änderung im Modell (`gehaeuse/hydrodesk_base.scad`, Parameter `pad_hole_dy = -3`): Die zwei runden M4-Senklöcher im Pad sind 3 mm zur vorderen Pad-Kante gerückt, von 10 und 25 mm auf 7 und 22 mm Abstand (Lochmitte zur Kante). Der Senkkopf-Rand liegt jetzt 2,7 mm von der Außenkante entfernt, der Tropfrand bleibt ganz.
- Neu gedruckt werden muss **nur** `gehaeuse/stl/pad.stl`. Boden und Deckel bleiben unverändert. Vorschaubilder 13/14 sind neu gerendert.
- Nachtrag: Die Pad-Löcher sind von Ø 4,5 auf Ø 4,8 mm vergrößert, weil gedruckte Löcher oft etwas enger werden. Die Senkung für den Schraubenkopf bleibt gleich.

## 11.11.2026 – iPhone-App (Software)

- Neuer Ordner `app-ios/`: Begleit-App für das iPhone in **Swift/SwiftUI** (iOS 17+), mit demselben Funktionsumfang wie die Android-App: Anmelden/Registrieren (Supabase) plus „Ohne Konto testen“, **Heute** (Fortschrittsring, Bluetooth-Status, letzter Schluck, heutige Schlucke), **Verlauf** (7-Tage-Balkendiagramm mit Swift Charts und Ziel-Linie, 30-Tage-Liste), **Profil** (Name, kg, cm, Tagesziel live, Demo-Modus, „Jetzt synchronisieren“, Abmelden) und **Admin** (Rolle `admin`).
- Gleiche Logik wie Android: Tagesziel nach Mosteller (70 kg, 175 cm → 2750 ml), Schluck-Erkennung (Anstieg des Tagesstands = Schluck, unter 5 ml ignoriert, Rückgang = Gerät zurückgesetzt), Offline-first mit Sync in **dieselben Supabase-Tabellen** (`profiles`, `drink_entries`, View `user_today`).
- Bluetooth mit CoreBluetooth: Gerät `HydroDesk`, Service-UUID `4f9a0001-6c1e-4b8e-9d6a-2b7c1e0a4d10`, Werte-Characteristic `4f9a0002-6c1e-4b8e-9d6a-2b7c1e0a4d10` (lesen + notify, Text „1250/2750 ml“) – aus `wokwi/sketch.ino` übernommen.
- Lokale Speicherung mit SwiftData. Supabase-URL und -Key stehen in der gitignorierten `app-ios/Config/Secrets.xcconfig` (Vorlage `Secrets.xcconfig.example`), nicht im Code.
- Fertiges `HydroDesk.xcodeproj` (mit XcodeGen aus `project.yml` erzeugt). Bauen und Starten geht auch ohne Xcode-Oberfläche aus VS Code (`app-ios/.vscode/tasks.json`, `xcodebuild` und `xcrun devicectl`); Xcode muss trotzdem installiert sein.
- **Geprüft:** Logik (Tagesziel, Schluck-Erkennung, BLE-Parser, Verlauf, Profil-Prüfung) und der Supabase-Teil wurden auf einem Linux-Rechner mit Swift 6.2 gebaut; **34 Unit-Tests grün**. **Nicht geprüft:** SwiftUI-Oberfläche, SwiftData und CoreBluetooth wurden noch nicht in Xcode gebaut oder auf dem iPhone gestartet (auf Linux gibt es kein iOS-SDK). Bluetooth mit dem echten HydroDesk und der Login gegen das echte Supabase stehen noch aus.
- Hinweis: Mit der kostenlosen Apple-ID läuft die App nur 7 Tage, danach neu aufs iPhone spielen.

## 11.11.2026 – iPhone-App: neues Design umgesetzt

- Die Oberfläche der App (`app-ios/`) wurde nach dem neuen Design (`HydroDesk_App_UI_Design.pdf`, 49 Seiten, Light und Dark) und der Build-Spezifikation (11 Seiten) umgebaut: Farb-Tokens als Color-Assets, Start-Ladeanzeige, neues Login mit Fehler-/Info-/Cloud-Zuständen, Heute mit Fortschrittsring, Lichtlinie und Gerätekarte (sieben Zustände), Verlauf mit Litern über den Balken, Profil mit Eingabezeilen, Admin als Liste in einer Karte. Logik (Supabase-Login/Profil/Sync, Bluetooth, Offline-first, Demo-Modus, Admin, „Fertig“-Knopf im Profil) ist unverändert.
- Die Spezifikation war am Ende abgeschnitten. Die fehlenden Stellen wurden aus dem Design ergänzt; alles steht in `app-ios/DESIGN_SPEC.md` (Ergänzungen sind markiert).
- **Geprüft:** 51 Unit-Tests grün (17 neue für Zielherkunft, Sync-Texte, die sieben Gerätezustände und die Zahlenformate), auf Linux und auf dem Mac; Bau für das iPhone mit Xcode erfolgreich und auf dem iPhone installiert. **Nicht geprüft:** Aussehen im Vergleich zum PDF am Gerät, Dynamic Type AX3, iPhone SE (Simulator ließ sich nicht starten).
- Nachtrag: Im **Verlauf** öffnet ein Tipp auf einen Tag (Karte unter „Letzte 30 Tage“ oder Balken im Diagramm) jetzt eine **Tagesseite** mit allen Einträgen dieses Tages (neueste zuerst) und einer Zusammenfassung (Menge, Ziel, Prozent, Schlucke, „Ziel erreicht“). Auf „Heute“ führt „… und N weitere“ zur Tagesseite von heute. 6 neue Tests (57 grün).

## 12.11.2026 – Pad: Spritzschutz verworfen, Freistich behalten

- Ein Spritzschutz am Pad (Rand, Mulde, Tropfkragen) wurde ausprobiert und aus **Designgründen verworfen**. Das Pad ist wieder wie vorher (Commit 35fdb60 zurückgenommen), mit Ablaufkerbe, 4,6 mm Platte, Silikonmatte 86 × 86 mm.
- **Behalten:** Ein Freistich an der Pad-Unterseite vorne. Die verdickte Front-Innenwand (seit der Lichtkammer) ragte 2,3 mm in die Pad-Unterseite (Kollision im Modell). Das Pad hat jetzt vorne 1,6 mm Luft über der Wand. Der Kollisionstest (`part = "pad_check"`) ist leer, auch mit ±1 mm seitlichem Versatz und 1,4 mm Absenkung. Neu gedruckt werden muss nur `pad.stl`.

## 12.12.2026 – Pad drückt den Deckel hoch: Pad-Löcher als Langlöcher

- Problem: Mit dem Pad vom 10.11. (runde M4-Löcher 7 und 22 mm von der vorderen Pad-Kante, Y = 12/27) gehen die Schrauben in die Wägezelle, aber der Deckel liegt an einer Ecke nicht auf und lässt sich dort nicht verschrauben.
- Ursache (im Modell nachgerechnet): Die M4-Gewinde der echten Zelle liegen doch 5 und 20 mm vom Zellenende (Y = 15/30, wie im Datenblatt). Das Pad mit Löchern bei 12/27 sitzt dadurch 3 mm zu weit hinten (+Y). Rund um das Pad ist nur 1 mm Luft zur Deckel-Öffnung; schon ab ca. 1,1 mm Versatz stößt die hintere Pad-Kante an Öffnung und Zentrierkragen des Deckels, bei 3 mm sind es ca. 2 mm Überdeckung über die ganze hintere Kante (Kollisionsvolumen ca. 537 mm³).
- Die Korrektur vom 09./10.11. (Löcher 3 mm nach vorne) war also falsch. Wahrscheinlicher Grund für das Problem damals: die Kollision mit der verdickten Frontwand, die erst am 12.11. mit dem Freistich behoben wurde.
- Änderung (hydrodesk_base.scad: lc_m4_end = 5, pad_hole_slot = 3): Die Pad-Löcher sind jetzt Langlöcher in Y von 12 bis 15 bzw. 27 bis 30 mm (Ø 4,8, Senkung mitgeführt). Passt für beide Lagen, das Pad wird beim Festschrauben in der Deckel-Öffnung mittig ausgerichtet.
- Geprüft (OpenSCAD, Pad gegen Boden + Deckel): mittig keine Überschneidung; auch bei 0,95 mm Versatz in ±X, ±Y und 1 mm angehoben keine; Überschneidung erst ab 1,1 mm Versatz. Luft rundum also 1,0 mm.
- Neu gedruckt werden muss **nur** gehaeuse/stl/pad.stl. Boden und Deckel bleiben. Blender-Modell: Zellen-Gewinde und M4-Schrauben wieder bei Y = 15/30, Pad mit Langlöchern.

## 12.12.2026 (Nachmittag) – Pad 88 × 88 mm: 2 mm Luft rundherum

- Auslöser: Im Blender-Modell sah das Pad am Gehäuse „anliegend“ aus. Nachgemessen in hydrodesk_realistisch.blend und hydrodesk_komplett.blend (Weltkoordinaten, alle Modifier angewendet): Das Pad **berührt nichts** (keine Überschneidung), aber der Spalt war nur 1,0 mm (Deckel-Öffnung und Wand der Unterschale links) bzw. 1,5 mm (rechts). Die Modelle sind mit den STL-Dateien identisch. 1 mm sieht in der Perspektive wie „kein Spalt“ aus und ist für den Druck zu knapp.
- Änderung (hydrodesk_base.scad): pad_size 90 → **88 mm** (Mitte unverändert), Deckel-Öffnung bleibt 92 mm (Deckel und Unterschale müssen nicht neu gedruckt werden). Tropfrand 1,6 → **0,8 mm** (2 Bahnen), damit die 86-mm-Matte (modelliert 85,8 mm) noch in das Innenmaß von 86,4 mm passt. Freistich vor der verdickten Frontwand 1,5 → 2,2 mm. Langlöcher, Senkungen, Ablaufkerbe und Freikanal bleiben.
- Geprüft (Boolean und Mindestabstand): Pad gegen Deckel 2,0 mm rundherum, gegen Unterschale seitlich mindestens 2,05 mm; nur über der verdickten Frontwand bleiben 1,6 mm senkrecht Luft (mehr geht bei 2,4 mm Plattenstärke nicht). Überschneidung 0 mm³. Das Pad darf sich bis 2,0 mm in jede Richtung verschieben.
- Neu gedruckt werden muss nur gehaeuse/stl/pad.stl. Matte besser auf 85,5 × 85,5 mm zuschneiden.
