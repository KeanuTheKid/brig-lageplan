# Lageplan Zentralfest 2026 – Brig

Interaktiver Lageplan der Stammlokale am Zentralfest des Schweizerischen Studentenvereins
(28.–31. August 2026, Brig-Glis). Verbindung suchen → Stammlokal, Mitbewohner und die vier
nächstgelegenen Lokale mit ihren Stämmen.

**Live:** wird über Netlify aus diesem Repo deployt (statisch, kein Build-Schritt).

## Inhalt

| Datei | Inhalt |
| --- | --- |
| `index.html` | Die ganze Seite – Karte, Daten und Skript sind eingebettet, keine externen Requests ausser Google Fonts |
| `lageplan.pdf` | Statische Fassung: Seite 1 Lageplan mit Legende, Seite 2 Stämme nach Lokal, Seite 3 Verbindungen A–Z |
| `data/staemme-verbindungen.json` | Rohdaten: 17 Lokale mit Koordinaten, 80 Einträge mit Ort, Kanton, Stufe, Gründungsjahr, Sprache, Website |
| `netlify.toml` | Publish-Verzeichnis und Header |

## Bedienung

- **Suchen** – Präfix ist optional, „Turicia“ findet „AV Turicia“. Enter wählt den ersten Treffer.
- **Buchstaben** – die Leiste unter der Karte, die Badges in der Liste und in den Detailkarten
  öffnen jeweils das ganze Lokal.
- **Karte** – ziehen zum Verschieben, scrollen zum Zoomen, `FIT` setzt die Ansicht zurück.
- Gewähltes Lokal rot, die vier Nachbarn rot umrandet mit gestrichelten Linien, Distanzen sind
  Luftlinien zwischen den Lokalen. Goldene Marker sind die Festorte aus dem offiziellen Lageplan.

## Datenquellen

- Zuteilung der Stämme: [zentralfest.ch](https://zentralfest.ch/de/), Stand 26. August 2026
- Adresse, Kanton, Stufe, Website der Sektionen: [schw-stv.ch/sektionen](https://schw-stv.ch/sektionen)
- Gründungsjahr, Sprache, Mitgliedschaft, Kürzel: Wikipedia, „Liste der Verbindungen im
  Schweizerischen Studentenverein“
- Kartenbild und Koordinaten: © OpenStreetMap-Mitwirkende (ODbL)

## Bekannte Abweichungen

- Das offizielle Lageplan-PDF führt unter **p** die *Taferna*, die Stammliste der Website nennt
  stattdessen den *Glacier*. Der Glacier steht hier ohne Buchstaben (`•`).
- SG Himéria, GV Munatia und CA Rezia fehlen im Sektionsverzeichnis des Schw. StV; ihre Orte
  stammen aus Wikipedia.
- Grünwaldsaal, Stockalperhof und die Treppe beim Sebastiansplatz liessen sich nicht sicher
  verorten und fehlen als Marker.
