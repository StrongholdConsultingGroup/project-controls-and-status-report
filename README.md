# Project Controls & Status Report (Excel)

**Current version:** 1.5 (2026-12-17). Each file shows its version, release date and what changed on the ReadMe tab (VERSION section).

A free, corporate-grade project controls system and status report in Excel, from **[Stronghold Consulting Group](https://strongholdconsulting.group/)**. It tracks budget, forecast, actuals, commitments, accruals, change control and estimate at completion, and produces a one-page monthly status report. A Program Roll-up combines every project into program reports.

- **Project file**: one per project, kept by its Project Manager.
- **Program Roll-up**: one per program. It reads every Project file in a shared folder with Power Query and produces program-level reports.

No macros, nothing to install, any industry. Licensed under CC BY 4.0: free to use and adapt with credit.

> **Before you start**
> - **Excel:** Microsoft 365, or Excel 2021 or later, on Windows or Mac.
> - **One project:** the Project file works anywhere, even on your own computer. OneDrive, SharePoint or Teams is recommended so others can read it.
> - **A program:** the Roll-up and every Project file must be in **one** OneDrive, SharePoint or Teams folder, and the refresh needs **desktop** Excel.
> - **Unzip** before opening. Full steps are in **GETTING_STARTED.pdf** (also inside both zips).

---

## Downloads

Click a file name to download it. These links always give the newest version.

| File | What it is |
|---|---|
| [`Project_Controls_Starter_Kit.zip`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Project_Controls_Starter_Kit.zip) | **Start here.** Both blank files, the Getting Started guide and the Roll-up query code |
| [`Project_Controls_Demo_Program.zip`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Project_Controls_Demo_Program.zip) | A complete fictional program (three Project files and a Roll-up) to try the refresh on your own OneDrive or SharePoint |
| [`GETTING_STARTED.pdf`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/GETTING_STARTED.pdf) | Two-page setup guide: one project, a program roll-up, the demo, and troubleshooting |
| [`Project_Controls_Status_Report_BLANK.xlsx`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Project_Controls_Status_Report_BLANK.xlsx) | Empty Project file |
| [`Project_Controls_Status_Report_EXAMPLE.xlsx`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Project_Controls_Status_Report_EXAMPLE.xlsx) | The same file filled with a fictional construction project, to explore |
| [`Program_Rollup_BLANK.xlsx`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Program_Rollup_BLANK.xlsx) | Empty Program Roll-up |
| [`Program_Rollup_EXAMPLE.xlsx`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/Program_Rollup_EXAMPLE.xlsx) | Roll-up showing the three example projects |
| [`RollupQueries.txt`](https://github.com/StrongholdConsultingGroup/project-controls-and-status-report/raw/main/RollupQueries.txt) | The Roll-up's Power Query code (also on its *Query Code* tab) |

---

## Project file: what it does

- **Status report** (one page): overall and six indicator ratings (Schedule, Cost, Scope, Resources, Quality, Stakeholders), trend, variance explanation and path to green, key milestones, financials, RAID and change requests.
- **Money**: budget, forecast and actual by cost type and month, with capital and expense shown separately.
  - **Committed costs**: purchase orders and contracts, in any currency.
  - **Accruals**: suggested from work delivered but not invoiced, above a minimum you set.
  - **EAC** (estimate at completion): actuals plus whichever is larger of the open commitments or the remaining forecast.
- **Cost Workings**: a scratch tab with the same months as Budget and Forecast, in two sections (Budget and Forecast). Add working rows (each person, contract or item with its Cost ID, % time, rate, hours), and link rows add them up by Cost ID and check them against the Budget and Forecast tabs, so the file records how each line was built.
- **Change log**: funding approvals, change requests, in-budget transfers and baselines, with a check that the budget matches what was approved.
- **Forecast accuracy**: how close each month's forecast was to what was actually spent, one month and three months ahead.
- **Settings**: role names, cost categories, thresholds, colours, and whether actuals are typed or imported from your ERP.
- **Built-in guidance**: a ReadMe, a step-by-step How To, colour-coded columns (required, optional, if needed, automatic), notes on every column heading, and protected sheets so only entry cells can be typed in.

## Program Roll-up: what it does

- **Program Status Report**: ratings by project, program financials and reserve, key milestones in the next 90 days, top risks and issues, and change requests awaiting a decision.
- **Reports**: Dashboard, Financials by category, Burn Rate, and Forecast Accuracy by project.
- **Program entry tabs**: program summary and decisions, program RAID, program funding (reserve releases and scope moves between projects, checked against each project's change requests).
- **Files check**: flags missing files, duplicate Project IDs and projects reporting behind the program month.

---

## Quick start: one project

1. Download the Starter Kit, unzip it, and take `Project_Controls_Status_Report_BLANK.xlsx`; rename it `ProgramID_ProjectID_ShortName.xlsx`, and save it in your shared folder.
2. Open it and follow the **How To** tab, guide A (first-time setup).
3. Each month, follow guides B (actuals) and C (forecast), then read the Status Report tab.

## Quick start: a program

1. Put every Project file and `Program_Rollup_BLANK.xlsx` in one folder.
2. Open the Roll-up in desktop Excel and follow its **How To** tab, guide A (about 30 minutes, once).
3. Each month, change the reporting month and choose **Data > Refresh All**.

**Want to see it working first?** Unzip `Project_Controls_Demo_Program.zip`, upload the folder to OneDrive or SharePoint, and follow part C of GETTING_STARTED.pdf.

---

## Licence

© 2026 Stronghold Consulting Group. Created by Marshall Stawart.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt these files, including commercially, if you credit Stronghold Consulting Group, link to the licence, and say if you made changes. The files are provided as is, without warranty.

## Version history

| Version | Date | Notes |
|---|---|---|
| 1.0 | December 2026 | First public release: Project file and Program Roll-up |
| 1.1 | December 2026 | Renamed to Project Controls & Status Report (formerly Program & Project Status Report). Added Starter Kit and Demo zips and a Getting Started guide. File names no longer include the version, so download links stay the same. Existing 1.0 files keep working with the 1.1 Roll-up. |
| 1.2 | December 2026 | Change Log budget check explains itself: flags funding approvals not yet Approved, change requests missing a category, and pending change requests not yet in the approved budget. |
| 1.3 | December 2026 | Redesigned Status Report for PDF (two Letter pages: title band, key facts, rating tiles, financial KPIs; empty rows hidden). New Decisions needed field. Project tab moved next to Settings. Every Settings and Project field now says whether it is required and what it is for. More colour choices (Excel's theme colours cannot be changed on protected tabs). Unused settings removed. |
| 1.4 | December 2026 | New Cost Workings tab (team build-ups and other working behind Budget and Forecast lines, linked with Paste Link). Entry cells are now pale green instead of yellow. Wider Status Report columns so milestone dates always fit. Program Roll-up recoloured to match; it works with 1.3 and 1.4 project files. |

| 1.5 | 2026-12-17 | New VERSION section on the ReadMe of the project file and the Program Roll-up. (1.4 added the Cost Workings tab and wider Status Report columns.) |