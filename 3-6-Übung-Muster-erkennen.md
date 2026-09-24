# 3.6 Übung: Muster erkennen

> **Zur Erinnerung aus Lektion 2:** Wenn Sie zwei Dateien mit Ausgangs- und Zielsprache haben – woran würden Sie erkennen, ob sie zueinander passen? Mit den Werkzeugen dieser Lektion lässt sich das jetzt konkret angehen.

**Ziel:** Sie finden für drei typische Aufgaben aus der Übersetzungspraxis ein passendes Muster – zuerst interaktiv in regex101, danach angewendet auf eine ganze Datei mit dem Skript aus [3.5](3.5-Anwendung-in-Python).

## Vorbereitung

Erstellen Sie eine Datei `segmente.txt` mit folgendem Beispieltext:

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

Fügen Sie denselben Text auch in regex101 in das Feld **Test String** ein.

## Teil 1 – Muster finden (in regex101)

**Aufgabe 1 – Zahlen finden**
Finden Sie ein Muster, das alle Zahlen im Text markiert (z. B. `42`, `15`, `10`).
*Hinweis:* Ein Baustein aus [3.3](3.3-Die-wichtigsten-Bausteine) erkennt eine einzelne Ziffer, mit `+` beliebig oft wiederholt.

**Aufgabe 2 – Klammern finden**
Finden Sie ein Muster, das alle Segmente mit einem Ausdruck in runden Klammern markiert, z. B. `(siehe Anhang)`.
*Hinweis:* Runde Klammern müssen mit `\` maskiert werden: `\(` und `\)`.

**Aufgabe 3 – Fehlende Grossschreibung finden**
Finden Sie ein Muster, das nur Segmente markiert, die nicht mit einem Grossbuchstaben beginnen.
*Hinweis:* `^` steht für den Zeilenanfang, `[a-zäöü]` für einen Kleinbuchstaben inkl. Umlaute.

Notieren Sie sich Ihre drei Muster – Sie brauchen sie in Teil 2 wieder.

## Teil 2 – Anwendung auf die ganze Datei (Python-Skript)

5. Setzen Sie eines Ihrer Muster aus Teil 1 im Skript aus [3.5](3.5-Anwendung-in-Python) bei `MUSTER = r"..."` ein.
6. Führen Sie das Skript aus und notieren Sie die Trefferzahl.
7. Wiederholen Sie die Schritte 5–6 für Ihre anderen beiden Muster.
8. Vergleichen Sie Ihre Ergebnisse mit Ihrer Sitznachbarin / Ihrem Sitznachbarn.

## Bonusaufgabe (falls Zeit bleibt)

Finden Sie ein Muster, das E-Mail-Adressen erkennt (im Beispieltext: `info@beispiel.ch`).
*Hinweis:* Eine E-Mail-Adresse besteht grob aus Zeichen, dann `@`, dann Zeichen, dann einem Punkt, dann Zeichen. Es muss nicht perfekt für jede denkbare Adresse sein.

---

## Lösungsvorschläge

*Nicht vorher lesen – erst nach eigenem Versuch!*

| Aufgabe | Muster |
|---|---|
| 1 – Zahlen | `\d+` |
| 2 – Klammern | `\(.*\)` |
| 3 – Fehlende Grossschreibung | `^[a-zäöü]` |
| Bonus – E-Mail | `\S+@\S+\.\S+` |

---
*Zurück: [3.5 Anwendung in Python](3.5-Anwendung-in-Python) · Weiter: [Lektion 4 – Webscraping mit trafilatura](4.1-Warum-Webscraping)*
