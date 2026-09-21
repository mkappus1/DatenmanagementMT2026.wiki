## Anhang A: Werkzeuge für TMX-Dateien

TMX-Dateien sind primär als Austauschformat gedacht, nicht zum manuellen Lesen. Trotzdem gibt es verschiedene Wege, sich Inhalte anzusehen oder gezielt zu bearbeiten.

### GUI-Texteditoren mit XML-Unterstützung

Für den Alltag am praktikabelsten – Syntaxhervorhebung erleichtert das Lesen von TMX/XML:

| Tool | Plattform |
|---|---|
| **Visual Studio Code** | Windows, Mac, Linux |
| **Mark Text** | Windows, Mac, Linux |
| **Sublime Text** | Windows, Mac |
| **Notepad++** | nur Windows |

Diese eignen sich gut für kleinere bis mittelgrosse TMX-Dateien. Bei sehr grossen Dateien werden sie spürbar langsam.

### Dedizierte TMX-Editoren (bei Bedarf)

Falls gezielt TMX bearbeitet, gefiltert oder sortiert werden soll, gibt es spezialisierte GUI-Tools, z. B. **TMX Editor** von [Maxprograms](https://www.maxprograms.com) (Windows/macOS/Linux) oder **Okapi Olifant** (Windows). Für den Kurs reicht in der Regel ein gewöhnlicher Texteditor.

### Einfache Kommandozeilen-Tools

Für grosse Dateien oder wiederkehrende Aufgaben (Suchen, Zählen, Zusammenführen) sind die in dieser Lektion vorgestellten Standardbefehle oft die effizienteste Lösung:

- `cat` / `less` – Inhalt anzeigen
- `grep` – nach Inhalten suchen
- `wc` – Zeilen/Wörter/Zeichen zählen

Diese Befehle sind schnell erlernbar und decken die meisten TMX-Aufgaben im Kursalltag ab. Ein vollständiges Nachschlagewerk dazu finden Sie im [Anhang B](Anhang-B-Terminal-PowerShell-Befehle).

> **Fortgeschritten (nicht Teil des Kurses):** Für tiefere XML-spezifische Bearbeitung gibt es spezialisierte Tools wie `xmllint` oder `xmlstarlet`, sowie Python-Bibliotheken wie `xml.etree.ElementTree` oder `lxml`. Diese sind mächtiger, aber auch deutlich komplexer in der Anwendung und werden hier nicht vertieft.
