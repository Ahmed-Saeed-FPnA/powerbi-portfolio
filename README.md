# Power BI and FP&A Portfolio

**Ahmed Saeed**, FP&A Specialist | [LinkedIn](https://www.linkedin.com/in/muhammad-ahmed-saeed-2183131b4/)

This repository holds my Power BI projects for finance and commercial reporting. Each project folder has its own documentation covering the pages, the data model and the DAX.

| Project | Area | Status |
|---|---|---|
| [Sales Pipeline Analytics](#1-sales-pipeline-analytics) | Won revenue, team performance and pipeline health | Published |
| [Accounts Receivable Dashboard](#2-accounts-receivable-dashboard) | Collections, DSO and credit exposure | Published |
| [Consolidated SOP&L](#3-consolidated-sopl) | Multi-entity financial reporting | In progress |

## 1. Sales Pipeline Analytics

A five-page report for sales leadership and finance. It shows what was sold, when deals close, where the revenue comes from, how much depends on a few people, and which open deals have gone stale.

| Overview | Accounts & Regions |
|---|---|
| ![Sales overview page](sales-pipeline/assets/previews/02-overview.png) | ![Accounts and regions page](sales-pipeline/assets/previews/03-accounts-and-regions.png) |
| **Team Performance** | **Pipeline Health** |
| ![Team performance page](sales-pipeline/assets/previews/04-team-performance.png) | ![Pipeline health page](sales-pipeline/assets/previews/05-pipeline-health.png) |

- Won revenue, win rate, average deal and sales cycle, each against the quarter before
- Quarter-end months against the rest: the win rate is 81% against 52%
- A test for stale deals taken from the data: open longer than any deal ever took to win
- Chart titles that state the finding and change with the filters
- Ask Spot, a custom visual that lets an invited reader ask questions in plain words. The AI plans the sums, and the figures are worked out inside the report
- Star schema with one fact table, four dimensions and 96 documented DAX measures

The data describes a fictitious company (CRM Sales Opportunities dataset by Maven Analytics).

[All pages, data model and DAX documentation](sales-pipeline/)

## 2. Accounts Receivable Dashboard

A nine-page report for a CFO and a credit control team. It shows what customers owe, why collections miss target, which balances have stopped moving and which invoices to work first.

| Position | Cash vs. Target |
|---|---|
| ![Receivables position page](accounts-receivable/assets/previews/02-position.png) | ![Cash against target page](accounts-receivable/assets/previews/03-cash-vs-target.png) |
| **Stuck Cash** | **Exposure** |
| ![Stuck cash page](accounts-receivable/assets/previews/04-stuck-cash.png) | ![Credit exposure page](accounts-receivable/assets/previews/06-exposure.png) |

- Ageing, DSO and credit limit use at any month end from January 2024 to September 2026
- The gap to the collection target, split into cash that never fell due and cash collected late
- A one-month cash forecast, tested against 21 months of actual collections
- A worklist of overdue invoices with a next step for each, and a drill-through page for every customer
- A method page that reconciles the balance to the invoice and receipt ledgers
- Star schema with 296 documented DAX measures and a calculated month-end snapshot table

The data is synthetic (dataset DD-ARC-001 by Data Dare).

[All pages, data model and DAX documentation](accounts-receivable/)

## 3. Consolidated SOP&L

In progress. The aim is to consolidate financial statements across several business units and replace a manual Excel process. The planned scope covers financial statement hierarchies and variance analysis.

## Repository Structure

```text
.
├── sales-pipeline/         documentation, page images and the earlier report file (.pbix)
└── accounts-receivable/    documentation, page images and source data
```

The report file in `sales-pipeline` is the first version of that report. It opens in Power BI Desktop, which is free to download from Microsoft.
