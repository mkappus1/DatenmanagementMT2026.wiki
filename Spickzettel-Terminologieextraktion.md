# Spickzettel Terminologieextraktion

Alle Befehle aus T3–T5 auf einen Blick. Ersetzen Sie die Dateinamen durch Ihre eigenen.

> **Windows:** Bei `Get-Content` und `Select-String` immer `-Encoding UTF8` angeben – sonst werden Umlaute falsch gelesen.

## Vorbereitung

| Aufgabe | Mac | Windows (PowerShell) |
|---|---|---|
| Datei herunterladen | `curl -O URL` | `curl.exe -O URL` |
| Datei in VS Code öffnen | `code datei.txt` | `code datei.txt` |
| Zeilen zählen | `wc -l datei.txt` | `(Get-Content datei.txt -Encoding UTF8).Count` |
| Erste 10 Zeilen | `head datei.txt` | `Get-Content datei.txt -Encoding UTF8 -TotalCount 10` |
| Erste n Zeilen in Datei | `head -n 1000 a.txt > b.txt` | `Get-Content a.txt -Encoding UTF8 -TotalCount 1000 \| Set-Content b.txt -Encoding UTF8` |

## Die Pipeline

### ① Tokenisieren

**Mac**

```bash
grep -oE '[[:alpha:]]+' fachtext_de.txt | tr '[:upper:]' '[:lower:]' > tokens.txt
```

**Windows**

```powershell
Select-String -Path fachtext_de.txt -Pattern '\p{L}+' -AllMatches -Encoding UTF8 |
  ForEach-Object { $_.Matches.Value.ToLower() } | Set-Content tokens.txt -Encoding UTF8
```

### ② Zählen und sortieren

**Mac**

```bash
sort tokens.txt | uniq -c | sort -nr > termkandidaten.txt
```

**Windows**

```powershell
Get-Content tokens.txt -Encoding UTF8 | Group-Object -NoElement | Sort-Object Count -Descending |
  ForEach-Object { "$($_.Count) $($_.Name)" } | Set-Content termkandidaten.txt -Encoding UTF8
```

### ③ Nach Häufigkeit (≥ 2) und Länge (> 6) filtern

**Mac**

```bash
awk '$1 >= 2 && length($2) > 6' termkandidaten.txt > gefiltert.txt
```

**Windows**

```powershell
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object { $f = $_.Trim() -split '\s+'; [int]$f[0] -ge 2 -and $f[1].Length -gt 6 } |
  Set-Content gefiltert.txt -Encoding UTF8
```

### ④ Stoppwörter entfernen

Rohmaterial für die Stoppwortliste (25 häufigste Wörter):

| Mac | Windows |
|---|---|
| `head -n 25 termkandidaten.txt \| awk '{print $2}' > stopwords.txt` | `Get-Content termkandidaten.txt -Encoding UTF8 -TotalCount 25 \| ForEach-Object { ($_.Trim() -split '\s+')[1] } \| Set-Content stopwords.txt -Encoding UTF8` |

Filtern:

**Mac**

```bash
grep -v -w -F -f stopwords.txt termkandidaten.txt > termkandidaten_bereinigt.txt
```

**Windows**

```powershell
$stop = Get-Content stopwords.txt -Encoding UTF8
Get-Content termkandidaten.txt -Encoding UTF8 |
  Where-Object { ($_.Trim() -split '\s+')[1] -notin $stop } |
  Set-Content termkandidaten_bereinigt.txt -Encoding UTF8
```

Mit zusätzlicher fertiger Liste: Mac `… -f stopwords.txt -f stopwords-de.txt …` · Windows `$stop = Get-Content stopwords.txt, stopwords-de.txt -Encoding UTF8`

### ⑤ Bigramme

**Mac**

```bash
grep -v -x -F -f stopwords.txt tokens.txt | awk 'NR>1 {print prev, $1} {prev=$1}' | sort | uniq -c | sort -nr > bigramme.txt
```

**Windows**

```powershell
$stop = Get-Content stopwords.txt -Encoding UTF8
$tok  = Get-Content tokens.txt -Encoding UTF8 | Where-Object { $_ -notin $stop }
$bi   = for ($i = 1; $i -lt $tok.Count; $i++) { "$($tok[$i-1]) $($tok[$i])" }
$bi | Group-Object -NoElement | Sort-Object Count -Descending |
  ForEach-Object { "$($_.Count) $($_.Name)" } | Set-Content bigramme.txt -Encoding UTF8
```

### ⑥ Äquivalent im Paralleltext finden

| Aufgabe | Mac | Windows (PowerShell) |
|---|---|---|
| Zeilennummer eines Terms | `grep -n -i -w "term" text_de.txt \| cut -d: -f1` | `Select-String -Path text_de.txt -Pattern '\bterm\b' -Encoding UTF8 \| ForEach-Object { $_.LineNumber }` |
| Zeile n im Zieltext | `sed -n '3p' text_fr.txt` | `(Get-Content text_fr.txt -Encoding UTF8)[2]` ← zählt ab 0! |
| Wort mit Kontext | `… \| grep -o -i "[^,.]*wort[^,.]*"` | `… \| Select-String '[^,.]*wort[^,.]*' -AllMatches \| ForEach-Object { $_.Matches.Value }` |

## Stolperfallen

| Problem | Lösung |
|---|---|
| Umlaute als `Ã¤` (Windows) | `-Encoding UTF8` ergänzen |
| `curl`-Fehler bei `-O` (Windows) | `curl.exe` statt `curl` tippen |
| Ergebnis nach Stoppwortfilter leer (Mac) | leere Zeile in `stopwords.txt` löschen |
| Stoppwortfilter wirkt nicht (Mac) | Windows-Zeilenenden entfernen: `tr -d '\r' < stopwords.txt > stopwords_ok.txt` |
| PowerShell zeigt `>>` und wartet | Klammer oder Anführungszeichen fehlt – `Ctrl + C` und neu einfügen |

## Die Pipe in einem Satz

`|` reicht die Ausgabe des linken Befehls als Eingabe an den rechten weiter. `>` schreibt die Ausgabe in eine Datei (und überschreibt sie dabei).
