# 3.4 Ausprobieren in regex101

Bevor wir Python anfassen, testen wir Muster interaktiv – ganz ohne Terminal und ohne Installation. Das Online-Tool regex101 markiert Treffer sofort farbig und erklärt jedes Muster Schritt für Schritt. So sehen Sie unmittelbar, ob ein Muster das tut, was Sie erwarten.

## regex101 einrichten

1. Öffnen Sie [regex101.com](https://regex101.com).
2. Wählen Sie links unter **Flavor** die Option **Python**.

<img width="540" height="692" alt="grafik" src="https://github.com/user-attachments/assets/97a2f04d-8819-41f0-89ed-deb0db74d09c" />


3. Fügen Sie einen Beispieltext in das Feld **Test String** ein.
4. Tippen Sie im Feld **Regular Expression** ein Muster ein. Treffer werden sofort farbig markiert.

<img width="1260" height="565" alt="grafik" src="https://github.com/user-attachments/assets/36272c07-cb94-4170-8ec5-86f05c9387ed" />


> **Warum Python als Flavor?** Reguläre Ausdrücke gibt es in verschiedenen «Dialekten», die sich in Details unterscheiden. Im Standardmodus von regex101 erkennt `\w` zum Beispiel keine Umlaute – das Muster würde «ä» oder «ü» nicht als Buchstaben behandeln. Mit dem Flavor Python sehen Sie genau die Treffer, die Sie später auch im Skript in [3.5](3.5-Anwendung-in-Python) erhalten.

## Die wichtigsten Bereiche

- **Explanation** (rechts oben): Hier übersetzt regex101 Ihr Muster Baustein für Baustein in Worte (auf Englisch). Wenn ein Muster nicht tut, was Sie erwarten, lohnt sich ein Blick hierher.
- **Match Information** (rechts): listet alle Treffer einzeln auf.
- **Quick Reference** (rechts unten): eine Kurzreferenz aller Symbole – praktisch, wenn Sie einen Baustein aus [3.3](3.3-Die-wichtigsten-Bausteine) nochmals nachschlagen möchten.
- **Flags** (am rechten Ende des Musterfelds, standardmässig `gm`): Diese Einstellungen steuern, wie gesucht wird. Lassen Sie sie für die Übungen unverändert. Das `m` sorgt dafür, dass `^` und `$` für jede einzelne Zeile gelten.

> **Datenschutz:** regex101 ist ein Online-Dienst. Fügen Sie keine vertraulichen Texte ein, zum Beispiel Kundenaufträge oder unveröffentlichte Übersetzungen – insbesondere nicht, wenn Sie Ihr Muster über «Save & Share» speichern. Dabei wird auch der Testtext auf dem Server abgelegt. Für Übungen verwenden Sie am besten eigene oder öffentlich zugängliche Texte.

## Übung

Kopieren Sie den folgenden Text in das Feld **Test String**:

    Die Übersetzung kostet CHF 1'250.
    bitte senden Sie die Datei bis Freitag.
    Weitere Informationen unter www.zhaw.ch.
    Die Übersetzerin hat 3 Fragen zum Text.
    Das ist ein „wichtiger“ Hinweis.
    Kontakt: info@beispiel.ch
    Wir übersetzen  in 12 Sprachen.
    Die Straße ist gesperrt.

Lösen Sie nun die folgenden Aufgaben. Überlegen Sie sich zuerst, welche Bausteine Sie brauchen, und probieren Sie dann aus. Die Lösungen lassen sich aufklappen.

### Grundaufgaben

**1. Finden Sie alle Zahlen.**

<details>
<summary>Lösung</summary>

`\d+` findet «1», «250», «3» und «12».

Fällt Ihnen etwas auf? Die Zahl «1'250» wird in *zwei* Treffer zerlegt, weil der Apostroph keine Ziffer ist. Mit `\d[\d']*` wird sie als ein einziger Treffer erkannt: eine Ziffer, gefolgt von beliebig vielen Ziffern oder Apostrophen.
</details>

**2. Finden Sie die Zeile, die mit einem Kleinbuchstaben beginnt.**

<details>
<summary>Lösung</summary>

`^[a-zäöü]` findet das «b» von «bitte» in Zeile 2.
</details>

**3. Finden Sie alle Wörter der Wortfamilie «übersetzen» – unabhängig von Gross- und Kleinschreibung.**

<details>
<summary>Lösung</summary>

`[Üü]bersetz\w*` findet «Übersetzung», «Übersetzerin» und «übersetzen».
</details>

**4. Prüfen Sie den Text auf Schweizer Rechtschreibung: Wo steht ein «ß», wo stehen deutsche Anführungszeichen?**

<details>
<summary>Lösung</summary>

`ß` findet das «ß» in «Straße». `[„“]` findet die beiden Anführungszeichen in Zeile 5.
</details>

**5. Finden Sie das doppelte Leerzeichen.**

<details>
<summary>Lösung</summary>

`\s\s+` findet die zwei Leerzeichen in Zeile 7 nach «übersetzen».
</details>

### Knobelaufgaben

**6. Finden Sie die Zeile, die nicht mit einem Punkt endet.**

<details>
<summary>Lösung</summary>

`[^.]$` findet das «h» am Ende von Zeile 6 («info@beispiel.ch»): ein Zeichen, das kein Punkt ist, direkt am Zeilenende.

Übrigens: Innerhalb eckiger Klammern verliert der Punkt seine Sonderbedeutung und steht einfach für einen Punkt – escapen ist dort nicht nötig.
</details>

**7. Finden Sie die Web-Adresse und die E-Mail-Adresse.**

<details>
<summary>Lösung</summary>

`www\.\w+\.ch` findet «www.zhaw.ch».
`\w+@\w+\.ch` findet «info@beispiel.ch».

Beachten Sie die Backslashes vor den Punkten: Ohne sie würde `.` für ein beliebiges Zeichen stehen.

Beide Muster sind bewusst einfach gehalten und funktionieren nur für `.ch`-Adressen ohne Bindestriche oder Unterverzeichnisse. Muster, die *alle* denkbaren Adressen finden, sind deutlich komplexer – in der Praxis sucht man dafür meist ein erprobtes Muster im Internet.
</details>

### Zusatz: Ersetzen ausprobieren

regex101 kann nicht nur suchen, sondern auch ersetzen. Wählen Sie links unter **Function** die Option **Substitution**. Unter dem Testtext erscheint ein zusätzliches Feld. Geben Sie oben `ß` als Muster und im neuen Feld `ss` als Ersatz ein – im Ergebnis steht nun «Strasse».

---
*Zurück: [3.3 Die wichtigsten Bausteine](3.3-Die-wichtigsten-Bausteine) · Weiter: [3.5 Anwendung in Python](3‐5-Anwendung-in-Python)*