## 2.1 Einführung TMX

In dieser Lektion geht es um den Umgang mit TMX-Dateien und um grundlegende Kommandozeilen-Werkzeuge zur Bearbeitung und Analyse solcher Daten und anderer mehrsprachiger Korpora.

### Inhalte der Lektion

- Einführung in TMX (möglicherweise schon bekannt)
- Praktische Übung: Bearbeiten von TMX-Dateien in der Kommandozeile
- Exkurs: OPUS Corpora und Vorverarbeitung mehrsprachiger Korpusdateien
- Anhang / Nachschlagewerk: Überblick über Tools für TMX-Dateien sowie die wichtigsten Terminal- und PowerShell-Befehle

### Voraussetzungen für diese Lektion

- Ein funktionierendes Terminal: **Terminal** auf dem Mac oder **PowerShell** unter Windows (siehe [Lektion 1](https://github.com/mkappus1/DatenmanagementMT2026/wiki/Lektion-1-%E2%80%90-Kommandozeile-und-Dateisystem))

### Motivation

In diesem Block beschäftigen wir uns mit dem Anzeigen und Bearbeiten von Dateien in der Kommandozeile. Dabei liegt der Fokus auf dem TMX-Dateiformat, weil es:

- für viele Übersetzer:innen ein bekanntes und relevantes Format ist.
- auch beim Training und bei der Feinanpassung von NMT-Systemen nützlich sein kann,
- ein XML-basiertes Format ist, sodass sich viele Konzepte auch auf andere XML-basierte Formate übertragen lassen.

> **Hinweis:** Viele der hier gezeigten Befehle sind besonders im Umgang mit grossen Dateien sinnvoll. Aus Gründen der Anschaulichkeit arbeiten wir im Kurs aber immer wieder auch mit kleineren Dateien, für die es allenfalls effizientere Werkzeuge gäbe. Verwenden Sie trotzdem, wann immer möglich, die hier vorgestellten Kommandozeilen-Tools – Sie können sie später auch für andere Aufgaben einsetzen.

### Was ist eine TMX-Datei?

**TMX** (*Translation Memory eXchange*) ist ein standardisiertes, XML-basiertes Austauschformat für Translation Memories. Es erlaubt es, Übersetzungspaare zwischen verschiedenen CAT-Tools auszutauschen, unabhängig vom jeweiligen Hersteller.

Eine TMX-Datei besteht im Kern aus zwei Elementtypen:

- **`<tu>`** (*translation unit*): eine einzelne Übersetzungseinheit, meist ein Satz oder Segment, das in mehreren Sprachen vorliegt.
- **`<tuv>`** (*translation unit variant*): die sprachspezifische Variante innerhalb einer `<tu>` – jede `<tu>` enthält also mehrere `<tuv>`-Elemente (z. B. eine für Deutsch, eine für Englisch), jede davon mit dem Attribut `xml:lang`.

Vereinfachtes Beispiel:

```xml
<tu>
  <tuv xml:lang="de"><seg>Guten Tag.</seg></tuv>
  <tuv xml:lang="en"><seg>Good afternoon.</seg></tuv>
</tu>
```

**Reflexionsfragen:**

- Warum macht es Sinn, dass eine `<tu>` mehrere `<tuv>`-Elemente enthalten kann statt nur eines Sprachenpaars?
- Welche Vorteile bringt ein standardisiertes, XML-basiertes Format wie TMX gegenüber einem proprietären Format des jeweiligen CAT-Tools?

Einen Überblick über Werkzeuge, mit denen sich TMX-Dateien anzeigen und bearbeiten lassen – von GUI-Editoren bis zu einfachen Kommandozeilen-Tools – finden Sie im [Anhang: TMX-Tools](Anhang-A-TMX-Tools).

Im nächsten Abschnitt geht es direkt praktisch weiter: die [Praktische Übung zur Bearbeitung von TMX-Dateien](2-2-Praktische-Uebung-TMX).
