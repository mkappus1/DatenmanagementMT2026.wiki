# Lektion 4: Webscraping mit trafilatura

In den bisherigen Lektionen haben Sie mit Textdaten gearbeitet, die schon vorhanden waren: Translation Memories im TMX-Format, Beispieltexte und Testdateien. In dieser Lektion gehen wir einen Schritt zurück und fragen: **Woher bekommt man solche Daten überhaupt?**

Eine wichtige Quelle kennen Sie bereits aus Lektion 2: das Korpus-Repository OPUS. Eine zweite, sehr naheliegende Quelle sind **mehrsprachige Webseiten**. Gerade in der Schweiz veröffentlichen Behörden, Hochschulen und Unternehmen viele Inhalte in mehreren Landessprachen. Diese Texte sind oft sorgfältig übersetzt und damit wertvolles Material für Translation Memories, Terminologiearbeit oder das Training von MT-Systemen.

Das automatisierte Herunterladen solcher Inhalte nennt man **Webscraping**.

---

## Lernziele

Nach dieser Lektion können Sie:

- erklären, was Webscraping ist und wozu man es im Datenmanagement für die MT braucht,
- beschreiben, warum man für Webscraping spezielle Werkzeuge wie *trafilatura* braucht,
- die Datei `robots.txt` einer Website finden und grob interpretieren,
- einschätzen, was Sie mit heruntergeladenen Texten tun dürfen und was nicht,
- mit dem Skript `texte_herunterladen.py` den Text einzelner oder mehrerer Webseiten herunterladen,
- zwei Sprachversionen einer Webseite vergleichen und beurteilen, ob sich daraus ein Translation Memory bauen liesse,
- ein kleines mehrsprachiges Korpus aufbauen und seine Qualität mit Stichproben prüfen.

---

## Aufbau der Lektion

| Abschnitt | Inhalt |
|---|---|
| [4.1 Was ist Webscraping?](4.1-Was-ist-Webscraping) | Grundidee, Anwendungsfälle und warum HTML allein nicht reicht |
| [4.2 Regeln und Fairness](4.2-Regeln-und-Fairness-robots.txt-und-Sitemaps) | `robots.txt`, Sitemaps und was rechtlich zu beachten ist |
| [4.3 trafilatura und das Skript](4.3-trafilatura-installieren-und-das-Skript-verwenden) | Installation und Arbeit mit `texte_herunterladen.py` |
| [4.4 Übung: Mein mehrsprachiges Korpus in Leichter Sprache](4.4-Übung-Mein-zweisprachiges-Mini-Korpus) | Die angewandte Übung zur Lektion |

---

## Voraussetzungen

- Python ist installiert (siehe [Anhang 3A: Python installieren](https://github.com/mkappus1/DatenmanagementMT2026/wiki/Anhang%E2%80%903A%E2%80%90Python%E2%80%90installieren)).
- Sie wissen, wie Sie ein Python-Skript bearbeiten und starten (siehe [Mit dem Python-Skript arbeiten](https://github.com/mkappus1/DatenmanagementMT2026/wiki/3%E2%80%905%E2%80%901-Mit-dem-Python%E2%80%90Skript-arbeiten)).
- Sie kennen die Befehle aus Lektion 1 und 2 (`cd`, `ls`, `cat`) und das Skript `regex_suche.py` aus Lektion 3. Beides brauchen Sie in der Übung wieder.

---

## Das Anwendungsbeispiel dieser Lektion

Stellen Sie sich vor, Sie sollen für ein Projekt zur barrierefreien Kommunikation ein kleines mehrsprachiges Korpus in **Leichter Sprache** aufbauen – zum Beispiel Deutsch–Französisch oder Deutsch–Italienisch. Später soll daraus vielleicht ein Translation Memory entstehen.

Als Quelle verwenden wir die **[Texte in Leichter Sprache](https://www.ebgb.admin.ch/de/informationen-in-leichter-sprache-in-leichter-sprache)** des Eidgenössischen Büros für die Gleichstellung von Menschen mit Behinderungen (EBGB). Leichte Sprache verwendet kurze Sätze, einfache Wörter und eine klare Struktur. Das EBGB veröffentlicht seine Texte auf Deutsch, Französisch und Italienisch – parallele Texte in Leichter Sprache sind sonst eher selten.

---

Im nächsten Abschnitt klären wir, [was Webscraping eigentlich ist](4.1-Was-ist-Webscraping).
