# 3.2 Was ist ein regulärer Ausdruck?

Am Ende von 3.1 haben Sie überlegt, wie Sie ein Muster in Worten beschreiben würden. Genau das ist der Kern eines regulären Ausdrucks: Er beschreibt ein Muster – nur nicht in Alltagssprache, sondern in einer knappen, festgelegten Schreibweise, die der Computer versteht.

## Muster statt exakter Text

Bei einer gewöhnlichen Suche geben Sie genau den Text ein, den Sie finden möchten: Die Suche nach «42» findet 42, aber nicht 17 oder 2026. Ein regulärer Ausdruck sucht dagegen nach einer **Struktur**. Statt «finde genau die Zahl 42» sagen Sie: «finde eine Zahl, egal welche».

Die Stellen in einem Text, auf die ein Muster passt, nennt man **Treffer** (englisch: *match*).

## Ein erstes Beispiel

Die Beschreibung «eine oder mehrere Ziffern hintereinander» lautet in Regex-Schreibweise:

`\d+`

- `\d` steht für eine beliebige Ziffer von 0 bis 9 (*d* wie *digit*).
- `+` bedeutet «das Vorherige einmal oder mehrmals».

Dieses eine Muster passt auf ganz unterschiedliche Texte:

| Text | Treffer |
|---|---|
| Bitte in Zimmer 42 melden. | `42` |
| Die Sitzung beginnt um 9 Uhr. | `9` |
| Das Projekt kostet CHF 1200. | `1200` |
| In diesem Satz steht keine Zahl. | – (kein Treffer) |

## Ein Beispiel aus der Sprachpraxis

Muster funktionieren nicht nur für Zahlen, sondern auch für Wörter. Das Muster

`Übersetz\w*`

findet alle Wörter, die mit «Übersetz» beginnen: *Übersetzung*, *Übersetzer*, *Übersetzerin*, *Übersetzungen*. Der Teil `\w*` steht dabei für «beliebig viele weitere Wortzeichen» – also für den Rest des Wortes, wie auch immer er lautet.

Übrigens: *übersetzen* (klein geschrieben) findet dieses Muster nicht. Reguläre Ausdrücke unterscheiden zwischen Gross- und Kleinschreibung. Dazu später mehr.

## Kennen Sie schon: Wildcards

In Lektion 1 haben Sie mit `rm *.txt` alle Textdateien in einem Verzeichnis gelöscht. Das `*` war dort ein Platzhalter für «beliebiger Dateiname». Reguläre Ausdrücke funktionieren nach demselben Prinzip, sind aber viel ausdrucksstärker: Sie können genau festlegen, *welche Art* von Zeichen an einer Stelle stehen darf und *wie oft*.

> **Achtung:** Das Zeichen `*` hat in Regex eine andere Bedeutung als in der Kommandozeile. Dort steht es für «beliebige Zeichen», in Regex hingegen für «das Vorherige beliebig oft, auch keinmal» – wie im Beispiel `\w*` oben. Diese Verwechslung ist eine der häufigsten Fehlerquellen.

## Warum das so nützlich ist

Ein und dasselbe Muster lässt sich auf beliebig viele Texte anwenden, ohne dass Sie es für jeden Einzelfall neu schreiben müssen. Genau das macht Regex für grosse Textmengen wie TMX-Dateien oder Korpora so wertvoll: Sie formulieren das Muster einmal, und der Computer prüft Tausende von Segmenten in Sekunden.

Die einzelnen Bausteine wie `\d`, `\w`, `+` und `*` lernen Sie im nächsten Abschnitt systematisch kennen.

---
*Zurück: [3.1 Warum reguläre Ausdrücke?](3.1-Warum-reguläre-Ausdrücke) · Weiter: [3.3 Die wichtigsten Bausteine](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%903-Die-wichtigsten-Bausteine)*