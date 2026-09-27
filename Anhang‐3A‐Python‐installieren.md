# Python installieren – Schritt für Schritt

Ab Lektion 3 arbeiten wir mit kleinen Python-Skripten. Sie müssen dafür **nicht programmieren können** – Sie passen in fertigen Skripten nur ein paar Parameter an. Damit das funktioniert, muss Python auf Ihrem Computer installiert sein.

⏱️ Zeitaufwand: ca. 10–15 Minuten
📌 Bitte **vor Lektion 3** erledigen. Wenn etwas nicht klappt: kein Problem, siehe [Plan B](#plan-b-python-im-browser-ohne-installation) am Ende.

---

## Schritt 0: Ist Python vielleicht schon installiert?

Öffnen Sie das Terminal (Mac) bzw. die PowerShell (Windows) – wie in Lektion 1 – und tippen Sie:

| Mac                 | Windows            |
| ------------------- | ------------------ |
| `python3 --version` | `python --version` |

- Erscheint etwas wie **`Python 3.13.2`** (oder eine höhere Zahl als 3.10): Sie sind fertig! 🎉
- Erscheint eine Fehlermeldung, öffnet sich der Microsoft Store oder ein Fenster mit «Befehlszeilen-Entwicklertools»: weiter mit der Anleitung für Ihr System.

---

## Anleitung für den Mac

1. **Download:** Gehen Sie auf [python.org/downloads](https://www.python.org/downloads/) und klicken Sie auf den gelben Knopf **«Download Python 3.x.x»**. Die Webseite erkennt automatisch, dass Sie einen Mac haben.

2. **Installieren:** Öffnen Sie die heruntergeladene Datei (`python-3.x.x-macos11.pkg`) im Ordner *Downloads*. Klicken Sie sich durch den Installer: *Fortfahren* → *Fortfahren* → *Akzeptieren* → *Installieren*. Am Schluss werden Sie nach Ihrem Mac-Passwort gefragt.

3. **Zertifikate installieren (wichtig für Lektion 4):** Nach der Installation öffnet sich ein Finder-Fenster. Doppelklicken Sie dort auf **`Install Certificates.command`**. Ein Terminal-Fenster öffnet sich kurz und meldet am Ende `update complete`. Sie können es danach schliessen.
   
   > Ohne diesen Schritt kann Python später beim Webscraping keine Webseiten herunterladen.

4. **Terminal neu starten:** Beenden Sie das Terminal ganz (**Cmd + Q**) und öffnen Sie es neu.

5. **Testen:**
   
   ```
   python3 --version
   ```
   
   Es sollte `Python 3.x.x` erscheinen.

> **Merke (Mac):** Auf dem Mac heisst der Befehl immer **`python3`** (mit 3), nicht `python`.

---

## Anleitung für Windows

1. **Microsoft Store öffnen:** Klicken Sie auf das Startmenü, tippen Sie **Microsoft Store** und öffnen Sie die App.
   
   <img width="361" height="221" alt="grafik" src="https://github.com/user-attachments/assets/dce2d6e4-5ab2-4273-bc4e-eeaa91fe971a" />
   
   <img width="625" height="274" alt="grafik" src="https://github.com/user-attachments/assets/4b3d2614-8c1d-4937-b0c0-29959ba59539" />

2. **Python suchen:** Suchen Sie im Store nach **«Python install manager»** (Herausgeber: *Python Software Foundation*) und klicken Sie auf **Installieren** bzw. **Herunterladen**.

<img width="713" height="496" alt="grafik" src="https://github.com/user-attachments/assets/fa3bad57-5ad7-4652-ae43-95fdc95897a6" />


5. Klicken Sie gegebenenfalls auf _Öffen_.

6. **PowerShell neu öffnen:** Schliessen Sie alle offenen PowerShell-Fenster und öffnen Sie eine neue PowerShell.

7. **Python einrichten:** Tippen Sie:
   
   ```
   python --version
   ```
   
   Beim ersten Mal richtet sich Python selbst ein und stellt Ihnen eventuell ein paar Fragen im Fenster. Bestätigen Sie diese jeweils mit **`y`** und **Enter**. Das kann ein bis zwei Minuten dauern.

8. **Testen:** Tippen Sie nochmals `python --version`. Es sollte `Python 3.x.x` erscheinen.

> **Falls sich beim Tippen von `python` immer wieder der Microsoft Store öffnet:** Öffnen Sie *Einstellungen → Apps → Erweiterte App-Einstellungen → App-Ausführungsaliase* und schalten Sie dort die Einträge **python.exe** und **python3.exe** aus (die Bezeichnungen können je nach Windows-Version leicht abweichen). Danach PowerShell neu öffnen.

---

## Geschafft? Kurzer Funktionstest

Tippen Sie (Mac: `python3`, Windows: `python`):

```
python3 -c "import re; print(re.findall(r'\d+', 'Lektion 3 im Jahr 2026'))"
```

Wenn `['3', '2026']` erscheint, funktioniert alles – inklusive regulärer Ausdrücke. Sie sind bereit für Lektion 3!

---

## Hilfe, es klappt nicht!

| Problem                                                                       | Lösung                                                                                    |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `command not found` bzw. «Befehl nicht gefunden» direkt nach der Installation | Terminal/PowerShell komplett schliessen und neu öffnen.                                   |
| Mac: Es erscheint ein Fenster «Befehlszeilen-Entwicklertools installieren»    | Auf *Abbrechen* klicken und Python wie oben über python.org installieren.                 |
| Mac: Der Installer lässt sich nicht öffnen («nicht verifizierter Entwickler») | Rechtsklick auf die Datei → *Öffnen* → nochmals *Öffnen*.                                 |
| Windows: Sie haben keine Administratorrechte (z. B. Arbeitslaptop)            | Wenden Sie sich an Ihre IT oder nutzen Sie Plan B.                                        |
| Etwas anderes                                                                 | Bringen Sie Ihren Laptop in die Lektion mit – wir lösen das gemeinsam. Bis dahin: Plan B. |

---

## Plan B: Python im Browser (ohne Installation)

Falls die Installation nicht klappt, können Sie die Übungen auch im Browser mit **Google Colab** machen. Sie brauchen dafür nur ein Google-Konto – alles Weitere ist bereits vorbereitet.

1. Öffnen Sie das Übungs-Notebook für Lektion 3:
   👉 **[Lektion 3 in Google Colab öffnen](https://colab.research.google.com/github/mkappus1/datenmanagement-mt-25/blob/main/Lektion%203/Lektion3_Regex_PlanB.ipynb)**
2. Melden Sie sich mit Ihrem Google-Konto an (oben rechts).
3. Arbeiten Sie die grauen Code-Zellen **von oben nach unten** ab: Zelle anklicken und links auf den **▶-Knopf** drücken (oder **Shift + Enter**).
   - Erscheint die Warnung «Dieses Notebook wurde nicht von Google erstellt», klicken Sie auf **Trotzdem ausführen**.
   - Die erste Zelle lädt die Übungsdateien automatisch – Sie müssen nichts hochladen.
4. Für die Übungen ändern Sie nur die Zelle **«Schritt 2: Parameter anpassen»** – genau wie im Skript `regex_suche.py` aus der Lektion.
5. Ergebnisse, die Sie abgeben möchten, laden Sie mit der Zelle **«Schritt 4»** herunter.

> **Hinweis:** Sie arbeiten in Ihrer eigenen Kopie – Sie können nichts kaputt machen. Colab löscht aber alle Dateien, sobald Sie das Notebook schliessen. Laden Sie Ihre Ergebnisse also vorher herunter.
