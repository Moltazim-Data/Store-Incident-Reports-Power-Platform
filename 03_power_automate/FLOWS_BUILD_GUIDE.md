# Power Automate – 3 cloud flows

## Flow 1 – "Meldung routen & freigeben" (Automated)
**Trigger:** SharePoint – *When an item is created* (site Filialmeldungen, list Meldungen)

| # | Action | Detail |
|---|---|---|
| 1 | Get items – Kategorien | Filter Query: `Kategorie eq '@{triggerOutputs()?['body/Kategorie/Value']}'` · Top Count 1 |
| 2 | Compose – Team email | `first(outputs('Get_items')?['body/value'])?['Team_Email']` |
| 3 | Condition | `GeschaetzteKosten` **is greater than** `500` |
| 3a | **If yes** → Update item: Status = *Wartet auf Freigabe* → **Start and wait for an approval** (Approve/Reject – first to respond) to the Filialbetreuung | Title: `Freigabe nötig: @{triggerOutputs()?['body/Title']} – @{triggerOutputs()?['body/GeschaetzteKosten']} €` |
| 3b | Condition on outcome `Approve` → Update item: Status = *In Bearbeitung*; else Status = *Abgelehnt* + Kommentar = approver comment |
| 3c | **If no** → Update item: Status = *In Bearbeitung* |
| 4 | Send an email (V2) / Post message in Teams to the team email | Subject: `Neue Meldung @{triggerOutputs()?['body/Title']} – @{triggerOutputs()?['body/Kategorie/Value']}` · include link `@{triggerOutputs()?['body/{Link}']}` |
| 5 | If Prioritaet = *Hoch* → also post to Teams channel *Filial-Notfälle* |

## Flow 2 – "Erinnerung offene Meldungen" (Scheduled, daily 07:30)
1. Get items – Meldungen, Filter Query: `Status ne 'Erledigt' and Status ne 'Abgelehnt'`
2. Filter array: items where `Created` is older than SLA → expression:
```
less(item()?['Created'], addHours(utcNow(), -24))
```
3. If `length(body('Filter_array'))` > 0 → **Create HTML table** → send one summary email to Filialbetreuung.

## Flow 3 – "Erledigt-Datum setzen" (Automated)
**Trigger:** *When an item is modified* · **Trigger condition** (Settings):
```
@equals(triggerOutputs()?['body/Status/Value'], 'Erledigt')
```
→ Update item: ErledigtAm = `utcNow()` → email the reporter (`Author Email`): *"Ihre Meldung ist erledigt."*

## Good practice
- Name actions clearly (`Get Kategorie`, not `Get items 2`)
- Use **Scope** + *Configure run after* (has failed) for error handling → email to the flow owner
- Store emails/URLs in **environment variables**, not hard-coded
- Build inside a **Solution**, not in "My flows" – needed for moving to test/production
- Trigger conditions save runs (and licence capacity)
