# Anleitung: Doubletten im Korpus entfernen (Windows PowerShell)

Diese Anleitung gehört zur Vertiefungsaufgabe «Ein Korpus prüfen und bereinigen». Sie zeigt, wie ihr mit der Windows PowerShell doppelte Segmente aus eurem Korpus entfernt, ohne die Parallelität der beiden Sprachdateien zu zerstören.

> 💡 **Ihr arbeitet mit einem einsprachigen Korpus** (nur eine Textdatei)? Dann lest «Worum geht es?» und die «Vorbereitung» und springt danach direkt zum Abschnitt [Variante: einsprachiges Korpus](#variante-einsprachiges-korpus).

## Worum geht es?

Viele Korpora enthalten dieselben Segmente mehrfach, zum Beispiel Überschriften wie «Artikel 1», Standardformeln oder ganze Abschnitte, die in mehreren Dokumenten vorkommen. Für ein Translation Memory sind solche Doubletten überflüssig. Sie blähen das Korpus auf und verfälschen Häufigkeiten, also auch eure Termkandidatenliste.

> ⚠️ **Die wichtigste Regel: immer paarweise arbeiten.**
> Euer Korpus besteht aus zwei Dateien. Zeile 17 der deutschen Datei gehört zu Zeile 17 der anderen Datei. Wenn ihr Doubletten nur in einer Datei entfernt, verschieben sich alle folgenden Zeilen und nichts passt mehr zusammen.
> 
> Als Doublette gilt deshalb nur ein **Segmentpaar**, bei dem **beide** Seiten identisch sind. Wenn derselbe deutsche Satz zweimal vorkommt, aber unterschiedlich übersetzt ist, ist das keine Doublette. Es ist ein Konsistenzproblem (siehe Teil 2 der Aufgabe und den Zusatz am Ende dieser Anleitung).

### Warum nicht einfach `Sort-Object -Unique`?

Im Netz findet ihr oft den Tipp `Get-Content datei.txt | Sort-Object -Unique`. Für ein Parallelkorpus ist das ungeeignet:

- Der Befehl bearbeitet nur **eine** Datei und zerstört damit die Parallelität.
- Er **sortiert** die Zeilen alphabetisch, die ursprüngliche Reihenfolge geht verloren.
- Er unterscheidet **nicht** zwischen Gross- und Kleinschreibung: «Die Kommission prüft.» und «die Kommission prüft.» gelten als gleich, und eine der beiden Zeilen verschwindet.

Die folgenden Befehle vermeiden alle drei Probleme.

### Wann im Arbeitsablauf?

Wir empfehlen zwei Durchgänge:

1. **Zu Beginn (Teil 2) nur zählen:** Wie viele Doubletten gibt es? Das ist ein Befund für eure Problemliste.
2. **Am Ende der Bereinigung (Teil 3) entfernen:** Eure Regex-Ersetzungen können nämlich neue Doubletten erzeugen. Wenn ihr zum Beispiel «ß» durch «ss» ersetzt, sind «Maßnahmen» und «Massnahmen» danach identisch.

---

## Vorbereitung

### PowerShell im richtigen Ordner öffnen

Öffnet die PowerShell und wechselt in den Ordner mit euren Korpusdateien, zum Beispiel:

```powershell
cd C:\Users\euername\Documents\korpus
ls
```

Mit `ls` prüft ihr, ob die beiden Sprachdateien im Ordner liegen.

> 💡 Schneller geht es so: Öffnet den Ordner im Explorer, klickt mit gedrückter **Shift-Taste** mit der rechten Maustaste in einen leeren Bereich und wählt **«PowerShell-Fenster hier öffnen»** bzw. **«Im Terminal öffnen»**.

### Dateinamen festlegen

Damit ihr die Dateinamen nicht in jedem Befehl neu tippen müsst, speichert ihr sie in zwei **Variablen**. Eine Variable ist ein Behälter, in dem PowerShell etwas für spätere Befehle aufbewahrt. Variablen beginnen immer mit `$`.

Ersetzt die Beispielnamen durch eure eigenen Dateinamen:

```powershell
$datei_de = 'DGT.de-it.de'
$datei_xx = 'DGT.de-it.it'
```

`$datei_xx` steht für eure zweite Sprache (en, fr, it …).

> ⚠️ **Variablen gelten nur, solange das PowerShell-Fenster offen ist.** Wenn ihr das Fenster schliesst und später weiterarbeitet, müsst ihr die Vorbereitung und Schritt 1 noch einmal ausführen.

---

## Schritt 1: Dateien einlesen und Zeilenzahl prüfen

```powershell
$de = Get-Content $datei_de -Encoding UTF8
$xx = Get-Content $datei_xx -Encoding UTF8
"Deutsch:  $($de.Count) Zeilen"
"Sprache 2: $($xx.Count) Zeilen"
```

| Teil                           | Bedeutung                                                                                                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `Get-Content … -Encoding UTF8` | Liest die Datei Zeile für Zeile ein. `-Encoding UTF8` sorgt dafür, dass Umlaute und Akzente richtig gelesen werden.                       |
| `$de = …`                      | Speichert alle Zeilen in der Variable `$de`. `$de[0]` ist die erste Zeile, `$de[16]` die siebzehnte (PowerShell beginnt bei 0 zu zählen). |
| `$de.Count`                    | Die Anzahl Zeilen.                                                                                                                        |

**Beide Zahlen müssen gleich sein.** Wenn nicht, stimmt mit eurem Korpus schon etwas nicht. Arbeitet dann nicht weiter, sondern prüft zuerst, wo die Dateien auseinanderlaufen, oder meldet euch bei uns.

---

## Schritt 2: Doubletten zählen und anschauen

Dieser Schritt verändert nichts. Er liefert euch die Zahlen für die Problemliste und das Bereinigungsprotokoll.

```powershell
$zaehler = New-Object System.Collections.Hashtable
for ($i = 0; $i -lt $de.Count; $i++) {
    $zaehler[$de[$i] + ' ||| ' + $xx[$i]]++
}
$doubletten = $zaehler.GetEnumerator() | Where-Object { $_.Value -gt 1 }
"Segmentpaare, die mehrfach vorkommen: $(@($doubletten).Count)"
"Zeilen, die beim Entfernen wegfallen: $(($doubletten | Measure-Object Value -Sum).Sum - @($doubletten).Count)"
```

**Was passiert hier?** PowerShell führt eine Art Strichliste:

| Teil                                         | Bedeutung                                                                                                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `New-Object System.Collections.Hashtable`    | Legt eine leere Strichliste an (eine *Hashtable*). Diese Form unterscheidet Gross- und Kleinschreibung. Die kürzere Schreibweise `@{}` würde das **nicht** tun. |
| `for ($i = 0; $i -lt $de.Count; $i++) { … }` | Eine **Schleife**: Sie geht alle Zeilennummern von 0 bis zur letzten durch.                                                                                     |
| `$de[$i] + ' \|\|\| ' + $xx[$i]`             | Klebt die deutsche Zeile und die Zeile der zweiten Sprache zu einem Paar zusammen, getrennt durch `\|\|\|`.                                                     |
| `$zaehler[…]++`                              | Macht in der Strichliste einen Strich beim entsprechenden Paar.                                                                                                 |
| `Where-Object { $_.Value -gt 1 }`            | Behält nur die Paare mit mehr als einem Strich, also die Doubletten.                                                                                            |

### Die häufigsten Doubletten anzeigen

```powershell
$doubletten | Sort-Object Value -Descending | Select-Object -First 20 |
  ForEach-Object { "$($_.Value)x  $($_.Key)" }
```

Beispiel für eine mögliche Ausgabe:

```
211x  Artikel 1 ||| Articolo 1
109x   |||
 99x  Die Kommission prüft. ||| La Commissione esamina.
```

Die Zeile mit `109x   |||` sind **leere Segmentpaare**. Wie ihr diese gleich mitentfernen könnt, steht unten unter «Variante».

Wenn ihr die ganze Liste in einer Datei haben wollt (zum Beispiel für die Präsentation):

```powershell
$doubletten | Sort-Object Value -Descending |
  ForEach-Object { "$($_.Value)`t$($_.Key)" } |
  Set-Content doubletten_liste.txt -Encoding UTF8
```

`` `t `` ist ein Tabulator. Ihr könnt die Datei deshalb auch in Excel öffnen.

---

## Schritt 3: Doubletten entfernen

Jetzt schreiben wir zwei **neue** Dateien. Von jedem Segmentpaar bleibt das **erste** Vorkommen erhalten, alle weiteren werden weggelassen. Die Reihenfolge bleibt unverändert, und die Originaldateien werden nicht angetastet.

```powershell
$gesehen = New-Object 'System.Collections.Generic.HashSet[string]'
$de_neu  = New-Object 'System.Collections.Generic.List[string]'
$xx_neu  = New-Object 'System.Collections.Generic.List[string]'

for ($i = 0; $i -lt $de.Count; $i++) {
    if ($gesehen.Add($de[$i] + ' ||| ' + $xx[$i])) {
        $de_neu.Add($de[$i])
        $xx_neu.Add($xx[$i])
    }
}

$de_neu | Set-Content ($datei_de + '.ohne_doubletten') -Encoding UTF8
$xx_neu | Set-Content ($datei_xx + '.ohne_doubletten') -Encoding UTF8
"Entfernt: $($de.Count - $de_neu.Count) Segmentpaare"
```

| Teil                                   | Bedeutung                                                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HashSet[string]`                      | Eine Liste der Paare, die wir schon gesehen haben. Ein *HashSet* nimmt jeden Eintrag nur einmal auf und unterscheidet Gross- und Kleinschreibung. |
| `$gesehen.Add(…)`                      | Versucht, das Paar in die Liste aufzunehmen. Das Ergebnis ist **wahr**, wenn das Paar neu ist, und **falsch**, wenn es schon drin war.            |
| `if (…) { … }`                         | Nur wenn das Paar neu ist, werden die beiden Zeilen in die neuen Listen `$de_neu` und `$xx_neu` übernommen.                                       |
| `Set-Content (… + '.ohne_doubletten')` | Schreibt die neuen Listen in Dateien. Aus `DGT.de-it.de` wird `DGT.de-it.de.ohne_doubletten`.                                                     |

> 💡 Die Zahl bei «Entfernt» muss mit der Zahl «Zeilen, die beim Entfernen wegfallen» aus Schritt 2 übereinstimmen.

---

## Schritt 4: Ergebnis kontrollieren

```powershell
(Get-Content ($datei_de + '.ohne_doubletten') -Encoding UTF8).Count
(Get-Content ($datei_xx + '.ohne_doubletten') -Encoding UTF8).Count
```

Beide Zahlen müssen wieder **gleich** sein.

Prüft zusätzlich eine Stichprobe von Hand: Lasst euch die ersten 10 Zeilen beider neuen Dateien nebeneinander anzeigen:

```powershell
$a = Get-Content ($datei_de + '.ohne_doubletten') -Encoding UTF8 -TotalCount 10
$b = Get-Content ($datei_xx + '.ohne_doubletten') -Encoding UTF8 -TotalCount 10
for ($i = 0; $i -lt 10; $i++) { "$($i+1)  $($a[$i])"; "   $($b[$i])"; '' }
```

Passt jede Übersetzung zu ihrem Ausgangssatz? Dann ist alles in Ordnung.

Wenn ihr mit den neuen Dateien weiterarbeiten wollt (zum Beispiel mit `regex_suche.py`), könnt ihr sie in Moses-üblicher Form umbenennen, etwa in `DGT_bereinigt.de` und `DGT_bereinigt.it`.

---

## Variante: leere Segmente gleich mitentfernen

Leere Segmentpaare (oder Paare, bei denen eine Seite leer ist) sind für ein Translation Memory wertlos. Wenn ihr sie im selben Durchgang entfernen wollt, ersetzt die `if`-Zeile in Schritt 3 durch diese:

```powershell
    if ($de[$i].Trim() -ne '' -and $xx[$i].Trim() -ne '' -and $gesehen.Add($de[$i] + ' ||| ' + $xx[$i])) {
```

`.Trim()` entfernt Leerzeichen am Anfang und Ende, `-ne ''` heisst «ist nicht leer». Ein Paar wird nur übernommen, wenn **beide** Seiten Text enthalten **und** es neu ist.

> 📝 Haltet im Protokoll getrennt fest, wie viele Zeilen ihr als Doubletten und wie viele als leere Segmente entfernt habt. Am einfachsten macht ihr dafür zwei Durchgänge: zuerst die leeren Segmente entfernen, dann die Doubletten.

---

## Zusatz: gleicher Ausgangssatz, verschiedene Übersetzungen

Für Teil 2 (Problemfeld **Konsistenz**) ist auch interessant, welche deutschen Segmente **mehrfach mit unterschiedlicher Übersetzung** vorkommen. Diese Segmente entfernt ihr nicht automatisch, denn welche Übersetzung richtig ist, muss ein Mensch entscheiden. Ihr könnt sie aber auflisten.

Der Trick: Nach dem Entfernen der Doubletten ist jedes Paar nur noch einmal vorhanden. Wenn ein deutscher Satz jetzt noch mehrfach vorkommt, **muss** er unterschiedlich übersetzt sein.

```powershell
$de2 = Get-Content ($datei_de + '.ohne_doubletten') -Encoding UTF8
$xx2 = Get-Content ($datei_xx + '.ohne_doubletten') -Encoding UTF8

$anzahl = New-Object System.Collections.Hashtable
foreach ($satz in $de2) { $anzahl[$satz]++ }

$zeilen = for ($i = 0; $i -lt $de2.Count; $i++) {
    if ($de2[$i].Trim() -ne '' -and $anzahl[$de2[$i]] -gt 1) {
        "$($de2[$i])`t$($xx2[$i])`t$($i + 1)"
    }
}
$zeilen | Sort-Object | Set-Content inkonsistente_uebersetzungen.txt -Encoding UTF8
"Betroffene Zeilen: $(@($zeilen).Count)"
```

Die Datei `inkonsistente_uebersetzungen.txt` enthält pro Zeile den deutschen Satz, die Übersetzung und die Zeilennummer, getrennt durch Tabulatoren. Weil sie nach dem deutschen Satz sortiert ist, stehen die verschiedenen Übersetzungen desselben Satzes direkt untereinander. Öffnet sie in Excel oder VS Code und schaut euch die Fälle an: Sind die Varianten gleichwertig, oder ist eine davon falsch oder veraltet?

---

## Variante: einsprachiges Korpus

Bei einem einsprachigen Korpus gibt es nur **eine** Datei und damit auch kein Parallelitätsproblem. Als Doublette gilt hier jede Zeile, die genau gleich schon einmal vorgekommen ist. Das Vorgehen bleibt gleich: zuerst zählen, dann in eine **neue** Datei schreiben. Das erste Vorkommen bleibt jeweils erhalten, die Reihenfolge ändert sich nicht.

### Schritt 1: Datei einlesen

Ersetzt den Beispielnamen durch euren Dateinamen:

```powershell
$datei = 'korpus_de.txt'
$zeilen = Get-Content $datei -Encoding UTF8
"Zeilen: $($zeilen.Count)"
```

### Schritt 2: Doubletten zählen und anschauen

```powershell
$zaehler = New-Object System.Collections.Hashtable
foreach ($zeile in $zeilen) { $zaehler[$zeile]++ }
$doubletten = $zaehler.GetEnumerator() | Where-Object { $_.Value -gt 1 }
"Segmente, die mehrfach vorkommen: $(@($doubletten).Count)"
"Zeilen, die beim Entfernen wegfallen: $(($doubletten | Measure-Object Value -Sum).Sum - @($doubletten).Count)"

$doubletten | Sort-Object Value -Descending | Select-Object -First 20 |
  ForEach-Object { "$($_.Value)x  $($_.Key)" }
```

Das ist dieselbe Strichliste wie in der zweisprachigen Version, nur zählt PowerShell hier einzelne Zeilen statt Segmentpaare. Eine Zeile wie `109x` ohne Text dahinter steht für leere Zeilen.

### Schritt 3: Doubletten entfernen

```powershell
$gesehen = New-Object 'System.Collections.Generic.HashSet[string]'
$zeilen | Where-Object { $gesehen.Add($_) } |
  Set-Content ($datei + '.ohne_doubletten') -Encoding UTF8
"Übrig: $((Get-Content ($datei + '.ohne_doubletten') -Encoding UTF8).Count) Zeilen"
```

| Teil                                   | Bedeutung                                                                                                                                                                                                 |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$zeilen \| Where-Object { … }`        | Geht alle Zeilen durch und behält nur die, für die die Bedingung in `{ }` zutrifft.                                                                                                                       |
| `$gesehen.Add($_)`                     | `$_` ist die aktuelle Zeile. `.Add()` nimmt sie in die Liste der schon gesehenen Zeilen auf. Das Ergebnis ist **wahr**, wenn die Zeile neu ist, sonst **falsch**. So kommt nur das erste Vorkommen durch. |
| `Set-Content (… + '.ohne_doubletten')` | Schreibt das Ergebnis in eine neue Datei, zum Beispiel `korpus_de.txt.ohne_doubletten`. Die Originaldatei bleibt unverändert.                                                                             |

Kontrolle: Zeilen vorher minus Zeilen nachher muss die Zahl aus Schritt 2 ergeben.

### Leere Zeilen gleich mitentfernen

Ersetzt dafür in Schritt 3 die zweite Zeile durch:

```powershell
$zeilen | Where-Object { $_.Trim() -ne '' -and $gesehen.Add($_) } |
```

Führt vorher die Zeile `$gesehen = New-Object …` noch einmal aus. Sonst «erinnert» sich die Liste an den letzten Durchgang, und es bleibt keine einzige Zeile übrig.

> ⚠️ **Warum nicht `Sort-Object -Unique` oder `Get-Unique`?** `Sort-Object -Unique` sortiert die Zeilen alphabetisch und ignoriert die Gross-/Kleinschreibung. `Get-Unique` entfernt nur Doubletten, die **direkt untereinander** stehen. Beide liefern also ein anderes Ergebnis als hier gewünscht.

---

## Für euer Bereinigungsprotokoll

Ein möglicher Eintrag (mit Beispielzahlen):

| Problem               | Muster                                                                                          | Treffer            | False Positives (Stichprobe) | Ersatz                    | Ersetzungen                | Bemerkung                             |
| --------------------- | ----------------------------------------------------------------------------------------------- | ------------------ | ---------------------------- | ------------------------- | -------------------------- | ------------------------------------- |
| Doppelte Segmentpaare | (kein Regex; PowerShell-Skript, Vergleich ganzer Segmentpaare, Gross-/Kleinschreibung beachtet) | 190 Paare mehrfach | 0 von 20                     | erstes Vorkommen behalten | 2'143 Zeilenpaare entfernt | nach den Regex-Ersetzungen ausgeführt |

Überlegt euch für die Reflexion auch: Sind Segmente, die sich nur durch ein Leerzeichen am Ende oder durch die Gross-/Kleinschreibung unterscheiden, «echte» Doubletten? Unser Verfahren behandelt sie als verschieden.

---

## Wenn etwas nicht klappt

| Problem                                                                                              | Ursache und Lösung                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Der Pfad … wurde nicht gefunden` / `Cannot find path`                                               | Ihr seid im falschen Ordner, oder der Dateiname in `$datei_de` bzw. `$datei_xx` ist falsch geschrieben. Prüft mit `pwd` und `ls`.                                                                                                                                             |
| Umlaute erscheinen als `Ã¤`, `Ã¶`                                                                    | Bei `Get-Content` fehlt `-Encoding UTF8`.                                                                                                                                                                                                                                     |
| Fehlermeldung `Cannot index into a null array` oder Zahlen sind 0                                    | Die Variablen sind leer, meist weil das Fenster zwischendurch geschlossen wurde. Führt die Vorbereitung und Schritt 1 erneut aus.                                                                                                                                             |
| PowerShell zeigt `>>` und wartet                                                                     | Der Befehl ist unvollständig, zum Beispiel fehlt eine schliessende Klammer `}`. Drückt `Ctrl + C` und fügt den ganzen Block noch einmal ein.                                                                                                                                  |
| Die Befehle dauern sehr lange                                                                        | Bei sehr grossen Korpora (mehrere 100'000 Zeilen) kann das einige Minuten dauern. Arbeitet wie in der Aufgabe vorgesehen mit einem Ausschnitt (zum Beispiel den ersten 20'000 Zeilen).                                                                                        |
| In der ersten Zeile taucht ein unsichtbares Zeichen auf (z. B. in `regex_suche.py` oder auf dem Mac) | Die Windows PowerShell 5.1 schreibt mit `-Encoding UTF8` eine sogenannte BOM (eine unsichtbare Markierung) an den Dateianfang. Meist stört das nicht. Wenn doch: Öffnet die Datei in VS Code, klickt unten rechts auf `UTF-8 with BOM` → «Mit Codierung speichern» → `UTF-8`. |
| Ihr arbeitet zu zweit, eine Person mit Mac                                                           | Dateien aus der PowerShell haben Windows-Zeilenenden (`CRLF`). Auf dem Mac könnt ihr sie in VS Code unten rechts von `CRLF` auf `LF` umstellen.                                                                                                                               |
