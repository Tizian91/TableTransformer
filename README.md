<p align="center"><img src="icons/icon.svg" width="96" alt=""></p>

# TableTransformer

Markdown-Tabelle einfügen → gestalten → als Bild, Word-Tabelle, LaTeX oder Markdown exportieren.

Der Tabellen-Designer ist eine einzelne HTML-Datei ohne Abhängigkeiten. Er läuft komplett im Browser; die Tabellen verlassen den Rechner nicht.

**➜ Online nutzen:** [tizian91.github.io/TableTransformer](https://tizian91.github.io/TableTransformer/)

## Funktionen

- **Eingabe:** Markdown-Tabellen, CSV (Trennzeichen `;`, `,` oder Tabulator werden erkannt), aus Excel kopierte Zellen, `.md`/`.csv`/`.tsv`/`.txt`-Dateien per Öffnen-Dialog oder Drag & Drop
- **Formatierung und Formeln in Zellen:** `**fett**`, `*kursiv*`, `~~durchgestrichen~~`, `` `code` ``, `<br>`, `<sup>`/`<sub>`, HTML-Entities wie `&alpha;`. Einfache LaTeX-Formeln in `$…$` werden mit Hoch- und Tiefstellung dargestellt, z. B. `$R^2$`, `$\alpha = 0{,}05$`, `$\bar{x} \pm SD$`, `$m/s^2$`, `$\Delta T \leq 5\,K$`, `$20^\circ C$`. Unterstützt werden griechische Buchstaben, gängige Operatoren und Relationen, `\frac`, `\sqrt`, `\text`, `\bar`/`\hat`/`\vec`. Beim LaTeX-Export bleiben Formeln unverändert als `$…$` erhalten. Brüche erscheinen in einer Zeile als `a/b`. Ein Dollarzeichen als Text schreibt man als `\$`
- **Zahlen:** deutsche und englische Schreibweise mit Tausendertrennzeichen (`1.234,5`, `1,234.5`, `1 234`, `1'234`) werden je Spalte erkannt. Bei mehrdeutigen Werten wie `1.234` entscheidet die Mehrheit der Spalte, oder das Format wird fest eingestellt
- **Filter:** Bedingungen je Spalte (enthält, ist gleich, größer/kleiner als, leer …), mit UND oder ODER verknüpft, Werteliste zum An- und Abhaken, doppelte Zeilen entfernen
- **Umformen:**
  - *Wide → Long* (wie `pandas.melt`): ausgewählte Spalten untereinander stapeln, z. B. für den PlotTransformer
  - *Long → Wide* (wie `pandas.pivot`): die Werte einer Spalte auf neue Spalten verteilen
  - *Pivot-Tabelle:* je Kombination aus Zeilen und Spalten zusammenfassen mit Anzahl, Summe, Mittelwert, Median, Minimum, Maximum, Standardabweichung, **M ± SD** oder **n (%)** (Prozent je Spalte, Zeile oder gesamt), optional mit Gesamt-Zeile und -Spalte. Mehrere Wertespalten neben- oder untereinander, z. B. für eine „Tabelle 1“ mit Variablen als Zeilen und Gruppen als Spalten
- **Daten:** sortieren, Zahlen runden, Zeilen und Spalten tauschen, Spalten ausblenden. Für große Tabellen lässt sich die Anzeige auf die ersten n Zeilen begrenzen (Vorschau); alle Exporte enthalten trotzdem die ganze Tabelle
- **Auswählen in der Vorschau:** Zelle anklicken, Bereich ziehen oder Umschalt+Klick, Kopfzelle = ganze Spalte, Strg+A = alles. Strg+C kopiert die Auswahl als Text (tabulatorgetrennt, ohne Formatierung), z. B. für einen Filter oder Excel. Rechtsklick bietet Filter („ist gleich“, „nur diese Werte behalten“ …), Sortieren und Ausblenden an. Filter verwenden den ungerundeten Wert
- **Zoom:** Strg+Mausrad (oder die Zoomgeste am Touchpad) vergrößert und verkleinert nur die Vorschau, nicht die ganze Seite; gezoomt wird um den Mauszeiger
- **Zwei Seitenleisten** wie im PlotTransformer: links alles, was für die ganze Tabelle gilt; rechts die Auswahl mit Inhalt, Aktionen, Breite und Ausrichtung der Spalte, Zeilenhöhe und einer kurzen Statistik (ohne Auswahl: alle Spalten). Rechts einklappbar, beide Leisten in der Breite ziehbar. Links klappt „alle zuklappen“ alle Bereiche zu, Alt+Klick auf einen Bereich lässt nur diesen offen
- Filter, Umformen und Daten sind nur eine Ansicht: Der Eingabetext bleibt unverändert, alle Exporte verwenden die angezeigte Tabelle, und die Einstellungen werden im Projekt gespeichert
- **Projekte:** Tabelle, Stil, Datenansicht, Spaltenbreiten und Zeichnungen als `.tabelle`-Datei speichern und wieder öffnen (Strg+S, Strg+Umschalt+S, Strg+O). In Edge/Chrome speichert Strg+S direkt in dieselbe Datei
- **Gestaltung:** Schrift, Ausrichtung, Spaltenbreiten und Zeilenhöhen, Linien, Farben, Zebrastreifen, Beschriftung und Fußnote
- **Stile:** Vorlagen, eigene Stile im Browser oder in einem Ordner speichern, als JSON exportieren/importieren
- **Export:**
  - als echte Tabelle für Word (Zwischenablage oder `.doc`)
  - als Bild (PNG kopieren/speichern, SVG, PDF über Drucken)
  - als LaTeX (`booktabs`, Farben) oder bereinigtes Markdown
  - als CSV mit Voreinstellungen für Excel (deutsch) & PlotTransformer, Excel (englisch) sowie R/Python. Einstellbar sind Trennzeichen (`;`/`,`/Tab), Dezimal- und Tausendertrennzeichen, Anführungszeichen (nur wenn nötig, um Text, um alles), Kopfzeile, Zeilenende (CRLF/LF), BOM und das Entfernen der Formatierung

## Als App installieren (Microsoft Edge)

Der Tabellen-Designer lässt sich als eigenständige App installieren. Danach hat er ein eigenes Fenster und Icon im Startmenü und in der Taskleiste und funktioniert auch offline.

1. Die Online-Version (Link oben) in **Microsoft Edge** öffnen.
2. Rechts in der Adressleiste auf das Symbol **„App verfügbar – Installieren“** klicken
   *oder* Menü **⋯ → Apps → Diese Website als App installieren**.
3. Mit **Installieren** bestätigen. Optional: an Taskleiste/Startmenü anheften.

In Chrome funktioniert es genauso (Menü **⋮ → Streamen, speichern und teilen → Seite als App installieren**).

### Dateien aus dem Explorer öffnen

Die installierte App meldet sich bei Windows als Programm für `.md`, `.markdown`, `.csv`, `.tsv`, `.txt` und Projektdateien (`.tabelle`) an:
im Explorer Rechtsklick auf die Datei → **Öffnen mit** → **Tabellen-Designer**. Beim ersten Mal fragt Edge einmalig, ob die App Dateien öffnen darf.

### Deinstallieren

In der App oben rechts **⋯ → App-Einstellungen → Deinstallieren** oder unter `edge://apps`.

> **Warum nicht direkt aus der lokalen Datei?** Browser erlauben die App-Installation nur für Seiten, die über `https://` (oder `http://localhost`) geladen werden, nicht für Dateien, die per Doppelklick geöffnet werden (`file://`). Deshalb wird über GitHub Pages installiert. Nach der Installation läuft die App trotzdem vollständig lokal und offline.

## Ohne Installation nutzen

`TableTransformer.html` herunterladen und per Doppelklick im Browser öffnen. Alles funktioniert offline. Nur die App-Installation und „Öffnen mit“ sind dann nicht verfügbar.

## Datenspeicherung

Tabelle, Stil und eigene Vorlagen werden nur lokal im Browser (`localStorage`) gespeichert. Die lokale Datei, die Online-Version und die installierte App haben jeweils einen eigenen Speicher. Stile lassen sich über **Stil exportieren/importieren** übertragen.

## Eigene Kopie auf GitHub Pages veröffentlichen

1. Repository auf GitHub anlegen und die Dateien hochladen (`git push`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach ca. einer Minute ist die App unter `https://<GITHUB-NAME>.github.io/<REPO-NAME>/` erreichbar.

Wenn Sie Dateien ändern, erhöhen Sie in `sw.js` die Konstante `VERSION`, damit installierte Apps die neue Fassung laden.

## Projektstruktur

| Datei | Zweck |
|---|---|
| `TableTransformer.html` | Die komplette Anwendung |
| `index.html` | Weiterleitung, damit die Startadresse von GitHub Pages funktioniert |
| `manifest.webmanifest` | App-Name, Icons, Dateizuordnungen für die Installation |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Icons (SVG-Quelle und PNGs) |

## Lizenz

Copyright (C) 2026 Tizian Arold

Dieses Programm ist freie Software: Sie können es unter den Bedingungen der [GNU General Public License](LICENSE), Version 3 oder (nach Ihrer Wahl) jeder späteren Version, weitergeben und/oder verändern. Es wird ohne jede Gewährleistung bereitgestellt.
