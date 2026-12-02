# Power BI – "Filialmeldungen Dashboard"

**Source:** SharePoint list *Meldungen* (or `Meldungen_Beispieldaten.csv` for offline practice).

## Measures (DAX)
```
Meldungen = COUNTROWS(Meldungen)
Offen = CALCULATE([Meldungen], Meldungen[Status] <> "Erledigt", Meldungen[Status] <> "Abgelehnt")
Erledigungsquote = DIVIDE(CALCULATE([Meldungen], Meldungen[Status] = "Erledigt"), [Meldungen])
Ø Bearbeitungszeit (h) =
AVERAGEX(
    FILTER(Meldungen, NOT ISBLANK(Meldungen[Erledigt_am])),
    DATEDIFF(Meldungen[Gemeldet_am], Meldungen[Erledigt_am], HOUR))
SLA eingehalten % =
VAR t = ADDCOLUMNS(FILTER(Meldungen, NOT ISBLANK(Meldungen[Erledigt_am])),
        "h", DATEDIFF(Meldungen[Gemeldet_am], Meldungen[Erledigt_am], HOUR),
        "sla", RELATED(Kategorien[SLA_Stunden]))
RETURN DIVIDE(COUNTROWS(FILTER(t, [h] <= [sla])), COUNTROWS(t))
```
(Relationship: Meldungen[Kategorie] → Kategorien[Kategorie])

## Page layout
| Area | Visual |
|---|---|
| Top | 4 cards: Meldungen · Offen · Ø Bearbeitungszeit · SLA eingehalten % |
| Left | Bar: Meldungen by Kategorie |
| Right | Line: Meldungen per week |
| Bottom | Table: Filiale × Kategorie with SLA % (conditional colours) |
| Slicers | Monat, Bundesland, Priorität |

