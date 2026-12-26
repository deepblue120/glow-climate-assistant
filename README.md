# Climate Assistant Glow

Dunkle, kartenbasierte Lovelace-Karte für die Integration [Climate Assistant](https://github.com/weskona/climate-assistant).
Räume und Etagen kommen aus den Bereichen und Etagen von Home Assistant, es ist nichts einzutragen.

Stand: 0.25.0, bisher nur mit Beispieldaten geprüft.

![Übersicht](docs/uebersicht.png)

## Seiten

- **Übersicht:** Titelleiste, alle Räume als große Zeilen je Etage in zwei Spalten (Ist, Soll, Feuchte), Symbole für Fenster und Rollläden, Therme mit Betriebsart und
  24-h-Verlauf (Vorlauf, Rücklauf, Außen, Brauchwasser); Haus-Score in der Kopfzeile; passt auf eine Bildschirmseite
- **Räume:** Titelleiste (Außen, Ø Haus, Winter/Sommer, Therme, Wärmebedarf, Verbrauch, Fenster, Urlaub wenn aktiv, Hinweise),
  Filter nach Etage, „Heizt“ und „Standby“, Raumliste, gewählter Raum mit Bedienung, 24-h-Verlauf und heutiger Zeitplan,
  je mit Balken für Heizen/Standby und offene Fenster; je Thermostat Zustand, Temperatur und Name des Zeitplans
  Jeder Zeitplan hat eine eigene Farbe; Fenster- und Rollladenstatus stehen je Raum in der Liste und in der Raumkarte
- **Auswertung:** Note und Werte aller Räume (24 Stunden, 3 oder 7 Tage), Wärmeverteilung
- **Rollläden:** Hitzeschutz im Überblick (Außen, Helligkeit, Sonnenstand), je Rollladen Fensterrichtung, Sonnenfenster, Zeiten und Wirkung, Markise mit Wind und Regen, Sonnenverlauf (Himmelskreis und Höhe über den Tag), die Fahrten von heute
- **Raumluft:** Feuchte, CO₂, VOC, Taupunkt, Verlauf, Schimmelwarnung und Lüftungswirkung
- **Heizung:** mit Unterseiten
  - *Übersicht:* aktuelle Werte, Bewertung, Gas je Tag, Empfehlungen, Wärmebedarf je Raum
  - *Verbessern:* Vorschläge, Aufgaben, „Was wäre wenn?“, Wirkung von Änderungen und Maßnahmen
  - *Räume & Analyse:* Ventil, Aufheizen, Auskühlen, Fenster je Thermostat, Vergleich, Heizlast
  - *Warmwasser:* Speicher, Zirkulation, Nachladungen, Profil über den Tag
  - *Heizkörper:* Leistung gegen Bedarf und nötiger Vorlauf (braucht Typ, Maße und Raumgröße in Climate Assistant)
  - *Gebäude & Daten:* Kennzahlen, Jahresvergleich, Datenbasis, CSV und Datensicherung
  - *Diagnose:* was die Auswertung gerade sieht
- **Rollläden** (nur wenn Climate Assistant welche steuert) und **Protokoll**

Die Auswertung der Heizung liefert Climate Assistant nur an Administratoren.

Die Übersicht zeigt nur Räume, deren Bereich einer Etage zugeordnet ist, und weder die Etage noch den Bereich „Haus“.
Räume ohne Thermostat erscheinen auf der Übersicht mit Temperatur und Feuchte, wenn ihr Bereich eine Temperatur
zugewiesen hat, ein Fühler in Climate Assistant beobachtet wird oder ein Gerät im Bereich beides misst.

## Installation

HACS → ⋮ → Benutzerdefinierte Repositories → dieses Repository, Typ **Dashboard** → herunterladen, Browser neu laden.

Manuell: `dist/climate-assistant-glow.js` nach `/config/www/glow-climate-assistant/` kopieren und unter
Einstellungen → Dashboards → Ressourcen als JavaScript-Modul eintragen:
`/local/glow-climate-assistant/climate-assistant-glow.js?v=1`

Am besten als eigenes Dashboard vom Typ „Panel“ mit genau dieser Karte:

```yaml
type: custom:climate-assistant-glow
# language: en        # de oder en, sonst die Sprache von Home Assistant
# fit_screen: false   # Übersicht nicht an die Fensterhöhe anpassen
# chart_days: 14      # Tage im Gas-Diagramm (bis 28)
# hide_rooms: [Garten] # Bereiche, die auf der Übersicht nicht als Raum ohne Thermostat erscheinen sollen
# therme:             # nur nötig, wenn in Climate Assistant nicht eingetragen
#   return: sensor.ruecklauf      # auch: flow, dhw, outdoor, power, state
```

## Statistik

Reiter „Statistik“: Heizzeit und Brennerstarts je Tag, Woche oder Monat (Administratoren, aus der Auswertung der Integration; ist ein Gas-Impulssensor eingetragen, werden die letzten Tage direkt aus dessen Verlauf bestimmt und im Browser gemerkt). Die Tagesansicht zeigt 28 Tage samt Gas pro Tag, Heizzeit je Raum der letzten 14 Tage und Heizen nach Uhrzeit der letzten 7 Tage (aus dem Verlauf von Home Assistant, der standardmäßig 10 Tage zurückreicht).

## Geräte

Reiter „Geräte“: alle in Climate Assistant eingetragenen Entitäten (dazu die automatisch aus dem Bereich genutzten Feuchtesensoren und die Sensoren der Räume ohne Thermostat) mit Wert, Batterie und letzter Meldung, filterbar nach Etage, Raum, Gerätetyp und Problem.

## Protokoll

Filterbar nach Gerät, Kategorie und Suchwort, mit deutschen Texten aus Climate Assistant.

Markisen werden getrennt von den Rollläden gezeigt („eingefahren“ / „ausgefahren“). Erkannt werden sie an der Geräteklasse, der Markisen-Einstellung der Integration oder dem Namen; sonst hilft die Kartenoption `awnings: [cover.…]`.

## Symbole

Fenster und Rollläden: Iconaut und Uix Icons, MIT-Lizenz (`dist/LICENSE-icons.txt`).

## Schrift

Outfit, SIL Open Font License 1.1 (`dist/OFL-Outfit.txt`), in der Datei eingebettet.

## Herkunft der Rechenwege

Die Berechnungen für Heizkörper, Heizlast und „Was wäre wenn?“ sowie die zugehörigen Hinweistexte stammen aus [weskona/climate-assistant](https://github.com/weskona/climate-assistant) (MIT License, Copyright (c) 2026 weskona).
