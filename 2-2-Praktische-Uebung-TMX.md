## 2.2 Praktische Übung zur Bearbeitung von TMX-Dateien

In dieser Übung lernen Sie anhand von echten TMX-Daten, wie Sie Translation-Memory-Dateien mit einfachen Kommandozeilenbefehlen anzeigen, durchsuchen und auswerten können. Das ist gerade bei grossen TM- oder Korpusdateien deutlich schneller als ein GUI-Editor.



### Vorbereitung: Dateien herunterladen

Legen Sie zuerst ein neues Übungsverzeichnis an und wechseln Sie hinein. Laden Sie dann die drei Übungsdateien  `tmx_klein.tmx`, `tmx_klein2.tmx` und `tmx_gross.tmx`herunter 

– **Mac** speichert automatisch unter dem Namen aus der URL
-  **Windows** braucht pro Datei ein eigenes `-o`:

**Mac (Terminal)**
```
wget https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_gross.tmx
wget https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein.tmx
wget https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein2.tmx
```

**Windows (PowerShell)**
```powershell
curl.exe https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein.tmx -o tmx_klein.tmx
curl.exe https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein2.tmx -o tmx_klein2.tmx
curl.exe https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_gross.tmx -o tmx_gross.tmx
```
> **Warum drei separate `-o`-Angaben?** `curl.exe` speichert den heruntergeladenen Inhalt – anders als `wget` – nicht automatisch unter dem Namen aus der URL. Ohne `-o dateiname.tmx` gibt `curl.exe` den Inhalt nur im Terminal aus, statt ihn zu speichern. Deshalb braucht jede der drei Zeilen einen eigenen, passenden Dateinamen. (-o steht für `output`)

>:warning: Und: **unbedingt** `curl.exe` (mit `.exe`) schreiben – sonst greift PowerShells eigener `curl`-Alias auf `Invoke-WebRequest` zu, das ebenfalls nichts automatisch speichert (siehe Anhang B).

> Falls `wget` auf dem Mac nicht installiert ist: `curl <URL> -o dateiname.tmx` funktioniert genauso. Eine ausführlichere Anleitung finden Sie im [Anhang: Terminal- & PowerShell-Befehle](Anhang-B-Terminal-PowerShell-Befehle).

Dateien:

- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_gross.tmx`
- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein.tmx`
- `https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/tmx_klein2.tmx`


> **Abgabedokument:** Erstellen Sie ein neues Dokument, in dem Sie während der Übung Ihre Beobachtungen, Antworten und ggf. Screenshots sammeln. Dieses Dokument geben Sie am Ende auf Moodle ab.

### `cat` – Dateien anzeigen und zusammenführen

`cat` ("concatenate") zeigt den Inhalt einer Datei an und kann mehrere Dateien zusammenführen.

1. `cat tmx_klein.tmx` – Inhalt der kleinen Datei anzeigen
2. `cat tmx_gross.tmx` – Inhalt der grossen Datei anzeigen. **Beobachtung:** Was fällt Ihnen auf, wenn die Datei sehr lang ist?
3a. `cat tmx_klein.tmx tmx_klein2.tmx` – beide Dateien nacheinander anzeigen (MAC)
3b. `cat tmx_klein.tmx, tmx_klein2.tmx` – beide Dateien nacheinander anzeigen (Windows)
4a. `cat tmx_klein.tmx, tmx_klein2.tmx > tmx_neu.tmx` – Ausgabe statt am Bildschirm in eine neue Datei schreiben (`>` überschreibt, `>>` hängt an)
4b. `cat tmx_klein.tmx, tmx_klein2.tmx > tmx_neu.tmx` – Ausgabe statt am Bildschirm in eine neue Datei schreiben (`>` überschreibt, `>>` hängt an)
5. `ls` – Verzeichnisinhalt prüfen: Ist `tmx_neu.tmx` entstanden?
6. `cat tmx_neu.tmx` – Ergebnis kontrollieren

**Frage fürs Abgabedokument:** Bei welcher Art von Datei stösst `cat` an praktische Grenzen?

### `less` – grosse Dateien seitenweise lesen

Bei Dateien, die mehr als einen Bildschirm füllen, ist `less` praktischer als `cat`.

`less tmx_gross.tmx`

- `Leertaste` → nächste Seite, `b` → vorherige Seite, `q` → beenden, `/wort` → nach "wort" suchen

> **Windows:** `more tmx_gross.tmx` bietet ein einfaches Blättern (kein Rückwärtsscrollen). Für ein `less`-nahes Erlebnis empfiehlt sich `less` via Git for Windows oder `winget install jftuga.less`.

### Editieren mit `nano` (optional)

Zum reinen Anzeigen reichen `cat` und `less`; zum Bearbeiten braucht es einen Editor. Auf dem Mac steht `nano` direkt zur Verfügung (`nano tmx_klein.tmx`, Speichern mit `Ctrl+O`, Beenden mit `Ctrl+X`). Da Sie ohnehin mit **Mark Text** bzw. **VS Code** arbeiten, können Sie TMX-Dateien für diese Übung genauso gut dort öffnen und bearbeiten – wichtig ist nur, dass Sie den Aufbau der Datei einmal im Rohformat gesehen haben.

### `wc` – Zeilen, Wörter, Zeichen zählen

```
wc -l tmx_gross.tmx     # Zeilen zählen
wc -w tmx_gross.tmx     # Wörter zählen
```

⚠️ **Achtung:** Obwohl `tmx_gross.tmx` gross wirkt, meldet `wc -l` unter Umständen nur **eine** Zeile. TMX-Dateien werden oft ohne Zeilenumbrüche gespeichert – der gesamte Inhalt steht technisch in einer einzigen Zeile. Das erklärt auch, warum `grep` (nächster Abschnitt) auf dieser Datei zunächst unerwartete Ergebnisse liefert.

> **Windows-Entsprechung:** `(Get-Content tmx_gross.tmx | Measure-Object -Line).Lines` bzw. `-Word` für Wörter. Details im Anhang.

### `grep` – Inhalte durchsuchen

----
#### Exkurs für Windows Nutzer:innen -- ripgrep (rg) installieren

`grep` gibt es unter Windows nicht nativ. Wir nutzen deshalb **ripgrep** (`rg`) – ein Tool mit fast identischer Syntax zu `grep`.

1. **PowerShell öffnen** (reicht als normale:r Benutzer:in, kein Administrator nötig).
2. **Installieren:**
`winget install BurntSushi.ripgrep.MSVC`
3. **PowerShell neu starten**, falls `rg` danach nicht sofort erkannt wird (neues Fenster öffnen).
4. **Installation prüfen:**
`rg --version`  
5. Erscheint eine Versionsnummer (z. B. `ripgrep 15.2.0`), ist alles bereit.

> **Falls `winget` nicht verfügbar ist** (z. B. auf älteren Windows-Versionen oder verwalteten Hochschul-Geräten): Binärdatei von [github.com/BurntSushi/ripgrep/releases](https://github.com/BurntSushi/ripgrep/releases) herunterladen (`x86_64-pc-windows-msvc.zip`), entpacken und den Ordner mit `rg.exe` zum PATH hinzufügen – oder die Kursleitung fragen.

Ab jetzt funktioniert `rg` genauso wie `grep` in den folgenden Beispielen.

----

`grep` durchsucht eine Datei zeilenweise nach einem Suchbegriff:

`grep "<tu>" tmx_gross.tmx`

Wichtige Optionen:

| Option | Bedeutung                         |
| ------ | --------------------------------- |
| `-c`   | nur die Anzahl Treffer            |
| `-i`   | Gross-/Kleinschreibung ignorieren |
| `-n`   | Zeilennummern anzeigen            |
| `-v`   | Negation: Zeilen **ohne** Treffer |

**Workaround für einzeilige TMX-Dateien:** Damit `grep -c "<tu>"` sinnvolle Ergebnisse liefert, muss die Datei zuerst so umformatiert werden, dass jede Übersetzungseinheit in einer eigenen Zeile steht:

```
sed 's|</tu>|</tu>\n|g' tmx_gross.tmx > tmx_zeilenweise.tmx
```

Jetzt können Sie sinnvoll auswerten:

1. **Übersetzungseinheiten zählen:** `grep -c "<tu>" tmx_zeilenweise.tmx`
2. **Nach Sprache filtern:** `grep 'xml:lang="en"' tmx_zeilenweise.tmx` – wie viele Treffer? Mit `| wc -l` nur die Anzahl anzeigen lassen.
3. **Nach einem Begriff suchen** (unabhängig von Gross-/Kleinschreibung): `grep -i "climate" tmx_zeilenweise.tmx`
4. **Negation:** `grep -vi "climate" tmx_zeilenweise.tmx` – zeigt alle Zeilen **ohne** "climate". Wozu ist das nützlich?
5. **Mit Pipes kombinieren:** `grep -i "energy" tmx_zeilenweise.tmx | head -n 10` (erste 10 Treffer) bzw. `| tail -n 5` (letzte 5 Treffer)

> **Windows-Entsprechung:** `Select-String "climate" tmx_zeilenweise.tmx` (Syntax/Output weichen leicht ab, siehe Anhang). Wer öfter mit grep-ähnlicher Syntax arbeiten will, installiert **ripgrep** (`winget install BurntSushi.ripgrep.MSVC`).

**Für das Abgabedokument:** Notieren Sie zu jeder Teilaufgabe kurz den verwendeten Befehl und das Ergebnis (Anzahl Treffer bzw. relevante Beobachtung).


# Übung: "Terminologie-Check am TMX"

## Szenario

Eine Kollegin schickt Ihnen ein Translation Memory (`kursbeispiel.tmx`) aus einem laufenden Projekt. Bevor Sie es in Ihr CAT-Tool importieren oder an jemand anderen weitergeben, wollen Sie es kurz prüfen: Wie gross ist es? Ist die Terminologie einheitlich übersetzt? Gibt es leere oder fehlerhafte Segmente?

> https://raw.githubusercontent.com/mkappus1/DatenmanagementMT2026/refs/heads/main/02-Lektion2/kursbeispiel.tmx

Genau das machen professionelle Übersetzer:innen regelmässig – und genau dafür ist die Kommandozeile ideal.

---

## Schritte 1–5: Erste Bestandsaufnahme

**1. In das Verzeichnis mit der TMX-Datei wechseln**
`cd` zum entsprechenden Ordner

**2. Kurz reinschauen: Wie ist die Datei aufgebaut?**
`cat kursbeispiel.tmx` – Sie sehen die `<tu>`- und `<tuv>`-Struktur aus 2.1 wieder.

**3. Wie viele Übersetzungseinheiten enthält das TM überhaupt?**
Frage an sich selbst stellen, bevor Sie den Befehl tippen: Wie würden Sie das ohne Terminal herausfinden? (Antwort: mühsam von Hand zählen oder scrollen.)
Dann: `grep -c "<tu>" kursbeispiel.tmx`

**4. Gibt es leere Segmente in der Datei?**
Ein leeres Segment wäre ein Qualitätsproblem – bevor Sie das TM weitergeben, wollen Sie das wissen.
`grep -c "^$" kursbeispiel.tmx`

**5. Kurz festhalten:** Notieren Sie sich die beiden Zahlen aus Schritt 3 und 4 – die brauchen Sie später für die Diskussion.

---

## Schritte 6–9: Der Terminologie-Check

**6. Einen Fachbegriff im TM suchen**
Stellen Sie sich vor, Sie möchten wissen, wie der Begriff **"Cloud"** in diesem TM ins Deutsche übersetzt wurde – einheitlich als *"Cloud"* übernommen oder als *"Wolke"* eingedeutscht?
`grep "Cloud" kursbeispiel.tmx`

**7. Ergebnis anschauen und diskutieren**
Wie viele Treffer gibt es? Tauchen unterschiedliche Übersetzungen auf? Was würden Sie einer Kollegin empfehlen, wenn Sie für dieses Projekt konsistent bleiben müsste?

**8. Zeitprobe (gemeinsam im Kurs)**
Schätzen Sie: Wie lange würden Sie brauchen, um denselben Begriff von Hand in einer TMX-Datei mit 5'000 Segmenten zu finden – wenn Sie pro Segment ca. 10 Sekunden lesen? *(Rechnung: über 13 Stunden.)* Und wie lange hat `grep` gebraucht?

**9. Die Fundstellen für die Kollegin sichern**
Sie wollen das Ergebnis nicht nur sehen, sondern auch weitergeben können.
`grep "Cloud" kursbeispiel.tmx > cloud-treffer.txt`

---

## Abschlussdiskussion (Plenum)

- Woran hätten Sie eine uneinheitliche Terminologie erkannt, wenn Sie die Datei nur in Mark Text/einem Editor geöffnet hätten?
- Für welche anderen Begriffe aus eurem eigenen Fachgebiet wäre so ein Konsistenz-Check sinnvoll?
- Was macht die Kommandozeile hier schneller als eine grafische Anwendung – Geschwindigkeit, Wiederholbarkeit, oder beides?

---

## Referenz: Befehle nach Plattform

| Aufgabe                    | Mac/Unix                               | Windows (PowerShell)                                                   |
| -------------------------- | -------------------------------------- | ---------------------------------------------------------------------- |
| Einheiten zählen           | `grep -c "<tu>" datei.tmx`             | `(Select-String "<tu>" datei.tmx).Count` oder `rg -c "<tu>" datei.tmx` |
| Leere Segmente finden      | `grep -c "^$" datei.tmx`               | `(Select-String "^$" datei.tmx).Count` oder `rg -c "^$" datei.tmx`     |
| Begriff suchen             | `grep "Cloud" datei.tmx`               | `Select-String "Cloud" datei.tmx` oder `rg "Cloud" datei.tmx`          |
| Treffer in Datei speichern | `grep "Cloud" datei.tmx > treffer.txt` | `Select-String "Cloud" datei.tmx \| Out-File treffer.txt`              |

*Empfehlung wie gehabt: ripgrep (`rg`) unter Windows installieren, dann bleibt die Syntax fast identisch zu Mac/Unix.*

---

Im nächsten Abschnitt lernen Sie mit [OPUS Corpora](2-3-OPUS-Corpora) eine wichtige Quelle für grössere mehrsprachige Korpora kennen – und wenden die hier gelernten Befehle darauf an.
