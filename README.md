# CarPlay- und Android-Auto-Navigation im originalen Head-up-Display · BMW mit CIC

**[English version](#english)**

Zeigt die Abbiegehinweise aus **Apple Maps** und **Android Auto** (Google Maps, Waze) im werkseitigen Head-up-Display:
Pfeil, Straßenname und Entfernung. Gebaut als Erweiterung des CarPlay-Plugins aus
[wdijahah/bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi), für Android Auto zusammen mit
[josemalm32/bmw-cic-androidauto](https://github.com/josemalm32/bmw-cic-androidauto).

**Welche Version?** Mit CarPlay auf dem CIC v1.3, nur mit Android Auto, ohne CarPlay, v1.4. Beide sind im Auto bewährt. Neu ist **v1.6** für das
fertige CarPlay **2026.12.19**: mit Tempolimit-Schild, Titel im Head-up-Display und den Firmwares `B1009-500-1019C` und `B1107-501-1123Q`. Sie ist eine **Vorabversion** zum
Ausprobieren. Es gibt sie auch nur für Android Auto, ohne CarPlay. Mit CarPlay 2026.12.19-pr2 bleibt es bei v1.5.1.

| Version | CarPlay auf dem CIC | Android Auto auf dem CIC | Stand |
|---|---|---|---|
| **[v1.6](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.6)** | **2026.12.19**, oder **ohne CarPlay** | AAPlugin 1.1.3 oder 1.1.4-rc2 | **Vorabversion**. Schild und Pfeile laufen in einer privaten Fassung im E60 535d und im F02. Diese Fassung selbst ist bisher nur am PC gestartet, [Rückmeldungen](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues) sind willkommen |
| **[v1.5.1](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.5.1)** | 2026.12.19-pr2, oder **ohne CarPlay** | AAPlugin 1.1.3 | Die Funktionen laufen in einer privaten Fassung im E60. Diese Fassung selbst ist bisher nur am PC gestartet, [Rückmeldungen](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues) sind willkommen |
| **[v1.3](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.3)** | 2026.12.19-pr2 | AAPlugin 1.1.3, wenn gewünscht | **empfohlen**, Android Auto mit Google Maps im E60 getestet |
| **[v1.4](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.4)** | **ohne CarPlay** | AAPlugin 1.1.3 | **nur für Android Auto ohne CarPlay**, in einem E61 (2008) und einem F13 (2012) getestet |
| **[v1.1](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.1)** | 2026.12.16 | – | Apple Maps im E60 auf der Straße getestet |
| [v1.2](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.2) | 2026.12.19-pr2 | AAPlugin 1.1.3 | durch v1.3 ersetzt |

> [!IMPORTANT]
> **Für v1.1 bis v1.3, `carplay-hud-v1.5.1.zip` und `carplay-hud-v1.6.zip` muss CarPlay vorher schon installiert sein und laufen.** Dieses Projekt rüstet kein CarPlay nach, es bringt nur die
> Navigation von CarPlay ins Head-up-Display. Installiere zuerst [wdijahah/bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi)
> und prüfe, dass CarPlay auf dem CIC funktioniert. Erst danach kommt dieses Projekt dazu.

> [!NOTE]
> **Nur Android Auto, ganz ohne CarPlay, funktioniert auch.** Am 23.12.2026 hat das ein Tester in seinem E61 (2008,
> nachgerüstetes CIC mit freigeschalteter Navigation) bestätigt: Menü, Pfeil, Straßenname und Balken laufen. Am selben Abend kam die
> Rückmeldung aus einem F13 von 2012, dass es auch dort läuft. Gebraucht wird
> dafür nur AAPlugin 1.1.3. Das ist **v1.4**, siehe [Einbau ohne CarPlay](docs/EINBAU.md#6-nur-android-auto-ohne-carplay-v14).

![Test im Auto](docs/hud-carplay-test.jpg)

*Testbild im E60. Darunter eine am PC berechnete Vorschau, keine Fotos:*

![Vorschau der Pfeile](docs/arrows.png)

## Neu in v1.6

![Vorschau: Schild und Titel](docs/v1.6.png)

*Am PC berechnete Vorschau, kein Foto. Die Farben macht das Head-up-Display selbst.*

- **Eigene Seite am Navi:** Unter **Einstellungen > HUD Settings** schaltest du alles im Auto ein und aus, in der Sprache des CIC. Eine Zeile zeigt, was das
  HUD gerade macht. Dateien auf dem Stick braucht es dafür nicht mehr. Bisher nur im Emulator geprüft
- **Tempolimit-Schild** neben dem Pfeil, auf Wunsch auch ohne Route. Das Limit kommt aus der Karte von BMWs Navigation, nicht aus einer Kamera. Mit alten
  Karten fehlen neue Limits, Baustellen kennt sie nicht. **Es gilt immer das Schild an der Straße.** Idee, Ring und Leseweg sind von
  [mr-perfekt/bmw-e60-hud-sli](https://github.com/mr-perfekt/bmw-e60-hud-sli). Geht mit `B1107`, nicht mit `B1009-500-1019C`
- **Titel und Interpret** von CarPlay und Android Auto, dort, wo sonst der Straßenname steht. Eine Route geht immer vor. Ein neues Lied steht 8 Sekunden da, danach kommt
  die Ladedruck-Uhr wieder. Ohne die Uhr bleibt der Titel stehen, solange das Lied läuft. Das HUD muss dafür nicht extra codiert werden. In keinem Auto
  geprüft. In F-Modellen hat nicht jedes Kombi Platz für die Zeile
- **Firmware `B1107-501-1123Q`** (F10): alles wie mit `-1123S`, auch das Schild. Die Werte hat ein Nutzer aus seinem F10 geschickt ([#24](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/24)), sie
  passen genau zu `-1123S`. Im Auto noch nicht geprüft
- **Firmware `B1009-500-1019C`** (E60, E61 und E9x von 2010): Pfeil, Straße, Entfernung und Balken. Gebaut aus dem Bericht eines Autos und **in keinem Auto
  geprüft**. Das Plugin sieht vorher selbst nach, ob alles passt. Endet HmiMain dreimal kurz nach dem ersten Bild, bleibt das HUD aus
- **F-Modelle:** Pfeil und Schild stehen unter der Entfernung, auf Wunsch größer. Die Einheit hinter der Zahl verschwand manchmal, sie wird jetzt
  nachgeschrieben
- **BMW-Navi nicht freigeschaltet:** Manche Navis sagen dann nie, ob sie gerade führen, und das HUD blieb dunkel. Jetzt zeichnet das Plugin nach 45 Sekunden
  trotzdem. Im Auto noch nicht bestätigt
- **Neben anderen Plugins:** Schreibt noch ein Plugin ins HUD, zum Beispiel [bmw-e60-hud-info](https://github.com/mr-perfekt/bmw-e60-hud-info), laufen jetzt
  beide. Bis v1.5.1 blieb unser HUD-Teil dann aus
- **Android Auto ohne CarPlay:** `androidauto-hud-only-v1.6.zip` hat dieselbe Seite und dieselben Funktionen. Den Eintrag „HUD Android Auto“ unter Multimedia gibt es
  dort nicht mehr
- **CarPlay 2026.12.19**, die fertige Version, und **AAPlugin 1.1.4-rc2** zusätzlich zu 1.1.3

Schild, Titel, Ladedruck-Uhr und große Ansicht sind **am Anfang aus**. Eingeschaltet wird alles im Auto unter **Einstellungen > HUD Settings**, siehe
[Einstellungen](docs/EINBAU.md#einstellungen-ab-v16).

## Neu in v1.5.1

- **F-Modelle:** Der Straßenname kommt jetzt von selbst. Bis v1.5 musste man ihn einschalten, deshalb [fehlte er im F02](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/4).
  Stört er in deinem Auto, nimmt ihn die Datei `street.off` wieder weg. Mit CarPlay ist er in einem F-Modell noch nicht bestätigt

## Neu in v1.5

- **F-Modelle:** Die Zeile für den Straßennamen ist kürzer als gedacht, das hat ein Test im F13 gezeigt. Die Namen werden jetzt passend
  gekürzt
- **Zu lange Namen** enden mit drei Punkten, damit man sieht, dass etwas fehlt
- **CarPlay-Bild und Ton:** Das Bild holt schneller auf, wenn der Chip nicht hinterherkommt, die Bilder kommen gleichmäßiger, und der Ton wartet
  kürzer. Setzt der Ton aus oder ruckelt das Bild, geht beides [auf den alten Wert zurück](docs/EINBAU.md#einstellungen-ab-v15)
- **Ladedruck-Uhr:** mit der Datei `boost.on`, solange keine Route läuft. Nur für den BMW-Diesel **M57 mit DDE 6**, zum Beispiel E60 535d. Der Weg
  zum Motorsteuergerät ist je nach Auto ein anderer, er wird gesucht und gemerkt. Es wird nur gelesen, nichts geschrieben. Die Zeichnung
  ist von [@isaacrivas10](https://github.com/isaacrivas10)
- **HUD ohne Felder vom BMW-Navi:** mit `arrows-own.on` legt das Plugin sie selbst an. Das ist ein Versuch und in keinem Auto bestätigt
- **Ein Quellpaket** für beide Fassungen, mit und ohne CarPlay

## Neu in v1.4 (nur Android Auto, ohne CarPlay)

- **Ohne CarPlay:** Pfeil, Straßenname, Entfernung und Balken von Android Auto, ganz ohne CarPlay, iPhone und MFi-Dateien
- **Eigener Stick** mit eigenem Installer. Er prüft vorher, ob AAPlugin 1.1.3 drauf ist, und ändert nichts, wenn CarPlay installiert ist
- **Neue Seite „HUD Android Auto“** unter Multimedia: Balken, Straßenname für F-Modelle, Logs und eine Zeile mit dem aktuellen Stand, in der
  Sprache des CIC
- **Rückweg:** Mit einer leeren Datei `REMOVE.txt` auf dem Stick kommt wieder das originale AAPlugin drauf

Diese Version ist nur für Autos ohne CarPlay.

## Neu in v1.3

- **Android Auto läuft im echten Auto:** die Pfeile sind im E60 bestätigt. Aus einem E70 kam
  [die Rückmeldung](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/1), dass v1.2 dort mit Yandex Navigator läuft
- **Sprache:** Die CarPlay-Seiten und die Ausfahrt im HUD richten sich nach der Sprache, die im CIC eingestellt ist
- **Balken neben dem Pfeil:** Er zählt den letzten Kilometer bis zur Abbiegung herunter. Den Befehl dafür hat FullBashes gefunden.
  Mit `arrows-bar.off` geht er aus
- **Kurz nach dem Start:** Sind die Felder des BMW-Navis noch nicht da, wird bis zu 7 Minuten lang weiter danach gesucht. Bisher blieb das
  HUD dann bis zum nächsten Verbinden dunkel

## Neu in v1.2

- **Android Auto im HUD:** Pfeil, Straße, Entfernung und Ausfahrtnummer, zum Beispiel aus Google Maps oder Waze. Dafür gibt es
  eine zweite Datei für den Android-Auto-Stick, siehe [Einbau](docs/EINBAU.md#3-android-auto-im-hud-ab-v12)
- **Neuere CarPlay-Version:** passt zu CarPlay 2026.12.19-pr2
- **Mehr Autos:** die Firmware `B1107-501-1123S` (zum Beispiel F10, F13, F30 mit CIC) ist dazugekommen. Adressen von
  [@isaacrivas10](https://github.com/isaacrivas10) aus seinem F13
- **F-Modelle:** Straßenname im HUD, bis v1.5 einzuschalten mit der Datei `street.on`, ab v1.5.1 von selbst
- **Werkzeug für weitere Firmware:** [tools/hud_profile.py](tools/hud_profile.py) prüft am PC, ob eine andere Version passt

Die Reihenfolge ist fest: BMW-Navi vor CarPlay vor Android Auto.

## Stand

| | |
|---|---|
| Getestete Autos | E60 535d LCI (v1.1 und v1.3), laut Rückmeldung ein E70 (v1.2), ein [F02 760Li von 2010](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/4) (v1.3, CarPlay mit iPhone: Pfeil und Entfernung laufen stabil, auch im Kombiinstrument, wenn das HUD aus ist), ein [E61 525d LCI von 2008](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/5) und ein F13 von 2012 (v1.4, nur Android Auto) |
| Firmware | HmiMain `B1107-501-1121A`, im F13 `B1107-501-1123S` |
| Android Auto | Pfeile im E60 mit v1.3 und im E70 mit v1.2 |
| Android Auto ohne CarPlay | v1.4 im E61: Menü, Pfeil, Straßenname (auch kyrillisch) und Balken. Im F13 auf der Straße getestet: Pfeil, Straßenname (auch griechisch), Entfernung und Balken. Ist das HUD aus, erscheint die Navigation dort im Kombiinstrument. In F-Modellen hat der Straßenname nur eine Zeile, lange Namen werden abgeschnitten (ab v1.5 passend und mit drei Punkten) |
| Apple Maps | mit v1.1 auf der Straße: Pfeil, Straße, Entfernung, zweizeilige Straßennamen, Ausfahrtnummer im Kreisverkehr, Ausblenden am Ende der Route |
| Noch nicht einzeln im Auto geprüft | v1.5, v1.5.1 und v1.6 in dieser Fassung, Titel im HUD, `B1009-500-1019C`, `B1107-501-1123Q`, `arrows-own.on`, andere Sprachen als Deutsch und Englisch, Straßenname in F-Modellen mit CarPlay |
| Karten-Apps | Apple Maps und Google Maps bestätigt, beide mit Balken. Waze im E61 und im F13 bestätigt (v1.4), Yandex Navigator laut Rückmeldung (v1.2) |

Das ist ein Hobbyprojekt ohne Garantie. Es verändert die Software der Headunit. Benutzung auf eigene Gefahr. Verlass
dich beim Fahren auf die Straße und die Schilder, nicht auf den Pfeil.

## Was ist hier neu?

m-zeb zeigt die Abbiegepfeile vom iPhone im **Kombiinstrument** eines F11. Von ihm kommen das Auslesen der Route, die
Pfeilbilder und der Weg durch HmiMain. Neu in diesem Projekt ist:

- das **Head-up-Display** des E60 als Anzeige, mit eigenen Feldern und eigener Adresse
- die Firmware `B1107-501-1121A` mit eigenen Prüfsummen
- der Straßenname, auf zwei Zeilen verteilt
- die Nummer der Ausfahrt im Kreisverkehr
- Entfernung und Einheit in einem Feld
- das Abschalten nach 10 Sekunden ohne Daten

## Was es macht

- Pfeil für jede Manöverart, die das iPhone meldet, auch Kreisverkehr, Ausfahrten und Ziel
- Straßenname in Großbuchstaben auf zwei Zeilen. Lange Wörter werden getrennt, „STRASSE“ wird bei Bedarf zu „STR.“
- Im Kreisverkehr die Nummer der Ausfahrt vor dem Straßennamen
- Läuft eine Route im BMW-Navi, hat sie Vorrang
- Meldet das iPhone 10 Sekunden lang nichts mehr, verschwindet der Pfeil. Bei Android Auto erst nach 2 Minuten, weil Waze
  auf langen Strecken lange schweigt, oder 5 Sekunden nach dem Abstecken
- Vor dem Einschalten werden 12 Funktionen der Firmware per Prüfsumme verglichen. Passt etwas nicht, bleibt das HUD aus

**Grenzen:** In v1.1 zeigt Android Auto nichts im HUD. In v1.1 und v1.2 ist das Wort „Ausfahrt“ fest auf Deutsch, und den Balken gibt es
erst ab v1.3.

## Das wird gebraucht

Ohne CarPlay (`androidauto-hud-only-*.zip`) nur ein installiertes und laufendes AAPlugin 1.1.3, mit v1.6 auch 1.1.4-rc2, und Punkt 3. Mit CarPlay:

1. **Zuerst CarPlay:** ein bereits installiertes und laufendes CarPlay-Plugin aus [bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi), samt der dort
   beschriebenen Codierung
2. **Eine eigene MFi-Identität.** Hier sind keine Zertifikate und keine Schlüssel enthalten. Bitte auch nicht per
   Issue danach fragen
3. **Ein richtig codiertes HUD.** Beim E60/E61/E63/E64 muss im HUD-Steuergerät `NAVI_AUSSTATTUNG = low_guiding` stehen;
   `high_guiding` nimmt BMW nur für Japan, Korea, China und Taiwan. Mit dem falschen Wert bleibt das HUD dunkel
   ([so prüfst du es](docs/EINBAU.md#hud-richtig-codieren-e60-e61-e63-e64)). Ein nicht
   freigeschaltetes BMW-Navi (FSC) war bei dem betroffenen Tester nicht der Grund, anders als hier vorher stand: Nach dem
   Umcodieren kam der Testpfeil, obwohl die Navigation im CIC ausgegraut ist. Er hat dabei eine Testversion benutzt; v1.3 bis
   v1.5 sind ohne freigeschaltetes Navi noch nicht geprüft
4. Nur zum Selberbauen: QNX Momentics 6.3 mit den SH4-Werkzeugen, siehe Anleitung des Originalprojekts

## Einbauen

Am einfachsten geht es mit der fertigen Datei: `carplay-hud-v1.3.zip` oder `carplay-hud-v1.5.1.zip` für CarPlay 2026.12.19-pr2, `carplay-hud-v1.6.zip` für
CarPlay 2026.12.19 oder `carplay-hud-v1.1.zip` für CarPlay 2026.12.16. Sie wird auf den vorhandenen CarPlay-Stick kopiert. Ohne CarPlay ist es `androidauto-hud-only-v1.4.zip` oder
`androidauto-hud-only-v1.6.zip` auf einem eigenen, leeren Stick. Schritt für Schritt, mit Versionsprüfung und Rückweg: **[docs/EINBAU.md](docs/EINBAU.md)**

## Selbst bauen

v1.3:

```sh
git clone --recurse-submodules https://github.com/wdijahah/bmw-cic-mmi
cd bmw-cic-mmi
git checkout 2026.12.19-pr2
git submodule update --init --recursive
git apply /pfad/zu/patches/v1.2/*.patch /pfad/zu/patches/v1.3/*.patch
python3 cpl/tools/build.py
```

Für v1.4 zusätzlich `patches/v1.4/*.patch` und beim Bauen `CPL_HUD_ONLY=1.4` setzen, mehr dazu steht im Quellpaket.

Für v1.5 zusätzlich zu v1.2 bis v1.4 die Dateien aus `patches/v1.5/`, `patches/v1.5.1/` und `androidauto/cicaalive/`. Ohne CarPlay `CPL_HUD_ONLY=1.5.1` setzen.

Für v1.6 `git checkout 2026.12.19` und dann nur `patches/v1.6/*.patch` und `androidauto/cicaalive/0002*.patch`. Darin ist alles bis v1.5.1 schon enthalten.
Ohne CarPlay `CPL_HUD_ONLY=1.6` setzen.

Für v1.1 stattdessen `git checkout 0c9c3b1` und die Dateien aus `patches/v1.1/`. Der Teil für Android Auto steht in
[androidauto/](androidauto/).

## Einschalten

Die Dateien aus `stick/CPLSET/` (Stand v1.6) auf den CarPlay-Stick in den Ordner `CPLSET` legen. Steht dort schon eine
`switches.list`, die Zeilen aus unserer Datei ergänzen. In der fertigen Datei ist das schon erledigt. Zum
Ausschalten siehe [Rückweg](docs/EINBAU.md#5-rückweg).

Für einen Test ohne Route zusätzlich eine Datei `arrowtest.on` mit dem Inhalt `1` in `CPLSET` anlegen. Nach dem Verbinden erscheint
dann rund 24 Sekunden lang ein Rechtspfeil mit „CARPLAY TEST“.

## Anderes Auto oder andere Firmware?

Berichte sind willkommen. Bitte HmiMain-Version, Fahrzeug, Baujahr und die Zeilen mit `cluster arrows` aus der
`plugin.log` angeben. **Logs vorher durchsehen:** Sie können Routen, Straßennamen und Gerätedaten enthalten.

Wie das HUD angesprochen wird, steht in [docs/PROTOKOLL.md](docs/PROTOKOLL.md).

## Danke

- [wdijahah](https://github.com/wdijahah/bmw-cic-mmi) und Mitwirkende für CarPlay auf dem CIC
- [m-zeb](https://github.com/m-zeb) für die Abbiegepfeile im F11
  ([Pull Request 36](https://github.com/wdijahah/bmw-cic-mmi/pull/36)). Darauf baut dieses Projekt auf
- [JayJay3071/nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto) für die Dokumentation des HUD-Terminals
- [@isaacrivas10](https://github.com/isaacrivas10) für die Hilfe bei der Analyse, die Firmware-Adressen aus seinem F13 und die
  Zeichnung der Uhr
- [josemalm32](https://github.com/josemalm32/bmw-cic-androidauto) und Mitwirkende für Android Auto auf dem CIC und die Beschreibung des
  Diagnosedienstes, über den die Ladedruck-Uhr fragt
- [seriyodessit](https://github.com/seriyodessit/bmw-cic-androidauto), der Android Auto im HUD seines E61 (Firmware `0947B`) auf die
  Straße gebracht hat. Von ihm wissen wir, was Google Maps und Waze wirklich senden
- [FullBashes](https://github.com/FullBashes/bmw-cic-mmi) für den Befehl des Balkens
- [mr-perfekt](https://github.com/mr-perfekt) für das [Tempolimit-Schild](https://github.com/mr-perfekt/bmw-e60-hud-sli) und die Anregung, den Titel im HUD zu
  zeigen
- [@virus20042006](https://github.com/virus20042006) für die erste Rückmeldung aus einem E70
- **Claude**, die KI von [Anthropic](https://www.anthropic.com), für die Hilfe bei Analyse, Code und Anleitung. Getestet hat
  alles ein Mensch im echten Auto

## Urheberrecht und Lizenz

Copyright (C) 2026 [Pedro98XX](https://github.com/Pedro98XX) und die in [NOTICE](NOTICE) genannten Mitwirkenden. Du darfst das Projekt nutzen, ändern
und weitergeben. Lass dabei bitte die Urheberhinweise und Lizenztexte drin, schreib dazu, was du geändert hast, und gib den Quellcode mit weiter.

GPL-3.0, siehe [LICENSE](LICENSE) und [NOTICE](NOTICE). Ausnahme: Der Ordner [androidauto/](androidauto/), die Datei
`androidauto-hud-v1.*.zip`, die Ordner `HUD-AA` und `AAP` in `androidauto-hud-only-v1.*.zip` und das Programm `CPL/cicaalive` in `carplay-hud-v1.5.1.zip` und `carplay-hud-v1.6.zip` stehen wie AAPlugin unter der PolyForm Noncommercial License 1.0.0, also nur nichtkommerziell. Kein Produkt von BMW oder Apple und nicht mit ihnen verbunden.
BMW, Apple, CarPlay, Apple Maps, Android Auto, Google Maps und Waze sind Marken ihrer Inhaber. BMW-Firmware ist nicht enthalten.

---

## English

Shows the turn-by-turn guidance of **Apple Maps** and **Android Auto** (Google Maps, Waze) in the original BMW head-up display: arrow,
street name and distance. Built as an extension of the CarPlay plugin from
[wdijahah/bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi), for Android Auto together with
[josemalm32/bmw-cic-androidauto](https://github.com/josemalm32/bmw-cic-androidauto). The first picture at the top is a test image in the car.
The second one is a preview of the arrows, drawn on a PC.

**Which version?** With CarPlay on the CIC v1.3, with Android Auto only, without CarPlay, v1.4. Both are proven in cars. **v1.6** is new, for the final
CarPlay **2026.12.19**: with a speed limit sign, the song in the head-up display and the firmwares `B1009-500-1019C` and `B1107-501-1123Q`. It is a **pre-release** to try out.
There is a version for Android Auto only, without CarPlay, too. With CarPlay 2026.12.19-pr2 stay with v1.5.1.

| Version | CarPlay on the CIC | Android Auto on the CIC | Status |
|---|---|---|---|
| **[v1.6](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.6)** | **2026.12.19**, or **without CarPlay** | AAPlugin 1.1.3 or 1.1.4-rc2 | **pre-release**. The sign and the arrows run in a private build in an E60 535d and an F02. This build itself has only been started on a PC so far, [reports](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues) are welcome |
| **[v1.5.1](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.5.1)** | 2026.12.19-pr2, or **without CarPlay** | AAPlugin 1.1.3 | Its functions run in an E60 in a private build. This build itself has only been started on a PC so far, [reports](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues) are welcome |
| **[v1.3](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.3)** | 2026.12.19-pr2 | AAPlugin 1.1.3, if wanted | **recommended**, Android Auto with Google Maps tested in an E60 |
| **[v1.4](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.4)** | **without CarPlay** | AAPlugin 1.1.3 | **only for Android Auto without CarPlay**, tested in an E61 (2008) and an F13 (2012) |
| **[v1.1](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.1)** | 2026.12.16 | – | Apple Maps tested on the road in an E60 |
| [v1.2](https://github.com/Pedro98XX/bmw-cic-hud-carplay/releases/tag/V1.2) | 2026.12.19-pr2 | AAPlugin 1.1.3 | replaced by v1.3 |

> [!IMPORTANT]
> **For v1.1 to v1.3, `carplay-hud-v1.5.1.zip` and `carplay-hud-v1.6.zip` CarPlay must already be installed and working.** This project does not add CarPlay to the car, it only brings
> CarPlay's navigation to the head-up display. First install [wdijahah/bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi)
> and make sure CarPlay runs on your CIC. Only then add this project.

> [!NOTE]
> **Android Auto only, without any CarPlay, works too.** On 23 December 2026 a tester confirmed it in his E61 (2008, retrofitted
> CIC with activated navigation): the menu, the arrow, the street name and the bar all work. The same evening an F13 from 2012
> was reported to work, too. It only needs AAPlugin 1.1.3.
> This is **v1.4**, see [Installation without CarPlay](docs/INSTALL.md#6-android-auto-only-without-carplay-v14).

### New in v1.6

There is a preview of the sign and the song [further up](docs/v1.6.png), calculated on a PC, not a photo.

- **Its own page on the CIC:** under **Settings > HUD Settings** you switch everything on and off in the car, in the language of the CIC. One line shows what the
  HUD is doing. No more files on the stick for that. Only checked in an emulator so far
- **Speed limit sign** beside the arrow, if you like without a route, too. The limit comes from the map of BMW's navigation, not from a camera. With old maps
  new limits are missing, and it knows no road works. **The sign on the road always counts.** The idea, the ring and the way to read the limit are by
  [mr-perfekt/bmw-e60-hud-sli](https://github.com/mr-perfekt/bmw-e60-hud-sli). Works with `B1107`, not with `B1009-500-1019C`
- **Title and artist** from CarPlay and Android Auto, in the place of the street name. A route always goes first. A new song is there for 8 seconds, then the boost gauge comes
  back. Without the gauge the title stays for as long as the song plays. The HUD needs no extra coding for it. Not checked in any car. In F models not every
  instrument cluster has room for the line
- **Firmware `B1107-501-1123Q`** (F10): everything as with `-1123S`, the sign, too. A user sent the values from his F10 ([#24](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/24)), they match
  `-1123S` exactly. Not checked in a car yet
- **Firmware `B1009-500-1019C`** (E60, E61 and E9x from 2010): arrow, street, distance and bar. Built from a car's report and **not checked in any car**. The
  plugin looks by itself whether everything fits. If HmiMain ends three times soon after the first picture, the HUD stays off
- **F models:** arrow and sign are below the distance, larger if you like. The unit behind the number sometimes vanished, it is now written again
- **BMW's navigation not activated:** some never say then whether they are guiding, and the HUD stayed dark. Now the plugin draws after 45 seconds anyway. Not
  confirmed in a car yet
- **Beside other plugins:** if another plugin writes to the HUD, for example [bmw-e60-hud-info](https://github.com/mr-perfekt/bmw-e60-hud-info), both work
  now. Up to v1.5.1 our HUD part stayed off then
- **Android Auto without CarPlay:** `androidauto-hud-only-v1.6.zip` has the same page and the same functions. The entry "HUD Android Auto" in the Multimedia menu is
  gone there
- **CarPlay 2026.12.19**, the final version, and **AAPlugin 1.1.4-rc2** in addition to 1.1.3

The sign, the song, the boost gauge and the large view are **off at first**. You switch everything on in the car under **Settings > HUD Settings**, see
[Options](docs/INSTALL.md#options-from-v16-on).

### New in v1.5.1

- **F models:** the street name now shows up by itself. Up to v1.5 it had to be switched on, that is why it was [missing in the F02](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/4).
  If it is in the way in your car, the file `street.off` takes it away. With CarPlay it is not confirmed in an F model yet

### New in v1.5

- **F models:** the line for the street name is shorter than thought, as a test in an F13 showed. The names are now cut to fit
- **Names that are too long** end with three dots, so you can see that something is missing
- **CarPlay picture and sound:** the picture catches up sooner when the chip falls behind, the pictures come more evenly, and the sound waits
  less. If the sound breaks up or the picture stutters, both can be [set back to the old value](docs/INSTALL.md#options-from-v15-on)
- **Boost gauge:** with the file `boost.on`, while no route is active. Only for BMW's **M57 diesel with DDE 6**, for example the E60 535d. The way to
  the engine's control unit depends on the car; it is searched for and remembered. It only reads and never writes. The drawing is
  by [@isaacrivas10](https://github.com/isaacrivas10)
- **Head-up display without areas from BMW's navigation:** with `arrows-own.on` the plugin makes them itself. This is an experiment, not confirmed
  in any car
- **One source package** for both builds, with and without CarPlay

### New in v1.4 (Android Auto only, without CarPlay)

- **No CarPlay needed:** Android Auto's arrow, street name, distance and bar without any CarPlay, iPhone or MFi files
- **Its own stick** with its own installer. It checks for AAPlugin 1.1.3 first and changes nothing when CarPlay is installed
- **A new page "HUD Android Auto"** in the Multimedia menu: the bar, the street name for F models, logs and a line with the current status, in the
  language of the CIC
- **Way back:** an empty file `REMOVE.txt` on the stick brings the original AAPlugin back

This version is only for cars without CarPlay.

### New in v1.3

- **Android Auto works in a real car:** the arrows are confirmed in the E60. A
  [report from an E70](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/1) says that v1.2 works there with Yandex Navigator
- **Language:** the CarPlay pages and the exit in the head-up display follow the language set on the CIC
- **A bar next to the arrow:** it counts down the last kilometre to the turn. FullBashes found the command for it.
  `arrows-bar.off` switches it off
- **Shortly after the start:** if the areas of BMW's navigation are not there yet, they are looked for again for up to 7 minutes. Until now the
  head-up display stayed dark until the next connection

### New in v1.2

- **Android Auto in the head-up display:** arrow, street, distance and exit number, for example from Google Maps or Waze. It
  needs a second file for the Android Auto stick, see [Installation](docs/INSTALL.md#3-android-auto-in-the-head-up-display-from-v12-on)
- **Newer CarPlay version:** made for CarPlay 2026.12.19-pr2
- **More cars:** firmware `B1107-501-1123S` (for example F10, F13, F30 with CIC) was added, with addresses from
  [@isaacrivas10](https://github.com/isaacrivas10)'s F13
- **F models:** the street name in the head-up display, up to v1.5 switched on with the file `street.on`, from v1.5.1 on by itself
- **A tool for other firmware:** [tools/hud_profile.py](tools/hud_profile.py) checks on a PC whether another version fits

The order is fixed: BMW's navigation, then CarPlay, then Android Auto.

### Status

| | |
|---|---|
| Tested cars | E60 535d LCI (v1.1 and v1.3), and according to reports an E70 (v1.2), an [F02 760Li from 2010](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/4) (v1.3, CarPlay with an iPhone: arrow and distance work stably, also in the instrument cluster when the head-up display is off), an [E61 525d LCI from 2008](https://github.com/Pedro98XX/bmw-cic-hud-carplay/issues/5) and an F13 from 2012 (v1.4, Android Auto only) |
| Firmware | HmiMain `B1107-501-1121A`, in the F13 `B1107-501-1123S` |
| Android Auto | arrows in the E60 with v1.3 and in the E70 with v1.2 |
| Android Auto without CarPlay | v1.4 in the E61: menu, arrow, street name (Cyrillic, too) and bar. In the F13, tested on the road: arrow, street name (Greek, too), distance and bar. With the head-up display off, the guidance shows up in the instrument cluster there. F models have one line for the street name, long names are cut (from v1.5 on to fit, with three dots) |
| Apple Maps | on the road with v1.1: arrow, street, distance, two-line street names, roundabout exit number, clearing at the end of the route |
| Not yet checked one by one in a car | v1.5, v1.5.1 and v1.6 in this build, the song in the HUD, `B1009-500-1019C`, `B1107-501-1123Q`, `arrows-own.on`, languages other than German and English, the street name in F models with CarPlay |
| Maps apps | Apple Maps and Google Maps confirmed, both with the bar. Waze confirmed in the E61 and the F13 (v1.4), Yandex Navigator according to a report (v1.2) |

This is a hobby project without any warranty. It changes the software of the head unit. Use it at your own risk. While
driving, trust the road and the signs, not the arrow.

### What is new here?

m-zeb shows the iPhone's turn arrows in the **instrument cluster** of an F11. Reading the route, the arrow pictures and the
way through HmiMain are his work. New in this project:

- the **head-up display** of the E60 as the target, with its own areas and address
- the firmware `B1107-501-1121A` with its own checksums
- the street name, laid out on two lines
- the exit number at roundabouts
- distance and unit in a single area
- the switch-off after 10 seconds without data

### What it does

- An arrow for every kind of maneuver the iPhone reports, including roundabouts, exits and the destination
- The street name in capitals on two lines. Long words are hyphenated, and "STRASSE" becomes "STR." when needed
- At roundabouts, the exit number in front of the street name
- A route in BMW's own navigation always has priority
- If the iPhone sends nothing for 10 seconds, the arrow disappears. With Android Auto it takes 2 minutes, because Waze can be
  silent for long on a long road, or 5 seconds after unplugging
- Before anything is switched on, 12 firmware functions are compared by checksum. If one differs, the HUD stays off

**Limits:** In v1.1 Android Auto shows nothing in the HUD. In v1.1 and v1.2 the word "Ausfahrt" (exit) is fixed German text, and the bar
exists only from v1.3 on.

### How it works

1. Apple Maps sends the route to the CarPlay plugin as data (iAP2 route guidance). Nothing is read from the picture.
2. The plugin picks the arrow, lays out the street name and builds the drawing commands.
3. It sends them through HmiMain's own channel to the HUD (MOST FBlock `0x82`), into the areas BMW's navigation made there.

The details are in [docs/PROTOCOL.md](docs/PROTOCOL.md).

### What you need

Without CarPlay (`androidauto-hud-only-*.zip`) only an installed and working AAPlugin 1.1.3, with v1.6 also 1.1.4-rc2, and point 3. With CarPlay:

1. **CarPlay first:** an already installed and working CarPlay plugin from [bmw-cic-mmi](https://github.com/wdijahah/bmw-cic-mmi), including the coding described
   there
2. **Your own MFi identity.** No certificates or keys are included here. Please do not open issues asking for them
3. **A correctly coded head-up display.** In an E60/E61/E63/E64 the HUD module needs `NAVI_AUSSTATTUNG = low_guiding`; BMW uses
   `high_guiding` only for Japan, Korea, China and Taiwan. With the wrong value the head-up display stays dark
   ([how to check it](docs/INSTALL.md#coding-the-head-up-display-correctly-e60-e61-e63-e64)). A BMW navigation
   that is not activated (FSC) was not the reason in that tester's car, unlike this page said before: after the recoding the
   test arrow came up although the navigation is greyed out on his CIC. He used a test build; v1.3 to v1.5 have not been
   checked without an activated navigation yet
4. Only to build it yourself: QNX Momentics 6.3 with the SH4 tools, see the instructions of the original project

### Install

The easiest way is the ready-made file: `carplay-hud-v1.3.zip` or `carplay-hud-v1.5.1.zip` for CarPlay 2026.12.19-pr2, `carplay-hud-v1.6.zip` for CarPlay 2026.12.19 or
`carplay-hud-v1.1.zip` for CarPlay 2026.12.16. It is copied to your existing CarPlay stick. Without CarPlay it is `androidauto-hud-only-v1.4.zip` or
`androidauto-hud-only-v1.6.zip` on an empty stick of its own. Step by step, including the version check and the way back: **[docs/INSTALL.md](docs/INSTALL.md)**

### Build it yourself

v1.3:

```sh
git clone --recurse-submodules https://github.com/wdijahah/bmw-cic-mmi
cd bmw-cic-mmi
git checkout 2026.12.19-pr2
git submodule update --init --recursive
git apply /path/to/patches/v1.2/*.patch /path/to/patches/v1.3/*.patch
python3 cpl/tools/build.py
```

For v1.4 also apply `patches/v1.4/*.patch` and set `CPL_HUD_ONLY=1.4` for the build; the source package says more.

For v1.5 apply the files in `patches/v1.5/`, `patches/v1.5.1/` and `androidauto/cicaalive/` on top of v1.2 to v1.4. Without CarPlay set `CPL_HUD_ONLY=1.5.1`.

For v1.6 use `git checkout 2026.12.19` and then only `patches/v1.6/*.patch` and `androidauto/cicaalive/0002*.patch`. Everything up to v1.5.1 is in there already.
Without CarPlay set `CPL_HUD_ONLY=1.6`.

For v1.1 use `git checkout 0c9c3b1` and the files in `patches/v1.1/` instead. The Android Auto part is in
[androidauto/](androidauto/).

### Switch it on

Copy the files from `stick/CPLSET/` (as of v1.6) into the `CPLSET` folder of your CarPlay stick. If there already is a `switches.list`,
add the lines of our file to it. The ready-made file already contains this. To switch it off, see
[Way back](docs/INSTALL.md#5-way-back).

To test it without a route, also create a file `arrowtest.on` containing `1` in `CPLSET`. After connecting, a right arrow
with "CARPLAY TEST" is shown for about 24 seconds.

### Another car or firmware?

Reports are welcome. Please include the HmiMain version, the car, its model year and the lines with `cluster arrows` from
`plugin.log`. **Check your logs first:** they may contain routes, street names and device data.

### Thanks

- [wdijahah](https://github.com/wdijahah/bmw-cic-mmi) and contributors for CarPlay on the CIC
- [m-zeb](https://github.com/m-zeb) for the turn arrows in the F11
  ([pull request 36](https://github.com/wdijahah/bmw-cic-mmi/pull/36)), which this project is based on
- [JayJay3071/nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto) for documenting the HUD terminal
- [@isaacrivas10](https://github.com/isaacrivas10) for his help with the analysis, the firmware addresses from his F13 and the
  drawing of the gauge
- [josemalm32](https://github.com/josemalm32/bmw-cic-androidauto) and contributors for Android Auto on the CIC and the description of the
  diagnostic service the boost gauge asks
- [seriyodessit](https://github.com/seriyodessit/bmw-cic-androidauto), who took Android Auto in the HUD of his E61 (firmware `0947B`) on
  the road. From him we know what Google Maps and Waze really send
- [FullBashes](https://github.com/FullBashes/bmw-cic-mmi) for the bar's command
- [mr-perfekt](https://github.com/mr-perfekt) for the [speed limit sign](https://github.com/mr-perfekt/bmw-e60-hud-sli) and the inspiration to show the song
  in the HUD
- [@virus20042006](https://github.com/virus20042006) for the first report from an E70
- **Claude**, the AI made by [Anthropic](https://www.anthropic.com), for help with the analysis, the code and the guides. All
  testing in the car was done by a human

### Copyright and licence

Copyright (C) 2026 [Pedro98XX](https://github.com/Pedro98XX) and the contributors named in [NOTICE](NOTICE). You may use, change and pass on this
project. Please keep the copyright notices and licence texts, say what you changed, and pass on the source code with it.

GPL-3.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Exception: the folder [androidauto/](androidauto/), the file
`androidauto-hud-v1.*.zip`, the folders `HUD-AA` and `AAP` in `androidauto-hud-only-v1.*.zip` and the program `CPL/cicaalive` in `carplay-hud-v1.5.1.zip` and `carplay-hud-v1.6.zip` are under the PolyForm Noncommercial License 1.0.0, like AAPlugin, so noncommercial use only. Not a product of BMW or Apple and not affiliated with them. BMW, Apple,
CarPlay, Apple Maps, Android Auto, Google Maps and Waze are trademarks of their owners. No BMW firmware is included.
