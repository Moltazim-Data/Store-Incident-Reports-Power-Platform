# Store Incident Reports – Microsoft Power Platform

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Practice project: digitalising how retail stores report incidents (cooling, cash desk, building, IT …) with **SharePoint, Power Apps, Power Automate, Copilot Studio and Power BI**.

**Scenario (fictional chain "Frischmarkt", 8 stores):** today, store managers report damage by phone and email and the office forwards it by hand. Nobody sees the status, urgent cases get lost, and there are no KPIs.

**To-be process:** Canvas app → automatic routing by category → approval for repairs over €500 → status updates for the store → SLA dashboard → FAQ chatbot.

| As-is | To-be |
|---|---|
| ![As-is](diagrams/ist_prozess.png) | ![To-be](diagrams/soll_prozess.png) |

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

Author: Abdelhamid Moltazim · [moltazimdata.com](https://moltazimdata.com)
