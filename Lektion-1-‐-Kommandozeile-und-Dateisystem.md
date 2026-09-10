<html>
<body>
<!--StartFragment--><h1 id="lektion-1-kommandozeile-und-dateisystem" class="atx">Lektion 1: Kommandozeile und Dateisystem</h1>
<h2 id="warum-arbeiten-wir-mit-dem-terminal" class="atx">Warum arbeiten wir mit dem Terminal?</h2>
<p>Die meisten von Ihnen kennen Dateien und Ordner bisher nur über eine grafische Oberfläche (Explorer unter Windows, Finder auf dem Mac) – mit Symbolen, Doppelklicks und Drag&amp;Drop. Das Terminal arbeitet mit denselben Dateien und Ordnern, aber über Textbefehle statt Klicks. Das wirkt am Anfang ungewohnt, ist aber schnell erlernt – und hat zwei handfeste Vorteile für unseren Kurs:</p>
<ul>
<li><strong>Grosse Textdateien effizient verarbeiten:</strong> Viele der Dateien, mit denen wir im ersten Teil dieses Kurse arbeiten (Translation Memories, Korpora), sind reine Textdateien und können sehr gross werden. Das Terminal ist darin deutlich schneller und ressourcenschonender als eine grafische Anwendung.</li>
<li><strong>Tools ohne grafische Oberfläche:</strong> Viele der Werkzeuge, die wir nutzen (z. B. für die Textanalyse), gibt es nur als Kommandozeilen-Programm – es lohnt sich also, sich damit vertraut zu machen.</li>
</ul>
<blockquote>
<p>Keine Sorge: Der Umgang mit dem Terminal und den grundlegenden Befehlen ist leicht zu erlernen, und genau damit beginnen wir jetzt.</p>
</blockquote>
<h2 id="terminal-starten" class="atx">Terminal starten</h2>
<blockquote>
<p>Anders als beim ursprünglichen Kurskonzept aus den Vorjahren arbeiten wir <strong>ohne WSL</strong> (eone Linux Umgebung für Windows) – Sie nutzen direkt das Terminal Ihres eigenen Betriebssystems.</p>
</blockquote>
<p>Je Nach Betriebssystem funktioniert der Zugriff auf die Kommandozeile etwas anders.</p>
<h3 id="mac-terminal" class="atx">Mac: Terminal</h3>
<p>Das Programm <strong>Terminal</strong> ist auf jedem Mac bereits vorinstalliert.</p>
<ul>
<li>Klicken Sie oben rechts auf die <strong>Lupe</strong> (Spotlight-Suche) und tippen Sie <code>Terminal</code>.</li>
<li>Oder gehen Sie zu <strong>Programme → Dienstprogramme → Terminal</strong>.</li>
</ul>
<p>Weiterführende Hilfe (Apple-Webseite):</p>
<ul>
<li><a href="https://support.apple.com/de-ch/guide/terminal/trmld4c92d55/2.14/mac/15.0">Was ist Terminal?</a></li>
<li><a href="https://support.apple.com/de-ch/guide/terminal/welcome/2.14/mac">Terminal – Benutzerhandbuch</a></li>
</ul>
<blockquote>
<p>Für spätere Lektionen praktisch: Software lässt sich auf dem Mac bequem über <a href="https://brew.sh/es/">Homebrew</a> installieren.</p>
</blockquote>
<h3 id="windows-powershell" class="atx">Windows: PowerShell</h3>
<p>Auch <strong>PowerShell</strong> ist bereits in Windows enthalten – anders als WSL brauchen Sie also <strong>keine zusätzliche Installation</strong>.</p>
<ul>
<li>Klicken Sie auf das <strong>Startmenü</strong> und tippen Sie <code>PowerShell</code>.</li>
<li>Öffnen Sie die App <strong>Windows PowerShell</strong>.</li>
</ul>
<p>Sie erkennen ein erfolgreich geöffnetes Fenster an einem Prompt, der ungefähr so aussieht:</p>
<pre><code class="fenced-code-block">PS C:\Users\IhrName&gt;</code></pre>
<blockquote>
<p>Alle Befehle in diesem Kurs funktionieren in der PowerShell entweder identisch oder mit einer kleinen, jeweils angegebenen Abweichung zum Mac-Terminal.</p>
</blockquote>
<hr>
<h2 id="erste-schritte-dateien-erstellen-und-lesen" class="atx">Erste Schritte: Dateien erstellen und lesen</h2>
<p>Probieren Sie die folgenden Befehle direkt aus, um ein Gefühl für die Kommandozeile zu bekommen.</p>
<p>Damit wir nicht gleich Ihr Home-Verzeichnis mit Testdateien &quot;&quot;vollmüllen&quot;&quot;, wechseln wir zuerst an einen Ort, an dem wir die Dateien später leicht wiederfinden – zum Beispiel auf den Desktop: <code>cd Desktop</code></p>
<blockquote>
<p>Was <code>cd</code> genau macht und wie Sie sich damit im Dateisystem bewegen, erklären wir gleich im Detail. Für den Moment reicht: Dieser Befehl bringt Sie an einen bestimmten Ort in Ihrem Dateisystem.</p>
</blockquote>
<p><strong>Leere Datei erstellen</strong></p>
<pre><code class="fenced-code-block"># Mac
touch test.txt

# Windows
New-Item test.txt</code></pre>
<p>Lassen Sie sich den Inhalt des Verzeichnisses mit <code>ls</code> anzeigen (funktioniert auf Mac und Windows identisch) – die Datei <code>test.txt</code> erscheint im aktuellen Verzeichnis.</p>
<p><strong>Text in die Datei schreiben</strong></p>
<pre><code class="fenced-code-block">echo &quot;Hallo Welt!&quot; &gt; test.txt</code></pre>
<blockquote>
<p>Der Befehl <code>echo</code> gibt Text aus – hier wird er verwendet, um Text in eine Datei zu schreiben. Existiert die Datei bereits, wird ihr Inhalt überschrieben; existiert sie noch nicht, wird sie neu erstellt. Dieser Befehl funktioniert auf Mac und Windows identisch.</p>
</blockquote>
<p><strong>Dateiinhalt anzeigen</strong></p>
<pre><code class="fenced-code-block">cat test.txt</code></pre>
<p><strong>Eine weitere Zeile anhängen (ohne zu überschreiben)</strong></p>
<pre><code class="fenced-code-block">echo &quot;Noch eine Zeile.&quot; &gt;&gt; test.txt
cat test.txt</code></pre>
<p>Jetzt sehen Sie beide Zeilen in der Datei.</p>
<p><strong>Zur Beruhigung:</strong> Öffnen Sie jetzt einmal den Finder (Mac) bzw. Explorer (Windows) und navigieren Sie zum selben Ort. Sie sehen dort <code>test.txt</code> genauso liegen. Terminal und Finder/Explorer arbeiten auf demselben Dateisystem – nur mit unterschiedlichen Werkzeugen. Nichts, was Sie im Terminal tun, ist eine &quot;Parallelwelt&quot;.</p>
<hr>
<h2 id="wo-bin-ich-wie-bewege-ich-mich" class="atx">Wo bin ich? Wie bewege ich mich?</h2>
<p>Um herauszufinden, in welchem Verzeichnis Sie sich gerade befinden:</p>
<pre><code class="fenced-code-block">pwd</code></pre>
<blockquote>
<p><code>pwd</code> steht für <em>print working directory</em> – funktioniert auf Mac und Windows identisch.</p>
</blockquote>
<p>Um das Verzeichnis zu wechseln:</p>
<pre><code class="fenced-code-block">cd Dokumente</code></pre>
<p>Um eine Ebene nach oben zu wechseln:</p>
<pre><code class="fenced-code-block">cd ..</code></pre>
<blockquote>
<p>Achtung: Zwischen <code>cd</code> und <code>..</code> muss ein Leerzeichen stehen.</p>
</blockquote>
<h2 id="verzeichnisse-und-dateien-erstellen-kopieren-loschen" class="atx">Verzeichnisse und Dateien erstellen, kopieren, löschen</h2>

Aufgabe | Mac | Windows (PowerShell)
-- | -- | --
Verzeichnis erstellen | mkdir ordnername | identisch
Kopieren | cp quelle.txt ziel.txt | identisch
Datei löschen | rm datei.txt | identisch
Verzeichnis löschen (samt Inhalt) | rm -r ordnername | rm ordnername -Recurse


<hr>
<h2 id="praktische-ubung-mein-erstes-verzeichnisandquot" class="atx">Praktische Übung: „Mein erstes Verzeichnis&quot;</h2>
<p>Jetzt sind Sie dran. Arbeiten Sie die folgenden Schritte der Reihe nach ab – nutzen Sie dafür ausschliesslich die Befehle von oben. Wenn Sie nicht mehr wissen, wo Sie sich befinden, hilft jederzeit <code>pwd</code>.</p>
<ol>
<li>Erstellen Sie ein Verzeichnis <code>uebung1</code>.</li>
<li>Wechseln Sie in dieses Verzeichnis.</li>
<li>Erstellen Sie eine leere Datei <code>notizen.txt</code>.</li>
<li>Schreiben Sie den Text <code>Das ist meine erste Datei</code> in die Datei (überschreibend).</li>
<li>Lassen Sie sich den Inhalt der Datei anzeigen.</li>
<li>Hängen Sie eine zweite Zeile <code>Zweite Zeile</code> an, ohne die Datei zu überschreiben.</li>
<li>Lassen Sie sich den Inhalt erneut anzeigen – beide Zeilen sollten sichtbar sein.</li>
<li>Erstellen Sie ein Unterverzeichnis <code>backup</code>.</li>
<li>Kopieren Sie <code>notizen.txt</code> nach <code>backup/notizen_kopie.txt</code>.</li>
<li>Lassen Sie sich den Inhalt von <code>uebung1</code> inklusive Unterverzeichnis anzeigen.</li>
<li>Ermitteln Sie den aktuellen vollständigen Pfad.</li>
<li>Wechseln Sie eine Ebene nach oben.</li>
<li>Löschen Sie das Verzeichnis <code>uebung1</code> samt Inhalt.</li>
</ol>
<hr>
<h2 id="praxistipps" class="atx">Praxistipps</h2>
<blockquote>
<ul>
<li><strong>Tab-Vervollständigung:</strong> Beginnen Sie einen Datei- oder Ordnernamen zu tippen und drücken Sie <code>Tab</code> – das Terminal vervollständigt ihn automatisch. Funktioniert auf Mac und in PowerShell.</li>
<li><strong>Vorherige Befehle wiederholen:</strong> Die Pfeiltaste <code>↑</code> ruft den letzten Befehl wieder auf; mit <code>Strg+R</code> können Sie Ihren Befehlsverlauf durchsuchen. Beides funktioniert auch in PowerShell.</li>
<li><strong>Wildcards:</strong> Das Sternchen <code>*</code> steht für beliebig viele Zeichen, z. B. löscht <code>rm *.txt</code> alle <code>.txt</code>-Dateien im aktuellen Verzeichnis. Funktioniert auf Mac und in PowerShell identisch. Vorsicht: Es gibt keinen Papierkorb, aus dem gelöschte Dateien wiederhergestellt werden können.</li>
<li><strong>Absolute vs. relative Pfade:</strong> Ein absoluter Pfad beginnt beim Stammverzeichnis (Mac: <code>/Users/...</code>, Windows: <code>C:\...</code>) und funktioniert von überall aus. Ein relativer Pfad (z. B. <code>backup/notizen_kopie.txt</code>) bezieht sich auf das aktuelle Verzeichnis.</li>
</ul>
</blockquote>
<hr>
<p><em>Nächste Lektion: [Lektion 2: Kommandozeile und TMX]</em></p>
<!--EndFragment-->
</body>
</html># Lektion 1: Kommandozeile und Dateisystem

## Warum arbeiten wir mit dem Terminal?

Die meisten von Ihnen kennen Dateien und Ordner bisher nur über eine grafische Oberfläche (Explorer unter Windows, Finder auf dem Mac) – mit Symbolen, Doppelklicks und Drag&Drop. Das Terminal arbeitet mit denselben Dateien und Ordnern, aber über Textbefehle statt Klicks. Das wirkt am Anfang ungewohnt, ist aber schnell erlernt – und hat zwei handfeste Vorteile für unseren Kurs:

- **Grosse Textdateien effizient verarbeiten:** Viele der Dateien, mit denen wir im ersten Teil dieses Kurse arbeiten (Translation Memories, Korpora), sind reine Textdateien und können sehr gross werden. Das Terminal ist darin deutlich schneller und ressourcenschonender als eine grafische Anwendung.
- **Tools ohne grafische Oberfläche:** Viele der Werkzeuge, die wir nutzen (z. B. für die Textanalyse), gibt es nur als Kommandozeilen-Programm – es lohnt sich also, sich damit vertraut zu machen.

> Keine Sorge: Der Umgang mit dem Terminal und den grundlegenden Befehlen ist leicht zu erlernen, und genau damit beginnen wir jetzt.

## Terminal starten

> Anders als beim ursprünglichen Kurskonzept aus den Vorjahren arbeiten wir **ohne WSL** (eone Linux Umgebung für Windows) – Sie nutzen direkt das Terminal Ihres eigenen Betriebssystems.

Je Nach Betriebssystem funktioniert der Zugriff auf die Kommandozeile etwas anders.

### Mac: Terminal

Das Programm **Terminal** ist auf jedem Mac bereits vorinstalliert.

- Klicken Sie oben rechts auf die **Lupe** (Spotlight-Suche) und tippen Sie `Terminal`.
- Oder gehen Sie zu **Programme → Dienstprogramme → Terminal**.

Weiterführende Hilfe (Apple-Webseite):

- [[Was ist Terminal?](https://support.apple.com/de-ch/guide/terminal/trmld4c92d55/2.14/mac/15.0)](https://support.apple.com/de-ch/guide/terminal/trmld4c92d55/2.14/mac/15.0)
- [[Terminal – Benutzerhandbuch](https://support.apple.com/de-ch/guide/terminal/welcome/2.14/mac)](https://support.apple.com/de-ch/guide/terminal/welcome/2.14/mac)

> Für spätere Lektionen praktisch: Software lässt sich auf dem Mac bequem über [[Homebrew](https://brew.sh/es/)](https://brew.sh/es/) installieren.

### Windows: PowerShell

Auch **PowerShell** ist bereits in Windows enthalten – anders als WSL brauchen Sie also **keine zusätzliche Installation**.

- Klicken Sie auf das **Startmenü** und tippen Sie `PowerShell`.
- Öffnen Sie die App **Windows PowerShell**.

Sie erkennen ein erfolgreich geöffnetes Fenster an einem Prompt, der ungefähr so aussieht:

```
PS C:\Users\IhrName>
```

> Alle Befehle in diesem Kurs funktionieren in der PowerShell entweder identisch oder mit einer kleinen, jeweils angegebenen Abweichung zum Mac-Terminal.

---

## Erste Schritte: Dateien erstellen und lesen

Probieren Sie die folgenden Befehle direkt aus, um ein Gefühl für die Kommandozeile zu bekommen.

Damit wir nicht gleich Ihr Home-Verzeichnis mit Testdateien ""vollmüllen"", wechseln wir zuerst an einen Ort, an dem wir die Dateien später leicht wiederfinden – zum Beispiel auf den Desktop: `cd Desktop`

> Was `cd` genau macht und wie Sie sich damit im Dateisystem bewegen, erklären wir gleich im Detail. Für den Moment reicht: Dieser Befehl bringt Sie an einen bestimmten Ort in Ihrem Dateisystem.

**Leere Datei erstellen**


Mac: `touch test.txt`


## Windows `New-Item test.txt`


Lassen Sie sich den Inhalt des Verzeichnisses mit `ls` anzeigen (funktioniert auf Mac und Windows identisch) – die Datei `test.txt` erscheint im aktuellen Verzeichnis.

**Text in die Datei schreiben**

```
echo "Hallo Welt!" > test.txt
```

> Der Befehl `echo` gibt Text aus – hier wird er verwendet, um Text in eine Datei zu schreiben. Existiert die Datei bereits, wird ihr Inhalt überschrieben; existiert sie noch nicht, wird sie neu erstellt. Dieser Befehl funktioniert auf Mac und Windows identisch.

**Dateiinhalt anzeigen**

```
cat test.txt
```

**Eine weitere Zeile anhängen (ohne zu überschreiben)**

```
echo "Noch eine Zeile." >> test.txt
cat test.txt
```

Jetzt sehen Sie beide Zeilen in der Datei.

**Zur Beruhigung:** Öffnen Sie jetzt einmal den Finder (Mac) bzw. Explorer (Windows) und navigieren Sie zum selben Ort. Sie sehen dort `test.txt` genauso liegen. Terminal und Finder/Explorer arbeiten auf demselben Dateisystem – nur mit unterschiedlichen Werkzeugen. Nichts, was Sie im Terminal tun, ist eine "Parallelwelt".

---

## Wo bin ich? Wie bewege ich mich?

Um herauszufinden, in welchem Verzeichnis Sie sich gerade befinden:

```
pwd
```

> `pwd` steht für *print working directory* – funktioniert auf Mac und Windows identisch.

Um das Verzeichnis zu wechseln:

```
cd Dokumente
```

Um eine Ebene nach oben zu wechseln:

```
cd ..
```

> Achtung: Zwischen `cd` und `..` muss ein Leerzeichen stehen.

## Verzeichnisse und Dateien erstellen, kopieren, löschen

| Aufgabe | Mac | Windows (PowerShell) |
| --- | --- | --- |
| Verzeichnis erstellen | `mkdir ordnername` | identisch |
| Kopieren | `cp quelle.txt ziel.txt` | identisch |
| Datei löschen | `rm datei.txt` | identisch |
| Verzeichnis löschen (samt Inhalt) | `rm -r ordnername` | `rm ordnername -Recurse` |

---

## Praktische Übung: „Mein erstes Verzeichnis"

Jetzt sind Sie dran. Arbeiten Sie die folgenden Schritte der Reihe nach ab – nutzen Sie dafür ausschliesslich die Befehle von oben. Wenn Sie nicht mehr wissen, wo Sie sich befinden, hilft jederzeit `pwd`.

1. Erstellen Sie ein Verzeichnis `uebung1`.
2. Wechseln Sie in dieses Verzeichnis.
3. Erstellen Sie eine leere Datei `notizen.txt`.
4. Schreiben Sie den Text `Das ist meine erste Datei` in die Datei (überschreibend).
5. Lassen Sie sich den Inhalt der Datei anzeigen.
6. Hängen Sie eine zweite Zeile `Zweite Zeile` an, ohne die Datei zu überschreiben.
7. Lassen Sie sich den Inhalt erneut anzeigen – beide Zeilen sollten sichtbar sein.
8. Erstellen Sie ein Unterverzeichnis `backup`.
9. Kopieren Sie `notizen.txt` nach `backup/notizen_kopie.txt`.
10. Lassen Sie sich den Inhalt von `uebung1` inklusive Unterverzeichnis anzeigen.
11. Ermitteln Sie den aktuellen vollständigen Pfad.
12. Wechseln Sie eine Ebene nach oben.
13. Löschen Sie das Verzeichnis `uebung1` samt Inhalt.

---

## Praxistipps

> - **Tab-Vervollständigung:** Beginnen Sie einen Datei- oder Ordnernamen zu tippen und drücken Sie `Tab` – das Terminal vervollständigt ihn automatisch. Funktioniert auf Mac und in PowerShell.
> - **Vorherige Befehle wiederholen:** Die Pfeiltaste `↑` ruft den letzten Befehl wieder auf; mit `Strg+R` können Sie Ihren Befehlsverlauf durchsuchen. Beides funktioniert auch in PowerShell.
> - **Wildcards:** Das Sternchen `*` steht für beliebig viele Zeichen, z. B. löscht `rm *.txt` alle `.txt`-Dateien im aktuellen Verzeichnis. Funktioniert auf Mac und in PowerShell identisch. Vorsicht: Es gibt keinen Papierkorb, aus dem gelöschte Dateien wiederhergestellt werden können.
> - **Absolute vs. relative Pfade:** Ein absoluter Pfad beginnt beim Stammverzeichnis (Mac: `/Users/...`, Windows: `C:\...`) und funktioniert von überall aus. Ein relativer Pfad (z. B. `backup/notizen_kopie.txt`) bezieht sich auf das aktuelle Verzeichnis.

---

*Nächste Lektion: [Lektion 2: Kommandozeile und TMX]*