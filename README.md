# KI-Qualitätsassistent

Ein KI-Agent, der Fehlermeldungen zu Stahlblechen vorbereitet: Er sucht ähnliche frühere Fälle, schätzt den Fehler ein und macht einen Vorschlag. **Die Entscheidung trifft immer der Ingenieur.**

> Eigenes Übungsprojekt. Szenario, Meldungen, Zeiten und Kosten sind erfunden oder angenommen und stammen aus keinem Unternehmen.

| | |
|---|---|
| **Umfang** | Prozessmodell, Lastenheft, Testdaten, Prototyp, Test, Dashboard, Nutzenrechnung |
| **Werkzeuge** | n8n, Gemini, BPMN 2.0, SAP Signavio, Power BI |
| **Zum Lesen** | [Projektbericht (4 Seiten)](dokumente/Projektbericht.pdf) · [Lastenheft (5 Seiten)](dokumente/Lastenheft.pdf) |

## Problem

Findet ein Mitarbeiter eine Delle oder einen Kratzer im Blech, meldet er den Fehler. Ein Ingenieur sucht dann von Hand nach ähnlichen Fällen, entscheidet und dokumentiert. Im angenommenen Szenario dauert das 66 Minuten je Fall, davon 30 Minuten allein für die Suche.

![Ist-Prozess](bilder/ist-prozess.png)

## Lösung

Der Agent übernimmt Suche, Einschätzung und Dokumentation. Bei klaren Fällen macht er einen Vorschlag, unklare Fälle gibt er ohne Vorschlag weiter.

![Soll-Prozess](bilder/soll-prozess.png)

## So arbeitet der Prototyp

```mermaid
flowchart LR
    A[Meldung im Chat] --> B[KI-Agent]
    C[(Fallarchiv<br/>40 Fälle)] --> B
    D[Gemini] --> B
    B --> E{Ingenieur<br/>entscheidet}
    E -->|freigegeben oder abgelehnt| F[(Entscheidungen)]
```

Beispiel aus dem Test (gekürzt):

| | |
|---|---|
| **Meldung** | „kratzer längs, A400, 11 cm, fühlbar, rechts“ |
| **Ähnliche Fälle** | F13, F33, F40 |
| **Einschätzung** | K_Scatch (Kratzer), Schweregrad schwer, Sicherheit hoch |
| **Vorschlag** | Defekte Führungsrolle tauschen und Blech aussortieren |

## Testergebnis

Getestet wurde mit 50 Meldungen, die nicht im Archiv stehen. Für 44 liegt eine Antwort vor, davon 36 klare und 8 unklare Fälle.

| Geprüft | Richtig |
|---|---|
| Fehlerart bei klaren Fällen | 36 von 36 |
| Schweregrad bei klaren Fällen | 36 von 36 |
| Vorschlag bei klaren Fällen | 35 von 36 |
| Sicherheit bei klaren Fällen | 29 von 36 |
| Unklare Fälle ohne Vorschlag | 8 von 8 |

**Schwachstelle:** In sieben Fällen gab der Agent eine zu niedrige Sicherheit an. Künftig soll eine feste Regel sie berechnen und nicht mehr das Sprachmodell. Da die Meldungen erfunden sind, sagt das Ergebnis noch nichts über echte Meldungen aus.

Das Dashboard zählt alle 50 Testfälle, auch die sechs ohne Antwort. Deshalb steht dort zum Beispiel 36 von 40 bei der Fehlerart.

![Dashboard zum Test in Power BI](bilder/dashboard.png)

## Nutzen (Annahmen)

Bei klaren Fällen sinkt die Bearbeitungszeit von 66 auf rund 19 Minuten. Mit 100 Fällen im Monat, davon 80 klar, ergibt das rund 4.800 € Nutzen pro Monat. Bei 15.000 € für die Einführung rechnet sich der Agent nach gut drei Monaten. Die ganze Rechnung steht im [Projektbericht](dokumente/Projektbericht.pdf).

## Selbst ausprobieren

1. n8n installieren und starten, zum Beispiel mit `npx n8n`.
2. In n8n eine Data Table `Fallarchiv` aus [`daten/fallarchiv.csv`](daten/fallarchiv.csv) anlegen.
3. Eine zweite Data Table `Entscheidungen` mit den Textspalten `Meldung`, `Vorschlag` und `Entscheidung` anlegen.
4. [`workflow/ki-qualitaetsassistent.json`](workflow/ki-qualitaetsassistent.json) importieren.
5. Im Gemini-Knoten einen eigenen API-Schlüssel hinterlegen und in den beiden Tabellen-Knoten die Tabellen auswählen.
6. Den Chat öffnen und eine Meldung eingeben, zum Beispiel: `Delle, A300, 14 mm, fühlbar, vorne Mitte`.

Zugangsdaten sind nicht enthalten. Der Test lief in einem eigenen Ablauf mit leicht ergänzter Anweisung und Gemini 3.5 Flash Lite.

## Inhalt

| Ordner | Inhalt |
|---|---|
| `dokumente/` | Projektbericht und Lastenheft als PDF |
| `prozess/` | Ist- und Soll-Prozess als BPMN, zu öffnen zum Beispiel auf [demo.bpmn.io](https://demo.bpmn.io) |
| `workflow/` | Ablauf für n8n |
| `daten/` | Fallarchiv, Testfälle mit Musterlösung und Antworten des Agenten |
| `bilder/` | Prozessbilder und Dashboard |

## Quelle

Die Fehlerarten stammen aus dem Datensatz „Steel Plates Faults“: Buscema, M., Terzi, S., Tastle, W. (2010), UCI Machine Learning Repository, [DOI 10.24432/C5J88N](https://doi.org/10.24432/C5J88N), CC BY 4.0. Die Rohdaten sind hier nicht enthalten.

---

**Lawand Shevan** · [Portfolio](https://lawandshevan.github.io/) · [LinkedIn](https://www.linkedin.com/in/lawand-shevan)
