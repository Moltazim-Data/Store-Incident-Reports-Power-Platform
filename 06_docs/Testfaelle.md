# Testfälle

| # | Test | Erwartetes Ergebnis | OK? |
|---|---|---|---|
| T1 | Meldung ohne Beschreibung senden | Fehlermeldung, nichts gespeichert | |
| T2 | Meldung Kategorie Kassa, 0 € | Status „In Bearbeitung“, E-Mail an IT-Support | |
| T3 | Meldung Kategorie Kühlung, 900 € | Status „Wartet auf Freigabe“, Approval an Filialbetreuung | |
| T4 | Freigabe ablehnen | Status „Abgelehnt“, Kommentar gespeichert | |
| T5 | Status auf „Erledigt“ setzen | ErledigtAm gesetzt, Mail an Meldende:n | |
| T6 | Meldung > 24 h offen | Erscheint in der täglichen Erinnerung | |
| T7 | Chatbot: „Kühlregal 9 Grad“ | Nennt Hotline + Priorität Hoch | |
| T8 | Chatbot: Frage ohne Bezug | Höflicher Hinweis, keine erfundene Antwort | |
