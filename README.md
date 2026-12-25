# Topps NFL TC

Installierbare Web-App für die Checkliste **2026 Topps Flagship Football**. Grundlage ist die bereitgestellte Excel-Datei mit 400 Basiskarten, 55 Base-Parallelarten und zusätzlichen Set-Familien. Die fünf Bereiche sind Basisset, Variationen, Autogramme, Relics und Inserts & Extras. Es werden keine Kartenbilder verwendet. Sammlungsdaten bleiben im lokalen Speicher des jeweiligen Browsers.

## Auf dem iPhone öffnen

Die App benötigt einen Webserver und eine HTTPS-Adresse, damit iOS sie zuverlässig zum Home-Bildschirm hinzufügen und offline nutzen kann.

1. Veröffentliche diesen Ordner auf einem statischen HTTPS-Host (z. B. GitHub Pages, Netlify oder einem eigenen Webserver).
2. Öffne die URL in Safari auf dem iPhone.
3. Tippe auf **Teilen** → **Zum Home-Bildschirm** → **Hinzufügen**.

Zum lokalen Vorschauen im Projektordner `python3 -m http.server 8000` starten und am Rechner `http://localhost:8000` öffnen. `file://` funktioniert wegen des lokalen Checklisten-Imports nicht.

## Sammlung sichern

Das Export-Symbol oben öffnet eine Auswahl: „OK“ lädt eine JSON-Sicherung herunter; „Abbrechen“ wählt eine vorhandene Sicherung zum Import aus. Beim Import wird der aktuelle Sammlungsstand ersetzt.

## Checklistenquelle

Die Masterdaten stammen aus der bereitgestellten Excel-Datei. Einzelkartendaten für zusätzliche Sets stammen aus der bisherigen [Checkliste von Degree Grading](https://degreegrading.com/checklists/2026-topps-flagship-football/). Wo Excel größere Mengen nennt, werden diese als zusätzlicher Set-Fortschritt geführt. Sammelgruppen können sich überschneiden. Die 22.000 Base-Parallel-Einträge sind mögliche Kombinationen; die Verfügbarkeit jeder Kombination ist nicht bestätigt.

Zur erneuten Übernahme einer Excel-Datei dient `tools/import_master.py` mit dem Dateipfad als Argument und installiertem openpyxl. Das Skript benötigt die bestehenden Einzelkartendaten in `checklist.json`.
