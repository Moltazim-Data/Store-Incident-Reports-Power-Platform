# Store Incident Reports – Microsoft Power Platform

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Practice project: digitalising how retail stores report incidents (cooling, cash desk, building, IT …) with **SharePoint, Power Apps, Power Automate, Copilot Studio and Power BI**.

**Scenario (fictional chain "Frischmarkt", 8 stores):** today, store managers report damage by phone and email and the office forwards it by hand. Nobody sees the status, urgent cases get lost, and there are no KPIs.

**To-be process:** Canvas app → automatic routing by category → approval for repairs over €500 → status updates for the store → SLA dashboard → FAQ chatbot.

| As-is | To-be |
|---|---|
| ![As-is](diagrams/ist_prozess.png) | ![To-be](diagrams/soll_prozess.png) |

## Build status – implemented in a Microsoft 365 test tenant (Dec 2026)

| Part | Status |
|---|---|
| SharePoint site *Filialmeldungen* with lists **Meldungen**, **Kategorien** (team + SLA per category), **Meldungen_Historie** | ✅ built |
| Canvas app **Filialmeldung**: create, browse and view reports | ✅ built |
| Flow **Meldung routen und freigeben**: new report → look up team + SLA in *Kategorien* → e-mail to the team → set status *In Bearbeitung* and responsible team | ✅ built and tested end to end |
| Power BI report (Power Query cleaning, KPI cards) | 🟡 in progress |
| Approval above €500, daily reminder, done-date flow, Copilot Studio FAQ agent | 📄 designed in the build guides, not built yet |

### Screenshots

| | |
|---|---|
| **Power App – report details** ![](screenshots/01_power_app_report.png) | **Power App editor – SharePoint data source** ![](screenshots/02_power_app_editor_data.png) |
| **SharePoint – categories with team and SLA** ![](screenshots/03_sharepoint_kategorien.png) | **SharePoint – reports list** ![](screenshots/04_sharepoint_meldungen.png) |
| **Flow run – all steps succeeded** ![](screenshots/05_flow_run_succeeded.png) | **Flow – e-mail step** ![](screenshots/06_flow_send_email.png) |
| **Flow – update item (status + responsible team)** ![](screenshots/07_flow_update_item.png) | **Result – e-mail to the responsible team** ![](screenshots/08_outlook_notification.png) |
| **Result – status set automatically** ![](screenshots/09_sharepoint_status_updated.png) | **Power Query – cleaned report data** ![](screenshots/10_power_query_meldungen.png) |
| **Power BI – first KPI cards (work in progress)** ![](screenshots/11_power_bi_kpi_cards_wip.png) | |

**Lesson learned:** a test run failed because the Outlook connection had expired. The run history showed the failing step; after re-authenticating the connection and re-testing, all steps succeeded. In production this calls for monitoring and failure alerts (see the error-handling design in `03_power_automate`).

## Contents

| Folder | Content |
|---|---|
| `01_sharepoint` | List schema + CSV data: 8 stores, 6 categories, 80 sample reports |
| `02_power_apps` | Canvas app design with Power Fx formulas (report form, my reports, status) |
| `03_power_automate` | 3 flows: routing + approval (> €500), daily reminder for open cases, set done date |
| `04_copilot_studio` | FAQ agent design + knowledge base (German) |
| `05_power_bi` | Data model, DAX measures (SLA rate, resolution time, backlog) and report layout |
| `06_docs` | Requirements, test cases, Citizen Development guideline (governance, naming, environments) |
| `diagrams` | As-is / to-be process (Graphviz source + PNG) |

## Key design decisions
- **SharePoint lists** as the data source: available in every Microsoft 365 tenant, no premium licence needed.
- **Approval only above €500**: small repairs go straight to the responsible team, so routine cases stay fast.
- **Error handling** in flows (scope + "run after" on failure → notification), so no report is silently lost.
- **Citizen Development guideline**: separate dev/prod environments, naming rules, DLP policy, owner per solution.

## Tech
SharePoint Online · Power Apps (Canvas, Power Fx) · Power Automate · Copilot Studio · Power BI (DAX)

All data is fictional sample data.

## License
MIT – see [LICENSE](LICENSE). Sample data only.

---

### 🇩🇪 Kurzfassung
Übungsprojekt: Digitalisierung von Filialmeldungen (Kühlung, Kassa, Gebäude, IT) mit SharePoint, Power Apps, Power Automate (Weiterleitung und Freigabe ab 500 €), Copilot Studio und Power BI. Mit Ist-/Soll-Prozess, Anforderungen, Testfällen und Citizen-Development-Leitfaden. Fiktive Musterdaten.

**Umgesetzt (Dez. 2026, Microsoft-365-Testumgebung):** SharePoint-Listen, Canvas-App und ein Flow, der bei jeder neuen Meldung das zuständige Team und die SLA nachschlägt, das Team per E-Mail informiert und den Status auf „In Bearbeitung" setzt – siehe Screenshots oben. Power BI ist in Arbeit; Freigabe ab 500 €, Erinnerungs-Flow und Copilot-Agent sind konzipiert.

Author: Abdelhamid Moltazim · [moltazimdata.com](https://moltazimdata.com)
