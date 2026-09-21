# Übung: Ein kleines OPUS-Korpus – herunterladen und bereinigen

(*für Mac Terminal und Windows PowerShell*)

## Szenario

Sie möchten für ein Projekt ein kleines zweisprachiges Korpus als Ausgangsmaterial nutzen. OPUS bietet dafür frei verfügbare Korpora an – aber bevor man damit weiterarbeitet, lohnt sich ein kurzer Blick hinein: Wie viele Sätze sind es wirklich? Und stecken Dubletten drin?

> **Hintergrund:** OPUS weist selbst darauf hin, dass Moses-Downloads (reine Textdateien) alle nicht leeren Einheitenaus dem Alignment (inklusive Dubletten) enthalten, während TMX-Downloads nur eindeutige Einheiten liefern. Für diese Übung nehmen wir bewusst das Moses-Format – da gibt es etwas zu bereinigen.

---

## Schritte 1–3: Korpus besorgen

**1. Korpus herunterladen**

Auf [opus.nlpl.eu/corpora](https://opus.nlpl.eu/corpora) das Korpus **"Tatoeba"** suchen, Sprachpaar **Deutsch–Englisch** wählen und im **Moses-Format** (`.txt.zip`) herunterladen. *(Der genaue Downloadlink ändert sich mit neuen Versionen – deshalb über die Suche navigieren statt einen fixen Link zu speichern.)*


> Stand September 2026 findet man die verschiedenen Versionen unter: 
> - [en-it](https://opus.nlpl.eu/datasets/Tatoeba?pair=en&it) 
> - [de-en](https://opus.nlpl.eu/datasets/Tatoeba?pair=en&de)


>⚠️ Hinweis: Diese Datei hat mehrere Hunderttausend Zeilen. Bitte **nicht** im (graphischen) Editor öffnen und **nicht** im Finder oder Explorer doppelklicken – beides kann das Programm zum Einfrieren bringen. Für den ersten Blick reicht `head` (Mac) bzw. Get-Content -TotalCount 10` (Windows).

**2. Entpacken**

Mac: `unzip tatoeba.txt.zip`
Windows: `Expand-Archive tatoeba.txt.zip`

Sie erhalten zwei Dateien, z. B. `Tatoeba.de-en.de` und `Tatoeba.de-en.en`.

**3. Kurz reinschauen**

⚠️ Nicht im grafischen Editor öffnen

Mac: `cd pfad/zum/ordner` dann `head Tatoeba.de-en.de`
Windows: `cd pfad\zum\ordner` dann `Get-Content Tatoeba.de-en.de -TotalCount 10`

Eine Zeile entspricht einem Satz.

---

## Schritte 4–7: Zählen und Dubletten aufspüren

**4. Wie viele Sätze enthält die Datei?**

Mac: `wc -l Tatoeba.de-en.de`
Windows: `(Get-Content Tatoeba.de-en.de | Measure-Object -Line).Lines`

**5. Gibt es Dubletten – also Sätze, die mehrfach vorkommen?**

Mac: `sort Tatoeba.de-en.de | uniq -d`
Windows: `Get-Content Tatoeba.de-en.de | Group-Object | Where-Object Count -gt 1 | Select-Object -ExpandProperty Name`

Das zeigt alle Zeilen an, die mindestens doppelt vorhanden sind. *(Unter Mac muss dafür erst sortiert werden, weil `uniq` nur direkt aufeinanderfolgende Duplikate erkennt – PowerShells `Group-Object` braucht das nicht, weil es alle gleichen Zeilen über die ganze Datei hinweg gruppiert, unabhängig von der Reihenfolge.)*

**6. Wie viele Dubletten sind es genau?**

Mac: `sort Tatoeba.de-en.de | uniq -d | wc -l`
Windows: `(Get-Content Tatoeba.de-en.de | Group-Object | Where-Object Count -gt 1).Count`

**7. Bereinigte, sortierte Version erstellen**

Mac: `sort -u Tatoeba.de-en.de > Tatoeba_bereinigt.de`
Windows: `Get-Content Tatoeba.de-en.de | Sort-Object -Unique | Set-Content Tatoeba_bereinigt.de`

`-u` bei `sort` sortiert und entfernt Dubletten in einem Schritt; `Sort-Object -Unique` macht unter PowerShell dasselbe.

---

## Schritt 8: Kontrolle

**8. Vergleichen Sie die Zeilenzahl vorher/nachher**

Mac: `wc -l Tatoeba_bereinigt.de`
Windows: `(Get-Content Tatoeba_bereinigt.de | Measure-Object -Line).Lines`

Stimmt die Differenz mit der Dubletten-Anzahl aus Schritt 6 überein?

---

## Diskussion (Plenum)

- Warum enthält gerade das Moses-Format Dubletten, das TMX-Format aber nicht? *(Tipp: unterschiedliche Filterlogik bei der Erstellung.)*
- **Wichtiger Hinweis für die Praxis:** Wir haben hier nur die deutsche Seite bereinigt. Bei einem echten zweisprachigen Korpus dürfte man das **nie isoliert auf einer Sprachseite** tun – dadurch geht die Zeile-für-Zeile-Ausrichtung zur englischen Datei verloren! In der Praxis müsste man Dubletten anhand von **Satzpaaren** (nicht einzelnen Zeilen) entfernen. Das ist ein guter Vorgeschmack auf die Herausforderungen im Abschlussprojekt.

---

## Hinweis zu `grep`/`rg` in dieser Übung

Diese Übung braucht keinen Text-Suchbefehl wie `grep` – hier geht es ums Zählen und Bereinigen (`wc`, `sort`, `uniq`). Falls Sie in der Diskussion einen bestimmten Begriff im Korpus suchen wollen, funktioniert das wie in 2.4:

Mac: `grep "Begriff" Tatoeba.de-en.de`
Windows (mit ripgrep): `rg "Begriff" Tatoeba.de-en.de`

