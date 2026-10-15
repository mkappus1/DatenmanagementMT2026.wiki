# T4 Stoppwortlisten – unwichtige Wörter erkennen und filtern

## Warum Stoppwortlisten?

In T3 haben Sie gesehen: Die häufigsten Wörter sind Funktionswörter (*der, die, und*), und der Längenfilter ist ungenau. Er

- **wirft kurze Terme weg** (*EKG, Stent, Bypass*) und
- **lässt lange Allgemeinwörter durch** (*zahlreiche, Bedeutung, Verfahren*).

Eine **Stoppwortliste** löst das gezielter. Sie ist eine Liste von Wörtern, die sicher **keine Terme** sind und deshalb aus der Kandidatenliste entfernt werden. Statt pauschal nach Form zu filtern (alle kurzen Wörter weg), filtern wir nach Inhalt (genau diese Wörter weg).

> **Definition:** Eine Stoppwortliste ist eine Liste von Wörtern, die bei einer Textanalyse ignoriert werden, weil sie keine inhaltliche Bedeutung tragen oder für den konkreten Zweck irrelevant sind.

Typische Stoppwörter sind:

| Art | Beispiele |
|---|---|
| Artikel, Pronomen | der, die, das, ein, sich, es |
| Präpositionen, Konjunktionen | von, mit, zu, und, oder, wie |
| Hilfs- und Allerweltsverben | ist, werden, kommen, stellen |
| Allgemeine Adjektive und Adverbien | wichtig, zahlreich, besonders, deshalb |
| Allgemeine Nomen (je nach Fachgebiet!) | Bedeutung, Rolle, Verfahren, Methode |

> 💡 Die letzte Zeile zeigt: **Was ein Stoppwort ist, hängt vom Zweck ab.** In einem Text über Verwaltungsrecht kann *Verfahren* ein zentraler Term sein. In unserem Kardiologietext ist es ein Allgemeinwort.

## Woher bekommt man eine Stoppwortliste?

| | Selbst erstellen | Fertige Liste aus dem Netz |
|---|---|---|
| **Vorteile** | auf Text, Sprache und Fachgebiet zugeschnitten; Sie lernen dabei, welche Wörter stören | sofort einsatzbereit; für viele Sprachen verfügbar; deckt Funktionswörter vollständig ab |
| **Nachteile** | braucht Zeit; deckt anfangs nicht alles ab | nicht auf Ihr Fachgebiet zugeschnitten; enthält manchmal Wörter, die Sie behalten wollen |
| **Ideal für** | allgemeine Wörter Ihres Fachgebiets | Funktionswörter |

**In der Praxis kombiniert man beides.** Genau das tun wir hier.

---

## Teil A: Eine eigene Stoppwortliste erstellen

Wir nutzen den Umstand, dass die häufigsten Wörter einer Liste fast immer Stoppwörter sind. Wir nehmen die 25 häufigsten Wörter als Rohmaterial und prüfen sie von Hand.

### Schritt 1: Die 25 häufigsten Wörter in eine Datei schreiben

**Mac**

```bash
head -n 25 termkandidaten.txt | awk '{print $2}' > stopwords.txt
```

- `head -n 25` gibt die ersten 25 Zeilen aus. (Das Gegenstück `tail -n 25` gibt die letzten 25 aus.)
- `awk '{print $2}'` gibt nur die zweite Spalte aus – das Wort ohne die Zahl.

**Windows (PowerShell)**

```powershell
Get-Content termkandidaten.txt -Encoding UTF8 -TotalCount 25 |
  ForEach-Object { ($_.Trim() -split '\s+')[1] } |
  Set-Content stopwords.txt -Encoding UTF8
```

- `-TotalCount 25` liest nur die ersten 25 Zeilen.
- `($_.Trim() -split '\s+')[1]` nimmt das zweite Element jeder Zeile – das Wort.

### Schritt 2: Die Liste von Hand bearbeiten

Öffnen Sie `stopwords.txt` in VS Code:

```
code stopwords.txt
```

1. Gehen Sie die Wörter Zeile für Zeile durch.
2. **Löschen Sie alle Wörter, die Terme sein könnten.** Übrig bleiben nur Wörter ohne terminologischen Wert. Achtung: Bei unserem kurzen Text rutschen unten in die Top 25 auch echte Terme wie *ventrikels* und *therapie* – die müssen raus!
3. **Ergänzen Sie** weitere Stoppwörter, die Ihnen in `gefiltert.txt` aus T3 aufgefallen sind (z. B. *zahlreiche, wichtige, bedeutung*).
4. Speichern Sie.

**Formatregeln – bitte genau beachten:**

- ein Wort pro Zeile
- alles kleingeschrieben
- keine Zahlen, keine Leerzeichen
- **keine leeren Zeilen** – auch nicht am Ende (siehe Kasten unten)

> ⚠️ **Mac: nicht mit TextEdit bearbeiten!** TextEdit speichert standardmässig im Format RTF statt als reine Textdatei. Verwenden Sie VS Code.

<details>
<summary>Beispiel: eine mögliche Stoppwortliste für den Kardiologietext</summary>

```
die
der
und
zu
von
wie
oder
eine
des
zur
zum
um
ist
für
durch
das
den
mit
sich
verfahren
besonders
deshalb
beispielsweise
zahlreiche
wichtige
wertvolle
weltweit
entscheidender
bedeutung
ermöglicht
erlaubt
liefert
```

Das ist nur ein Vorschlag – Ihre Liste darf anders aussehen.
</details>

---

## Teil B: Die Stoppwortliste anwenden

### Befehl

**Mac**

```bash
grep -v -w -F -f stopwords.txt termkandidaten.txt > termkandidaten_bereinigt.txt
```

| Teil | Bedeutung |
|---|---|
| `-f stopwords.txt` | Nimmt die Suchbegriffe nicht aus dem Befehl, sondern aus der Datei – jede Zeile ist ein Suchbegriff. |
| `-F` | Behandelt die Suchbegriffe als **festen Text**, nicht als reguläre Ausdrücke. |
| `-w` | Findet nur **ganze Wörter**. Ohne `-w` würde das Stoppwort *die* auch *Diagnose* und *Diabetes* treffen! |
| `-v` | Kehrt die Suche um: Ausgegeben werden alle Zeilen, die **keinen** der Suchbegriffe enthalten. |

**Windows (PowerShell)**

```powershell
$stop = Get-Content stopwords.txt -Encoding UTF8
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object { ($_.Trim() -split '\s+')[1] -notin $stop } |
  Set-Content termkandidaten_bereinigt.txt -Encoding UTF8
```

| Teil | Bedeutung |
|---|---|
| `$stop = Get-Content stopwords.txt …` | Liest die Stoppwortliste in eine **Variable** namens `$stop`. Eine Variable ist ein Behälter, in dem PowerShell etwas für spätere Befehle aufbewahrt. |
| `-notin $stop` | Behält nur Zeilen, deren Wort **nicht in** der Stoppwortliste steht. |

### Ergebnis kontrollieren

Schauen Sie sich die ersten 20 Zeilen an:

- Mac: `head -n 20 termkandidaten_bereinigt.txt`
- Windows: `Get-Content termkandidaten_bereinigt.txt -Encoding UTF8 -TotalCount 20`

Mit der Beispielliste oben sieht der Anfang so aus:

```
1 zentral
1 verfügung
1 ventrikels
1 therapie
1 systems
1 stentimplantation
1 stenosen
1 statine
…
```

Die Funktionswörter sind verschwunden. Weil in unserem kurzen Text fast alle Wörter nur einmal vorkommen, ist die Liste nun im Wesentlichen alphabetisch rückwärts sortiert. Bei einem grossen Korpus stünden hier die häufigsten Fachwörter oben.

### Filter kombinieren

Sie können den Längenfilter aus T3 zusätzlich auf die bereinigte Liste anwenden:

- Mac: `awk 'length($2) > 6' termkandidaten_bereinigt.txt > termkandidaten_final.txt`
- Windows:

  ```powershell
  Get-Content termkandidaten_bereinigt.txt -Encoding UTF8 |
    Where-Object { ($_.Trim() -split '\s+')[1].Length -gt 6 } |
    Set-Content termkandidaten_final.txt -Encoding UTF8
  ```

Vergleichen Sie: Was hat der Längenfilter jetzt noch gebracht – und welche Terme hat er gekostet? (Mit der Beispielliste fallen unter anderem *ekg, bypass, herz, ace* und *hemmer* weg.)

### Nur die Wörter ohne Zahlen

Für ein Glossar brauchen Sie die Häufigkeiten am Ende nicht mehr:

- Mac: `awk '{print $2}' termkandidaten_final.txt > termliste.txt`
- Windows: `Get-Content termkandidaten_final.txt -Encoding UTF8 | ForEach-Object { ($_.Trim() -split '\s+')[1] } | Set-Content termliste.txt -Encoding UTF8`

---

## Teil C: Eine fertige Stoppwortliste dazunehmen

Für die Funktionswörter müssen Sie das Rad nicht neu erfinden. Das Projekt **stopwords-iso** stellt Listen für über 50 Sprachen bereit (Deutsch: rund 600 Wörter).

**Herunterladen (Deutsch – für Französisch bzw. Italienisch ersetzen Sie beide Male `de` durch `fr` bzw. `it`):**

- Mac: `curl -O https://raw.githubusercontent.com/stopwords-iso/stopwords-de/master/stopwords-de.txt`
- Windows: `curl.exe -O https://raw.githubusercontent.com/stopwords-iso/stopwords-de/master/stopwords-de.txt`

**Beide Listen gleichzeitig anwenden:**

**Mac** – `grep` akzeptiert mehrere `-f`:

```bash
grep -v -w -F -f stopwords.txt -f stopwords-de.txt termkandidaten.txt > termkandidaten_bereinigt.txt
```

**Windows** – `Get-Content` liest mehrere Dateien auf einmal:

```powershell
$stop = Get-Content stopwords.txt, stopwords-de.txt -Encoding UTF8
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object { ($_.Trim() -split '\s+')[1] -notin $stop } |
  Set-Content termkandidaten_bereinigt.txt -Encoding UTF8
```

> 💡 Werfen Sie einen Blick in die fertige Liste (`cat stopwords-de.txt`). Sie enthält Funktionswörter, aber keine fachspezifischen Allgemeinwörter wie *Verfahren* – die gehören in Ihre eigene Liste.

---

## ⚠️ Zwei Stolperfallen

| Problem | Ursache | Lösung |
|---|---|---|
| **Mac:** `termkandidaten_bereinigt.txt` ist komplett **leer** | Die Stoppwortliste enthält eine **leere Zeile**. Für `grep` passt «nichts» auf jede Zeile – also wird alles herausgefiltert. | Leere Zeilen löschen, auch am Dateiende. Oder automatisch: `grep -v '^$' stopwords.txt > stopwords_ok.txt` und dann mit `stopwords_ok.txt` weiterarbeiten. |
| **Mac:** Der Filter wirkt **gar nicht**, alle Stoppwörter stehen noch drin | Die Stoppwortliste wurde auf einem Windows-Rechner erstellt und enthält unsichtbare Windows-Zeilenenden (`\r`). | `tr -d '\r' < stopwords.txt > stopwords_ok.txt` und dann mit `stopwords_ok.txt` weiterarbeiten. In VS Code sehen Sie unten rechts `CRLF` – ein Klick darauf stellt auf `LF` um. |

Unter Windows (PowerShell) treten beide Probleme nicht auf.

---

## Reflexion

- Welche Wörter haben Sie zusätzlich ausgeschlossen – und warum?
- Welche Wörter haben Sie **trotz** hoher Häufigkeit behalten?
- Wir haben nur die 25 häufigsten Wörter als Rohmaterial genommen. Weiter unten in der Liste stehen noch Allgemeinwörter. Wie könnten Sie diese auch noch erfassen?

<details>
<summary>Mögliche Antworten auf die letzte Frage</summary>

- Mehr Zeilen als Rohmaterial nehmen (z. B. `head -n 100`).
- Eine fertige Stoppwortliste dazunehmen (Teil C).
- Die bereinigte Liste noch einmal durchgehen und die Stoppwortliste in mehreren Runden ergänzen.
- Einen allgemeinsprachlichen Vergleichstext (z. B. einen Zeitungsartikel) durch dieselbe Pipeline schicken: Wörter, die in **beiden** Texten häufig sind, sind wahrscheinlich keine Terme.

Es gibt nicht die eine richtige Lösung – je nach Textsorte und Textmenge ist ein anderes Vorgehen sinnvoll.
</details>

---

⬅️ [T3 Termkandidaten automatisch extrahieren](T3-Termkandidaten-automatisch-extrahieren) · ➡️ Weiter zu [T5 Mehrwortterme und Äquivalente](T5-Mehrwortterme-und-Aequivalente)
