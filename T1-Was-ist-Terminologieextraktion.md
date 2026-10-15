# T1 Was ist Terminologieextraktion?

## Definition

**Terminologieextraktion** bezeichnet den Prozess, aus einem oder mehreren Texten **fachspezifische Ausdrücke (Terme)** zu identifizieren und herauszufiltern.

Ein **Term** ist ein Ausdruck, der in einem Fachgebiet eine **festgelegte Bedeutung** hat. Meist ist er

- ein **Nomen** (*Myokardinfarkt*, *Stent*) oder eine **Nominalphrase** aus mehreren Wörtern (*koronare Herzkrankheit*, *arterielle Hypertonie*),
- **spezifisch für ein Fachgebiet** – im Alltag kommt er selten vor oder bedeutet etwas anderes,
- **eindeutig**: Er bezeichnet im Fachgebiet genau eine Sache.

Ein **Termkandidat** ist ein Wort oder eine Wortgruppe, die *möglicherweise* ein Term ist und die man deshalb genauer prüft. Eine Maschine liefert immer nur Kandidaten – ob daraus ein Term wird, entscheidet ein Mensch.

> 💡 **Wort oder Term?** *Kapsel* ist im Alltag ein Behälter. In der Pharmakologie ist es eine Darreichungsform mit genau definierten Eigenschaften. Dasselbe Wort kann also je nach Fachgebiet Term sein oder nicht.

## Wozu braucht man Terminologieextraktion?

Die Ergebnisliste ist der Ausgangspunkt für viele Aufgaben in der Sprachindustrie:

| Einsatz                             | Nutzen                                                                                                                                              |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Glossar / Terminologiedatenbank** | Die extrahierten Terme werden mit Definition, Äquivalenten und weiteren Angaben (Quelle, Kontext, Status) ergänzt und in einer Datenbank verwaltet. |
| **Vorbereitung einer Übersetzung**  | Sie sehen vor Arbeitsbeginn, welche Fachbegriffe recherchiert werden müssen – das spart Zeit und verhindert Inkonsistenzen.                         |
| **Qualitätssicherung**              | Fachbegriffe müssen präzise und einheitlich übersetzt werden – besonders in medizinischen, juristischen und technischen Texten.                     |
| **Maschinelle Übersetzung**         | Viele MÜ-Systeme (z. B. DeepL) erlauben **Glossare**: Sie legen fest, wie ein Term übersetzt werden muss. Dafür brauchen Sie zuerst eine Termliste. |
| **Post-Editing**                    | Termfehler gehören zu den häufigsten Fehlern der MÜ. Wer die Terme eines Texts kennt, kann beim Post-Editing gezielt prüfen.                        |

## Arten der Extraktion

| Art                 | Wie?                                                                          | Vorteile                                               | Nachteile                                                            |
| ------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------- |
| **Manuell**         | Fachpersonen markieren Terme beim Lesen                                       | sehr genau                                             | langsam, nicht für grosse Textmengen                                 |
| **Halbautomatisch** | Software schlägt Kandidaten vor, Menschen prüfen                              | schnell **und** kontrolliert                           | Kandidatenliste enthält viel «Rauschen»                              |
| **Vollautomatisch** | Spezialisierte Tools (z. B. SketchEngine, TermSuite, Funktionen in CAT-Tools) | sehr schnell, berücksichtigt Wortarten und Grundformen | Ergebnisse müssen trotzdem geprüft werden, Tools oft kostenpflichtig |

In diesem Kurs arbeiten wir **halbautomatisch** mit einigen wenigen Befehlen der Kommandozeile. Das Verfahren ist bewusst einfach gehalten. Es geht nicht um ein perfektes Ergebnis, sondern darum, zu verstehen, **wie** datenbasierte Terminologiearbeit funktioniert – das Prinzip steckt auch in den professionellen Werkzeugen.

## Selbstcheck

<details>
<summary>1. Was ist der Unterschied zwischen einem Term und einem Termkandidaten?</summary>

Ein Termkandidat ist ein Ausdruck, der *vielleicht* ein Term ist und deshalb geprüft werden muss. Ein Term ist ein Ausdruck, der nach der Prüfung als Fachbegriff bestätigt wurde. Maschinen liefern Kandidaten, Menschen bestätigen Terme.

</details>

<details>
<summary>2. Warum reicht es nicht, einfach ein vollautomatisches Tool zu verwenden?</summary>

Auch vollautomatische Tools liefern Fehler: zu allgemeine Wörter, unvollständige Mehrwortterme, falsch erkannte Grundformen. Zudem hängt es vom Zweck ab, was als Term gilt – das kann nur ein Mensch entscheiden.

</details>

<details>
<summary>3. Nennen Sie zwei Situationen in Ihrem künftigen Berufsalltag, in denen Sie eine Termliste brauchen.</summary>

Zum Beispiel: Vorbereitung eines grossen Übersetzungsauftrags, Aufbau eines Kundenglossars, Erstellen eines DeepL-Glossars für ein MÜ-Projekt, Prüfung der Terminologiekonsistenz beim Post-Editing.

</details>

---

⬅️ [Übersicht](Terminologieextraktion-Uebersicht) · ➡️ Weiter zu [T2 Woran erkennt man Termkandidaten?](T2-Woran-erkennt-man-Termkandidaten)
