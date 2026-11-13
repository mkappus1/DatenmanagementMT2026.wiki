# Anleitung: Termkandidaten aus dem Korpus extrahieren (Windows PowerShell)

Diese Anleitung gehört zur **Zusatzaufgabe für die Note 6** der Vertiefungsaufgabe. Sie überträgt die Schritte aus der Wiki-Lektion [4.3 Automatische Termkandidaten-Extraktion mit der Kommandozeile](https://github.com/mkappus1/datenmanagement-mt-25/wiki/4.3-Automatische-Termkandidaten%E2%80%90Extraktion-mit-der-Kommandozeile) aus dem alten Kurs auf die Windows PowerShell und auf euer eigenes, bereinigtes deutsches Korpus.

Wenn ihr die Selbststudiumseinheiten T3 und T4 schon durchgearbeitet habt, kennt ihr die Schritte bereits. Die Befehle hier sind an **grosse Textmengen** angepasst. Die Varianten aus T3 funktionieren zwar auch, werden bei einem Korpus mit 20'000 Zeilen in der Windows PowerShell aber sehr langsam.

> **Warum sind die PowerShell-Befehle so viel länger als auf dem Mac?**  
> In der Wiki-Lektion sind die Befehle kurz, zum Beispiel `sort tokens.txt | uniq -c | sort -nr`. Die Befehle in dieser Anleitung sehen dagegen deutlich komplizierter aus. Die Wiki-Lektion stammt aus dem Vorgängerkurs. Dort haben alle mit Unix-Befehlen gearbeitet, auf dem Mac im Terminal und unter Windows mit WSL (Windows-Subsystem für Linux, eine Linux-Umgebung innerhalb von Windows). Wir verzichten auf WSL, weil die Installation aufwendig und fehleranfällig ist. Unter Windows arbeitet ihr deshalb direkt mit der PowerShell. Die beiden Umgebungen gehen unterschiedlich an Textverarbeitung heran:

- **Unix (Mac, Linux, WSL)** hat für die Textverarbeitung viele kleine Spezialwerkzeuge. Jedes kann genau eine Sache: `tr` ersetzt Zeichen, `sort` sortiert, `uniq -c` zählt gleiche Zeilen, `awk` filtert Spalten. Diese Werkzeuge werden mit `|` aneinandergereiht wie Stationen an einem Fliessband.
- **PowerShell** wurde für die Verwaltung von Windows-Computern entwickelt, nicht speziell für Text. Sie arbeitet mit sogenannten *Objekten* statt mit reinen Textzeilen und hat weniger fertige Spezialbefehle. Was unter Unix ein einzelnes Werkzeug erledigt, muss man in der PowerShell deshalb oft selbst ausformulieren. Ein Beispiel: Zum Zählen der Wörter legt man ausdrücklich eine Strichliste an, und danach muss man das Ergebnis selbst wieder in das Format «Anzahl Wort» bringen.

> Dazu kommt, dass die Befehle hier für grosse Korpora angepasst sind. Die kürzeren PowerShell-Varianten aus T3/T4 funktionieren zwar auch, werden aber bei mehreren zehntausend Zeilen sehr langsam.

> Für euch heisst das: Lasst euch von der Länge nicht abschrecken. Die **Schritte** und die **Ergebnisse** sind auf beiden Systemen genau dieselben. Nur der Weg dorthin ist in der PowerShell etwas umständlicher formuliert.

## Worum es hier geht – und worum nicht

**Ihr müsst die PowerShell-Befehle nicht im Detail verstehen.** Ihr könnt sie kopieren, einfügen und ausführen. Die Tabellen mit den Erklärungen zu den einzelnen Befehlsteilen sind ein Angebot für Interessierte. Ihr müsst sie nicht durcharbeiten.

Wichtig ist etwas anderes: Ihr sollt verstehen, **was in jedem Schritt mit dem Text passiert** und **was das mit dem Erkennen von Terminologie zu tun hat**. Jeder Schritt setzt eine Annahme darüber um, woran man Termini erkennt:

| Schritt                        | Annahme dahinter                                                                                              | Wo sie nicht greift                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ① Tokenisieren                 | Ein Terminus ist ein Wort, also eine Folge von Buchstaben zwischen Leerzeichen und Satzzeichen.               | Mehrwortbenennungen (*elektronische Signatur*) werden zerlegt, Bindestrich-Komposita ebenfalls.                                         |
| ② Zählen                       | Was in einem Fachtext häufig vorkommt, ist für das Fachgebiet wichtig.                                        | Die häufigsten Wörter sind Funktionswörter (*der*, *und*). Flexionsformen (*Vertrag*, *Vertrages*, *Verträge*) werden getrennt gezählt. |
| ③ Häufigkeit und Länge filtern | Termini kommen mehrfach vor, und Fachwörter sind im Deutschen oft lange Komposita.                            | Kurze Termini (*Zoll*, *Frist*, *MwSt*) fallen weg, lange Allgemeinwörter (*insbesondere*) bleiben drin.                                |
| ④ Stoppwortliste               | Manche Wörter sind sicher keine Termini und können gezielt ausgeschlossen werden.                             | Was ein Stoppwort ist, hängt vom Fachgebiet ab: *Verfahren* ist im Verwaltungsrecht ein Terminus, in der Medizin eher nicht.            |
| ⑤ Von Hand prüfen              | Die Maschine liefert nur **Kandidaten**. Ob ein Wort ein Terminus ist, entscheidet ein Mensch mit Fachwissen. | –                                                                                                                                       |

Achtet beim Arbeiten deshalb vor allem auf die **Ergebnisse** der einzelnen Schritte: Was ist nach diesem Schritt in der Liste, was ist herausgefallen, und warum? Genau diese Beobachtungen braucht ihr für die Auswertung und die Reflexion. Wie gut hat das Verfahren funktioniert, wo liegen seine Grenzen, und wie könnte man es verbessern?

> 💡 Ihr werdet merken: Mit wenigen, sehr einfachen Annahmen kommt man schon erstaunlich weit. Ebenso schnell sieht man aber, wo rein statistische Verfahren an ihre Grenzen stossen. Professionelle Extraktionswerkzeuge setzen genau dort an, zum Beispiel mit Grundformen (Lemmatisierung), Wortarten oder dem Vergleich mit einem allgemeinsprachlichen Referenzkorpus.

## Überblick

```
euer bereinigtes deutsches Korpus
   │  ① Tokenisieren: ein Wort pro Zeile, alles klein
   ▼
tokens.txt
   │  ② Zählen und nach Häufigkeit sortieren
   ▼
termkandidaten.txt
   │  ③ Nach Häufigkeit und Länge filtern
   │  ④ Stoppwörter entfernen
   ▼
termkandidaten_final.txt
   │  ⑤ Die 30 häufigsten auswählen und von Hand prüfen
   │  ⑥ Entsprechungen in der zweiten Sprache suchen
   ▼
eure bewertete Termkandidatenliste
```

| Schritt             | Unix (Wiki 4.3, Mac)                                     | PowerShell (diese Anleitung)                   |
| ------------------- | -------------------------------------------------------- | ---------------------------------------------- |
| ① Tokenisieren      | `tr -sc '[:alpha:]' '\n'` + `tr '[:upper:]' '[:lower:]'` | `[regex]::Matches(…, '\p{L}+')` + `.ToLower()` |
| ② Zählen, sortieren | `sort \| uniq -c \| sort -nr`                            | Strichliste (Hashtable) + `Sort-Object`        |
| ③ Filtern           | `awk '$1 > 2 && length($2) > 6'`                         | `Where-Object { … -ge … -and ….Length -ge … }` |
| ④ Stoppwörter       | `grep -v -w -F -f stopwords.txt`                         | `Where-Object { … -notin $stop }`              |

---

## Vorbereitung

### Arbeitsordner

Arbeitet am besten in einem eigenen Unterordner, damit die vielen Zwischendateien nicht zwischen euren Korpusdateien liegen. Kopiert eure **bereinigte deutsche Korpusdatei** dorthin:

```powershell
mkdir termex
copy DGT_bereinigt.de termex\
cd termex
ls
```

Ersetzt `DGT_bereinigt.de` durch den Namen eurer Datei.

### Dateiname und Einstellungen festlegen

```powershell
$korpus_de     = 'DGT_bereinigt.de'
$min_anzahl    = 5
$min_laenge    = 10
```

- `$korpus_de` ist eure deutsche Korpusdatei.
- `$min_anzahl` und `$min_laenge` sind die Schwellenwerte für Schritt ③: Ein Wort muss mindestens 5-mal vorkommen und mindestens 10 Buchstaben lang sein. Diese Werte könnt ihr später anpassen. **Notiert, mit welchen Werten ihr gearbeitet habt** (das verlangt die Aufgabe).

> ⚠️ **Variablen gelten nur, solange das PowerShell-Fenster offen ist.** Wenn ihr es schliesst, führt diese drei Zeilen später einfach noch einmal aus.

> ⚠️ **Umlaute:** Gebt bei **jedem** `Get-Content` die Option `-Encoding UTF8` an, sonst wird aus *Prüfung* ein *PrÃ¼fung*. In allen Befehlen hier ist das bereits erledigt.

---

## Schritt ①: Tokenisieren

Der Text wird in einzelne Wörter zerlegt. Ein Token ist eine ununterbrochene Folge von Buchstaben. Alles andere (Leerzeichen, Satzzeichen, Ziffern, Bindestriche) trennt die Wörter und fällt weg. Ausserdem wird alles kleingeschrieben.

```powershell
$text = Get-Content $korpus_de -Raw -Encoding UTF8
$tokens = foreach ($treffer in [regex]::Matches($text.ToLower(), '\p{L}+')) { $treffer.Value }
$tokens | Set-Content tokens.txt -Encoding UTF8
"Anzahl Tokens: $($tokens.Count)"
```

| Teil                             | Bedeutung                                                                                                                                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Get-Content … -Raw`             | Liest die ganze Datei als **einen** langen Text ein (statt Zeile für Zeile). Das ist bei grossen Dateien deutlich schneller.                                                                         |
| `$text.ToLower()`                | Wandelt den ganzen Text in Kleinbuchstaben um.                                                                                                                                                       |
| `[regex]::Matches(…, '\p{L}+')`  | Findet alle Buchstabenfolgen. `\p{L}` heisst «ein Buchstabe in irgendeiner Sprache» (auch ä, é, ß), `+` heisst «einer oder mehrere». Dieser reguläre Ausdruck entspricht `[[:alpha:]]+` auf dem Mac. |
| `foreach (…) { $treffer.Value }` | Nimmt von jedem Treffer das gefundene Wort.                                                                                                                                                          |
| `Set-Content tokens.txt`         | Schreibt alle Wörter in die Datei `tokens.txt`, eines pro Zeile.                                                                                                                                     |

Schaut euch den Anfang der Datei an:

```powershell
Get-Content tokens.txt -Encoding UTF8 -TotalCount 20
```

### Variante: Bindestrich-Komposita behalten

Mit dem Muster oben wird aus *EU-Mitgliedstaat* zwei Tokens: *eu* und *mitgliedstaat*. Wenn ihr Bindestrich-Komposita zusammenhalten wollt, nehmt den Bindestrich ins Muster auf:

```powershell
$tokens = foreach ($treffer in [regex]::Matches($text.ToLower(), '\p{L}+(-\p{L}+)*')) { $treffer.Value }
$tokens | Set-Content tokens.txt -Encoding UTF8
```

`(-\p{L}+)*` heisst: «danach beliebig oft ein Bindestrich, gefolgt von Buchstaben». Probiert beide Varianten aus und vergleicht die Ergebnisse. Das ist ein guter Punkt für eure Reflexion.

---

## Schritt ②: Zählen und nach Häufigkeit sortieren

```powershell
$zaehler = @{}
foreach ($wort in $tokens) { $zaehler[$wort]++ }

$zaehler.GetEnumerator() |
  Sort-Object Value -Descending |
  ForEach-Object { "$($_.Value) $($_.Key)" } |
  Set-Content termkandidaten.txt -Encoding UTF8

"Verschiedene Wörter: $($zaehler.Count)"
Get-Content termkandidaten.txt -Encoding UTF8 -TotalCount 20
```

| Teil                                               | Bedeutung                                                                                       |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `$zaehler = @{}`                                   | Legt eine leere **Strichliste** an (eine *Hashtable*).                                          |
| `foreach ($wort in $tokens) { $zaehler[$wort]++ }` | Geht alle Tokens durch und macht bei jedem Wort einen Strich. Das entspricht `sort \| uniq -c`. |
| `Sort-Object Value -Descending`                    | Sortiert nach der Anzahl Striche, die grösste zuerst. Das entspricht `sort -nr`.                |
| `ForEach-Object { "$($_.Value) $($_.Key)" }`       | Schreibt jede Zeile im Format «Anzahl Wort», also genau so wie in der Wiki-Lektion.             |

Ganz oben in `termkandidaten.txt` stehen Funktionswörter wie *der*, *die*, *und*. Häufigkeit allein reicht also nicht. Deshalb brauchen wir Filter.

> 💡 Die Variable `$tokens` aus Schritt ① muss noch vorhanden sein. Wenn ihr das Fenster zwischendurch geschlossen habt, lest die Tokens zuerst wieder ein: `$tokens = Get-Content tokens.txt -Encoding UTF8`

---

## Schritt ③: Nach Häufigkeit und Wortlänge filtern

```powershell
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object {
    $teile = $_ -split ' '
    [int]$teile[0] -ge $min_anzahl -and $teile[1].Length -ge $min_laenge
  } |
  Set-Content gefiltert.txt -Encoding UTF8

"Verbleibende Kandidaten: $((Get-Content gefiltert.txt -Encoding UTF8).Count)"
Get-Content gefiltert.txt -Encoding UTF8 -TotalCount 30
```

| Teil                               | Bedeutung                                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `$_ -split ' '`                    | Teilt jede Zeile am Leerzeichen: `$teile[0]` ist die Anzahl, `$teile[1]` das Wort. Das entspricht `$1` und `$2` bei `awk`. |
| `[int]$teile[0] -ge $min_anzahl`   | Die Anzahl ist **g**rösser oder **g**leich (*greater or equal*) der Mindestanzahl.                                         |
| `$teile[1].Length -ge $min_laenge` | Das Wort hat mindestens so viele Buchstaben wie die Mindestlänge.                                                          |
| `-and`                             | Beide Bedingungen müssen zutreffen.                                                                                        |

> ℹ️ In der Wiki-Lektion steht `awk '$1 > 2 && length($2) > 6'`, also «grösser als». Hier verwenden wir «grösser oder gleich» (`-ge`), weil sich «mindestens 5 Vorkommen, mindestens 10 Zeichen» so direkt übertragen lässt. Wer lieber mit «grösser als» arbeitet, schreibt `-gt` statt `-ge`.

### Schwellenwerte ausprobieren

Ändert die Werte und führt Schritt ③ noch einmal aus, zum Beispiel:

```powershell
$min_anzahl = 3
$min_laenge = 8
```

Schaut euch jeweils die Liste an: Stehen oben vor allem Termini? Fallen zu viele echte Termini weg? Notiert, welche Werte ihr am Ende gewählt habt und warum.

---

## Schritt ④: Stoppwörter entfernen

Der Längenfilter allein ist grob: Er lässt lange Allgemeinwörter durch (*insbesondere*, *gegebenenfalls*, *entsprechend*). Mit einer Stoppwortliste entfernt ihr solche Wörter gezielt (vgl. Wiki-Lektion 4.4 bzw. T4).

### Fertige Stoppwortliste herunterladen

```powershell
curl.exe -O https://raw.githubusercontent.com/stopwords-iso/stopwords-de/master/stopwords-de.txt
```

> ⚠️ Tippt unbedingt `curl.exe` mit Endung. Ohne `.exe` startet PowerShell einen anderen Befehl, der `-O` nicht kennt.

### Eigene Stoppwortliste anlegen

Legt eine eigene Liste für die Allgemeinwörter **eures Fachgebiets** an:

```powershell
code stopwords.txt
```

Tragt dort Wörter ein, die in `gefiltert.txt` stehen, aber sicher keine Termini sind. Formatregeln: ein Wort pro Zeile, alles kleingeschrieben, keine Zahlen, keine Leerzeilen. Speichert die Datei.

> 💡 Habt ihr VS Code nicht? Dann öffnet die Datei mit `notepad stopwords.txt` und speichert sie mit der Codierung **UTF-8**.

### Beide Listen anwenden

```powershell
$stop = Get-Content stopwords.txt, stopwords-de.txt -Encoding UTF8

Get-Content gefiltert.txt -Encoding UTF8 |
  Where-Object { ($_ -split ' ')[1] -notin $stop } |
  Set-Content termkandidaten_final.txt -Encoding UTF8

"Verbleibende Kandidaten: $((Get-Content termkandidaten_final.txt -Encoding UTF8).Count)"
Get-Content termkandidaten_final.txt -Encoding UTF8 -TotalCount 30
```

| Teil                                                    | Bedeutung                                                            |
| ------------------------------------------------------- | -------------------------------------------------------------------- |
| `$stop = Get-Content stopwords.txt, stopwords-de.txt …` | Liest beide Stoppwortlisten in die Variable `$stop`.                 |
| `($_ -split ' ')[1]`                                    | Das Wort in der aktuellen Zeile (ohne die Zahl).                     |
| `-notin $stop`                                          | Behält nur Zeilen, deren Wort **nicht** in der Stoppwortliste steht. |

Seht euch die Liste an, ergänzt eure eigene Stoppwortliste und wiederholt diesen Schritt, bis ihr zufrieden seid. In der Regel braucht es zwei oder drei Runden.

---

## Schritt ⑤: Die 30 häufigsten Kandidaten auswählen

```powershell
Get-Content termkandidaten_final.txt -Encoding UTF8 -TotalCount 30 |
  ForEach-Object { $teile = $_ -split ' '; "$($teile[1])`t$($teile[0])`t" } |
  Set-Content top30.txt -Encoding UTF8
```

Die Datei `top30.txt` enthält pro Zeile das Wort, die Häufigkeit und eine leere Spalte, jeweils durch Tabulatoren getrennt. Öffnet sie in Excel (Datei → Öffnen → Textdatei, Trennzeichen **Tabstopp**, Dateiursprung **UTF-8**) und tragt in der dritten Spalte eure Bewertung ein: **Terminus** oder **kein Terminus**.

Den **Anteil echter Termini** berechnet ihr dann so: Anzahl «Terminus» ÷ 30 × 100.

---

## Schritt ⑥: Entsprechungen in der zweiten Sprache finden

Für zehn echte Termini sollt ihr die Entsprechung in eurer zweiten Sprache suchen. Weil Zeile *n* der deutschen Datei zu Zeile *n* der anderen Datei gehört, könnt ihr euch zu jedem deutschen Treffer direkt die Übersetzung anzeigen lassen.

Kopiert dafür auch die bereinigte Datei der zweiten Sprache in den Ordner `termex` und legt fest:

```powershell
$korpus_xx = 'DGT_bereinigt.it'
$de = Get-Content $korpus_de -Encoding UTF8
$xx = Get-Content $korpus_xx -Encoding UTF8
```

### Segmente mit einem Terminus anzeigen

```powershell
$term = 'mitgliedstaaten'
$zeilen = for ($i = 0; $i -lt $de.Count; $i++) { if ($de[$i] -match $term) { $i } }
"Segmente mit '$term': $(@($zeilen).Count)"
$zeilen | Select-Object -First 10 |
  ForEach-Object { "Zeile $($_ + 1)"; "  DE: $($de[$_])"; "  XX: $($xx[$_])"; '' }
```

| Teil                      | Bedeutung                                                                                                                                                                                             |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$term = '…'`             | Der Terminus, den ihr sucht. Für jeden neuen Terminus ändert ihr nur diese Zeile und führt den Block erneut aus.                                                                                      |
| `-match $term`            | Prüft, ob der Terminus in der Zeile vorkommt. Gross-/Kleinschreibung spielt dabei keine Rolle. Weil `-match` auch Wortteile findet, erwischt *vertrag* auch *Vertrages*, *Verträge* allerdings nicht. |
| `Select-Object -First 10` | Zeigt nur die ersten 10 Treffer an.                                                                                                                                                                   |

Lest die Übersetzungen und notiert, mit welcher Benennung der Terminus übersetzt wird.

### Wie einheitlich wird übersetzt?

Wenn ihr eine Übersetzung gefunden habt, könnt ihr zählen, in wie vielen der Segmente sie tatsächlich vorkommt:

```powershell
$uebersetzung = 'stati membri'
$mit = @($zeilen | Where-Object { $xx[$_] -match $uebersetzung }).Count
"$mit von $(@($zeilen).Count) Segmenten enthalten '$uebersetzung'"
```

Die Segmente, in denen die Übersetzung **nicht** vorkommt, sind besonders interessant: Wurde dort anders übersetzt, umschrieben oder ein Pronomen verwendet?

```powershell
$zeilen | Where-Object { $xx[$_] -notmatch $uebersetzung } | Select-Object -First 10 |
  ForEach-Object { "Zeile $($_ + 1)"; "  DE: $($de[$_])"; "  XX: $($xx[$_])"; '' }
```

**Bei Variante C** (zwei Korpora) führt ihr Schritt ① bis ⑤ für jedes Korpus einzeln durch und vergleicht die beiden Kandidatenlisten.

---

## Werkzeuge und Einstellungen dokumentieren

Haltet für eure Abgabe fest, wie ihr gearbeitet habt, zum Beispiel so:

| Einstellung                                       | Wert                                                                                |
| ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Korpus                                            | DGT_bereinigt.de (nach Bereinigung, ohne Doubletten)                                |
| Werkzeug                                          | Windows PowerShell, Befehle nach dieser Anleitung                                   |
| Tokenisierung                                     | Buchstabenfolgen (`\p{L}+`), alles kleingeschrieben, Bindestrich-Komposita getrennt |
| Anzahl Tokens / verschiedene Wörter               | … / …                                                                               |
| Mindesthäufigkeit                                 | 5                                                                                   |
| Mindestlänge                                      | 10 Zeichen                                                                          |
| Stoppwortlisten                                   | stopwords-iso (Deutsch) + eigene Liste mit … Wörtern                                |
| Anteil Termini unter den 30 häufigsten Kandidaten | … %                                                                                 |

---

## Wenn etwas nicht klappt

| Problem                                                              | Ursache und Lösung                                                                                                                                                      |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Der Pfad … wurde nicht gefunden` / `Cannot find path`               | Ihr seid im falschen Ordner, oder der Dateiname ist falsch geschrieben. Prüft mit `pwd` und `ls`.                                                                       |
| Umlaute erscheinen als `Ã¤`, `Ã¶`                                    | Bei `Get-Content` fehlt `-Encoding UTF8`.                                                                                                                               |
| `termkandidaten.txt` ist leer oder Schritt ② meldet 0 Wörter         | Die Variable `$tokens` ist leer, meist weil das Fenster zwischendurch geschlossen wurde. Lest die Tokens mit `$tokens = Get-Content tokens.txt -Encoding UTF8` neu ein. |
| Schritt ③ liefert eine leere Datei                                   | Die Schwellenwerte sind zu hoch, oder `$min_anzahl` / `$min_laenge` sind nicht gesetzt. Prüft mit `$min_anzahl` und `$min_laenge`, welche Werte gerade gelten.          |
| Die Stoppwortliste wirkt nicht                                       | Eure eigene Liste enthält Grossbuchstaben oder Leerzeichen am Zeilenende, oder sie wurde nicht als UTF-8 gespeichert (dann werden Wörter mit Umlauten nicht erkannt).   |
| `curl : A parameter cannot be found that matches parameter name 'O'` | Ihr habt `curl` statt `curl.exe` getippt.                                                                                                                               |
| PowerShell zeigt `>>` und wartet                                     | Der Befehl ist unvollständig, zum Beispiel fehlt eine schliessende Klammer `}`. Drückt `Ctrl + C` und fügt den ganzen Block noch einmal ein.                            |
| Ein Schritt dauert sehr lange                                        | Bei mehreren 100'000 Zeilen kann Schritt ① oder ② ein bis zwei Minuten dauern. Wartet, bis die Eingabeaufforderung `PS C:\…>` wieder erscheint.                         |
