# Collection & Financial Risk Intelligence Dashboard

An interactive **Power BI** dashboard built as a case study on Memaar Almorshedy, a real-estate developer that sells units by installments. It answers one question: **where is the money stuck, and which projects, installments and banks drive the risk?**

A portfolio project built with Power BI.

![Cover](screenshots/01_Cover.png)

**Demo video and write-up:** [LinkedIn post](https://lnkd.in/p/ejD2wTZu)

## Business problem

The developer sells units across 8 projects with installment plans (P1-P7), paid in cash or through banks. Management needs one place to see invoiced, collected and outstanding amounts, compare projects, and spot weak installments, banks and periods.

## Scope at a glance

| Item | Value |
|---|---|
| Projects | 8 |
| Units (portfolio) | 73,943 |
| Customers (sold) | 3,088 |
| Total outstanding balance | 791,013,325 |
| Report pages | 36 (cover, home, 2 global views, 32 project pages) |
| DAX measures | 49 (business logic + HTML UI measures) |

## Report structure

| Page | Purpose |
|---|---|
| Cover / Home | Entry point and project navigation |
| Global Summary | Cross-project portfolio table: units, sold %, invoiced, collected, bank / cash outstanding |
| Collection By Date | Period-driven **Old vs New** comparison with a date range slicer |
| Project - Overall | Full installment matrix (P1-P7): issued, collected, rate, outstanding |
| Project - Bank / Cash | Same matrix filtered by payment type |
| Project - Bank-wise | Breakdown by individual bank: rows, unit price, invoiced, collected, outstanding |

Every analytical page has a persistent navigation sidebar, a Project Completion % indicator and a No. of Units card.

| Home | Global Summary |
|---|---|
| ![Home](screenshots/02_Home.png) | ![Global Summary](screenshots/03_Global_Summary.png) |

| Collection By Date | Project - Bank-wise |
|---|---|
| ![Collection By Date](screenshots/04_Collection_By_Date.png) | ![Bank-wise](screenshots/05_Project_Bank_wise.png) |

## Data model

Star schema built in Power Query:

- `Fact_Installments` (installment amounts and status)
- `Dim_Customer`, `Dim_Project`, `Dim_Bank`, `Dim_Installment`, `Controls`
- `Dim_Date` - intentionally disconnected, used only by the slicer for the Old / New split

## Key DAX logic

| Measure | Definition |
|---|---|
| Issued Invoices | Installments with status PAID or DUE - NOT PAID |
| Collected Invoices | Installments with status PAID |
| Outstanding Invoices | Issued - Collected |
| Collection Rate | Collected Invoices / Issued Invoices (count-based) |
| Outstanding % | Outstanding Invoices / Issued Invoices |
| Invoiced Amount | Collected Amount + Outstanding Amount |
| Sold Count | Distinct customers (control rows excluded) |
| Sold % | Sold Count / project units |
| Collected / Outstanding OLD & NEW | Amounts split by customer date before / inside the selected range |

## Custom UI

Cards, matrices and tables are written as **HTML + CSS inside DAX measures** and rendered with the *HTML Content* custom visual (hover effects, data bars, logo sprite). Navigation uses native buttons placed over the visuals.

## Validation

All numbers were reconciled against the course answer key, including Global Summary totals, the Collection By Date totals (01 Jul - 03 Aug 2026) and the per-project installment matrices.

## One insight

Collection rate falls as installments progress. In **One Kattameya** it drops from **99.53% (P1)** to **85.77% (P4)**, so follow-up effort matters most on the middle and later installments.

## Files

- `dashboard/Collection_Financial_Risk_Dashboard.pbix` - the Power BI file
- `dashboard/Collection_Financial_Risk_Dashboard.pdf` - all 36 pages exported
- `screenshots/` - page previews

To open the .pbix you need Power BI Desktop and the **HTML Content** custom visual (AppSource).

## Tools

Power BI - Power Query - DAX - HTML / CSS

## Note

The data comes from a training case study.
