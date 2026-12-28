# Power BI and FP&A Portfolio

**Ahmed Saeed**, FP&A Specialist | [LinkedIn](https://www.linkedin.com/in/muhammad-ahmed-saeed-2183131b4/)

This repository holds my Power BI projects for finance and commercial reporting. Each project folder has its own documentation covering the pages, the data model and the DAX.

| Project | Area | Status |
|---|---|---|
| [Sales Pipeline Analytics](#1-sales-pipeline-analytics) | CRM and pipeline health | Published |
| [Accounts Receivable Dashboard](#2-accounts-receivable-dashboard) | Collections, DSO and credit exposure | Published |
| [Consolidated SOP&L](#3-consolidated-sopl) | Multi-entity financial reporting | In progress |

## 1. Sales Pipeline Analytics

A four-page report for sales leadership and finance. It brings pipeline health, win and loss trends, discounting and manager performance into one place, so the two teams do not have to maintain separate reports.

| Cover | Overview |
|---|---|
| ![Sales pipeline cover page](sales-pipeline/assets/cover.png) | ![Sales pipeline overview page](sales-pipeline/assets/overview.png) |
| **Regional Analysis** | **Manager Analysis** |
| ![Regional analysis page](sales-pipeline/assets/regional-analysis.png) | ![Manager analysis page](sales-pipeline/assets/manager-analysis.png) |

- Closed deals, win rate, sales cycle and lost deals, compared month over month
- Performance by region, sector, product and sales manager
- Star schema with one fact table and four dimensions
- 35 DAX measures, including dynamic titles and conditional bar colours
- A field parameter that switches the analysis between sector and product

[Documentation and report file](sales-pipeline/)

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
├── sales-pipeline/         report file (.pbix), documentation and page images
└── accounts-receivable/    documentation, page images and source data
```

The sales pipeline report opens in Power BI Desktop, which is free to download from Microsoft.
