# Terminologieextraktion – Übersicht

*Datenmanagement für die MT · Selbststudium · Mac Terminal & Windows PowerShell*

## Worum geht es?

Wer Fachtexte übersetzt oder ein MÜ-System mit einem Glossar füttert, muss zuerst wissen, **welche Fachbegriffe in einem Text überhaupt vorkommen**. Bei einem Text von zwei Seiten geht das von Hand. Bei einem Korpus mit 10 000 Sätzen nicht mehr.

In dieser Einheit lernen Sie ein einfaches, aber wirkungsvolles Verfahren kennen: Sie lassen die Kommandozeile **Termkandidaten** aus einem Text herausziehen, bereinigen die Liste Schritt für Schritt und entscheiden am Schluss selbst, was ein echter Term ist. Dafür brauchen Sie keine Programmierkenntnisse – nur die Befehle aus den bisherigen Lektionen und ein paar neue.

> **Einordnung:** Diese Einheit bereitet Sie auf die **Zusatzaufgabe Terminologieextraktion** im Leistungsnachweis vor (siehe [T6](T6-Zusatzaufgabe-Leistungsnachweis)). Sie wenden das Verfahren dort auf Ihr eigenes Korpus an.

## Lernziele

Nach dieser Einheit können Sie …

1. erklären, was Terminologieextraktion ist und wozu sie in Übersetzung und MÜ gebraucht wird,
2. Merkmale nennen, an denen man Termkandidaten erkennt – und sagen, welche davon eine Maschine prüfen kann,
3. aus einem Text eine nach Häufigkeit sortierte Wortliste erstellen,
4. diese Liste mit Häufigkeits-, Längen- und Stoppwortfiltern bereinigen,
5. Mehrwortterme (Bigramme) finden,
6. zu einem Term das Äquivalent in einem Paralleltext nachschlagen,
7. die Grenzen des Verfahrens benennen.

## Voraussetzungen

- **Lektion 1:** Sie können im Terminal Ordner anlegen, sich darin bewegen und Dateien anzeigen (`mkdir`, `cd`, `ls`, `cat`).
- **Lektion 2:** Sie kennen `grep` und `wc` und wissen, was die Pipe `|` und die Umleitung `>` tun.
- **Lektion 3:** Sie haben eine Vorstellung von regulären Ausdrücken (z. B. `[a-z]+`).
- Ein Texteditor, in dem Sie reine Textdateien bearbeiten können, z. B. **VS Code**.

## Ablauf und Zeitbedarf

| Teil | Inhalt | Zeit |
|---|---|---|
| [T1 Was ist Terminologieextraktion?](T1-Was-ist-Terminologieextraktion) | Begriffe, Zweck, Arten der Extraktion | 10 Min. |
| [T2 Woran erkennt man Termkandidaten?](T2-Woran-erkennt-man-Termkandidaten) | Merkmale von Termen, was die Maschine prüfen kann | 15 Min. |
| [T3 Termkandidaten automatisch extrahieren](T3-Termkandidaten-automatisch-extrahieren) | Tokenisieren, zählen, filtern | 30 Min. |
| [T4 Stoppwortlisten](T4-Stoppwortlisten) | Eigene Stoppwortliste erstellen und anwenden | 20 Min. |
| [T5 Mehrwortterme und Äquivalente](T5-Mehrwortterme-und-Aequivalente) | Bigramme, Übersetzungen im Paralleltext finden | 20 Min. |
| [T6 Zusatzaufgabe](T6-Zusatzaufgabe-Leistungsnachweis) | Aufgabenstellung für den Leistungsnachweis | – |
| [Spickzettel](Spickzettel-Terminologieextraktion) | Alle Befehle auf einen Blick | – |

**Gesamt:** ca. 90–100 Minuten plus Zusatzaufgabe.

## Übungsdateien

Wir arbeiten mit einem kurzen Fachtext aus der **Kardiologie**, den es in vier Sprachen gibt. Die vier Fassungen sind **absatzweise parallel**: Absatz 1 auf Deutsch entspricht Absatz 1 auf Französisch usw. Das nutzen wir in T5.

| Datei | Sprache |
|---|---|
| `fachtext_de.txt` | Deutsch |
| `fachtext_fr.txt` | Französisch |
| `fachtext_it.txt` | Italienisch |
| `fachtext_en.txt` | Englisch |

Wie Sie die Dateien herunterladen, steht in [T3](T3-Termkandidaten-automatisch-extrahieren).

## Hinweis zu Mac und Windows

Alle Befehle stehen in zwei Fassungen da:

- **Mac** – für das Terminal unter macOS (gilt auch für Linux).
- **Windows** – für die **PowerShell**, die auf jedem Windows-Rechner vorinstalliert ist.

Die Logik ist auf beiden Systemen dieselbe, nur die Befehle heissen anders. Die PowerShell-Befehle sind etwas länger – lassen Sie sich davon nicht abschrecken: Sie können sie kopieren und müssen nur die Dateinamen anpassen.

---

➡️ Weiter zu [T1 Was ist Terminologieextraktion?](T1-Was-ist-Terminologieextraktion)
