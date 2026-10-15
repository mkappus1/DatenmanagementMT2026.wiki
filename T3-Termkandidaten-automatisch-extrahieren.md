# T3 Termkandidaten automatisch extrahieren

In diesem Teil erstellen Sie aus dem Kardiologietext eine Liste aller Wörter, sortiert nach Häufigkeit, und filtern sie nach Häufigkeit und Wortlänge.

> ⚠️ **Vorab: Das Verfahren ist bewusst einfach.** Es kennt keine Wortarten, keine Bedeutungen und keine Grundformen (*Stenose* und *Stenosen* sind für die Maschine zwei verschiedene Wörter). Das Ziel ist nicht eine perfekte Liste, sondern ein Gefühl dafür, wie man Textdaten auswertet – und wo die Grenzen liegen.

## Überblick: die Pipeline

Alles, was wir in T3 und T4 tun, folgt einem festen Ablauf. Jeder Schritt nimmt das Ergebnis des vorherigen Schritts und verarbeitet es weiter – wie an einem Fliessband:

```
fachtext_de.txt
   │  ① Tokenisieren: ein Wort pro Zeile, alles klein
   ▼
tokens.txt
   │  ② Zählen und nach Häufigkeit sortieren
   ▼
termkandidaten.txt
   │  ③ Nach Häufigkeit und Länge filtern       (T3)
   │  ④ Stoppwörter entfernen                    (T4)
   ▼
termkandidaten_bereinigt.txt
   │  ⑤ Von Hand prüfen
   ▼
Ihre Termliste
```

---

## Vorbereitung

### Arbeitsordner anlegen

Öffnen Sie das Terminal (Mac) bzw. die PowerShell (Windows), legen Sie einen Ordner an und wechseln Sie hinein. Diese Befehle sind auf beiden Systemen gleich:

```
mkdir termex
cd termex
```

### Übungstext herunterladen

**Mac**

```bash
curl -O https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_de.txt
```

**Windows (PowerShell)**

```powershell
curl.exe -O https://raw.githubusercontent.com/mkappus1/datenmanagement-mt-25/refs/heads/main/Lektion4/fachtext_de.txt
```

- `curl` lädt eine Datei aus dem Internet herunter. `-O` (grosses O) speichert sie unter ihrem ursprünglichen Namen.
- **Windows:** Tippen Sie unbedingt `curl.exe` mit Endung. Ohne `.exe` startet PowerShell einen anderen Befehl, der `-O` nicht kennt.

Laden Sie auf dieselbe Weise auch `fachtext_fr.txt` und `fachtext_it.txt` herunter – Sie brauchen sie in T5 (ersetzen Sie in der Adresse einfach `de` durch `fr` bzw. `it`).

**Kontrolle:** Mit `ls` sehen Sie, ob die Dateien im Ordner liegen. Mit `cat fachtext_de.txt` sehen Sie den Inhalt.

> ⚠️ **Windows und Umlaute:** PowerShell liest Textdateien manchmal in der falschen Codierung ein – dann erscheint *Prävention* als *PrÃ¤vention*. Geben Sie deshalb bei **jedem** `Get-Content` und `Select-String` die Option `-Encoding UTF8` an. In allen Befehlen auf dieser Seite ist das bereits erledigt.

---

## Schritt ①: Tokenisieren

### Was passiert hier?

Ein Computer «sieht» in einem Text zunächst nur eine lange Folge von Zeichen. Damit er Wörter zählen kann, müssen wir den Text in einzelne Wörter zerlegen. Diesen Vorgang nennt man **Tokenisierung**, die einzelnen Einheiten **Tokens**.

Wir legen fest: Ein Token ist eine **ununterbrochene Folge von Buchstaben**. Alles andere – Leerzeichen, Satzzeichen, Ziffern, Bindestriche – trennt Tokens voneinander und fällt weg. Ausserdem schreiben wir alles klein, damit *Die* am Satzanfang und *die* im Satz als dasselbe Wort gezählt werden.

### Befehl

**Mac**

```bash
grep -oE '[[:alpha:]]+' fachtext_de.txt | tr '[:upper:]' '[:lower:]' > tokens.txt
```

| Teil | Bedeutung |
|---|---|
| `grep -oE '[[:alpha:]]+'` | Sucht alle Buchstabenfolgen. `[[:alpha:]]` heisst «ein Buchstabe» (auch ä, é, à), `+` heisst «einer oder mehrere». `-o` gibt **nur die Treffer** aus, jeden auf einer eigenen Zeile. `-E` schaltet erweiterte reguläre Ausdrücke ein. |
| `\|` | Die **Pipe** reicht das Ergebnis an den nächsten Befehl weiter. |
| `tr '[:upper:]' '[:lower:]'` | `tr` (*translate*) ersetzt Zeichen: alle Grossbuchstaben durch Kleinbuchstaben. |
| `> tokens.txt` | Schreibt das Endergebnis in die Datei `tokens.txt`. |

**Windows (PowerShell)**

```powershell
Select-String -Path fachtext_de.txt -Pattern '\p{L}+' -AllMatches -Encoding UTF8 |
  ForEach-Object { $_.Matches.Value.ToLower() } |
  Set-Content tokens.txt -Encoding UTF8
```

| Teil | Bedeutung |
|---|---|
| `Select-String … -Pattern '\p{L}+' -AllMatches` | Sucht alle Buchstabenfolgen. `\p{L}` heisst «ein Buchstabe in irgendeiner Sprache», `+` «einer oder mehrere». `-AllMatches` findet alle Treffer pro Zeile, nicht nur den ersten. |
| `ForEach-Object { $_.Matches.Value.ToLower() }` | Nimmt jeden Treffer (`$_.Matches.Value`) und wandelt ihn in Kleinbuchstaben um (`.ToLower()`). |
| `Set-Content tokens.txt` | Schreibt das Ergebnis in die Datei `tokens.txt`. |

> 💡 Der Befehl ist in PowerShell auf mehrere Zeilen verteilt, damit er lesbar bleibt. Endet eine Zeile mit `|`, weiss PowerShell, dass es weitergeht. Sie können den ganzen Block auf einmal einfügen.

### Ergebnis kontrollieren

Lassen Sie sich die Datei anzeigen (`cat tokens.txt`). Sie beginnt so:

```
die
kardiologie
befasst
sich
mit
der
prävention
…
```

Zählen Sie die Tokens:

- Mac: `wc -l tokens.txt`
- Windows: `(Get-Content tokens.txt -Encoding UTF8).Count`

Sie sollten **168** erhalten.

### Denkfragen

<details>
<summary>❓ Was ist aus «Herz-Kreislauf-Systems» und «ACE-Hemmer» geworden?</summary>

Weil der Bindestrich kein Buchstabe ist, wurden die Wörter zerlegt: *herz*, *kreislauf*, *systems* bzw. *ace*, *hemmer*. Für die Terminologie ist das ein Verlust – *Herz-Kreislauf-System* ist ein Term. Man könnte den Bindestrich in das Muster aufnehmen (`[[:alpha:]-]+` bzw. `[\p{L}-]+`), dann bleiben solche Komposita erhalten. Probieren Sie es aus!
</details>

<details>
<summary>❓ Warum ist das Kleinschreiben gerade für Deutsch problematisch?</summary>

Im Deutschen unterscheidet die Grossschreibung oft Wortarten: *Arm* (Körperteil) vs. *arm* (mittellos), *das Laufen* vs. *laufen*. Durch das Kleinschreiben fallen solche Wörter zusammen. Gleichzeitig erkennt man Nomen – und die meisten Terme sind Nomen – nicht mehr an der Grossschreibung.
</details>

> ℹ️ **Für Interessierte:** Im ursprünglichen Kurs wurde für diesen Schritt `tr -sc '[:alpha:]' '\n'` verwendet. Dieser Befehl arbeitet aber auf vielen Systemen Byte für Byte und zerschneidet dabei Wörter mit Umlauten und Akzenten (aus *für* wird *f*). Mit `grep -o` tritt dieses Problem nicht auf, deshalb können Sie jetzt auch mit deutschen, französischen und italienischen Texten arbeiten.

---

## Schritt ②: Zählen und nach Häufigkeit sortieren

### Was passiert hier?

Jetzt zählen wir, wie oft jedes Wort vorkommt, und sortieren die Liste so, dass die häufigsten Wörter oben stehen.

### Befehl

**Mac**

```bash
sort tokens.txt | uniq -c | sort -nr > termkandidaten.txt
```

| Teil | Bedeutung |
|---|---|
| `sort tokens.txt` | Sortiert alle Wörter alphabetisch. Dadurch stehen gleiche Wörter direkt untereinander. |
| `uniq -c` | Fasst **direkt aufeinanderfolgende** gleiche Zeilen zu einer zusammen. `-c` (*count*) schreibt die Anzahl davor. Deshalb muss vorher sortiert werden! |
| `sort -nr` | Sortiert noch einmal, diesmal **n**umerisch (nach der Zahl) und **r**ückwärts (grösste Zahl zuerst). |

**Windows (PowerShell)**

```powershell
Get-Content tokens.txt -Encoding UTF8 |
  Group-Object -NoElement |
  Sort-Object Count -Descending |
  ForEach-Object { "$($_.Count) $($_.Name)" } |
  Set-Content termkandidaten.txt -Encoding UTF8
```

| Teil | Bedeutung |
|---|---|
| `Group-Object -NoElement` | Fasst gleiche Wörter zu Gruppen zusammen und zählt sie (entspricht `sort \| uniq -c`). |
| `Sort-Object Count -Descending` | Sortiert nach der Anzahl, grösste zuerst. |
| `ForEach-Object { "$($_.Count) $($_.Name)" }` | Schreibt jede Gruppe als Zeile «Anzahl Wort», damit die Datei gleich aussieht wie auf dem Mac. |

### Ergebnis kontrollieren

Lassen Sie sich die ersten Zeilen anzeigen:

- Mac: `head termkandidaten.txt`
- Windows: `Get-Content termkandidaten.txt -Encoding UTF8 -TotalCount 10`

```
8 die
8 der
5 und
4 zu
4 von
3 wie
3 oder
3 eine
3 des
2 zur
```

Die Datei hat **129 Zeilen** – so viele verschiedene Wörter enthält der Text.

> ℹ️ Auf dem Mac stehen vor den Zahlen einige Leerzeichen, auf Windows nicht. Auch die Reihenfolge von Wörtern mit gleicher Häufigkeit kann abweichen. Beides spielt für die weiteren Schritte keine Rolle.

### Was sehen wir?

Die häufigsten Wörter sind **keine Terme**, sondern Funktionswörter: Artikel, Konjunktionen, Präpositionen. Das ist in jeder Sprache so. Häufigkeit allein reicht also nicht – wir brauchen Filter.

---

## Schritt ③: Nach Häufigkeit und Wortlänge filtern

### Was passiert hier?

Wir wenden zwei der Kriterien aus T2 an:

- **Häufigkeit:** Ein Wort muss mindestens *n*-mal vorkommen.
- **Wortlänge:** Ein Wort muss länger als *m* Buchstaben sein (Funktionswörter sind meist kurz, Fachwörter oft lang).

### Befehl

Für den Anfang: mindestens **2-mal** und länger als **6 Buchstaben**.

**Mac**

```bash
awk '$1 >= 2 && length($2) > 6' termkandidaten.txt > gefiltert.txt
```

| Teil | Bedeutung |
|---|---|
| `awk '…'` | `awk` liest eine Datei Zeile für Zeile und teilt jede Zeile in Spalten (getrennt durch Leerzeichen). |
| `$1` | Die erste Spalte – bei uns die Häufigkeit. |
| `$2` | Die zweite Spalte – das Wort. `length($2)` ist seine Länge. |
| `>=`, `>`, `&&` | «grösser oder gleich», «grösser als», «und». `awk` gibt nur Zeilen aus, auf die **beide** Bedingungen zutreffen. |

**Windows (PowerShell)**

```powershell
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object { $f = $_.Trim() -split '\s+'; [int]$f[0] -ge 2 -and $f[1].Length -gt 6 } |
  Set-Content gefiltert.txt -Encoding UTF8
```

| Teil | Bedeutung |
|---|---|
| `$_.Trim() -split '\s+'` | Teilt die Zeile an den Leerzeichen: `$f[0]` ist die Zahl, `$f[1]` das Wort. |
| `[int]$f[0] -ge 2` | Die Zahl ist **g**rösser oder **g**leich (*greater or equal*) 2. |
| `$f[1].Length -gt 6` | Das Wort ist länger als (*greater than*) 6 Zeichen. |
| `-and` | Beide Bedingungen müssen zutreffen. |

### Ergebnis – und eine wichtige Erkenntnis

Schauen Sie sich `gefiltert.txt` an. Sie enthält genau **ein** Wort:

```
2 verfahren
```

Und das ist nicht einmal ein Term! Was ist passiert?

Unser Text ist mit 168 Wörtern **sehr kurz**. Fast alle Fachwörter kommen darin nur einmal vor. Ein Häufigkeitsfilter ist bei so kleinen Texten wirkungslos – er wirft die Terme weg und behält ausgerechnet ein Allgemeinwort.

**Merke:** Der Häufigkeitsfilter lohnt sich erst bei **grossen Textmengen** (ab einigen tausend Wörtern), wie in Ihrem Korpus für den Leistungsnachweis. Bei kurzen Texten setzen Sie die Mindesthäufigkeit auf 1 und arbeiten mit den anderen Filtern.

### Zweiter Versuch: nur nach Länge

Probieren Sie es mit Mindesthäufigkeit 1:

- Mac: `awk '$1 >= 1 && length($2) > 6' termkandidaten.txt > gefiltert.txt`
- Windows: im Befehl oben `-ge 2` durch `-ge 1` ersetzen.

Jetzt bleiben **86 Wörter** übrig (auf manchen Macs 87, siehe Hinweis unten) – darunter viele echte Terme (*myokardinfarkt*, *koronarangiographie*, *echokardiographie*), aber auch Allgemeinwörter (*zahlreiche*, *wichtige*, *bedeutung*). Diese bekommen wir in T4 mit einer Stoppwortliste weg.

### Denkfragen

<details>
<summary>❓ Welche echten Terme verliert der Längenfilter?</summary>

Alle Terme mit 6 oder weniger Buchstaben, z. B. *EKG*, *Stent*, *Bypass*, *ACE*, *Herz*. Der Längenfilter ist ein grobes Werkzeug: Er wirft kurze Terme weg und lässt lange Allgemeinwörter durch.
</details>

<details>
<summary>❓ Wie würden Sie die Schwellenwerte bei einem Korpus mit 50 000 Wörtern wählen?</summary>

Es gibt keine allgemein richtige Antwort. Ein guter Ansatz: Mit einem niedrigen Wert beginnen (z. B. Häufigkeit ≥ 3, Länge > 5), die Liste anschauen und die Werte so lange anpassen, bis oben vor allem Terme stehen und unten nicht zu viele Terme verloren gehen. Notieren Sie, welche Werte Sie gewählt haben und warum.
</details>

> ℹ️ **Mac:** Auf manchen macOS-Versionen zählt `length()` ein *ä* oder *é* als zwei Zeichen. Wörter mit Umlauten gelten dann als etwas länger – im Übungstext schlüpft so *fällen* (6 Buchstaben) durch den Filter. Für unseren Zweck ist das vernachlässigbar.

---

## Für Fortgeschrittene: alles in einem Befehl

Weil jeder Schritt das Ergebnis des vorherigen weiterverarbeitet, können Sie die Pipeline auch in einem einzigen Befehl schreiben – ohne Zwischendateien:

**Mac**

```bash
grep -oE '[[:alpha:]]+' fachtext_de.txt | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -nr | awk 'length($2) > 6' > gefiltert.txt
```

Zwischendateien haben aber einen Vorteil: Sie können jeden Schritt einzeln prüfen. Gerade am Anfang empfehlen wir deshalb die Schritt-für-Schritt-Variante.

---

## Wenn etwas nicht klappt

| Problem | Ursache und Lösung |
|---|---|
| `No such file or directory` / `Der Pfad … wurde nicht gefunden` | Sie sind im falschen Ordner oder der Dateiname ist falsch geschrieben. Prüfen Sie mit `pwd` und `ls`. |
| Umlaute erscheinen als `Ã¤`, `Ã¶` (Windows) | Die Option `-Encoding UTF8` fehlt bei `Get-Content` oder `Select-String`. |
| Wörter mit Umlauten sind zerschnitten (Mac) | Ihr Terminal arbeitet nicht mit UTF-8. Geben Sie `locale` ein: Bei `LANG` sollte `UTF-8` stehen. Wenn nicht, tippen Sie vor den Befehlen `export LC_ALL=de_CH.UTF-8`. |
| `curl : A parameter cannot be found that matches parameter name 'O'` (Windows) | Sie haben `curl` statt `curl.exe` getippt. |
| Die Ergebnisdatei ist leer | Ein Befehl in der Pipeline ist fehlgeschlagen. Führen Sie die Schritte einzeln aus und prüfen Sie jede Zwischendatei. |
| PowerShell zeigt `>>` und wartet | Der Befehl ist unvollständig (z. B. fehlt eine schliessende Klammer `}` oder ein Anführungszeichen). Drücken Sie `Ctrl + C` und fügen Sie den Befehl erneut ein. |

---

⬅️ [T2 Woran erkennt man Termkandidaten?](T2-Woran-erkennt-man-Termkandidaten) · ➡️ Weiter zu [T4 Stoppwortlisten](T4-Stoppwortlisten)
