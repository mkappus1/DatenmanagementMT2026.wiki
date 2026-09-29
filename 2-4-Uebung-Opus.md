Hier die ausführlichere Version, mit expliziter Erklärung, dass ursprünglich ein echter OPUS-Download vorgesehen war:

---

# Übung: Ein kleines Korpus zählen und bereinigen

*(für Mac Terminal und Windows PowerShell)*

## Szenario

Sie möchten für ein Projekt ein kleines zweisprachiges Korpus als Ausgangsmaterial nutzen. Bevor man mit einem Korpus weiterarbeitet, lohnt sich immer ein kurzer Blick hinein: Wie viele Sätze sind es wirklich? Und stecken Dubletten drin, die man vor der Weiterverarbeitung bereinigen sollte?

> **Hintergrund:** Reale Korpora – z. B. von [[OPUS](https://opus.nlpl.eu/corpora)](https://opus.nlpl.eu/corpora) im Moses-Format (reine, zeilenweise ausgerichtete Textdateien) – enthalten oft alle nicht leeren Einheiten aus dem Alignment-Prozess, **inklusive Dubletten**. TMX-Downloads derselben Quelle liefern dagegen meist nur eindeutige Einheiten, weil bei der TMX-Erstellung eine andere Filterlogik angewendet wird. Grund genug, sich beim Moses-Format die Mühe der Dublettensuche zu machen.

> **Ursprünglich war für diese Übung ein echter Download vom OPUS-Korpus "Tatoeba" (Sprachpaar Deutsch–Englisch, Moses-Format) vorgesehen** – Sie hätten die Datei über [[opus.nlpl.eu/corpora](https://opus.nlpl.eu/corpora)](https://opus.nlpl.eu/corpora) selbst heruntergeladen und entpackt. Das bildet den Praxisfall am realistischsten ab: In der Praxis suchen Sie sich Ihr Korpus ja auch selbst zusammen.
>
> **Warum wir stattdessen eine vorbereitete Übungsdatei verwenden:** Echte OPUS-Korpora haben schnell mehrere Hunderttausend bis Millionen Zeilen. Das bringt zwei praktische Probleme mit sich:
> 1. **Verarbeitungsdauer:** Gerade der Dubletten-Befehl mit `Group-Object` unter PowerShell wird bei solchen Dateigrössen spürbar langsam (teils mehrere Minuten Wartezeit für einen einzigen Befehl) – das lenkt vom eigentlichen Lernziel ab.
> 2. **Download-/Entpack-Zeit:** Grosse ZIP-Dateien herunterzuladen und zu entpacken kostet zusätzlich Zeit, die in einer Unterrichtseinheit oft fehlt.
>
> Damit Sie sich in dieser Übung auf die Befehle selbst konzentrieren können statt auf Wartezeiten, nutzen wir eine kleine, eigens vorbereitete Übungsdatei (`uebung.de-it.de`, 500 Zeilen, davon 20 bewusst eingefügte Dubletten). Das Prinzip – Zählen, Dubletten finden, bereinigen – ist exakt dasselbe wie bei einem grossen OPUS-Korpus, nur die Wartezeit fällt weg. Wer möchte, kann die hier gelernten Befehle im Anschluss gerne auf ein echtes OPUS-Korpus anwenden (siehe Abschlussprojekt).

---

## Schritte 1–2: Datei bereitstellen und reinschauen

**1. Übungsdatei bereitlegen**

Speichern Sie die Datei `uebung.de-it.de` in einem Arbeitsverzeichnis Ihrer Wahl. (Im Unterschied zu einem echten OPUS-Download entfällt hier das Herunterladen und Entpacken – die Datei liegt bereits fertig vor.)

**2. Kurz reinschauen**

Auch bei kleineren Dateien ist es eine gute Angewohnheit, sich vor der Weiterverarbeitung die ersten Zeilen anzusehen – bei einer echten, grossen Korpusdatei ist das sogar Pflicht, da sich diese nicht mehr sinnvoll im grafischen Editor öffnen lässt.

Mac: `cd pfad/zum/ordner` dann `head uebung.de-it.de`
Windows: `cd pfad\zum\ordner` dann `Get-Content uebung.de-it.de -TotalCount 10`

Eine Zeile entspricht einem Satz.

---

## Schritte 3–6: Zählen und Dubletten aufspüren

**3. Wie viele Sätze enthält die Datei?**

Mac: `wc -l uebung.de-it.de`
Windows: `(Get-Content uebung.de-it.de | Measure-Object -Line).Lines`

**4. Gibt es Dubletten – also Sätze, die mehrfach vorkommen?**

Mac: `sort uebung.de-it.de | uniq -d`
Windows: `Get-Content uebung.de-it.de | Group-Object | Where-Object Count -gt 1 | Select-Object -ExpandProperty Name`

Das zeigt alle Zeilen an, die mindestens doppelt vorhanden sind. *(Unter Mac muss dafür erst sortiert werden, weil `uniq` nur direkt aufeinanderfolgende Duplikate erkennt – PowerShells `Group-Object` braucht das nicht, weil es alle gleichen Zeilen über die ganze Datei hinweg gruppiert, unabhängig von der Reihenfolge. Bei einer sehr grossen Datei ist das allerdings genau der Grund, warum `Group-Object` spürbar länger braucht als `sort | uniq`.)*

**5. Wie viele Dubletten sind es genau?**

Mac: `sort uebung.de-it.de | uniq -d | wc -l`
Windows: `(Get-Content uebung.de-it.de | Group-Object | Where-Object Count -gt 1).Count`

**6. Bereinigte, sortierte Version erstellen**

Mac: `sort -u uebung.de-it.de > uebung_bereinigt.de`
Windows: `Get-Content uebung.de-it.de | Sort-Object -Unique | Set-Content uebung_bereinigt.de`

`-u` bei `sort` sortiert und entfernt Dubletten in einem Schritt; `Sort-Object -Unique` macht unter PowerShell dasselbe.

---

## Schritt 7: Kontrolle

**7. Vergleichen Sie die Zeilenzahl vorher/nachher**

Mac: `wc -l uebung_bereinigt.de`
Windows: `(Get-Content uebung_bereinigt.de | Measure-Object -Line).Lines`

Stimmt die Differenz mit der Dubletten-Anzahl aus Schritt 5 überein?

---

## Diskussion (Plenum)

- Warum enthält gerade das Moses-Format oft Dubletten, ein TMX-Format der gleichen Quelle aber meist nicht? *(Tipp: unterschiedliche Filterlogik bei der Erstellung.)*
- **Wichtiger Hinweis für die Praxis:** Wir haben hier nur die deutsche Seite bereinigt. Bei einem echten zweisprachigen Korpus dürfte man das **nie isoliert auf einer Sprachseite** tun – dadurch geht die Zeile-für-Zeile-Ausrichtung zur zweiten Sprache verloren! (Zum Test: `uebung.de-it.it` liegt parallel dazu und enthält an denselben Zeilenpositionen die Dubletten.) In der Praxis müsste man Dubletten anhand von **Satzpaaren** (nicht einzelnen Zeilen) entfernen. Das ist ein guter Vorgeschmack auf die Herausforderungen im Abschlussprojekt – dort arbeiten Sie dann auch wieder mit einem echten, selbst zusammengestellten Korpus.

---

## Hinweis zu `grep`/`rg` in dieser Übung

Diese Übung braucht keinen Text-Suchbefehl wie `grep` – hier geht es ums Zählen und Bereinigen (`wc`, `sort`, `uniq`). Falls Sie in der Diskussion einen bestimmten Begriff im Korpus suchen wollen, funktioniert das wie in 2.4:

Mac: `grep "Begriff" uebung.de-it.de`
Windows (mit ripgrep): `rg "Begriff" uebung.de-it.de`