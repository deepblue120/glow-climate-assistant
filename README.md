# Climate Assistant Glow

Dunkle, kartenbasierte Lovelace-Karte für die Integration [Climate Assistant](https://github.com/weskona/climate-assistant).
Räume und Etagen kommen aus den Bereichen und Etagen von Home Assistant, es ist nichts einzutragen.

Stand: 0.3.0, bisher nur mit Beispieldaten geprüft.

![Übersicht](docs/uebersicht.png)

## Seiten

- **Übersicht:** Titelleiste (Außen, Ø Haus, Winter/Sommer, Therme, Wärmebedarf, Verbrauch, Fenster, Urlaub wenn aktiv, Hinweise),
  Filter nach Etage, „Heizt“ und „Standby“, Raumliste, gewählter Raum mit Bedienung, 24-h-Verlauf und heutiger Zeitplan,
  je mit Balken für Heizen/Standby und offene Fenster; je Thermostat Zustand, Temperatur und Name des Zeitplans
- **Räume:** Kacheln je Etage mit Solltemperatur; ein Tipp auf den Namen öffnet Note, Verlauf, Boost und Fensterkontakte
- **Heizung:** Gas je Tag, aktuelle Werte, Empfehlungen, Temperatur im Haus
- **Rollläden** (nur wenn Climate Assistant welche steuert) und **Protokoll**

Die Auswertung der Heizung liefert Climate Assistant nur an Administratoren.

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
```

## Schrift

Outfit, SIL Open Font License 1.1 (`dist/OFL-Outfit.txt`), in der Datei eingebettet.
