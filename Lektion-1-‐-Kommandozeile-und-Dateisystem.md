# Lektion 1: Kommandozeile und Dateisystem

## Warum arbeiten wir mit dem Terminal?

Die meisten von Ihnen kennen Dateien und Ordner bisher nur über eine grafische Oberfläche (Explorer unter Windows, Finder auf dem Mac) – mit Symbolen, Doppelklicks und Drag&Drop. Das Terminal arbeitet mit denselben Dateien und Ordnern, aber über Textbefehle statt Klicks. Das wirkt am Anfang ungewohnt, ist aber schnell erlernt – und hat zwei handfeste Vorteile für unseren Kurs:

- **Grosse Textdateien effizient verarbeiten:** Viele der Dateien, mit denen wir im ersten Teil dieses Kurse arbeiten (Translation Memories, Korpora), sind reine Textdateien und können sehr gross werden. Das Terminal ist darin deutlich schneller und ressourcenschonender als eine grafische Anwendung.
- **Tools ohne grafische Oberfläche:** Viele der Werkzeuge, die wir nutzen (z. B. für die Textanalyse), gibt es nur als Kommandozeilen-Programm – es lohnt sich also, sich damit vertraut zu machen.

> Keine Sorge: Der Umgang mit dem Terminal und den grundlegenden Befehlen ist leicht zu erlernen, und genau damit beginnen wir jetzt.

## Terminal starten

> Anders als beim ursprünglichen Kurskonzept aus den Vorjahren arbeiten wir **ohne WSL** (eone Linux Umgebung für Windows) – Sie nutzen direkt das Terminal Ihres eigenen Betriebssystems.

Je Nach Betriebssystem funktioniert der Zugriff auf die Kommandozeile etwas anders.

### Mac: Terminal

Das Programm **Terminal** ist auf jedem Mac bereits vorinstalliert.

- Klicken Sie oben rechts auf die **Lupe** (Spotlight-Suche) und tippen Sie `Terminal`.
- Oder gehen Sie zu **Programme → Dienstprogramme → Terminal**.

Weiterführende Hilfe (Apple-Webseite):

- [Was ist Terminal?](https://support.apple.com/de-ch/guide/terminal/trmld4c92d55/2.14/mac/15.0)
- [Terminal – Benutzerhandbuch](https://support.apple.com/de-ch/guide/terminal/welcome/2.14/mac)

> Für spätere Lektionen praktisch: Software lässt sich auf dem Mac bequem über [Homebrew](https://brew.sh/es/) installieren.

### Windows: PowerShell

Auch **PowerShell** ist bereits in Windows enthalten – anders als WSL brauchen Sie also **keine zusätzliche Installation**.

- Klicken Sie auf das **Startmenü** und tippen Sie `PowerShell`.
<img width="271" height="57" alt="grafik" src="https://github.com/user-attachments/assets/480b9450-cd42-4f2d-91ea-cffd802c37bf" />

- Öffnen Sie die App **Windows PowerShell**.
<img width="390" height="180" alt="grafik" src="https://github.com/user-attachments/assets/3b029bc2-095e-4589-8a5e-6584c8caf19e" />


Sie erkennen ein erfolgreich geöffnetes Fenster an einem Prompt, der ungefähr so aussieht:

```
PS C:\Users\IhrName>
```

<img width="593" height="350" alt="grafik" src="https://github.com/user-attachments/assets/f597c585-1d6c-49b6-858d-0cd2ac401c98" />


> Alle Befehle in diesem Kurs funktionieren in der PowerShell entweder identisch oder mit einer kleinen, jeweils angegebenen Abweichung zum Mac-Terminal.

---

## Erste Schritte: Dateien erstellen und lesen

Probieren Sie die folgenden Befehle direkt aus, um ein Gefühl für die Kommandozeile zu bekommen.

Damit wir nicht gleich Ihr Home-Verzeichnis mit Testdateien ""vollmüllen"", wechseln wir zuerst an einen Ort, an dem wir die Dateien später leicht wiederfinden – zum Beispiel auf den Desktop: `cd Desktop`


<img width="539" height="253" alt="grafik" src="https://github.com/user-attachments/assets/2b50f1e8-32cc-4c95-a6bb-c5bea53483b0" />

> Was `cd` genau macht und wie Sie sich damit im Dateisystem bewegen, erklären wir gleich im Detail. Für den Moment reicht: Dieser Befehl bringt Sie an einen bestimmten Ort in Ihrem Dateisystem.

**Leere Datei erstellen**

**Mac**

```
touch test.txt
```

**Windows**

```
New-Item test.txt
```

<img width="509" height="187" alt="grafik" src="https://github.com/user-attachments/assets/36ca8aa8-90f2-4d8f-a094-c4bd1e256ad5" />


Lassen Sie sich den Inhalt des Verzeichnisses mit `ls` anzeigen (funktioniert auf Mac und Windows identisch) – die Datei `test.txt` erscheint im aktuellen Verzeichnis.

**Text in die Datei schreiben**

```
echo "Hallo Welt!" > test.txt
```

<img width="679" height="121" alt="grafik" src="https://github.com/user-attachments/assets/8c34a9d5-04b4-48df-86dc-fe55bc0a23cd" />


> Der Befehl `echo` gibt Text aus – hier wird er verwendet, um Text in eine Datei zu schreiben. Existiert die Datei bereits, wird ihr Inhalt überschrieben; existiert sie noch nicht, wird sie neu erstellt. Dieser Befehl funktioniert auf Mac und Windows identisch.

**Dateiinhalt anzeigen**

```
cat test.txt
```


<img width="455" height="148" alt="grafik" src="https://github.com/user-attachments/assets/5e09aa78-bfa6-4e91-9ec3-a1220f3d338e" />


**Eine weitere Zeile anhängen (ohne zu überschreiben)**

```
echo "Noch eine Zeile." >> test.txt
cat test.txt
```



<img width="455" height="117" alt="grafik" src="https://github.com/user-attachments/assets/9ec5a277-951a-4a13-9983-50250e379390" />


Jetzt sehen Sie beide Zeilen in der Datei.

**Zur Beruhigung:** Öffnen Sie jetzt einmal den Finder (Mac) bzw. Explorer (Windows) und navigieren Sie zum selben Ort. Sie sehen dort `test.txt` genauso liegen. Terminal und Finder/Explorer arbeiten auf demselben Dateisystem – nur mit unterschiedlichen Werkzeugen. Nichts, was Sie im Terminal tun, ist eine "Parallelwelt".

---

## Wo bin ich? Wie bewege ich mich?

Um herauszufinden, in welchem Verzeichnis Sie sich gerade befinden:

```
pwd
```

<img width="356" height="209" alt="grafik" src="https://github.com/user-attachments/assets/702670f4-c0a1-4969-bb3e-a6d6eb38532e" />



> `pwd` steht für *print working directory* – funktioniert auf Mac und Windows identisch.



Um das Verzeichnis zu wechseln:

```
cd Dokumente
```

> Das Verzeichnis `Dokumente` kann je nach Installation anders heissen. Lassn Sie sich über den Befehl `ls` anzeigen, welche Verzeichnisse vom Desktop aus verfügbar sind. 

Um eine Ebene nach oben zu wechseln gibt man statt des Namens des Verzeichnisses `..`ein :

```
cd ..
```

> Achtung: Zwischen `cd` und `..` muss ein Leerzeichen stehen.

## Verzeichnisse und Dateien erstellen, kopieren, löschen

| Aufgabe                           | Mac                      | Windows (PowerShell)     |
| --------------------------------- | ------------------------ | ------------------------ |
| Verzeichnis erstellen             | `mkdir ordnername`       | identisch                |
| Kopieren                          | `cp quelle.txt ziel.txt` | identisch                |
| Datei löschen                     | `rm datei.txt`           | identisch                |
| Verzeichnis löschen (samt Inhalt) | `rm -r ordnername`       | `rm ordnername -Recurse` |

---

## Praktische Übung: „Mein erstes Verzeichnis"

Jetzt sind Sie dran. Arbeiten Sie die folgenden Schritte der Reihe nach ab – nutzen Sie dafür ausschliesslich die Befehle von oben. Wenn Sie nicht mehr wissen, wo Sie sich befinden, hilft jederzeit `pwd`.

1. Erstellen Sie ein Verzeichnis `uebung1`.
2. Wechseln Sie in dieses Verzeichnis.
3. Erstellen Sie eine leere Datei `notizen.txt`.
4. Schreiben Sie den Text `Das ist meine erste Datei` in die Datei (überschreibend).
5. Lassen Sie sich den Inhalt der Datei anzeigen.
6. Hängen Sie eine zweite Zeile `Zweite Zeile` an, ohne die Datei zu überschreiben.
7. Lassen Sie sich den Inhalt erneut anzeigen – beide Zeilen sollten sichtbar sein.
8. Erstellen Sie ein Unterverzeichnis `backup`.
9. Kopieren Sie `notizen.txt` nach `backup/notizen_kopie.txt`.
10. Lassen Sie sich den Inhalt von `uebung1` inklusive Unterverzeichnis anzeigen.
11. Ermitteln Sie den aktuellen vollständigen Pfad.
12. Wechseln Sie eine Ebene nach oben.
13. Löschen Sie das Verzeichnis `uebung1` samt Inhalt.

---

## Praxistipps

> - **Tab-Vervollständigung:** Beginnen Sie einen Datei- oder Ordnernamen zu tippen und drücken Sie `Tab` – das Terminal vervollständigt ihn automatisch. Funktioniert auf Mac und in PowerShell.
> - **Vorherige Befehle wiederholen:** Die Pfeiltaste `↑` ruft den letzten Befehl wieder auf; mit `Strg+R` können Sie Ihren Befehlsverlauf durchsuchen. Beides funktioniert auch in PowerShell.
> - **Wildcards:** Das Sternchen `*` steht für beliebig viele Zeichen, z. B. löscht `rm *.txt` alle `.txt`-Dateien im aktuellen Verzeichnis. Funktioniert auf Mac und in PowerShell identisch. Vorsicht: Es gibt keinen Papierkorb, aus dem gelöschte Dateien wiederhergestellt werden können.
> - **Absolute vs. relative Pfade:** Ein absoluter Pfad beginnt beim Stammverzeichnis (Mac: `/Users/...`, Windows: `C:\...`) und funktioniert von überall aus. Ein relativer Pfad (z. B. `backup/notizen_kopie.txt`) bezieht sich auf das aktuelle Verzeichnis.

---

## Hausaufgabe: Selbst recherchieren

Bisher haben Sie nur Befehle benutzt, die wir Ihnen direkt gegeben haben. Jetzt drehen wir den Spiess um: Sie bekommen eine Aufgabe – finden Sie selbst heraus, mit welchem Befehl sie sich lösen lässt. Nutzen Sie dafür die Quellen weiter unten.

> Tipp: Fast jeder Befehl kennt eine eingebaute Hilfe. Bevor Sie einen unbekannten Befehl ausführen, lohnt sich ein Blick in die Kurzbeschreibung:
> 
> - **Mac:** `man cp` (Anzeige mit `q` beenden)
> - **Windows:** `Get-Help Copy-Item`
> 
> So finden Sie auch später schnell heraus, was ein Befehl macht, ohne ihn erst auszuprobieren.

Erstellen Sie zunächst eine Datei mit dem Namen `notizen.txt` mit ca. 10 Zeilen Text (in einem geeigneten Editor in der grafischenn Benutzeroberfläche.
Wechseln Sie nun in die Kommandozeile 

| #   | Aufgabe                                                                                     | Ihr Befehl (Mac) | Ihr Befehl (Windows) |
| --- | ------------------------------------------------------------------------------------------- | ---------------- | -------------------- |
| 1   | Benennen Sie `notizen.txt` in `notizen_alt.txt` um.                                         |                  |                      |
| 2   | Finden Sie heraus, wie gross `notizen_alt.txt` ist (in Bytes/KB).                           |                  |                      |
| 3   | Leeren Sie den Bildschirm, damit Sie wieder von oben anfangen können.                       |                  |                      |
| 4   | Lassen Sie sich die letzten 5 Befehle anzeigen, die Sie in dieser Sitzung eingetippt haben. |                  |                      |
| 5   | Zeigen Sie nur die ersten 3 Zeilen von notizen_alt.txt an.                                  |                  |                      |
| 4   | Finden Sie heraus, wann notizen_alt.txt zuletzt geändert wurde.                             |                  |                      |

Tragen Sie zu jeder Aufgabe den Befehl ein, den Sie gefunden haben, und probieren Sie ihn aus. Wenn er nicht auf Anhieb funktioniert: Das ist normal – lesen Sie die Fehlermeldung, sie gibt oft schon einen Hinweis.

> **Zusatzfrage zum Nachdenken:** Bei Aufgabe 1 werden Sie feststellen, dass Mac und Windows hier denselben Befehlsnamen verwenden können. Woran, glauben Sie, liegt das?

---

*Nächste Lektion: [Lektion 2: Kommandozeile und TMX](https://github.com/mkappus1/DatenmanagementMT2026/wiki/Lektion-2-%E2%80%90-Kommandozeile-und-TMX)*
