# 3.1 Warum reguläre Ausdrücke?

In dieser Lektion lernen Sie reguläre Ausdrücke (kurz: Regex) kennen – ein Werkzeug, mit dem Sie Muster in Texten erkennen, durchsuchen und gezielt verändern können. Regex ist kein Selbstzweck, sondern spart in der Übersetzungspraxis oft Stunden manueller Arbeit.

Drei typische Situationen, in denen Regex hilft:

**Zahlen finden**
Wie viele Segmente einer TMX-Datei enthalten eine Zahl, die beim Übersetzen leicht übersehen wird? Statt jedes Segment einzeln zu lesen, findet ein Muster wie `\d+` alle Treffer auf einen Schlag.

**URLs und Adressen filtern**
Bevor Sie ein Korpus fürs Alignment vorbereiten, möchten Sie vielleicht alle E-Mail-Adressen oder Links herausfiltern. Auch das lässt sich mit einem passenden Muster automatisieren.

**Konsistenz prüfen**
Beginnen wirklich alle Segmente mit einem Grossbuchstaben? Ein Muster zeigt es in Sekunden – ganz ohne die Datei von Hand durchzugehen.

In den folgenden Abschnitten lernen Sie zunächst die wichtigsten Bausteine kennen (3.3), probieren diese interaktiv in einem Online-Tool aus (3.4) und wenden sie anschliessend mit einem kleinen Python-Skript auf ganze Dateien an (3.5–3.6).

---

*Weiter: [3.2 Was ist ein regulärer Ausdruck?](3.2-Was-ist-ein-regulaerer-Ausdruck)*
