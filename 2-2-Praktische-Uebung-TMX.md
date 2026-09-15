## 2.2 Praktische Übung zur Bearbeitung von TMX-Dateien

In dieser Übung lernen Sie anhand von echten TMX-Daten, wie Sie Translation-Memory-Dateien mit einfachen Kommandozeilenbefehlen anzeigen, durchsuchen und auswerten können. Das ist gerade bei grossen TM- oder Korpusdateien deutlich schneller als ein GUI-Editor.

### Vorbereitung: Dateien herunterladen

Legen Sie zuerst ein neues Übungsverzeichnis an und wechseln Sie hinein. Laden Sie dann die drei Übungsdateien `tmx_klein.tmx`, `tmx_klein2.tmx` und `tmx_gross.tmx` herunter:

| Mac (Terminal) | Windows (PowerShell)              |
| -------------- | --------------------------------- |
| `wget <URL>`   | `curl.exe <URL> -o dateiname.tmx` |

> Falls `wget` auf dem Mac nicht installiert ist: `curl <URL> -o dateiname.tmx` funktioniert genauso. Eine ausführlichere Anleitung finden Sie im [Anhang: Terminal- & PowerShell-Befehle](Anhang-B-Terminal-PowerShell-Befehle).

Dateien:

- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/Lektion2/tmx_gross.tmx`
- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/Lektion2/tmx_klein.tmx`
- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/Lektion2/tmx_klein2.tmx`

> **Abgabedokument:** Erstellen Sie ein neues Dokument, in dem Sie während der Übung Ihre Beobachtungen, Antworten und ggf. Screenshots sammeln. Dieses Dokument geben Sie am Ende auf Moodle ab.

### `cat` – Dateien anzeigen und zusammenführen

`cat` ("concatenate") zeigt den Inhalt einer Datei an und kann mehrere Dateien zusammenführen.

1. `cat tmx_klein.tmx` – Inhalt der kleinen Datei anzeigen
2. `cat tmx_gross.tmx` – Inhalt der grossen Datei anzeigen. **Beobachtung:** Was fällt Ihnen auf, wenn die Datei sehr lang ist?
3. `cat tmx_klein.tmx tmx_klein2.tmx` – beide Dateien nacheinander anzeigen
4. `cat tmx_klein.tmx tmx_klein2.tmx > tmx_neu.tmx` – Ausgabe statt am Bildschirm in eine neue Datei schreiben (`>` überschreibt, `>>` hängt an)
5. `ls` – Verzeichnisinhalt prüfen: Ist `tmx_neu.tmx` entstanden?
6. `cat tmx_neu.tmx` – Ergebnis kontrollieren

**Frage fürs Abgabedokument:** Bei welcher Art von Datei stösst `cat` an praktische Grenzen?

### `less` – grosse Dateien seitenweise lesen

Bei Dateien, die mehr als einen Bildschirm füllen, ist `less` praktischer als `cat`.

`less tmx_gross.tmx`

- `Leertaste` → nächste Seite, `b` → vorherige Seite, `q` → beenden, `/wort` → nach "wort" suchen

> **Windows:** `more tmx_gross.tmx` bietet ein einfaches Blättern (kein Rückwärtsscrollen). Für ein `less`-nahes Erlebnis empfiehlt sich `less` via Git for Windows oder `winget install jftuga.less`.

### Editieren mit `nano` (optional)

Zum reinen Anzeigen reichen `cat` und `less`; zum Bearbeiten braucht es einen Editor. Auf dem Mac steht `nano` direkt zur Verfügung (`nano tmx_klein.tmx`, Speichern mit `Ctrl+O`, Beenden mit `Ctrl+X`). Da Sie ohnehin mit **Mark Text** bzw. **VS Code** arbeiten, können Sie TMX-Dateien für diese Übung genauso gut dort öffnen und bearbeiten – wichtig ist nur, dass Sie den Aufbau der Datei einmal im Rohformat gesehen haben.

### `wc` – Zeilen, Wörter, Zeichen zählen

```
wc -l tmx_gross.tmx     # Zeilen zählen
wc -w tmx_gross.tmx     # Wörter zählen
```

⚠️ **Achtung:** Obwohl `tmx_gross.tmx` gross wirkt, meldet `wc -l` unter Umständen nur **eine** Zeile. TMX-Dateien werden oft ohne Zeilenumbrüche gespeichert – der gesamte Inhalt steht technisch in einer einzigen Zeile. Das erklärt auch, warum `grep` (nächster Abschnitt) auf dieser Datei zunächst unerwartete Ergebnisse liefert.

> **Windows-Entsprechung:** `(Get-Content tmx_gross.tmx | Measure-Object -Line).Lines` bzw. `-Word` für Wörter. Details im Anhang.

### `grep` – Inhalte durchsuchen

`grep` durchsucht eine Datei zeilenweise nach einem Suchbegriff:

`grep "<tu>" tmx_gross.tmx`

Wichtige Optionen:

| Option | Bedeutung                         |
| ------ | --------------------------------- |
| `-c`   | nur die Anzahl Treffer            |
| `-i`   | Gross-/Kleinschreibung ignorieren |
| `-n`   | Zeilennummern anzeigen            |
| `-v`   | Negation: Zeilen **ohne** Treffer |

**Workaround für einzeilige TMX-Dateien:** Damit `grep -c "<tu>"` sinnvolle Ergebnisse liefert, muss die Datei zuerst so umformatiert werden, dass jede Übersetzungseinheit in einer eigenen Zeile steht:

```
sed 's|</tu>|</tu>\n|g' tmx_gross.tmx > tmx_zeilenweise.tmx
```

> Alternativ direkt herunterladen: `https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion2/tmx_zeilenweise.tmx`
> 
> **Windows:** `(Get-Content tmx_gross.tmx) -replace '</tu>','</tu>`n' | Set-Content tmx_zeilenweise.tmx`

Jetzt können Sie sinnvoll auswerten:

1. **Übersetzungseinheiten zählen:** `grep -c "<tu>" tmx_zeilenweise.tmx`
2. **Nach Sprache filtern:** `grep 'xml:lang="en"' tmx_zeilenweise.tmx` – wie viele Treffer? Mit `| wc -l` nur die Anzahl anzeigen lassen.
3. **Nach einem Begriff suchen** (unabhängig von Gross-/Kleinschreibung): `grep -i "climate" tmx_zeilenweise.tmx`
4. **Negation:** `grep -vi "climate" tmx_zeilenweise.tmx` – zeigt alle Zeilen **ohne** "climate". Wozu ist das nützlich?
5. **Mit Pipes kombinieren:** `grep -i "energy" tmx_zeilenweise.tmx | head -n 10` (erste 10 Treffer) bzw. `| tail -n 5` (letzte 5 Treffer)

> **Windows-Entsprechung:** `Select-String "climate" tmx_zeilenweise.tmx` (Syntax/Output weichen leicht ab, siehe Anhang). Wer öfter mit grep-ähnlicher Syntax arbeiten will, installiert **ripgrep** (`winget install BurntSushi.ripgrep.MSVC`).

**Für das Abgabedokument:** Notieren Sie zu jeder Teilaufgabe kurz den verwendeten Befehl und das Ergebnis (Anzahl Treffer bzw. relevante Beobachtung).

---

Im nächsten Abschnitt lernen Sie mit [OPUS Corpora](2-3-OPUS-Corpora) eine wichtige Quelle für grössere mehrsprachige Korpora kennen – und wenden die hier gelernten Befehle darauf an.
