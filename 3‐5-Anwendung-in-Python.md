<html>
<body>
<!--StartFragment--><h1 id="35-anwendung-in-python" class="atx">3.5 Anwendung in Python</h1>
<p>Ein Muster in regex101 zu finden ist der erste Schritt. Um es auf eine ganze Datei anzuwenden – etwa auf Tausende von Segmenten eines Korpus –, nutzen wir ein kleines Python-Skript.</p>
<h2 id="warum-python-und-nicht-grep" class="atx">Warum Python und nicht <code>grep</code>?</h2>
<p>In Lektion 2 haben Sie mit <code>grep</code> bereits in Dateien gesucht, und <code>grep</code> versteht auch reguläre Ausdrücke. Warum also Python?</p>
<ul>
<li><strong>Gleiches Verhalten auf Mac und Windows:</strong> <code>grep</code> gibt es in der Windows-PowerShell nicht. Dessen Ersatz <code>Select-String</code> verwendet einen etwas anderen Regex-Dialekt. Ein Python-Skript liefert dagegen auf allen Systemen dieselben Ergebnisse – und dieselben wie regex101 mit dem Flavor Python.</li>
<li><strong>Übersichtlichere Ausgabe:</strong> Das Skript zeigt nicht nur die passenden Zeilen, sondern auch Zeilennummern und die einzelnen Treffer.</li>
<li><strong>Ausbaufähig:</strong> Dieselbe Technik lässt sich später erweitern, etwa zum automatischen Ersetzen oder Bereinigen ganzer Korpora.</li>
</ul>
<p>Sie schreiben dabei <strong>kein Python von Grund auf</strong>. Sie passen nur zwei Zeilen in einem fertigen Skript an. Diesem Prinzip begegnen Sie in <a href="4.3-trafilatura-installieren-und-das-Skript-verwenden">Lektion 4</a> beim Webscraping wieder.</p>
<h2 id="voraussetzungen" class="atx">Voraussetzungen</h2>
<ul>
<li><strong>Python</strong> ist installiert (Download unter <a href="https://www.python.org/downloads/">python.org</a>). Unter Windows bei der Installation das Häkchen <strong>«Add python.exe to PATH»</strong> setzen.</li>
<li><strong>VS Code</strong> ist installiert, inklusive der Erweiterung <strong>Python</strong> (von Microsoft).</li>
</ul>
<h2 id="schritt-1-arbeitsordner-vorbereiten" class="atx">Schritt 1: Arbeitsordner vorbereiten</h2>
<p>Skript und Textdatei müssen im selben Ordner liegen. Legen Sie dafür einen eigenen Ordner an, zum Beispiel mit den Befehlen aus Lektion 1:</p>
<pre><code class="fenced-code-block">mkdir lektion3</code></pre>
<p>Öffnen Sie diesen Ordner anschliessend in VS Code über <strong>Datei → Ordner öffnen</strong>. Wichtig: Öffnen Sie den <em>Ordner</em>, nicht nur die einzelne Datei – sonst findet das Skript die Textdatei unter Umständen nicht.</p>
<h2 id="schritt-2-textdatei-anlegen" class="atx">Schritt 2: Textdatei anlegen</h2>
<p>Erstellen Sie in VS Code im Ordner <code>lektion3</code> eine neue Datei <code>segmente.txt</code> und fügen Sie den Übungstext aus <a href="https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%904-Ausprobieren-in-regex101#%C3%BCbung">3.4</a> ein. So können Sie die Ergebnisse des Skripts direkt mit regex101 vergleichen.</p>
<blockquote>
<p>Alternativ können Sie die Datei auch <a href="https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/03%20Lektion%203/segmente.txt">von Github herunterladen</a></p>
</blockquote>
<h2 id="schritt-3-skript-anlegen" class="atx">Schritt 3: Skript anlegen</h2>
<p>Erstellen Sie im selben Ordner mit einem Texteditor (im Windows Explorer oder Finder) die Datei <code>regex_suche.py</code> und fügen Sie folgenden Code ein:</p>
<blockquote>
<p>Alternativ können Sie das Skript auch <a href="https://github.com/mkappus1/DatenmanagementMT2026/blob/main/03%20Lektion%203/regex_suche.py">von Github herunterladen</a>.</p>
</blockquote>
<pre><code class="fenced-code-block language-python"># regex_suche.py
# Datenmanagement für die MT – Lektion 3 (und Lektion 4)
#
# Passen Sie nur die beiden Werte in diesem Block an:

DATEINAME = &quot;segmente.txt&quot;
MUSTER = r&quot;\d+&quot;          # &lt;- Ihr Muster aus regex101

# Erst ab Lektion 4 – bis dahin nichts verändern:
MODUS   = &quot;suchen&quot;       # &quot;suchen&quot; oder &quot;ersetzen&quot;
ERSATZ  = &quot;&quot;             # nur für MODUS &quot;ersetzen&quot;
AUSGABE = &quot;&quot;             # nur für MODUS &quot;ersetzen&quot;: Name der neuen Datei

# --- Ab hier nichts mehr verändern ---
import re
import sys

try:
    with open(DATEINAME, encoding=&quot;utf-8&quot;) as f:
        text = f.read()
except FileNotFoundError:
    sys.exit(f&quot;Die Datei &#39;{DATEINAME}&#39; wurde nicht gefunden. Liegt sie im selben Ordner wie das Skript?&quot;)
except UnicodeDecodeError:
    sys.exit(f&quot;Die Datei &#39;{DATEINAME}&#39; ist nicht in UTF-8 gespeichert.&quot;)

try:
    muster = re.compile(MUSTER)
except re.error as fehler:
    sys.exit(f&quot;Das Muster &#39;{MUSTER}&#39; ist ungültig: {fehler}&quot;)

if MODUS == &quot;suchen&quot;:
    zeilen = text.splitlines()
    anzahl_zeilen = 0
    anzahl_treffer = 0
    for nummer, zeile in enumerate(zeilen, start=1):
        gefunden = [m.group() for m in muster.finditer(zeile) if m.group()]
        if gefunden:
            anzahl_zeilen += 1
            anzahl_treffer += len(gefunden)
            print(f&quot;Zeile {nummer}: {zeile}&quot;)
            print(f&quot;   Treffer: {&#39;, &#39;.join(gefunden)}&quot;)
    print(f&quot;\n{anzahl_zeilen} von {len(zeilen)} Zeilen enthalten das Muster &#39;{MUSTER}&#39;.&quot;)
    print(f&quot;Treffer insgesamt: {anzahl_treffer}&quot;)

elif MODUS == &quot;ersetzen&quot;:
    if not AUSGABE:
        sys.exit(&quot;Bitte bei AUSGABE den Namen der neuen Datei angeben.&quot;)
    if AUSGABE == DATEINAME:
        sys.exit(&quot;AUSGABE darf nicht gleich heissen wie DATEINAME – sonst wird Ihre Originaldatei überschrieben.&quot;)
    neu, anzahl = muster.subn(ERSATZ, text)
    with open(AUSGABE, &quot;w&quot;, encoding=&quot;utf-8&quot;) as f:
        f.write(neu)
    print(f&quot;{anzahl} Ersetzungen gespeichert in {AUSGABE}&quot;)

else:
    sys.exit(f&#39;MODUS muss &quot;suchen&quot; oder &quot;ersetzen&quot; sein, nicht &quot;{MODUS}&quot;.&#39;)</code></pre>
<h3 id="was-bedeutet-das-r-vor-dem-muster" class="atx">Was bedeutet das <code>r</code> vor dem Muster?</h3>
<p>Das <code>r</code> steht für <em>raw</em> (roh). Es sorgt dafür, dass Python die Backslashes in Ihrem Muster unverändert an die Regex-Suche weitergibt. Setzen Sie Ihr Muster daher immer zwischen <code>r&quot;</code> und <code>&quot;</code> – genau so, wie Sie es in regex101 getestet haben.</p>
<h3 id="und-die-drei-zeilen-darunter" class="atx">Und die drei Zeilen darunter?</h3>
<p>Der Block «Erst ab Lektion 4» schaltet das Skript vom Suchen aufs <strong>Ersetzen</strong> um – so wie die Funktion <em>Substitution</em> in regex101 (siehe Zusatz in 3.4). Diese Zeilen brauchen Sie erst in Lektion 4. Bis dahin lassen Sie sie unverändert: Mit <code>MODUS = &quot;suchen&quot;</code> werden <code>ERSATZ</code> und <code>AUSGABE</code> nicht beachtet.</p>
<h2 id="schritt-4-muster-einsetzen-und-skript-ausfuhren" class="atx">Schritt 4: Muster einsetzen und Skript ausführen</h2>
<ol>
<li>Ersetzen Sie <code>\d+</code> in der Zeile <code>MUSTER = r&quot;\d+&quot;</code> durch Ihr Muster aus regex101. Die Anführungszeichen und das <code>r</code> bleiben stehen.</li>
<li>Speichern Sie die Datei.</li>
<li>Führen Sie das Skript aus:<ul>
<li><strong>In VS Code:</strong> Klick auf das Dreieck ▷ oben rechts (<em>Run Python File</em>).</li>
<li><strong>Im Terminal:</strong> Wechseln Sie mit <code>cd</code> in den Ordner <code>lektion3</code> und geben Sie ein:<ul>
<li>Mac: <code>python3 regex_suche.py</code></li>
<li>Windows: <code>python regex_suche.py</code></li>
</ul>
</li>
</ul>
</li>
</ol>
<h2 id="so-sieht-das-ergebnis-aus" class="atx">So sieht das Ergebnis aus</h2>
<p>Mit dem Muster <code>\d+</code> und dem Übungstext aus 3.4 erhalten Sie:</p>
<pre><code class="fenced-code-block">Zeile 1: Die Übersetzung kostet CHF 1&#39;250.
   Treffer: 1, 250
Zeile 4: Die Übersetzerin hat 3 Fragen zum Text.
   Treffer: 3
Zeile 7: Wir übersetzen  in 12 Sprachen.
   Treffer: 12

3 von 8 Zeilen enthalten das Muster &#39;\d+&#39;.
Treffer insgesamt: 4</code></pre>
<p>Probieren Sie nun die übrigen Muster aus den Aufgaben in 3.4 aus. Erhalten Sie dieselben Treffer wie in regex101?</p>
<h2 id="wenn-etwas-nicht-klappt" class="atx">Wenn etwas nicht klappt</h2>

Meldung | Ursache und Lösung
-- | --
«Die Datei … wurde nicht gefunden» | Skript und Textdatei liegen nicht im selben Ordner, oder in VS Code ist nicht der richtige Ordner geöffnet (siehe Schritt 1). Prüfen Sie auch die genaue Schreibweise des Dateinamens.
«… ist nicht in UTF-8 gespeichert» | Die Datei wurde in einer anderen Kodierung gespeichert. In VS Code: unten rechts auf die Kodierung klicken → Mit Codierung speichern → UTF-8.
«Das Muster … ist ungültig» | Im Muster fehlt vermutlich eine schliessende Klammer, z. B. [aeiou statt [aeiou]. Testen Sie das Muster nochmals in regex101.
SyntaxError | Meist fehlt ein Anführungszeichen. Enthält Ihr Muster selbst ein gerades Anführungszeichen ", schreiben Sie es als r'…' mit einfachen Anführungszeichen.
python wird nicht gefunden | Mac: python3 statt python verwenden. Windows: Python neu installieren und dabei «Add python.exe to PATH» aktivieren, oder py regex_suche.py versuchen.


<hr>
<p><em>Zurück: <a href="3.4-Ausprobieren-in-regex101">3.4 Ausprobieren in regex101</a> · Weiter: <a href="3%E2%80%906-Uebung-Muster-erkennen">3.6 Übung: Muster erkennen</a></em></p>
<!--EndFragment-->
</body>
</html># 3.5 Anwendung in Python

Ein Muster in regex101 zu finden ist der erste Schritt. Um es auf eine ganze Datei anzuwenden – etwa auf Tausende von Segmenten eines Korpus –, nutzen wir ein kleines Python-Skript.

## Warum Python und nicht `grep`?

In Lektion 2 haben Sie mit `grep` bereits in Dateien gesucht, und `grep` versteht auch reguläre Ausdrücke. Warum also Python?

- **Gleiches Verhalten auf Mac und Windows:** `grep` gibt es in der Windows-PowerShell nicht. Dessen Ersatz `Select-String` verwendet einen etwas anderen Regex-Dialekt. Ein Python-Skript liefert dagegen auf allen Systemen dieselben Ergebnisse – und dieselben wie regex101 mit dem Flavor Python.
- **Übersichtlichere Ausgabe:** Das Skript zeigt nicht nur die passenden Zeilen, sondern auch Zeilennummern und die einzelnen Treffer.
- **Ausbaufähig:** Dieselbe Technik lässt sich später erweitern, etwa zum automatischen Ersetzen oder Bereinigen ganzer Korpora.

Sie schreiben dabei **kein Python von Grund auf**. Sie passen nur zwei Zeilen in einem fertigen Skript an. Diesem Prinzip begegnen Sie in [[Lektion 4](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%905-Anwendung-in-Python/4.3-trafilatura-installieren-und-das-Skript-verwenden)](4.3-trafilatura-installieren-und-das-Skript-verwenden) beim Webscraping wieder.

## Voraussetzungen

- **Python** ist installiert (Download unter [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/)). Unter Windows bei der Installation das Häkchen **«Add python.exe to PATH»** setzen.
- **VS Code** ist installiert, inklusive der Erweiterung **Python** (von Microsoft).

## Schritt 1: Arbeitsordner vorbereiten

Skript und Textdatei müssen im selben Ordner liegen. Legen Sie dafür einen eigenen Ordner an, zum Beispiel mit den Befehlen aus Lektion 1:

```
mkdir lektion3
```

Öffnen Sie diesen Ordner anschliessend in VS Code über **Datei → Ordner öffnen**. Wichtig: Öffnen Sie den *Ordner*, nicht nur die einzelne Datei – sonst findet das Skript die Textdatei unter Umständen nicht.

## Schritt 2: Textdatei anlegen

Erstellen Sie in VS Code im Ordner `lektion3` eine neue Datei `segmente.txt` und fügen Sie den Übungstext aus [[3.4](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%904-Ausprobieren-in-regex101#%C3%BCbung)](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%904-Ausprobieren-in-regex101#%C3%BCbung) ein. So können Sie die Ergebnisse des Skripts direkt mit regex101 vergleichen.

> Alternativ können Sie die Datei auch [[von Github herunterladen](https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/03%20Lektion%203/segmente.txt)](https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/03%20Lektion%203/segmente.txt)

## Schritt 3: Skript anlegen

Erstellen Sie im selben Ordner mit einem Texteditor (im Windows Explorer oder Finder) die Datei `regex_suche.py` und fügen Sie folgenden Code ein:

> Alternativ können Sie das Skript auch [[von Github herunterladen](https://github.com/mkappus1/DatenmanagementMT2026/blob/main/03%20Lektion%203/regex_suche.py)](https://github.com/mkappus1/DatenmanagementMT2026/blob/main/03%20Lektion%203/regex_suche.py).

```python
# regex_suche.py
# Datenmanagement für die MT – Lektion 3 (und Lektion 4)
#
# Passen Sie nur die beiden Werte in diesem Block an:

DATEINAME = "segmente.txt"
MUSTER = r"\d+"          # <- Ihr Muster aus regex101

# Erst ab Lektion 4 – bis dahin nichts verändern:
MODUS   = "suchen"       # "suchen" oder "ersetzen"
ERSATZ  = ""             # nur für MODUS "ersetzen"
AUSGABE = ""             # nur für MODUS "ersetzen": Name der neuen Datei

# --- Ab hier nichts mehr verändern ---
import re
import sys

try:
    with open(DATEINAME, encoding="utf-8") as f:
        text = f.read()
except FileNotFoundError:
    sys.exit(f"Die Datei '{DATEINAME}' wurde nicht gefunden. Liegt sie im selben Ordner wie das Skript?")
except UnicodeDecodeError:
    sys.exit(f"Die Datei '{DATEINAME}' ist nicht in UTF-8 gespeichert.")

try:
    muster = re.compile(MUSTER)
except re.error as fehler:
    sys.exit(f"Das Muster '{MUSTER}' ist ungültig: {fehler}")

if MODUS == "suchen":
    zeilen = text.splitlines()
    anzahl_zeilen = 0
    anzahl_treffer = 0
    for nummer, zeile in enumerate(zeilen, start=1):
        gefunden = [m.group() for m in muster.finditer(zeile) if m.group()]
        if gefunden:
            anzahl_zeilen += 1
            anzahl_treffer += len(gefunden)
            print(f"Zeile {nummer}: {zeile}")
            print(f"   Treffer: {', '.join(gefunden)}")
    print(f"\n{anzahl_zeilen} von {len(zeilen)} Zeilen enthalten das Muster '{MUSTER}'.")
    print(f"Treffer insgesamt: {anzahl_treffer}")

elif MODUS == "ersetzen":
    if not AUSGABE:
        sys.exit("Bitte bei AUSGABE den Namen der neuen Datei angeben.")
    if AUSGABE == DATEINAME:
        sys.exit("AUSGABE darf nicht gleich heissen wie DATEINAME – sonst wird Ihre Originaldatei überschrieben.")
    neu, anzahl = muster.subn(ERSATZ, text)
    with open(AUSGABE, "w", encoding="utf-8") as f:
        f.write(neu)
    print(f"{anzahl} Ersetzungen gespeichert in {AUSGABE}")

else:
    sys.exit(f'MODUS muss "suchen" oder "ersetzen" sein, nicht "{MODUS}".')
```

### Was bedeutet das `r` vor dem Muster?

Das `r` steht für *raw* (roh). Es sorgt dafür, dass Python die Backslashes in Ihrem Muster unverändert an die Regex-Suche weitergibt. Setzen Sie Ihr Muster daher immer zwischen `r"` und `"` – genau so, wie Sie es in regex101 getestet haben.

### Und die drei Zeilen darunter?

Der Block «Erst ab Lektion 4» schaltet das Skript vom Suchen aufs **Ersetzen** um – so wie die Funktion *Substitution* in regex101 (siehe Zusatz in 3.4). Diese Zeilen brauchen Sie erst in Lektion 4. Bis dahin lassen Sie sie unverändert: Mit `MODUS = "suchen"` werden `ERSATZ` und `AUSGABE` nicht beachtet.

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

```
Zeile 1: Die Übersetzung kostet CHF 1'250.
   Treffer: 1, 250
Zeile 4: Die Übersetzerin hat 3 Fragen zum Text.
   Treffer: 3
Zeile 7: Wir übersetzen  in 12 Sprachen.
   Treffer: 12

3 von 8 Zeilen enthalten das Muster '\d+'.
Treffer insgesamt: 4
```

Probieren Sie nun die übrigen Muster aus den Aufgaben in 3.4 aus. Erhalten Sie dieselben Treffer wie in regex101?

## Wenn etwas nicht klappt

| Meldung | Ursache und Lösung |
| --- | --- |
| «Die Datei … wurde nicht gefunden» | Skript und Textdatei liegen nicht im selben Ordner, oder in VS Code ist nicht der richtige Ordner geöffnet (siehe Schritt 1). Prüfen Sie auch die genaue Schreibweise des Dateinamens. |
| «… ist nicht in UTF-8 gespeichert» | Die Datei wurde in einer anderen Kodierung gespeichert. In VS Code: unten rechts auf die Kodierung klicken → **Mit Codierung speichern** → **UTF-8**. |
| «Das Muster … ist ungültig» | Im Muster fehlt vermutlich eine schliessende Klammer, z. B. `[aeiou` statt `[aeiou]`. Testen Sie das Muster nochmals in regex101. |
| `SyntaxError` | Meist fehlt ein Anführungszeichen. Enthält Ihr Muster selbst ein gerades Anführungszeichen `"`, schreiben Sie es als `r'…'` mit einfachen Anführungszeichen. |
| `python` wird nicht gefunden | Mac: `python3` statt `python` verwenden. Windows: Python neu installieren und dabei «Add python.exe to PATH» aktivieren, oder `py regex_suche.py` versuchen. |

---

*Zurück: [[3.4 Ausprobieren in regex101](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%905-Anwendung-in-Python/3.4-Ausprobieren-in-regex101)](3.4-Ausprobieren-in-regex101) · Weiter: [[3.6 Übung: Muster erkennen](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%905-Anwendung-in-Python/3%E2%80%906-Uebung-Muster-erkennen)](3‐6-Uebung-Muster-erkennen)*