## Anhang B: Die wichtigsten Terminal- & PowerShell-Befehle

Ein kompaktes Nachschlagewerk für die Befehle, die in diesem Kurs am häufigsten vorkommen – auf dem Mac (natives Terminal) und unter Windows (PowerShell, ohne WSL).

| # | Aufgabe | Mac / Terminal | Windows / PowerShell | Hinweis |
|---|---|---|---|---|
| 1 | Aktuelles Verzeichnis anzeigen | `pwd` | `pwd` | identisch (Alias) |
| 2 | Verzeichnis wechseln | `cd ordner` | `cd ordner` | identisch |
| 3 | Verzeichnisinhalt anzeigen | `ls` | `ls` | identisch (Alias) |
| 4 | Verzeichnis erstellen | `mkdir ordner` | `mkdir ordner` | identisch (Alias) |
| 5 | Leere Datei erstellen | `touch datei.txt` | `New-Item datei.txt` | kein Alias unter Windows |
| 6 | Datei kopieren | `cp a.txt b.txt` | `cp a.txt b.txt` | identisch (Alias) |
| 7 | Datei löschen | `rm datei.txt` | `rm datei.txt` | identisch (Alias) |
| 8 | Verzeichnis löschen | `rm -r ordner` | `rm ordner -Recurse` | andere Flag-Syntax |
| 9 | Text schreiben (überschreiben) | `echo "Text" > datei.txt` | `echo "Text" > datei.txt` | identisch |
| 10 | Text anhängen | `echo "Text" >> datei.txt` | `echo "Text" >> datei.txt` | identisch |
| 11 | Dateiinhalt anzeigen | `cat datei.txt` | `cat datei.txt` | Alias für `Get-Content` |
| 12 | Seitenweise lesen | `less datei.txt` | `more datei.txt` | `less` unter Windows nur via Zusatzinstallation |
| 13 | Nach Text suchen | `grep "wort" datei.txt` | `Select-String "wort" datei.txt` | Output-Format unterscheidet sich (Objekt statt Text) |
| 14 | Zeilen/Wörter zählen | `wc -l` / `wc -w datei.txt` | `(Get-Content datei.txt \| Measure-Object -Line/-Word).Lines/.Words` | kein 1:1-Befehl in PowerShell |
| 15 | Datei herunterladen | `wget <URL>` bzw. `curl <URL> -o datei` | `curl.exe <URL> -o datei` | unter Windows unbedingt `curl.exe` (mit Endung) verwenden |

### Praxistipps (Mac & Windows)

- **Tab-Vervollständigung:** Anfang eines Namens tippen, `Tab` drücken.
- **Befehlsverlauf:** Pfeiltaste ↑ ruft den letzten Befehl auf.
- **Wildcards:** `rm *.txt` löscht alle `.txt`-Dateien im Verzeichnis – kein Papierkorb, also Vorsicht!
- **Absolute vs. relative Pfade:** absolut = ab Stammverzeichnis (`/Users/...` bzw. `C:\...`), relativ = ab aktuellem Verzeichnis.

### Empfehlung für ein grep-nahes Erlebnis unter Windows

Wer öfter mit `grep`-artiger Syntax arbeiten möchte, installiert **ripgrep**:

```
winget install BurntSushi.ripgrep.MSVC
```

Die Syntax von `rg` bleibt sehr nah an `grep`, ganz ohne WSL.
