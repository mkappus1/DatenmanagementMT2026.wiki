# Lektion 4: Webscraping mit trafilatura

In den bisherigen Lektionen haben Sie mit Textdaten gearbeitet, die schon vorhanden waren: Translation Memories im TMX-Format, Beispieltexte und Testdateien. In dieser Lektion gehen wir einen Schritt zurück und fragen: **Woher bekommt man solche Daten überhaupt?**

Eine wichtige Quelle kennen Sie bereits aus Lektion 2: das Korpus-Repository OPUS. Eine zweite, sehr naheliegende Quelle sind **mehrsprachige Webseiten**. Gerade in der Schweiz veröffentlichen Behörden, Hochschulen und Unternehmen viele Inhalte in mehreren Landessprachen. Diese Texte sind oft sorgfältig übersetzt und damit wertvolles Material für Translation Memories, Terminologiearbeit oder das Training von MT-Systemen.

Das automatisierte Herunterladen solcher Inhalte nennt man **Webscraping**.

---

## Lernziele

Nach dieser Lektion können Sie:

- erklären, was Webscraping ist und wozu man es im Datenmanagement für die MT braucht
- beschreiben, warum man für Webscraping spezielle Werkzeuge wie *trafilatura* braucht
- die Datei `robots.txt` einer Website finden und grob interpretieren
- einschätzen, was Sie mit heruntergeladenen Texten tun dürfen und was nicht
- mit dem Skript `texte_herunterladen.py` den Text von Webseiten herunterladen
- zwei Sprachversionen einer Webseite vergleichen und beurteilen, ob sich daraus ein Translation Memory bauen liesse.

---

## Aufbau der Lektion

| Abschnitt                                                                               | Inhalt                                                        |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [4.1 Was ist Webscraping?](4.1-Was-ist-Webscraping)                                     | Grundidee, Anwendungsfälle und warum HTML allein nicht reicht |
| [4.2 Regeln und Fairness](4.2-Regeln-und-Fairness-robots.txt-und-Sitemaps)              | `robots.txt`, Sitemaps und was rechtlich zu beachten ist      |
| [4.3 trafilatura und das Skript](4.3-trafilatura-installieren-und-das-Skript-verwenden) | Installation und Arbeit mit `texte_herunterladen.py`          |
| [4.4 Übung: Mein zweisprachiges Mini-Korpus](4.4-Übung-Mein-zweisprachiges-Mini-Korpus) | Die angewandte Übung zur Lektion                              |

---

## Voraussetzungen

- Python ist installiert (siehe [Python installieren](Anhang‐3A‐Python‐installieren)).
- Sie wissen, wie Sie ein Python-Skript bearbeiten und starten (siehe [Mit dem Python-Skript arbeiten](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%905%E2%80%901-Mit-dem-Python%E2%80%90Skript-arbeiten)).
- Sie kennen die Befehle aus Lektion 1 und 2 (`cd`, `ls`, `cat`) und das Skript `regex_suche.py` aus Lektion 3. Beides brauchen Sie in der Übung wieder.

---

## Das Anwendungsbeispiel dieser Lektion

Stellen Sie sich vor, Sie sollen für eine Übersetzungsagentur ein kleines zweisprachiges Korpus zu Alltagsthemen in der Schweiz aufbauen – zum Beispiel Deutsch–Französisch oder Deutsch–Italienisch. Später soll daraus vielleicht ein Translation Memory entstehen.

Als Quelle verwenden wir **[ch.ch](https://www.ch.ch)**, das Informationsportal von Bund, Kantonen und Gemeinden. Es erklärt Themen wie Wohnen, Arbeit oder Steuern in einfacher Sprache – und zwar in fünf Sprachen: Deutsch, Französisch, Italienisch, Rätoromanisch und Englisch.

---

Im nächsten Abschnitt klären wir, [was Webscraping eigentlich ist](4.1-Was-ist-Webscraping).
