# 3.3 Die wichtigsten Bausteine

Reguläre Ausdrücke bestehen aus zwei Arten von Zeichen: **gewöhnlichen Zeichen**, die für sich selbst stehen (`a` findet ein «a», `Hallo` findet «Hallo»), und **Sonderzeichen**, die eine besondere Bedeutung haben. Mit einer Handvoll solcher Sonderzeichen lassen sich bereits erstaunlich viele Aufgaben lösen.

Die Bausteine beantworten drei Fragen:

1. **Was für ein Zeichen** soll an einer Stelle stehen?
2. **Wie oft** soll es vorkommen?
3. **Wo** im Text soll es stehen?

Weitere Operatoren (Gruppen, Lookaheads, nicht-gierige Quantifizierer usw.) gibt es zwar, sie sind für unsere Übungen aber nicht nötig und werden hier bewusst nicht behandelt.

## 1. Was für ein Zeichen?

| Baustein | Bedeutung | Beispiel | Treffer |
|---|---|---|---|
| `.` | ein beliebiges Zeichen (auch Leerzeichen) | `H.us` | «Haus», «Hous», «H us» |
| `\d` | eine Ziffer (0–9) | `\d` in «Zimmer 42» | «4», «2» |
| `\w` | ein Wortzeichen (Buchstabe, Ziffer oder `_`) | `\w` in «Tag!» | «T», «a», «g» – nicht aber «!» |
| `\s` | ein Leerraum (Leerzeichen, Tabulator, Zeilenumbruch) | `\s` in «Guten Tag» | das Leerzeichen |

### Zeichenklassen: `[ ]`

In eckigen Klammern legen Sie selbst fest, welche Zeichen an einer Stelle erlaubt sind. Die Klasse steht immer für **genau ein** Zeichen.

| Muster | Bedeutung | Treffer |
|---|---|---|
| `[aeiou]` | einer der Vokale a, e, i, o, u | in «Haus»: «a», «u» |
| `[0-9]` | eine Ziffer von 0 bis 9 (gleichbedeutend mit `\d`) | «4» |
| `[A-ZÄÖÜ]` | ein Grossbuchstabe inkl. Umlaute | «Z» in «Zimmer» |
| `[Üü]bersetz` | «Übersetz» oder «übersetz» | «Übersetzung», «übersetzen» |
| `[^0-9]` | ein Zeichen, das **keine** Ziffer ist | «Z» in «Z42» |

Das letzte Beispiel zeigt: Die Klasse `[Üü]` löst das Problem der Gross- und Kleinschreibung aus 3.2.

> **Achtung:** Das `^` hat innerhalb eckiger Klammern eine andere Bedeutung als ausserhalb. Innerhalb von `[^…]` bedeutet es «alles ausser». Ausserhalb steht es für den Zeilenanfang (siehe unten).

## 2. Wie oft?

Diese Zeichen beziehen sich immer auf das Zeichen (bzw. die Klasse) **direkt davor**.

| Baustein | Bedeutung | Beispiel | passt auf | passt nicht auf |
|---|---|---|---|---|
| `+` | einmal oder öfter | `ja+` | «ja», «jaa», «jaaaa» | «j» |
| `*` | beliebig oft, **auch keinmal** | `ja*` | «j», «ja», «jaaaa» | – |
| `?` | optional (keinmal oder einmal) | `colou?r` | «color», «colour» | «colouur» |

Der Unterschied zwischen `+` und `*` wirkt klein, ist aber wichtig: `\d*` findet auch Stellen *ohne* Ziffer (nämlich «nichts»). Für Zahlen ist daher fast immer `\d+` richtig.

## 3. Wo?

| Baustein | Bedeutung | Beispiel | Bedeutung des Beispiels |
|---|---|---|---|
| `^` | Anfang der Zeile | `^Hallo` | Zeilen, die mit «Hallo» beginnen |
| `$` | Ende der Zeile | `\.$` | Zeilen, die mit einem Punkt enden |

`^` und `$` finden selbst kein Zeichen, sondern eine **Position**. Sie sind besonders nützlich, um Segmente auf einheitliche Anfänge und Enden zu prüfen.

## 4. Sonderzeichen als gewöhnliche Zeichen: Escapen

Was, wenn Sie nach einem echten Punkt, Fragezeichen oder Pluszeichen suchen? Dann setzen Sie einen Backslash `\` davor. Man nennt das **Escapen** (Maskieren).

| Muster | findet |
|---|---|
| `zhaw\.ch` | «zhaw.ch» – aber nicht «zhawXch» |
| `Warum\?` | «Warum?» |
| `\(` bzw. `\)` | eine runde Klammer |

Ohne Backslash würde `zhaw.ch` auch auf «zhaw-ch» oder «zhaw ch» passen, weil `.` für ein beliebiges Zeichen steht. Gerade bei URLs und E-Mail-Adressen ist das eine häufige Fehlerquelle.

## Bausteine kombinieren

Richtig nützlich werden die Bausteine erst in Kombination. Hier sind die Situationen aus 3.1 als fertige Muster:

| Aufgabe | Muster | Erklärung |
|---|---|---|
| Segmente, die mit einem Kleinbuchstaben beginnen | `^[a-zäöü]` | Zeilenanfang, gefolgt von einem Kleinbuchstaben |
| Ein «ß» im Schweizer Text | `ß` | ein gewöhnliches Zeichen genügt |
| Deutsche statt Schweizer Anführungszeichen | `[„“]` | eines der beiden Zeichen |
| Doppelte Leerzeichen | `\s\s+` | ein Leerraum, gefolgt von mindestens einem weiteren |
| Zahlen mit Schweizer Tausendertrennzeichen | `\d[\d']*` | eine Ziffer, gefolgt von beliebig vielen Ziffern oder Apostrophen – findet «1'000» als *einen* Treffer |
| Wörter der Wortfamilie «Übersetzung» | `[Üü]bersetz\w*` | «Übersetz» oder «übersetz», gefolgt vom Rest des Wortes |

## Praktische Tipps

- **Immer zuerst testen:** Probieren Sie ein Muster nie direkt im Skript aus – vergewissern Sie sich zuerst in [regex101](3.4-Ausprobieren-in-regex101), dass es passt.
- **Gierig vs. genau:** `*` und `+` greifen sich standardmässig so viel Text wie möglich. Ein Beispiel aus einer TMX-Datei: Das Muster `<.*>` soll ein Tag finden, erfasst in `<seg>Guten Tag</seg>` aber die *gesamte* Zeile, vom ersten `<` bis zum letzten `>`. Präziser ist `<[^>]*>`: ein `<`, dann beliebig viele Zeichen, die **kein** `>` sind, dann ein `>`. So werden `<seg>` und `</seg>` einzeln gefunden.
- **Cheatsheet nutzen:** regex101 zeigt im Bereich «Quick Reference» eine Übersicht aller Symbole an. Auswendig lernen ist nicht nötig.
- **Klein anfangen:** Bauen Sie ein Muster Schritt für Schritt auf und prüfen Sie nach jedem Baustein, ob die Treffer noch stimmen.

## Kurzübersicht

| Baustein | Bedeutung |
|---|---|
| `.` | ein beliebiges Zeichen |
| `\d` / `\w` / `\s` | Ziffer / Wortzeichen / Leerraum |
| `[abc]` / `[^abc]` | eines dieser Zeichen / keines dieser Zeichen |
| `+` / `*` / `?` | einmal oder öfter / beliebig oft / optional |
| `^` / `$` | Zeilenanfang / Zeilenende |
| `\` | macht aus einem Sonderzeichen ein gewöhnliches Zeichen |

---
*Zurück: [3.2 Was ist ein regulärer Ausdruck?](3.2-Was-ist-ein-regulärer-Ausdruck) · Weiter: [3.4 Ausprobieren in regex101](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%904-Ausprobieren-in-regex101)*