# T5 Mehrwortterme und Äquivalente

Bisher haben wir nur einzelne Wörter betrachtet. Viele Terme bestehen aber aus mehreren Wörtern – und für ein Glossar brauchen wir auch die Übersetzung. Beides lernen Sie in diesem Teil.

## Teil A: Mehrwortterme finden

### Warum Mehrwortterme?

Schauen Sie sich diese Terme aus dem Kardiologietext an:

- *koronare Herzkrankheit*
- *arterielle Hypertonie*
- *Diabetes mellitus*
- *kardiale Ereignisse*

Unsere bisherige Liste enthält *koronare*, *herzkrankheit*, *arterielle* und *hypertonie* als einzelne Wörter. Aber *koronare* allein ist kein Term – erst die Kombination ergibt einen Fachbegriff. Im Englischen, Französischen und Italienischen ist das noch ausgeprägter, weil dort weniger Komposita gebildet werden (*maladie coronarienne*, *infarctus du myocarde*).

### Was ist ein Bigramm?

Ein **Bigramm** ist ein Paar von zwei Wörtern, die im Text direkt aufeinanderfolgen. Aus dem Satz *die koronare Herzkrankheit* entstehen die Bigramme:

```
die koronare
koronare herzkrankheit
```

Folgen von drei Wörtern heissen **Trigramme**, allgemein spricht man von **N-Grammen**. Wenn wir alle Bigramme eines Texts zählen, finden wir die Wortpaare, die besonders oft zusammen vorkommen – und darunter viele Mehrwortterme.

### Befehl

Wir arbeiten mit `tokens.txt` aus T3 (ein Wort pro Zeile) und entfernen zuerst die Stoppwörter. Sonst bestünde die Liste vor allem aus Paaren wie *und die* oder *von der*.

**Mac**

```bash
grep -v -x -F -f stopwords.txt tokens.txt | awk 'NR>1 {print prev, $1} {prev=$1}' | sort | uniq -c | sort -nr > bigramme.txt
```

| Teil | Bedeutung |
|---|---|
| `grep -v -x -F -f stopwords.txt tokens.txt` | Entfernt die Stoppwörter aus der Tokenliste. `-x` heisst: Die **ganze Zeile** muss übereinstimmen. |
| `awk 'NR>1 {print prev, $1} {prev=$1}'` | Das Herzstück. `awk` merkt sich in `prev` jeweils das vorherige Wort. Ab der zweiten Zeile (`NR>1`) gibt es das vorherige und das aktuelle Wort (`$1`) zusammen aus. |
| `sort \| uniq -c \| sort -nr` | Zählen und sortieren – genau wie in T3. |

**Windows (PowerShell)**

```powershell
$stop = Get-Content stopwords.txt -Encoding UTF8
$tok  = Get-Content tokens.txt -Encoding UTF8 | Where-Object { $_ -notin $stop }
$bi   = for ($i = 1; $i -lt $tok.Count; $i++) { "$($tok[$i-1]) $($tok[$i])" }
$bi | Group-Object -NoElement | Sort-Object Count -Descending |
  ForEach-Object { "$($_.Count) $($_.Name)" } | Set-Content bigramme.txt -Encoding UTF8
```

| Zeile | Bedeutung |
|---|---|
| `$stop = …` | Liest die Stoppwortliste in die Variable `$stop`. |
| `$tok = …` | Liest die Tokens ohne Stoppwörter in die Variable `$tok`. |
| `$bi = for (…) { … }` | Geht die Tokens der Reihe nach durch und bildet aus jedem Wort und seinem Vorgänger (`$tok[$i-1]`) ein Paar. |
| letzte Zeilen | Zählen und sortieren – genau wie in T3. |

### Ergebnis anschauen

- Mac: `cat bigramme.txt`
- Windows: `Get-Content bigramme.txt -Encoding UTF8`

In unserem kurzen Text kommt jedes Wortpaar nur einmal vor, die Häufigkeit hilft also noch nicht. Suchen Sie gezielt nach Paaren mit einem bestimmten Wort:

- Mac: `grep "herz" bigramme.txt`
- Windows: `Select-String -Path bigramme.txt -Pattern 'herz' -Encoding UTF8`

Gehen Sie die Liste durch. Sie finden unter anderem:

```
1 koronare herzkrankheit
1 arterielle hypertonie
1 diabetes mellitus
1 kardiale ereignisse
1 ace hemmer
1 bypass operationen
```

… aber auch viele zufällige Paare wie *zentral risiko* oder *ventrikels speziellen*.

> 💡 **Warum entstehen unsinnige Paare?** Die Methode kennt keine Satzgrenzen und keine Wortarten. Ausserdem rücken durch das Entfernen der Stoppwörter Wörter zusammen, die im Text gar nicht nebeneinander stehen: Aus *zentral, um das Risiko* wird *zentral risiko*. Solche Paare sortieren Sie von Hand aus.

### Bei grossen Korpora: nach Häufigkeit filtern

In einem grossen Korpus kommen echte Mehrwortterme deutlich öfter vor als zufällige Paare. Dort lohnt sich ein Häufigkeitsfilter:

- Mac: `awk '$1 >= 3' bigramme.txt > bigramme_haeufig.txt`
- Windows: `Get-Content bigramme.txt -Encoding UTF8 | Where-Object { [int]($_ -split ' ')[0] -ge 3 } | Set-Content bigramme_haeufig.txt -Encoding UTF8`

### Woran erkennt man einen Mehrwortterm?

Gehen Sie die Bigramme durch und fragen Sie sich:

1. Ist die Kombination **inhaltlich zusammengehörig** (*arterielle Hypertonie*) oder **zufällig** (*zentral risiko*)?
2. Folgt sie einem typischen **Muster**? Im Deutschen oft *Adjektiv + Nomen* (*koronare Herzkrankheit*), im Französischen und Italienischen oft *Nomen + Adjektiv* (*hypertension artérielle*) oder *Nomen + de/di + Nomen* (*infarctus du myocarde*).
3. Würde man die Kombination **als Ganzes nachschlagen** oder übersetzen?

<details>
<summary>❓ Denkfrage: Was passiert mit «infarctus du myocarde», wenn «du» in der Stoppwortliste steht?</summary>

Das Wort *du* wird entfernt, und es entsteht das Bigramm *infarctus myocarde*. Den Term erkennen Sie zwar noch, aber nicht in seiner korrekten Form. Für Französisch und Italienisch lohnt es sich deshalb, nach dem Finden eines Kandidaten im Originaltext nachzusehen, wie er wirklich lautet (siehe Teil B). Oder Sie erzeugen Trigramme ohne Stoppwortfilter.
</details>

<details>
<summary>Für Interessierte: Trigramme erzeugen</summary>

Trigramme bestehen aus drei aufeinanderfolgenden Wörtern. `awk` merkt sich dafür die zwei vorherigen Wörter:

**Mac**

```bash
awk 'NR>2 {print pp, p, $1} {pp=p; p=$1}' tokens.txt | sort | uniq -c | sort -nr > trigramme.txt
```

**Windows (PowerShell)**

```powershell
$tok = Get-Content tokens.txt -Encoding UTF8
$tri = for ($i = 2; $i -lt $tok.Count; $i++) { "$($tok[$i-2]) $($tok[$i-1]) $($tok[$i])" }
$tri | Group-Object -NoElement | Sort-Object Count -Descending |
  ForEach-Object { "$($_.Count) $($_.Name)" } | Set-Content trigramme.txt -Encoding UTF8
```

Hier ohne Stoppwortfilter – so bleiben Terme wie *infarctus du myocarde* intakt.
</details>

---

## Teil B: Äquivalente im Paralleltext nachschlagen

### Die Idee

Ein Glossar braucht zu jedem Term das **Äquivalent** in der Zielsprache. Wenn Sie ein **paralleles Korpus** haben – also denselben Text in zwei Sprachen, Zeile für Zeile aufeinander abgestimmt –, können Sie das Äquivalent direkt im Kontext finden:

1. Suchen Sie den Term im Ausgangstext und notieren Sie die **Zeilennummer**.
2. Lassen Sie sich **dieselbe Zeile** im Zieltext anzeigen.
3. Finden Sie in dieser Zeile die Übersetzung.

Unsere vier Übungstexte sind **absatzweise parallel**: Jede Datei hat drei Zeilen, jede Zeile ist ein Absatz. In Ihrem Korpus für den Leistungsnachweis (z. B. aus OPUS im Moses-Format) ist sogar jede Zeile ein einzelner Satz – dann geht es noch leichter.

### Beispiel: Was heisst «Stentimplantation» auf Französisch?

**Schritt 1: Zeilennummer im deutschen Text finden**

**Mac**

```bash
grep -n -i -w "stentimplantation" fachtext_de.txt | cut -d: -f1
```

- `-n` zeigt die Zeilennummer vor jedem Treffer, `-i` ignoriert Gross-/Kleinschreibung, `-w` sucht nur ganze Wörter.
- `cut -d: -f1` schneidet alles nach dem ersten Doppelpunkt ab – übrig bleibt nur die Nummer. (Ohne `cut` sehen Sie den ganzen Absatz.)

**Windows (PowerShell)**

```powershell
Select-String -Path fachtext_de.txt -Pattern '\bstentimplantation\b' -Encoding UTF8 |
  ForEach-Object { $_.LineNumber }
```

- `\b` steht im regulären Ausdruck für eine **Wortgrenze** – so wird nur das ganze Wort gefunden. `Select-String` ignoriert Gross-/Kleinschreibung automatisch.

Ergebnis: **3**

**Schritt 2: Dieselbe Zeile im französischen Text anzeigen**

**Mac**

```bash
sed -n '3p' fachtext_fr.txt
```

- `sed -n '3p'` gibt (**p**rint) nur Zeile 3 aus.

**Windows (PowerShell)**

```powershell
(Get-Content fachtext_fr.txt -Encoding UTF8)[2]
```

- `Get-Content` liest alle Zeilen, `[2]` wählt eine davon aus. **Achtung: PowerShell zählt ab 0!** Zeile 3 hat also die Nummer 2.

**Schritt 3: Das Äquivalent finden**

Lesen Sie den Absatz. Bei längeren Absätzen hilft eine Suche nach einem Wortteil, den Sie in der Zielsprache vermuten – bei *Stentimplantation* liegt *stent* nahe:

**Mac**

```bash
sed -n '3p' fachtext_fr.txt | grep -o -i "[^,.]*stent[^,.]*"
```

**Windows (PowerShell)**

```powershell
(Get-Content fachtext_fr.txt -Encoding UTF8)[2] |
  Select-String '[^,.]*stent[^,.]*' -AllMatches | ForEach-Object { $_.Matches.Value }
```

Der reguläre Ausdruck `[^,.]*stent[^,.]*` heisst: «*stent* mit allem davor und danach bis zum nächsten Komma oder Punkt». So sehen Sie das Wort mit seinem Kontext:

```
les inhibiteurs de l’enzyme de conversion ou les statines – aux interventions comme la pose de stents
```

**Ergebnis:** *Stentimplantation* = *pose de stents* (fr). Und als Bonus: *ACE-Hemmer* = *inhibiteurs de l’enzyme de conversion*.

> 💡 Nicht immer gibt es einen gemeinsamen Wortteil. Dann lesen Sie die Zeile und suchen die Stelle, die inhaltlich passt. Das ist die eigentliche Übersetzungsarbeit – und die nimmt Ihnen auch hier keine Maschine ab.

### Übung

Finden Sie mit dieser Methode die französischen **oder** italienischen Äquivalente von:

1. Myokardinfarkt
2. arterielle Hypertonie
3. Echokardiographie

<details>
<summary>Lösung</summary>

| Deutsch | Französisch | Italienisch |
|---|---|---|
| Myokardinfarkt (Zeile 1) | infarctus du myocarde | infarto del miocardio |
| arterielle Hypertonie (Zeile 1) | hypertension artérielle | Suchen Sie selbst – Tipp: `ipertension` |
| Echokardiographie (Zeile 2) | Suchen Sie selbst – Tipp: `cardiograph` | Suchen Sie selbst – Tipp: `cardiograf` |

</details>

---

## Teil C: Vom Termkandidaten zum Glossareintrag

Ein Glossar ist mehr als eine Wortliste. Für jeden Term halten Sie mindestens fest:

| Feld | Beispiel |
|---|---|
| Term (Ausgangssprache) | Stentimplantation |
| Äquivalent (Zielsprache) | pose de stents |
| Häufigkeit im Korpus | 1 |
| Kontext (Beispielsatz) | … bis hin zu interventionellen Verfahren wie der Stentimplantation. |
| Bemerkung | im fr. Text im Plural verwendet |

Professionelle Terminologiedatenbanken ergänzen weitere Angaben wie Definition, Quelle, Fachgebiet, Status (z. B. *empfohlen* / *abgelehnt*) und speichern alles in einem Austauschformat wie **TBX** (TermBase eXchange). Für ein MÜ-Glossar, etwa in DeepL, genügt oft eine zweispaltige Tabelle mit Term und Äquivalent.

---

⬅️ [T4 Stoppwortlisten](T4-Stoppwortlisten) · ➡️ Weiter zu [T6 Zusatzaufgabe](T6-Zusatzaufgabe-Leistungsnachweis)
