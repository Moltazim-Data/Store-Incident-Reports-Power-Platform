# SharePoint lists – schema

Create a SharePoint site **"Filialmeldungen"** (Team site). Then create 3 lists. Fastest: **New → List → From CSV** (or *From Excel*) and upload the CSV; then check the column types below.

## 1. Meldungen (main list)
| Column | Type | Notes |
|---|---|---|
| Title | Single line | rename display name to **Meldungs-ID** (the app fills it) |
| Filiale | Lookup → Filialen (Filialname) | |
| Kategorie | Choice: Kühlung, Kassa, Gebäude, Reinigung, Sicherheit, Sonstiges | |
| Beschreibung | Multiple lines | |
| Prioritaet | Choice: Hoch, Mittel, Niedrig | default Mittel |
| GeschaetzteKosten | Currency (EUR) | |
| Foto | Image | |
| Status | Choice: Offen, Wartet auf Freigabe, In Bearbeitung, Erledigt, Abgelehnt | default Offen |
| Zustaendig | Person | set by the flow |
| ErledigtAm | Date and time | set when status = Erledigt |
| Kommentar | Multiple lines | |

## 2. Filialen
Filialnummer, Filialname, Bundesland, Filialleitung (Person – optional).

## 3. Kategorien
Kategorie, Zustaendiges_Team, Team_Email, SLA_Stunden (Number).

`Meldungen_Beispieldaten.csv` has 80 fictional reports (Sept–Nov 2026) for the Power BI dashboard.
