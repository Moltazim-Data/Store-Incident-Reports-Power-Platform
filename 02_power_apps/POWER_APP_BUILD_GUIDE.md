# Power App "Filialmeldung" – build guide (canvas app, phone layout)

**Goal:** a store manager reports a problem in under 60 seconds, with a photo, and sees the status later.

## Setup
1. make.powerapps.com → **Create → Blank app → Blank canvas app → Phone**. Name: `Filialmeldung`.
2. **Data** → Add data → SharePoint → your site → lists **Meldungen**, **Filialen**, **Kategorien**.

## Screen 1 – scrHome (my reports)
- Header label: `"Meine Meldungen"`
- Button **+ Neue Meldung** → `OnSelect: NewForm(frmMeldung); Navigate(scrNeu)`
- Gallery `galMeldungen` → Items:
```
SortByColumns(
    Filter(Meldungen, Author.Email = User().Email),
    "Created", SortOrder.Descending)
```
- In the gallery: Title, Kategorie.Value, Status.Value, and a colour dot:
```
Fill: Switch(ThisItem.Status.Value,
  "Erledigt", Color.Green,
  "Wartet auf Freigabe", Color.Orange,
  "Abgelehnt", Color.Gray,
  Color.Red)
```

## Screen 2 – scrNeu (new report)
- Insert **Edit form** `frmMeldung`, DataSource `Meldungen`, fields: Filiale, Kategorie, Beschreibung, Prioritaet, GeschaetzteKosten, Foto.
- Hide Title, Status, Zustaendig, ErledigtAm (the flow sets them).
- Title default (auto ID):
```
"M-" & Text(Now(), "yymmdd-hhmmss")
```
- Button **Senden**:
```
If( IsBlank(DataCardValueBeschreibung.Text),
    Notify("Bitte Beschreibung eingeben", NotificationType.Error),
    SubmitForm(frmMeldung) )
```
- frmMeldung **OnSuccess**:
```
Notify("Danke! Meldung wurde gesendet.", NotificationType.Success);
Navigate(scrHome, ScreenTransition.Fade)
```

## Screen 3 – scrDetail (status)
- Gallery OnSelect: `Set(varMeldung, ThisItem); Navigate(scrDetail)`
- Display form, Item = `varMeldung`. Show Status, Zustaendig, Kommentar.

## Test checklist
- [ ] Report without description → error message
- [ ] Report with photo → appears in SharePoint with image
- [ ] Gallery only shows **my** reports
- [ ] Status colour changes after the flow runs

