## 2.3 OPUS Corpora – eine wichtige Quelle für mehrsprachige Korpora

Bisher haben wir mit relativ kleinen Dateien gearbeitet. Um NMT-Systeme zu trainieren, werden aber grössere parallele Korpora benötigt. Diese lassen sich zwar auch selbst erstellen, es gibt im Internet aber auch Repositories, aus denen man parallele Korpora für verschiedene Sprachpaare und Fachgebiete beziehen kann. Besonders hervorzuheben ist dabei: [OPUS Corpora](https://opus.nlpl.eu/).

Rufen Sie die Seite auf und geben Sie eine Ausgangs- und eine Zielsprache ein, z. B. Englisch → Deutsch. Sie erhalten eine Liste verfügbarer Korpora mit grundlegenden Statistiken (Anzahl Segmente, Anzahl Token). Jeder Korpusname ist ein Link zu einer Detailseite.

**Wichtig zu wissen:**

- Die "Ausgangssprache" eines OPUS-Korpus muss nicht die tatsächliche Originalsprache sein – in einem Segment kann Englisch das Original sein, im nächsten Deutsch (oder beide sind Übersetzungen aus einer dritten Sprache). Die Detailseite des Korpus gibt oft Hinweise darauf.
- Manche Korpora sind riesig – Download und Speicherbedarf können entsprechend gross ausfallen.

### Übung: Ein kleines Korpus herunterladen

Laden Sie ein **kleines** Korpus herunter, z. B. **"ELRC-vaccination v1"** (ein paar Hundert Segmente). Laden Sie **nicht** das deutlich grössere ELRC-EMEA herunter.

Das Korpus steht im **Moses-Format** und im **TMX-Format** zur Verfügung – laden Sie beide herunter, entpacken Sie sie bei Bedarf und lassen Sie sie sich in der Kommandoziele (mit ´cat`und ´less´) anzeigen oder öffnen Sie sie ein einem geeigneten graphischen Texteditor ([VS Code](https://code.visualstudio.com/), Notepad++, ...):

- `https://object.pouta.csc.fi/OPUS-ELRC-vaccination/v1/moses/en-it.txt.zip`
- `https://object.pouta.csc.fi/OPUS-ELRC-vaccination/v1/moses/de-en.txt.zip`

- `https://object.pouta.csc.fi/OPUS-ELRC-vaccination/v1/tmx/de-en.tmx.gz`
- `https://object.pouta.csc.fi/OPUS-ELRC-vaccination/v1/tmx/en-it.tmx.gz

> Verwenden Sie generell keine Korpora mit mehr als 1 Mio. Segmenten für die Ansicht im Texteditor – dieser stürzt sonst wahrscheinlich ab.

**Aufgabe fürs Abgabedokument:** Beschreiben Sie in wenigen Worten den Aufbau des Moses-Dateiformats. Wie unterscheidet es sich vom TMX-Format?

---

Im nächsten Abschnitt wenden wir die in dieser Lektion gelernten Befehle direkt auf ein solches Korpus an: [2.4 Mehrsprachige Korpusdateien (vor-)verarbeiten](2-4-Mehrsprachige-Korpusdateien-vorverarbeiten).
