# Program & Project Status Report (Excel)

Free Excel tools for monthly project and program status reporting, from **[Stronghold Consulting Group](https://strongholdconsulting.group/)**.

- **Project file**: one per project, kept by its Project Manager. It covers status ratings, budget, forecast, actuals, commitments, accruals, change log, RAID, milestones and forecast accuracy, and produces a one-page status report.
- **Program Roll-up**: one per program. It reads every Project file in a shared folder with Power Query and produces program-level reports.

The tools contain no macros and work for any industry. They are licensed under CC BY 4.0, so they are free to use and adapt with credit.

---

## What's in this repository

| File | What it is |
|---|---|
| `Project_Status_Report_v1.0_BLANK.xlsx` | Empty Project file: start here for a real project |
| `Project_Status_Report_v1.0_EXAMPLE.xlsx` | The same file filled with a fictional construction project, to explore |
| `Program_Rollup_v1.0_BLANK.xlsx` | Empty Program Roll-up |
| `Program_Rollup_v1.0_EXAMPLE.xlsx` | Roll-up showing sample data for the three example projects |
| `Northgate_test_program.zip` | A complete test program: three Project files and a Roll-up, to try the refresh on your own OneDrive or SharePoint |
| `RollupQueries.txt` | The Power Query code used by the Roll-up, also on its *Query Code* tab, for review or easy copying |

Download the files from the **[latest release](../../releases/latest)**.

---

## Project file: what it does

- **Status report** (one page): overall and six indicator ratings (Schedule, Cost, Scope, Resources, Quality, Stakeholders), trend, variance explanation and path to green, key milestones, financials, RAID and change requests.
- **Money**: budget, forecast and actual by cost type and month, with capital and expense shown separately.
  - **Committed costs**: purchase orders and contracts, in any currency.
  - **Accruals**: suggested from work delivered but not invoiced, above a minimum you set.
  - **EAC** (estimate at completion): actuals plus whichever is larger of the open commitments or the remaining forecast.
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

## Requirements

- **Excel**: Microsoft 365, or Excel 2021 or later, on Windows or Mac. Excel for the web can view and type, but the Roll-up refresh needs desktop Excel.
- **Shared folder (Roll-up only)**: all Project files and the Roll-up in one SharePoint, Teams or OneDrive folder.

## Quick start: one project

1. Download `Project_Status_Report_v1.0_BLANK.xlsx`, rename it `ProgramID_ProjectID_ShortName.xlsx`, and save it in your shared folder.
2. Open it and follow the **How To** tab, guide A (first-time setup).
3. Each month, follow guides B (actuals) and C (forecast), then read the Status Report tab.

## Quick start: a program

1. Put every Project file and `Program_Rollup_v1.0_BLANK.xlsx` in one folder.
2. Open the Roll-up in desktop Excel and follow its **How To** tab, guide A (about 30 minutes, once).
3. Each month, change the reporting month and choose **Data > Refresh All**.

**Want to see it working first?** Unzip `Northgate_test_program.zip` into a OneDrive or SharePoint folder. In the Roll-up, paste that folder's path into Settings, then follow How To steps A4 to A8.

---

## Licence

© 2026 Stronghold Consulting Group. Created by Marshall Stawart.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt these files, including commercially, if you credit Stronghold Consulting Group, link to the licence, and say if you made changes. The files are provided as is, without warranty.

## Version history

| Version | Date | Notes |
|---|---|---|
| 1.0 | December 2026 | First public release: Project file and Program Roll-up |
