# Mit dem Python-Skript arbeiten

In Lektion 3 arbeiten Sie mit dem Skript `regex_suche.py`. Sie müssen dafür nicht programmieren: Sie ändern nur ein paar Zeilen im oberen Teil des Skripts und starten es dann im Terminal.

Auf dieser Seite erfahren Sie, wie das in vier Schritten funktioniert:

1. Arbeitsordner anlegen
2. Dateien herunterladen
3. Skript bearbeiten
4. Skript im Terminal starten

> **Voraussetzung:** Python ist installiert (siehe [Python installieren](Python-installieren)). Wenn Sie mit Plan B (Google Colab) arbeiten, brauchen Sie diese Seite nicht.

---

## Schritt 1: Arbeitsordner anlegen

Legen Sie einen neuen Ordner an, zum Beispiel **`lektion3`** in Ihrem Ordner *Dokumente*. In diesem Ordner speichern Sie alle Dateien für die Übungen.

> ⚠️ **Wichtig:** Das Skript und die Datei, die es durchsuchen soll, müssen **im selben Ordner** liegen. Sonst findet das Skript die Datei nicht.

---

## Schritt 2: Dateien herunterladen

Sie brauchen zwei Dateien aus dem Kursmaterial:

- das Skript [`regex_suche.py`](https://github.com/mkappus1/datenmanagement-mt-25/blob/main/Lektion%203/regex_suche.py)
- die Übungsdatei [`beispiel.tmx`](https://github.com/mkappus1/datenmanagement-mt-25/blob/main/Lektion%203/beispiel.tmx)

So laden Sie eine Datei von GitHub herunter:

1. Klicken Sie auf den Link. Die Datei wird auf GitHub angezeigt.
2. Klicken Sie oben rechts über dem Dateiinhalt auf das Symbol **«Download raw file»** (Pfeil nach unten).
3. Verschieben Sie die heruntergeladene Datei aus dem Ordner *Downloads* in Ihren Ordner `lektion3`.

> ⚠️ Nicht mit Rechtsklick → «Seite speichern unter» arbeiten. Dann speichern Sie die ganze GitHub-Webseite statt der Datei.

---

## Schritt 3: Skript bearbeiten

### Welches Programm?

Ein Python-Skript ist eine reine Textdatei. Sie können es mit jedem einfachen Texteditor bearbeiten – aber **nicht mit Word**.

|             | Empfohlen                                                                  | So öffnen Sie das Skript                                     |
| ----------- | -------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Mac**     | TextEdit (vorinstalliert)                                                  | Rechtsklick auf `regex_suche.py` → *Öffnen mit* → *TextEdit* |
| **Windows** | Editor / Notepad (vorinstalliert)                                          | Rechtsklick auf `regex_suche.py` → *Öffnen mit* → *Editor*   |
| **Beide**   | VS Code (optional, [code.visualstudio.com](https://code.visualstudio.com)) | Rechtsklick → *Öffnen mit* → *Visual Studio Code*            |

> ⚠️ **Nur Mac, einmalig vorher einstellen:** TextEdit ersetzt gerade Anführungszeichen `"` automatisch durch typografische („ "). Python versteht diese nicht, und das Skript funktioniert nicht mehr.
> Öffnen Sie in TextEdit *TextEdit → Einstellungen* und entfernen Sie das Häkchen bei **«Intelligente Anführungszeichen und Striche»**.

### Was ändern Sie?

Sie ändern **nur** den Block zwischen den beiden Linien `# ----`:

```python
# ---- Parameter anpassen ----
DATEI   = "beispiel.tmx"
MUSTER  = r"Climate"
MODUS   = "zeilen"      # "zeilen", "treffer" oder "ersetzen"
ERSATZ  = ""            # nur für MODUS "ersetzen"
AUSGABE = "climate.txt"
# ----------------------------
```

Beim Bearbeiten gelten drei Regeln:

1. **Nur den Text zwischen den Anführungszeichen ändern.** Die Anführungszeichen selbst bleiben stehen.
2. **Das `r` vor dem Muster stehen lassen.** Es sorgt dafür, dass Python die Backslashes (`\d`, `\b` …) im Muster richtig liest.
3. **Enthält Ihr Muster selbst doppelte Anführungszeichen**, zum Beispiel `xml:lang="de"`, dann setzen Sie das ganze Muster in einfache Anführungszeichen:
   `MUSTER  = r'<tuv xml:lang="de"><seg>(.*?)</seg>'`

Speichern Sie die Datei danach (**Cmd + S** bzw. **Ctrl + S**). Das Editor-Fenster können Sie offen lassen.

> 💡 **Tipp:** Muster aus den Folien oder aus Word lieber abtippen statt kopieren. Beim Kopieren schleichen sich oft typografische Anführungszeichen ein.

---

## Schritt 4: Skript im Terminal starten

### In den Arbeitsordner wechseln

Öffnen Sie das Terminal (Mac) bzw. die PowerShell (Windows) und wechseln Sie mit `cd` in Ihren Ordner – wie in Lektion 1.

Am einfachsten geht das so:

1. Tippen Sie `cd` und **ein Leerzeichen** (noch nicht Enter drücken).
2. Ziehen Sie den Ordner `lektion3` aus dem Finder bzw. Explorer mit der Maus ins Terminalfenster. Der Pfad wird automatisch eingefügt.
3. Drücken Sie **Enter**.

Mit `ls` können Sie prüfen, ob Sie im richtigen Ordner sind: `regex_suche.py` und `beispiel.tmx` sollten angezeigt werden.

### Skript starten

| Mac                      | Windows                 |
| ------------------------ | ----------------------- |
| `python3 regex_suche.py` | `python regex_suche.py` |

Das Skript meldet, wie viele Treffer es gefunden hat, zum Beispiel:

```
8 Treffer gespeichert in climate.txt
```

Das Ergebnis schauen Sie sich mit `cat` an:

```
cat climate.txt
```

---

## Der Ablauf pro Übung

Für jede neue Aufgabe wiederholen Sie immer dieselben drei Schritte:

1. Im Editor die Parameter ändern (vor allem `MUSTER` und `AUSGABE`) und **speichern**.
2. Im Terminal das Skript starten. Tipp: Mit der **Pfeiltaste ↑** holen Sie den letzten Befehl zurück.
3. Das Ergebnis mit `cat` anschauen.

> Vergessen Sie das Speichern im Editor, läuft das Skript noch mit den alten Parametern. Kommt also dasselbe Ergebnis wie beim letzten Mal: zuerst speichern!

---

## Fehlermeldungen und was sie bedeuten

| Meldung im Terminal                            | Ursache                                                                                                        | Lösung                                                                                                                |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `No such file or directory: 'regex_suche.py'`  | Sie sind im Terminal im falschen Ordner.                                                                       | Mit `cd` in den Ordner `lektion3` wechseln (siehe oben) und mit `ls` prüfen.                                          |
| `FileNotFoundError: ... 'beispiel.tmx'`        | Die Übungsdatei liegt nicht im selben Ordner wie das Skript, oder der Name bei `DATEI` ist falsch geschrieben. | Datei in den Ordner `lektion3` verschieben bzw. den Namen genau prüfen.                                               |
| `SyntaxError`                                  | Beim Bearbeiten ist ein Anführungszeichen verloren gegangen oder wurde durch ein typografisches („ ") ersetzt. | Die Parameterzeilen genau mit dem Beispiel oben vergleichen.                                                          |
| `re.error: ...`                                | Das Muster selbst ist fehlerhaft, zum Beispiel eine Klammer ohne Gegenstück.                                   | Das Muster zuerst in [regex101.com](https://regex101.com) (Flavor: Python) testen.                                    |
| `0 Treffer`                                    | Das Skript funktioniert, aber das Muster findet nichts.                                                        | Gross-/Kleinschreibung prüfen, Muster in regex101 testen.                                                             |
| Windows: Die Datei heisst `regex_suche.py.txt` | Windows blendet Dateiendungen aus, und beim Speichern wurde `.txt` angehängt.                                  | Im Explorer unter *Ansicht → Einblenden → Dateinamenerweiterungen* die Endungen anzeigen lassen und `.txt` entfernen. |

Kommen Sie nicht weiter? Bringen Sie Ihren Laptop in die Lektion mit – oder weichen Sie für die Übung auf den [Plan B mit Google Colab](https://colab.research.google.com/github/mkappus1/datenmanagement-mt-25/blob/main/Lektion%203/Lektion3_Regex_PlanB.ipynb) aus.
