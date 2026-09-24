# 3.1 Warum reguläre Ausdrücke?

In Lektion 2 haben Sie mit `grep` nach Wörtern in TMX-Dateien gesucht. Das funktioniert gut, solange Sie genau wissen, wonach Sie suchen. Schwierig wird es, wenn Sie nicht ein bestimmtes Wort suchen, sondern eine *Art* von Zeichenfolge: irgendeine Zahl, irgendeine E-Mail-Adresse, jedes Segment, das mit einem Kleinbuchstaben beginnt.

Genau dafür gibt es **reguläre Ausdrücke** (kurz: Regex). Ein regulärer Ausdruck beschreibt nicht einen konkreten Text, sondern ein **Muster**, auf das viele verschiedene Texte passen können. Übrigens: Das «re» in `grep` steht für *regular expression*. Sie haben in Lektion 2 also bereits mit Regex gearbeitet, ohne es zu wissen.

Regex ist kein Selbstzweck, sondern spart in der Übersetzungspraxis oft Stunden manueller Arbeit.

## Wo Ihnen Regex im Berufsalltag begegnet

Reguläre Ausdrücke sind kein Spezialwissen für Programmierer:innen. Sie begegnen Ihnen in vielen Werkzeugen, die Sie als Übersetzer:in oder Sprachspezialist:in ohnehin nutzen:

- **CAT-Tools:** Trados Studio und memoQ unterstützen Regex in der Suchen-und-Ersetzen-Funktion. Auch Qualitätsprüfungen (z. B. in Xbench oder memoQ QA) lassen sich mit eigenen Regex-Regeln erweitern.
- **Texteditoren:** VS Code, Notepad++ und viele andere Editoren bieten beim Suchen eine Regex-Option.
- **Programmiersprachen:** In Python werden reguläre Ausdrücke eingesetzt, um ganze Dateien oder Korpora automatisch zu bearbeiten.

Was Sie in dieser Lektion lernen, können Sie also auch direkt in Ihren Übersetzungswerkzeugen anwenden – ganz ohne Kommandozeile oder Python.

## Drei typische Situationen

**Zahlen prüfen**
Zahlen gehören zu den häufigsten Fehlerquellen beim Übersetzen: Sie werden vergessen, vertauscht oder falsch formatiert (etwa `1,000.50` statt der Schweizer Schreibweise `1'000.50`). Statt jedes Segment einer TMX-Datei einzeln zu lesen, findet ein Muster wie `\d+` alle Zahlen auf einen Schlag.

**Unerwünschtes herausfiltern**
Texte aus dem Web enthalten oft E-Mail-Adressen, Links oder andere Elemente, die in einem Korpus nichts zu suchen haben. Bevor Sie ein solches Korpus weiterverwenden, etwa für das Alignment oder das Training eines MT-Systems, lassen sich diese Elemente mit einem passenden Muster automatisch finden und entfernen.

**Konsistenz prüfen**
Beginnen wirklich alle Segmente mit einem Grossbuchstaben? Hat sich irgendwo ein «ß» eingeschlichen, das in Schweizer Texten nicht vorkommen sollte? Werden durchgehend «Guillemets» verwendet, oder mischen sich „deutsche“ Anführungszeichen dazwischen? Ein Muster zeigt es in Sekunden, ganz ohne die Datei von Hand durchzugehen.

## Was Sie erwartet – und was nicht

Reguläre Ausdrücke sehen auf den ersten Blick kryptisch aus. Keine Sorge: Sie müssen keine Muster auswendig lernen. Auch Profis schlagen nach und testen ihre Ausdrücke in Online-Tools, bevor sie sie einsetzen. Ziel dieser Lektion ist, dass Sie die wichtigsten Bausteine verstehen und einfache Muster lesen, anpassen und selbst schreiben können.

Dazu gehen wir in vier Schritten vor:

1. Sie erfahren, was ein regulärer Ausdruck genau ist (3.2).
2. Sie lernen die wichtigsten Bausteine kennen (3.3).
3. Sie probieren diese interaktiv in einem Online-Tool aus (3.4).
4. Sie wenden sie mit einem kleinen Python-Skript auf ganze Dateien an (3.5–3.6).

## Zum Nachdenken

Denken Sie an Ihre letzte Übersetung oder Korrektur: Gab es eine Stelle, an der Sie viele ähnliche Dinge von Hand geprüft oder geändert haben? Wie würden Sie das «Muster» dahinter in Worten beschreiben?

---

*Weiter: [3.2 Was ist ein regulärer Ausdruck?](3‐2-Was-ist-ein-regulaerer-Ausdruck)*