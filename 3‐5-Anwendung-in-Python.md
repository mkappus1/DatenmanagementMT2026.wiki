# 3.5 Anwendung in Python

Ein Muster in regex101 zu finden ist der erste Schritt. Um es auf eine ganze Datei anzuwenden – etwa auf Tausende von Segmenten eines Korpus –, nutzen wir ein kleines Python-Skript.

## Warum Python und nicht `grep`?

In Lektion 2 haben Sie mit `grep` bereits in Dateien gesucht, und `grep` versteht auch reguläre Ausdrücke. Warum also Python?

- **Gleiches Verhalten auf Mac und Windows:** `grep` gibt es in der Windows-PowerShell nicht. Dessen Ersatz `Select-String` verwendet einen etwas anderen Regex-Dialekt. Ein Python-Skript liefert dagegen auf allen Systemen dieselben Ergebnisse – und dieselben wie regex101 mit dem Flavor Python.
- **Übersichtlichere Ausgabe:** Das Skript zeigt nicht nur die passenden Zeilen, sondern auch Zeilennummern und die einzelnen Treffer.
- **Ausbaufähig:** Dieselbe Technik lässt sich später erweitern, etwa zum automatischen Ersetzen oder Bereinigen ganzer Korpora.

Sie schreiben dabei **kein Python von Grund auf**. Sie passen nur zwei Zeilen in einem fertigen Skript an. Diesem Prinzip begegnen Sie in [Lektion 4](4.2-Das-Skript-Parameter-anpassen) beim Webscraping wieder.

## Voraussetzungen

- **Python** ist installiert (Download unter [python.org](https://www.python.org/downloads/)). Unter Windows bei der Installation das Häkchen **«Add python.exe to PATH»** setzen.
- **VS Code** ist installiert, inklusive der Erweiterung **Python** (von Microsoft).

## Schritt 1: Arbeitsordner vorbereiten

Skript und Textdatei müssen im selben Ordner liegen. Legen Sie dafür einen eigenen Ordner an, zum Beispiel mit den Befehlen aus Lektion 1:

    mkdir lektion3

Öffnen Sie diesen Ordner anschliessend in VS Code über **Datei → Ordner öffnen**. Wichtig: Öffnen Sie den *Ordner*, nicht nur die einzelne Datei – sonst findet das Skript die Textdatei unter Umständen nicht.

## Schritt 2: Textdatei anlegen

Erstellen Sie in VS Code im Ordner `lektion3` eine neue Datei `segmente.txt` und fügen Sie den Übungstext aus [3.4](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%904-Ausprobieren-in-regex101#%C3%BCbung) ein. So können Sie die Ergebnisse des Skripts direkt mit regex101 vergleichen.

> Alternativ können Sie die Datei auch [von Github herunterladen](https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/03%20Lektion%203/segmente.txt)


## Schritt 3: Skript anlegen

Erstellen Sie im selben Ordner mit einem Texteditor (im Windows Explorer oder Finder) die Datei `regex_suche.py` und fügen Sie folgenden Code ein:

> Alternativ können Sie das Skript auch [von Github herunterladen](https://github.com/mkappus1/DatenmanagementMT2026/blob/main/03%20Lektion%203/regex_suche.py). 

```python
# regex_suche.py
# Passen Sie nur die beiden Werte in diesem Block an:

DATEINAME = "segmente.txt"
MUSTER = r"\d+"          # <- Ihr Muster aus regex101

# --- Ab hier nichts mehr verändern ---
import re
import sys

try:
    with open(DATEINAME, encoding="utf-8") as f:
        zeilen = f.read().splitlines()
except FileNotFoundError:
    sys.exit(f"Die Datei '{DATEINAME}' wurde nicht gefunden. Liegt sie im selben Ordner wie das Skript?")
except UnicodeDecodeError:
    sys.exit(f"Die Datei '{DATEINAME}' ist nicht in UTF-8 gespeichert.")

try:
    muster = re.compile(MUSTER)
except re.error as fehler:
    sys.exit(f"Das Muster '{MUSTER}' ist ungültig: {fehler}")

anzahl = 0
for nummer, zeile in enumerate(zeilen, start=1):
    gefunden = [m.group() for m in muster.finditer(zeile) if m.group()]
    if gefunden:
        anzahl += 1
        print(f"Zeile {nummer}: {zeile}")
        print(f"   Treffer: {', '.join(gefunden)}")

print(f"\n{anzahl} von {len(zeilen)} Zeilen enthalten das Muster '{MUSTER}'.")
```

### Was bedeutet das `r` vor dem Muster?

Das `r` steht für *raw* (roh). Es sorgt dafür, dass Python die Backslashes in Ihrem Muster unverändert an die Regex-Suche weitergibt. Setzen Sie Ihr Muster daher immer zwischen `r"` und `"` – genau so, wie Sie es in regex101 getestet haben.

## Schritt 4: Muster einsetzen und Skript ausführen

1. Ersetzen Sie `\d+` in der Zeile `MUSTER = r"\d+"` durch Ihr Muster aus regex101. Die Anführungszeichen und das `r` bleiben stehen.
2. Speichern Sie die Datei.
3. Führen Sie das Skript aus:
   - **In VS Code:** Klick auf das Dreieck ▷ oben rechts (*Run Python File*).
   - **Im Terminal:** Wechseln Sie mit `cd` in den Ordner `lektion3` und geben Sie ein:
     - Mac: `python3 regex_suche.py`
     - Windows: `python regex_suche.py`

## So sieht das Ergebnis aus

Mit dem Muster `\d+` und dem Übungstext aus 3.4 erhalten Sie:

    Zeile 1: Die Übersetzung kostet CHF 1'250.
       Treffer: 1, 250
    Zeile 4: Die Übersetzerin hat 3 Fragen zum Text.
       Treffer: 3
    Zeile 7: Wir übersetzen  in 12 Sprachen.
       Treffer: 12

    3 von 8 Zeilen enthalten das Muster '\d+'.

Probieren Sie nun die übrigen Muster aus den Aufgaben in 3.4 aus. Erhalten Sie dieselben Treffer wie in regex101?

## Wenn etwas nicht klappt

| Meldung | Ursache und Lösung |
|---|---|
| «Die Datei … wurde nicht gefunden» | Skript und Textdatei liegen nicht im selben Ordner, oder in VS Code ist nicht der richtige Ordner geöffnet (siehe Schritt 1). Prüfen Sie auch die genaue Schreibweise des Dateinamens. |
| «… ist nicht in UTF-8 gespeichert» | Die Datei wurde in einer anderen Kodierung gespeichert. In VS Code: unten rechts auf die Kodierung klicken → **Mit Codierung speichern** → **UTF-8**. |
| «Das Muster … ist ungültig» | Im Muster fehlt vermutlich eine schliessende Klammer, z. B. `[aeiou` statt `[aeiou]`. Testen Sie das Muster nochmals in regex101. |
| `SyntaxError` | Meist fehlt ein Anführungszeichen. Enthält Ihr Muster selbst ein gerades Anführungszeichen `"`, schreiben Sie es als `r'…'` mit einfachen Anführungszeichen. |
| `python` wird nicht gefunden | Mac: `python3` statt `python` verwenden. Windows: Python neu installieren und dabei «Add python.exe to PATH» aktivieren, oder `py regex_suche.py` versuchen. |

---
*Zurück: [3.4 Ausprobieren in regex101](3.4-Ausprobieren-in-regex101) · Weiter: [3.6 Übung: Muster erkennen](3‐6-Uebung-Muster-erkennen)*