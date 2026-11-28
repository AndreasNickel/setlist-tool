---
name: Setlist-Tool
bereich: Privat
art: Browser-Tool
zweck: Zeigt Setlists und Songtexte mit Akkorden offline auf dem iPad, gepflegt am Laptop
status: fertig
ausloeser: [von Hand]
einsatz:
  - 'iPad: https://andreasnickel.github.io/setlist-tool/ als App auf dem Home-Bildschirm'
  - 'Laptop: python -m http.server 8000 im Projektordner'
voraussetzungen:
  - Songs und Setlists als .setlist.json-Export (liegen nicht im Repo)
getestet: [iPad Safari]
suchworte: [Setlist, Songtexte, Akkorde, Auftritt, Bühne, iPad, Word-Import]
stolperfallen:
  - Die Home-Bildschirm-App hat einen eigenen Speicher, getrennt von Safari
  - Änderungen am iPad danach exportieren, sonst fehlen sie am Laptop
  - Neue Dateien der App in sw.js (Liste DATEIEN) eintragen
---
# Setlist-Tool

Setlist- und Songtext-Anzeige für Auftritte – auf dem iPad, offline.

- **Bühne (iPad, Hochformat):** Übersicht der Setlist mit Sets, Ansagen und „gespielt“-Markierung;
  ein Tippen öffnet den Song als Text oder mit Akkorden, in großer, gut lesbarer Schrift.
- **Pflege (Laptop):** Song-Bestand und Setlists im Browser; Setlists werden als einfache Textliste geschrieben.
- **Übertragung:** Export als Datei, Import auf dem iPad (z. B. über ein NAS).

Das Repository enthält nur das Tool. Songtexte und Setlists bleiben lokal beim Nutzer.

## Starten

Kein Build nötig. Im Projektordner einen einfachen Webserver starten, z. B.

```
python -m http.server 8000
```

und im Browser öffnen:

- `http://localhost:8000/` – Bühne (Setlist wählen, Übersicht, Songseiten)
- `http://localhost:8000/#/editor` – Setlists bearbeiten (Laptop)
- `http://localhost:8000/#/songs` – Song-Bestand (Laptop)
- `http://localhost:8000/#/import` – Word-Import (Laptop)
- `http://localhost:8000/#/sichern` – Sichern & Übertragen (Export/Import, Offline-Status)
- `http://localhost:8000/#/druck/<id>` – Setlist drucken / als PDF (Knopf „Drucken / PDF“ im Editor)
- `http://localhost:8000/tests/` – Tests der Logik

Zum Ausprobieren gibt es auf der leeren Startseite „Beispieldaten laden“ (nur Platzhaltertexte).
Testen am Laptop mit iPad-Fenstergröße 834 × 1194 (Entwicklerwerkzeuge → Gerätesymbolleiste).

## Stand

- **Stufe 1:** Bühnenansicht (Übersicht, Songseite mit Text/Akkorden/Markierungen, Wischen,
  „gespielt“), Setlist-Editor mit Live-Vorschau, Einstellungen für Schriftgrößen.
- **Stufe 2:** Song-Bestand mit Suche und Filter, Texteingabe mit Akkorden (`[Am]`), Abschnitten
  (`Refrain:`) und Markierungen (`> `, Knopf „Markieren“ bzw. Strg+M), Umwandlung
  „Akkordzeile über Textzeile“ beim Einfügen, Vorschau der Songseite.
- **Stufe 3:** Word-Import (.docx, direkt im Browser, ohne Upload): Titel, Abschnitte,
  Akkordzeilen über Text (Position über die Zeichenbreiten der Originalschrift, auch bei
  Proportionalschrift), Textmarker/Schriftfarbe als Markierung; Prüfansicht Original | Ergebnis | Vorschau.
- **Stufe 4:** iPad-Betrieb: Export aller Songs und Setlists als `.setlist.json` (Download oder
  „Teilen / In Dateien sichern“), Import mit Prüfung und Warnung bei neueren Daten auf dem Gerät,
  Offline-Betrieb per Service Worker, Installation als App auf dem Home-Bildschirm.

- **Kurzfristige Änderungen am iPad:** In der Bühnen-Übersicht „Reihenfolge ändern“: Einträge
  ziehen oder mit ▲/▼ verschieben, mit ✕ entfernen (Rückgängig), Songs aus dem Bestand einfügen;
  danach exportieren, damit die Änderung auf den Laptop kommt. Der Setlist-Editor passt sich der
  Fensterbreite an (Vorschau einklappbar) und bietet „Titel im Bestand übernehmen“ an.

## iPad einrichten

1. https://andreasnickel.github.io/setlist-tool/ in Safari öffnen.
2. Teilen-Symbol → „Zum Home-Bildschirm“.
3. Die App vom Home-Bildschirm starten und unter „Sichern & Übertragen“ die Exportdatei importieren
   (z. B. vom NAS über die Dateien-App). Die Home-Bildschirm-App hat einen eigenen Speicher, getrennt von Safari.

Danach läuft die App ohne Internet. Neue Versionen lädt sie bei Internetverbindung im Hintergrund
und übernimmt sie beim nächsten Start, nie mitten im Auftritt. Auf `localhost` gilt „Netz zuerst“,
damit Änderungen bei der Entwicklung sofort sichtbar sind.

Neue Dateien der App müssen in `sw.js` (Liste `DATEIEN`) eingetragen werden; ein Test prüft das.

Veröffentlicht: https://andreasnickel.github.io/setlist-tool/

Schrift: Atkinson Hyperlegible (SIL Open Font License, siehe `fonts/OFL.txt`).
