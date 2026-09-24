# 3.3 Die wichtigsten Bausteine

Für diese Lektion reichen sechs Symbole aus. Weitere Operatoren (Gruppen, Lookaheads, nicht-gierige Quantifizierer usw.) gibt es zwar, sie sind für unsere Übungen aber nicht nötig und werden hier bewusst nicht behandelt.

| Symbol    | Bedeutung                                    | Beispiel                     |
| --------- | -------------------------------------------- | ---------------------------- |
| `.`       | ein beliebiges Zeichen                       | `a.c` passt auf `abc`, `axc` |
| `\d`      | eine Ziffer                                  | `\d+` passt auf `42`, `7`    |
| `*` / `+` | 0-mal / 1-mal-oder-öfter wiederholen         | `ab*`, `ab+`                 |
| `[ ]`     | eine Zeichenklasse (eines der Zeichen darin) | `[aeiou]`                    |
| `^` / `$` | Anfang / Ende der Zeile                      | `^Hallo`, `Ende$`            |

## Praktische Tipps

- **Immer zuerst testen:** Probieren Sie ein Muster nie direkt im Skript aus – gehen Sie zuerst in [regex101](3.4-Ausprobieren-in-regex101) sicher, dass es passt.
- **Gierig vs. genau:** `*` und `+` greifen sich standardmässig so viel Text wie möglich. Wenn ein Treffer unerwartet lang ausfällt, liegt es oft daran.
- **Cheatsheet nutzen:** regex101 zeigt rechts eine Referenzliste aller Symbole an – auswendig lernen ist nicht nötig.
- **Sonderzeichen escapen:** Ein echter Punkt oder eine echte Klammer im Text? Mit `\` davor maskieren, also `\.` bzw. `\(`.

---

*Zurück: [3.2 Was ist ein regulärer Ausdruck?](3.2-Was-ist-ein-regulärer-Ausdruck) · Weiter: [3.4 Ausprobieren in regex101](3.4-Ausprobieren-in-regex101)*
