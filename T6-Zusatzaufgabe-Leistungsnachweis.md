<!-- ENTWURF: Umfang, Abgabedetails und Bewertungskriterien bitte vor der Veröffentlichung prüfen und anpassen. -->

# T6 Zusatzaufgabe Terminologieextraktion

*Optional – Teil der Vertiefungsaufgabe Datenmanagement. Wer die Note 6 anstrebt, bearbeitet diese Zusatzaufgabe.*

## Worum geht es?

In der Vertiefungsaufgabe habt ihr ein Korpus aus OPUS oder EUR-Lex geprüft und mit regulären Ausdrücken bereinigt. In dieser Zusatzaufgabe holt ihr aus genau diesem Korpus die **Terminologie** heraus: Ihr erstellt mit der Pipeline aus T3–T5 eine Termkandidatenliste, bereinigt sie und baut daraus ein **kleines zweisprachiges Glossar**.

Ihr arbeitet in derselben Konstellation wie bei der Vertiefungsaufgabe (einzeln oder zu zweit).

## Aufgabe

### 1. Termkandidaten extrahieren

Wählt **eine Sprachseite** eures Korpus als Ausgangssprache (z. B. `korpus.de`) und schickt sie durch die Pipeline:

- tokenisieren (T3, Schritt ①)
- zählen und sortieren (T3, Schritt ②)

### 2. Stoppwortliste erstellen und anwenden

- Erstellt eine **eigene Stoppwortliste** für euer Korpus (T4, Teil A). Nehmt dafür mehr als die 25 häufigsten Wörter – bei einem grossen Korpus eher 100.
- Ihr dürft zusätzlich eine fertige Liste verwenden (T4, Teil C).
- Wendet die Liste(n) an und experimentiert mit den Schwellenwerten für Häufigkeit und Wortlänge (T3, Schritt ③). Notiert, welche Werte ihr am Ende gewählt habt und warum.

### 3. Mehrwortterme suchen

- Erzeugt die Bigramme eures Korpus (T5, Teil A) und sucht darin Mehrwortterme.

### 4. Glossar erstellen

Erstellt ein Glossar mit **15–20 Termen**, davon **mindestens 3 Mehrwortterme**. Sucht die Äquivalente in der anderen Sprachseite eures Korpus (T5, Teil B).

Das Glossar ist eine Tabelle (Word oder Excel) mit diesen Spalten:

| Term (AS) | Häufigkeit | Äquivalent (ZS) | Kontext (Beispielsatz AS) | Bemerkung |
|---|---|---|---|---|
| … | … | … | … | … |

### 5. Reflexion

Schreibt eine kurze Reflexion (**ca. ½ Seite**) zu folgenden Fragen:

- Was hat die automatische Extraktion gut gefunden, was hat sie übersehen?
- Welcher Filter (Häufigkeit, Länge, Stoppwortliste) hat am meisten gebracht?
- Wo musstet ihr am meisten von Hand eingreifen?
- Wie würdet ihr dieses Glossar in einem MÜ-Projekt einsetzen (z. B. als DeepL-Glossar, beim Post-Editing)?

## Abgabe

Gebt folgende Dateien ab:

| Datei | Inhalt |
|---|---|
| `termkandidaten.txt` | vollständige, nach Häufigkeit sortierte Liste |
| `stopwords.txt` | eure eigene Stoppwortliste |
| `termkandidaten_bereinigt.txt` | Liste nach Stoppwort- und ggf. Längenfilter |
| `bigramme.txt` | Bigrammliste |
| Glossar (`.docx` oder `.xlsx`) | 15–20 Terme mit Äquivalent und Kontext |
| Reflexion (`.docx` oder im Glossardokument) | ca. ½ Seite |

Abgabetermin und Abgabeort werden auf Moodle bekannt gegeben.

## Präsentation

In eurer Präsentation am **15. Dezember** zeigt ihr zusätzlich:

- 2–3 Beispiele aus eurem Glossar (mit Äquivalent und Kontext),
- eure wichtigste Erkenntnis zur automatischen Terminologieextraktion.

## Bewertung

Wir achten auf folgende Punkte:

| Kriterium | Worauf wir schauen |
|---|---|
| **Technische Umsetzung** | Die Pipeline wurde korrekt angewendet, alle Dateien sind vorhanden und plausibel. |
| **Stoppwortliste** | Die Liste ist sinnvoll auf das Korpus zugeschnitten; die gewählten Schwellenwerte sind begründet. |
| **Glossar** | Die Einträge sind echte Terme des Fachgebiets, die Äquivalente stimmen, der Kontext ist aussagekräftig. |
| **Reflexion** | Ihr benennt Stärken und Grenzen der Methode konkret, mit Beispielen aus eurem Korpus. |

## Checkliste vor der Abgabe

- [ ] Ich habe die Pipeline auf **mein eigenes Korpus** angewendet, nicht auf den Übungstext.
- [ ] Meine Stoppwortliste enthält **keine leeren Zeilen** und keine echten Terme.
- [ ] Ich habe meine Schwellenwerte notiert und begründet.
- [ ] Mein Glossar hat 15–20 Einträge, davon mindestens 3 Mehrwortterme.
- [ ] Jeder Eintrag hat ein Äquivalent und einen Beispielsatz aus dem Korpus.
- [ ] Die Reflexion beantwortet alle vier Fragen.

## Tipps

- **Fangt klein an.** Testet die Pipeline zuerst mit den ersten 1000 Zeilen eures Korpus (`head -n 1000 korpus.de > test.de` bzw. `Get-Content korpus.de -Encoding UTF8 -TotalCount 1000 | Set-Content test.de -Encoding UTF8`). Wenn alles funktioniert, nehmt das ganze Korpus.
- **Arbeitet mit Zwischendateien.** So seht ihr bei jedem Schritt, ob das Ergebnis plausibel ist.
- **Bei Problemen** schaut zuerst in die Abschnitte «Wenn etwas nicht klappt» (T3) und «Zwei Stolperfallen» (T4).
- **Alle Befehle auf einen Blick** findet ihr im [Spickzettel](Spickzettel-Terminologieextraktion).

---

⬅️ [T5 Mehrwortterme und Äquivalente](T5-Mehrwortterme-und-Aequivalente) · [Übersicht](Terminologieextraktion-Uebersicht)
