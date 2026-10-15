# T2 Woran erkennt man Termkandidaten?

Bevor wir eine Maschine Terme suchen lassen, überlegen wir, **woran wir selbst** einen Term erkennen. Denn nur was wir als Regel formulieren können, kann auch eine Maschine prüfen.

## Übung zum Einstieg (10 Min.)

Lesen Sie den folgenden Text aus der Kardiologie (er ist identisch mit der Übungsdatei `fachtext_de.txt`).

> Die Kardiologie befasst sich mit der Prävention, Diagnose und Behandlung von Erkrankungen des Herz-Kreislauf-Systems. Zu den häufigsten Krankheitsbildern gehören die koronare Herzkrankheit, die arterielle Hypertonie sowie Herzrhythmusstörungen. Besonders der Myokardinfarkt stellt weltweit eine der Hauptursachen für Morbidität und Mortalität dar. Ein frühzeitiges Erkennen von Risikofaktoren wie Rauchen, Diabetes mellitus oder Hypercholesterinämie ist deshalb von entscheidender Bedeutung.
>
> Zur Diagnostik stehen zahlreiche Verfahren zur Verfügung. Das Elektrokardiogramm (EKG) erlaubt die Analyse elektrischer Aktivitäten des Herzens und liefert wertvolle Hinweise auf Rhythmusstörungen oder Ischämien. Die Echokardiographie ermöglicht eine detaillierte Beurteilung der Herzklappenfunktion und der Pumpfunktion des linken Ventrikels. In speziellen Fällen kommen invasive Methoden wie die Koronarangiographie zum Einsatz, um Stenosen der Herzkranzgefässe sichtbar zu machen.
>
> Die Therapie reicht von medikamentösen Ansätzen – beispielsweise durch Betablocker, ACE-Hemmer oder Statine – bis hin zu interventionellen Verfahren wie der Stentimplantation. Auch chirurgische Massnahmen, etwa Bypass-Operationen, spielen eine wichtige Rolle. Neben der Akutversorgung ist die langfristige Sekundärprävention durch Lebensstiländerungen und regelmässige Nachsorge zentral, um das Risiko für erneute kardiale Ereignisse zu reduzieren.

**Aufgabe:**

1. Notieren Sie **10 Termkandidaten** aus diesem Text. Bewahren Sie die Liste auf – Sie vergleichen sie später mit dem Ergebnis der Maschine.
2. Notieren Sie **3–4 Kriterien**: Was hat Sie dazu gebracht, gerade diese Wörter auszuwählen?
3. Überlegen Sie: Welche Ihrer Kriterien könnte ein Computer prüfen, der den Inhalt *nicht versteht*, sondern nur Zeichen zählen kann?

Öffnen Sie die Lösung erst, wenn Sie fertig sind.

<details>
<summary>Lösung anzeigen</summary>

## Typische Merkmale von Termkandidaten

### 1. Fachspezifität

Der Ausdruck kommt überwiegend in einem bestimmten Fachgebiet vor und unterscheidet sich vom Alltagswortschatz.
*Beispiele im Text:* Myokardinfarkt, Hypercholesterinämie, Koronarangiographie
*Nicht fachspezifisch:* Bedeutung, Rolle, Hinweise

### 2. Eindeutigkeit (Monoreferenz)

Der Ausdruck bezeichnet im Fachgebiet genau eine Sache.
*Beispiel:* Ischämie bezeichnet einen klar definierten Zustand (Minderdurchblutung eines Gewebes).

### 3. Wortlänge und morphologische Komplexität

Terme sind oft (aber nicht immer!) länger als Alltagswörter, weil sie aus zusammengesetzten oder abgeleiteten Wörtern bestehen.
*Beispiele:* Herz·rhythmus·störungen, Sekundär·prävention, Lebensstil·änderungen
*Aber:* EKG, Stent, Bypass sind kurz – und trotzdem Terme.

### 4. Häufigkeit im Fachtext

Wenn ein Ausdruck in einem Text oder Korpus mehrfach vorkommt, ist er ein möglicher Termkandidat.
*Aber:* Die häufigsten Wörter überhaupt sind *der, die, und* – und allgemeine Wörter wie *Verfahren* oder *Methode* sind ebenfalls häufig, aber keine Terme.

### 5. Mehrwortausdrücke

Viele Terme bestehen aus mehreren Wörtern, oft nach dem Muster **Adjektiv + Nomen** oder **Nomen + Nomen**.
*Beispiele:* koronare Herzkrankheit, arterielle Hypertonie, Diabetes mellitus

### 6. Konsistente Verwendung

Ein Term wird im Fachgebiet immer gleich verwendet und hat keine umgangssprachliche Nebenbedeutung.

</details>

## Was kann die Maschine prüfen?

| Merkmal | Maschinell prüfbar? | Wie? |
|---|---|---|
| Häufigkeit | ✅ ja, einfach | Wörter zählen |
| Wortlänge | ✅ ja, einfach | Buchstaben zählen |
| Kein Funktions- oder Allgemeinwort | ✅ ja, mit Hilfsmittel | Abgleich mit einer **Stoppwortliste** |
| Mehrwortausdruck | ⚠️ teilweise | Wortpaare bilden und zählen (**Bigramme**) |
| Fachspezifität, Eindeutigkeit, konsistente Verwendung | ❌ nein | braucht Sprach- und Fachwissen |

Genau diese Aufteilung bestimmt unser Vorgehen:

- **T3:** Häufigkeit und Wortlänge
- **T4:** Stoppwortliste
- **T5:** Mehrwortausdrücke
- **Sie selbst:** Fachspezifität und Eindeutigkeit – das ist der «halb» in halbautomatisch.

> 💡 **Häufigkeit ist relativ.** Ein Wort, das in einem Kardiologietext 5-mal vorkommt, in einem Zeitungskorpus aber kaum, ist ein guter Termkandidat. Professionelle Tools vergleichen deshalb die Häufigkeit im Fachtext mit der Häufigkeit in einem allgemeinsprachlichen **Referenzkorpus**. Wir arbeiten hier vereinfacht nur mit der Häufigkeit im Fachtext.

---

⬅️ [T1 Was ist Terminologieextraktion?](T1-Was-ist-Terminologieextraktion) · ➡️ Weiter zu [T3 Termkandidaten automatisch extrahieren](T3-Termkandidaten-automatisch-extrahieren)
