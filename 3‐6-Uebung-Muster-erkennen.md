# 3.6 Übung: Muster erkennen

> **Zur Erinnerung aus Lektion 2:** Wenn Sie zwei Dateien mit Ausgangs- und Zielsprache haben – woran würden Sie erkennen, ob sie zueinander passen? Mit den Werkzeugen dieser Lektion lässt sich das jetzt konkret angehen.

**Ziel:** In dieser Abschlussübung wenden Sie alles an, was Sie in dieser Lektion gelernt haben – an einem realistischen Beispiel. Sie prüfen die deutsche Übersetzung einiger Texte für ein Kundenportal: zuerst interaktiv in regex101, dann mit dem Skript aus [3.5](3.5-Anwendung-in-Python) und schliesslich im Vergleich mit dem englischen Ausgangstext.

## Vorbereitung

Erstellen Sie im Ordner `lektion3` (siehe [3.5](3.5-Anwendung-in-Python)) zwei neue Dateien.

**`kundenportal_en.txt`** – der englische Ausgangstext:

```text
Please report to room 42.
Hello, how can I help you?
The delivery (see attachment) has been delayed.
Contact: info@beispiel.ch
The appointment has been moved to 15 May.
Welcome to the new customer portal
Refunds are made within 14 days.
Further information (optional) in the manual.
Your account has been activated successfully.
An error occurred while loading the page
```

**`kundenportal_de.txt`** – die deutsche Übersetzung:

```text
Bitte in Zimmer 42 melden.
guten Tag, wie kann ich helfen?
Die Lieferung (siehe Anhang) verzögert sich.
Kontakt: info@beispiel.ch
Der Termin wurde auf den 15. Mai verschoben.
willkommen im neuen Kundenportal
Rückerstattung erfolgt innerhalb von 10 Tagen.
Weitere Informationen (optional) im Handbuch.
Ihr Konto wurde erfolgreich aktiviert.
fehler beim Laden der Seite aufgetreten
```

Fügen Sie die **deutsche** Übersetzung zusätzlich in regex101 in das Feld **Test String** ein.

## Teil 1 – Muster finden (in regex101)

**Aufgabe 1 – Zahlen finden**
Finden Sie ein Muster, das alle Zahlen im Text markiert (z. B. `42`, `15`, `10`).
*Hinweis:* Ein Baustein aus [3.3](3.3-Die-wichtigsten-Bausteine) erkennt eine einzelne Ziffer, mit `+` beliebig oft wiederholt.

**Aufgabe 2 – Klammern finden**
Finden Sie ein Muster, das alle Ausdrücke in runden Klammern markiert, z. B. `(siehe Anhang)`.
*Hinweis:* Runde Klammern müssen mit `\` maskiert werden: `\(` und `\)`. Denken Sie auch an den Tipp «Gierig vs. genau» aus 3.3.

**Aufgabe 3 – Fehlende Grossschreibung finden**
Finden Sie ein Muster, das nur Segmente markiert, die nicht mit einem Grossbuchstaben beginnen.
*Hinweis:* `^` steht für den Zeilenanfang, `[a-zäöü]` für einen Kleinbuchstaben inkl. Umlaute.

Notieren Sie sich Ihre drei Muster – Sie brauchen sie in Teil 2 wieder.

## Teil 2 – Anwendung auf die ganze Datei (Python-Skript)

1. Öffnen Sie das Skript `regex_suche.py` aus [3.5](3.5-Anwendung-in-Python) und ändern Sie den Dateinamen: `DATEINAME = "kundenportal_de.txt"`
2. Setzen Sie Ihr erstes Muster aus Teil 1 bei `MUSTER = r"..."` ein.
3. Führen Sie das Skript aus und notieren Sie die Trefferzahl.
4. Wiederholen Sie die Schritte 2–3 für Ihre beiden anderen Muster.

Zur Selbstkontrolle: Bei allen drei Mustern sollte das Skript **2 oder 3 von 10 Zeilen** melden. Stimmen die Treffer mit denen in regex101 überein?

## Teil 3 – Passen Ausgangstext und Übersetzung zusammen?

Jetzt kommen wir auf die Frage aus Lektion 2 zurück. Zahlen gehören zu den Dingen, die in einer Übersetzung unverändert bleiben sollten – ein idealer Ansatzpunkt für eine automatische Prüfung.

1. Setzen Sie im Skript das Muster `\d+` ein und führen Sie es für `kundenportal_de.txt` aus.
2. Ändern Sie den Dateinamen auf `kundenportal_en.txt` und führen Sie das Skript nochmals aus.
3. Vergleichen Sie die beiden Ausgaben:
   - Enthalten beide Dateien gleich viele Zeilen?
   - Stehen die Zahlen jeweils in denselben Zeilen?
   - Stimmen die Zahlen überein?

<details>
<summary>Lösung</summary>

Beide Dateien haben 10 Zeilen, und die Zahlen stehen jeweils in den Zeilen 1, 5 und 7. In **Zeile 7** weichen sie aber voneinander ab: Der Ausgangstext spricht von **14** Tagen, die Übersetzung von **10** Tagen. Ein klassischer Übersetzungsfehler, der beim Lesen leicht übersehen wird.

Übrigens: Die gleiche Zeilenzahl ist eine wichtige Voraussetzung für diesen Vergleich. Fehlt in einer Datei eine Zeile, verschieben sich alle folgenden Segmente, und Zeile 7 der Übersetzung gehört plötzlich zu Zeile 8 des Originals.
</details>

**Zum Nachdenken:** Welche weiteren Elemente sollten in Ausgangstext und Übersetzung übereinstimmen und liessen sich auf dieselbe Weise prüfen?

## Bonusaufgaben (falls Zeit bleibt)

**Bonus A – Fehlende Satzzeichen**
Finden Sie alle Segmente der deutschen Datei, die **nicht** mit einem Satzzeichen (Punkt, Fragezeichen oder Ausrufezeichen) enden.
*Hinweis:* Probieren Sie zuerst `[^.]$` aus. Welche Zeile wird fälschlicherweise markiert – und warum?

**Bonus B – Datumsangaben**
Finden Sie ein Muster, das die Datumsangabe «15. Mai» erkennt, aber nicht die anderen Zahlen im Text.
*Hinweis:* Nach der Zahl folgen ein Punkt, ein Leerzeichen und ein Wort mit Grossbuchstaben am Anfang.

---

## Lösungsvorschläge

Versuchen Sie die Aufgaben zuerst selbst, bevor Sie die Lösungen aufklappen.

<details>
<summary>Teil 1 und 2</summary>

| Aufgabe | Muster | Treffer |
|---|---|---|
| 1 – Zahlen | `\d+` | Zeilen 1, 5, 7 (3 von 10) |
| 2 – Klammern | `\([^)]*\)` | Zeilen 3, 8 (2 von 10) |
| 3 – Fehlende Grossschreibung | `^[a-zäöü]` | Zeilen 2, 6, 10 (3 von 10) |

Zu Aufgabe 2: `\(.*\)` funktioniert in diesem Text ebenfalls, weil jede Zeile höchstens eine Klammer enthält. Enthält eine Zeile aber zwei Klammerausdrücke – etwa «(siehe Anhang) … (optional)» –, erfasst das gierige `.*` alles vom ersten `(` bis zum letzten `)`. Das Muster `\([^)]*\)` findet dagegen jeden Klammerausdruck einzeln: eine öffnende Klammer, beliebig viele Zeichen, die *keine* schliessende Klammer sind, dann die schliessende Klammer.
</details>

<details>
<summary>Bonus A</summary>

`[^.]$` markiert auch Zeile 2, weil sie mit einem Fragezeichen endet – und ein Fragezeichen ist nun mal kein Punkt. Richtig ist:

`[^.?!]$`

Das Muster findet die Zeilen 4, 6 und 10.

Aber: Nicht jeder Treffer ist ein Fehler. Auch im englischen Ausgangstext enden die Zeilen 6 und 10 ohne Punkt, und bei einer E-Mail-Adresse (Zeile 4) wäre ein Punkt sogar falsch. Kurze Texte in Benutzeroberflächen – Überschriften, Schaltflächen, Meldungen – kommen oft ohne Satzzeichen aus. Ein Muster findet Auffälligkeiten; ob es sich um einen Fehler handelt, entscheiden Sie.
</details>

<details>
<summary>Bonus B</summary>

`\d+\. [A-ZÄÖÜ]\w+`

Eine oder mehrere Ziffern, ein echter (maskierter) Punkt, ein Leerzeichen, ein Grossbuchstabe und der Rest des Wortes. Das Muster findet «15. Mai», nicht aber «42 melden» oder «10 Tagen», weil dort kein Punkt direkt nach der Zahl steht.
</details>

---

## Rückblick auf Lektion 3

In dieser Lektion haben Sie gelernt,

- was reguläre Ausdrücke sind und wo sie Ihnen in der Übersetzungspraxis begegnen,
- wie Sie mit wenigen Bausteinen Muster für Zahlen, Wörter, Zeichenklassen und Positionen im Text formulieren,
- wie Sie Muster in regex101 testen und
- wie Sie sie mit einem Python-Skript auf ganze Dateien anwenden – bis hin zum Vergleich von Ausgangstext und Übersetzung.

**Ausblick:** In Lektion 4 sammeln Sie mit Webscraping eigene Texte aus dem Internet. Solche Texte sind selten sauber: Sie enthalten Links, E-Mail-Adressen, doppelte Leerzeichen und andere Überbleibsel. Genau hier kommen Ihre Regex-Kenntnisse wieder zum Einsatz.

---
*Zurück: [3.5 Anwendung in Python](3.5-Anwendung-in-Python) · Weiter: [Lektion 4 – Webscraping mit trafilatura](4.1-Warum-Webscraping)*