# Sales Pipeline Dashboard | Power BI

A five-page Power BI report on what was sold, who sold it and which open deals have gone stale, with an AI question panel called Ask Spot. The page images below show the position at 31 December 2017, in USD, on data about a fictitious company.

## Dashboard Preview

### Cover

Animated landing page. It states the as-of date and currency, and gives each analysis page's question with its answer.

![Cover page](assets/previews/01-cover.png)

### 1. Overview

How are we doing, and when do deals close? Won revenue, win rate, deals won, average deal and sales cycle, each against the quarter before. Quarter-end months are highlighted, because that is when deals are won.

![1. Overview page](assets/previews/02-overview.png)

### 2. Accounts & Regions

Where does the revenue come from? Revenue by sector and regional office, which sectors each region sells to, and every account ranked by won revenue.

![2. Accounts & Regions page](assets/previews/03-accounts-and-regions.png)

### 3. Team Performance

Who converts, and how much do we depend on a few people? Every agent by win rate and revenue, the six managers side by side, and a leaderboard with each agent's stale deals.

![3. Team Performance page](assets/previews/04-team-performance.png)

### 4. Pipeline Health

Which open deals are real, and which are stale? Open deals by age, manager and product, and a list of whose deals to review first. Dashed outlines mark everything on this page as open, not won.

![4. Pipeline Health page](assets/previews/05-pipeline-health.png)

### Ask Spot

The speech bubble on each of the four analysis pages opens a panel where an invited reader can type a question about the data. See [Ask Spot](#ask-spot-1) for how it works.

![Overview page with the Ask Spot panel open](assets/previews/06-ask-spot.png)

## Table of Contents

- [Dashboard Preview](#dashboard-preview)
- [Overview](#overview)
- [Ask Spot](#ask-spot-1)
- [Repository Contents](#repository-contents)
- [Data Sources](#data-sources)
- [Data Model](#data-model)
- [Relationships](#relationships)
- [Measures](#measures)
- [Row-Level Security](#row-level-security)
- [Design Notes](#design-notes)
- [Refresh Behavior](#refresh-behavior)
- [Earlier Version](#earlier-version)
- [Credits](#credits)

## Overview

This report reads a CRM pipeline the way a sales director and a finance partner would. It covers 8,800 opportunities for a company that sells computer hardware, with 85 customer accounts, 7 products and 35 sales agents in three regional offices. Deals were engaged between October 2016 and December 2017 and closed between March and December 2017. It is presented as the sales dashboard of a company called Spot.

What it shows at 31 December 2017:

| Question | Answer in the report |
|---|---|
| How are we doing? | $10.01M won from 4,238 deals, at a 63.2% win rate. Q4 revenue was 6.0% below Q3 |
| When do deals close? | At quarter end. The win rate is 81% in quarter-end months and 52% in the others |
| Where does the revenue come from? | West leads with 36%, Retail is the largest sector with 19%, and GTX Pro is the largest product with 35% |
| Do we depend on a few people? | One agent, Darcel Schlecht, brings in 11.5%. The top five bring in 29.8% |
| Does the manager make a difference? | Not to conversion. The six teams' win rates are within 2.3 points |
| Is the open pipeline real? | Mostly not. 1,291 of 1,589 engaging deals (81%) have been open longer than any deal ever took to win |
| What is missing? | 1,425 of 2,089 open deals (68%) have no account recorded |

The model is a star schema with one fact table, `sales_pipeline`, and four dimensions. The date table links to the fact table twice: by engage date (active) and by close date (inactive). Won and lost measures switch to the close date.

| Item | Count |
|---|---|
| Tables | 7 (4 imported, 2 calculated, 1 measure table) |
| Columns | 41 |
| Relationships | 5 (4 active, 1 inactive) |
| Measures | 96, of which 56 were written for this design |
| Data sources | 4 CSV files, plus a data dictionary that is not loaded |
| Storage mode | Import |
| Row-level security | None |

## Ask Spot

Ask Spot is a custom Power BI visual with a small server behind it. It answers questions such as "What was the revenue for March?" or "Why is West ahead of East?" using an outside AI model. It does not use Copilot or any other Microsoft AI, and it runs in the Power BI service as well as in Desktop.

### How a question is answered

```mermaid
sequenceDiagram
    participant R as Reader
    participant V as Ask Spot visual
    participant S as Ask Spot server
    participant A as AI model
    R->>V: Types a question
    V->>S: Question, column names and common values
    S->>A: Which sums answer this?
    A-->>S: A plan of sums and filters
    S-->>V: The plan, checked against an allowed list
    V->>V: Works out the figures inside the report
    V-->>R: The figures and how they were worked out
    opt The question asks why
        V->>S: Totals only
        S->>A: Explain these totals
        A-->>S: What happened, why, and what to do now
        S-->>V: The explanation, as plain text
    end
```

The AI never does the arithmetic. It proposes which sums to run, and the visual runs them on the rows Power BI has already loaded.

- **Figure questions** get the figure, then an offer to explain it.
- **"Why" questions** get three parts: what happened, why it happened, and what to do now.
- **The model is picked automatically:** a quick one for figures and a stronger one for "why". The reader can choose another one instead.
- **"How this was worked out"** under every answer lists the real sums and filters, so the reader can check it.

The picture below comes from a test page, not from the published report. The figures are worked out from the project's data. The explanation is sample text written for the test, not a real AI reply, although the panel labels it with a model name.

![Ask Spot test page: the model picker, a figure answer and a "why" answer](assets/previews/07-ask-spot-answers.png)

### What is sent, and what is not

| Sent to the AI | Never sent |
|---|---|
| The question, as typed | Rows of data |
| Column names and types | Values shared by fewer than 5 rows |
| Common values, such as product or region names | The amount of any single deal |
| For "why" questions, totals that cover at least 5 rows | Totals that cover fewer than 5 rows |

### Access and limits

- Only people the report owner has invited can use it. They sign in on a separate page with a code sent by email, then paste a connection code into the panel. The code works once and for ten minutes, and gives one hour of use.
- No AI key is stored in the report or the visual.
- Each person can ask 40 questions a day, and each AI company gets at most 200 a day.
- The server keeps counts of questions, not their text.

### Status

| Part | Status |
|---|---|
| Panel opens, reads the page's 8,800 rows and reaches the server from the Power BI service | Tested |
| Sign-in, and OpenAI answers on made-up deals | Tested |
| A signed-in question inside the published report | Not tested yet |
| Claude and DeepSeek | Supported in the code, not connected |

## Repository Contents

```text
.
├── README.md
├── PowerBI Project 1.pbix   the earlier version of the report
└── assets/
    ├── previews/            page images used in this file
    └── *.png                page images of the earlier version
```

The report file here is the [earlier version](#earlier-version). It opens in Power BI Desktop, but it does not have the pages shown above or Ask Spot.

## Data Sources

The data is the [CRM Sales Opportunities](https://mavenanalytics.io/data-playground/crm-sales-opportunities) dataset from Maven Analytics.

| File | Rows | Contents |
|---|---|---|
| `sales_pipeline.csv` | 8,800 | One row per opportunity: agent, product, account, stage, dates and close value |
| `accounts.csv` | 85 | Customer accounts with sector, size and location |
| `sales_teams.csv` | 35 | Sales agents with their manager and regional office |
| `products.csv` | 7 | Products with series and list price |
| `data_dictionary.csv` | 21 | Field descriptions. Read as a query but not loaded into the model |

Three problems in the source are fixed in the model:

| Problem | Fix |
|---|---|
| `GTXPro` in `sales_pipeline.csv` does not match `GTX Pro` in `products.csv` | Replaced in Power Query |
| `technolgy` is misspelt in `accounts.csv` | Corrected in the `Sector Name` column |
| Blank text where an account is missing | Changed to null in Power Query, so missing accounts can be counted |

To refresh the report on another computer:

1. Download and unzip the dataset from Maven Analytics.
2. In Power BI Desktop, open **Transform data > Data source settings**.
3. Select each CSV file, choose **Change Source** and pick your copy.
4. Select **Close**, then **Apply changes**.

The queries below show `C:\<your folder>\` where the original points to a folder on the author's computer.

> **Security note:** a `.pbix` file keeps its file paths, including any user name in them. Set them to a neutral folder before sharing the file.

## Data Model

```mermaid
erDiagram
    accounts ||--o{ sales_pipeline : "account"
    products ||--o{ sales_pipeline : "product"
    sales_teams ||--o{ sales_pipeline : "sales_agent"
    Dim_Date ||--o{ sales_pipeline : "engage_date"
    Dim_Date ||..o{ sales_pipeline : "close_date (inactive)"
    accounts {
        string account PK
        string Sector_Name
        int year_established
        decimal revenue
        int employees
        string office_location
        string subsidiary_of
    }
    products {
        string product PK
        string series
        int sales_price
    }
    sales_teams {
        string sales_agent PK
        string manager
        string regional_office
    }
    Dim_Date {
        date Date PK
        int Year
        string Year_Quarter
        string Year_Month
    }
    sales_pipeline {
        string opportunity_id PK
        string sales_agent FK
        string product FK
        string account FK
        string deal_stage
        date engage_date FK
        date close_date FK
        int close_value
        int Days_Open
        string Open_Age
    }
```

Solid lines are active relationships and the dotted line is inactive. `Dim_Date` shows its main columns only.

### Imported tables

#### accounts

One row per customer account.

| Column | Type | Description |
|---|---|---|
| `account` | string | Key. Company name. |
| `sector` | string | Industry as it comes from the source, with each word capitalised. |
| `year_established` | int | Year the company was founded. |
| `revenue` | decimal | The customer's own annual revenue, in millions of USD. Not used for sales figures. |
| `employees` | int | Number of employees. |
| `office_location` | string | Headquarters. |
| `subsidiary_of` | string | Parent company. Null when there is none. |
| `Sector Name` | string | Sector with the source spelling "Technolgy" corrected. Used by the Sector filter and every sector visual. *Calculated.* |

<details>
<summary>Calculated columns in accounts (DAX)</summary>

```dax
Sector Name =
SUBSTITUTE(accounts[sector], "Technolgy", "Technology")
```

</details>

<details>
<summary>Power Query for accounts</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("C:\<your folder>\accounts.csv"),[Delimiter=",", Columns=7, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Capitalized Each Word" = Table.TransformColumns(#"Promoted Headers",{{"sector", Text.Proper, type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Capitalized Each Word","",null,Replacer.ReplaceValue,{"subsidiary_of"}),
    #"Changed Type" = Table.TransformColumnTypes(#"Replaced Value",{{"account", type text}, {"sector", type text}, {"year_established", Int64.Type}, {"revenue", type number}, {"employees", Int64.Type}, {"office_location", type text}, {"subsidiary_of", type text}})
in
    #"Changed Type"
```

</details>

#### products

One row per product. `Series Hierarchy` goes from series to product.

| Column | Type | Description |
|---|---|---|
| `product` | string | Key. Product name. |
| `series` | string | GTX, GTK or MG. |
| `sales_price` | int | Suggested retail price in USD. Used to value open deals. |

<details>
<summary>Power Query for products</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("C:\<your folder>\products.csv"),[Delimiter=",", Columns=3, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"product", type text}, {"series", type text}, {"sales_price", Int64.Type}})
in
    #"Changed Type"
```

</details>

#### sales_teams

One row per sales agent.

| Column | Type | Description |
|---|---|---|
| `sales_agent` | string | Key. Agent name. |
| `manager` | string | The agent's manager. |
| `regional_office` | string | Central, East or West. |

<details>
<summary>Power Query for sales_teams</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("C:\<your folder>\sales_teams.csv"),[Delimiter=",", Columns=3, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"sales_agent", type text}, {"manager", type text}, {"regional_office", type text}})
in
    #"Changed Type"
```

</details>

#### sales_pipeline

The fact table. One row per opportunity. Four columns are added in DAX.

| Column | Type | Description |
|---|---|---|
| `opportunity_id` | string | Unique identifier. |
| `sales_agent` | string | Agent. Links to `sales_teams`. |
| `product` | string | Product. Links to `products`. "GTXPro" in the source is changed to "GTX Pro" so it matches. |
| `account` | string | Account. Links to `accounts`. Null on 1,425 open deals. |
| `deal_stage` | string | Prospecting, Engaging, Won or Lost. |
| `engage_date` | date | Date the Engaging stage began. Null while prospecting. |
| `close_date` | date | Date the deal was won or lost. Null while open. |
| `close_value` | int | Revenue from the deal. 0 when lost, null while open. |
| `Discount Volume` | int | Close value less list price. *Calculated.* |
| `Days Open` | int | Days an Engaging deal has been open, measured to the last close date in the data (31 Dec 2017). *Calculated.* |
| `Open Age Sort` | int | Sort key for Open Age. *Calculated.* Hidden. |
| `Open Age` | string | Age band of an Engaging deal: 0-69, 70-138, 139-207 or 208+ days. *Calculated.* |

<details>
<summary>Calculated columns in sales_pipeline (DAX)</summary>

```dax
Discount Volume =
sales_pipeline[close_value] - LOOKUPVALUE(products[sales_price],products[product],sales_pipeline[product])

Days Open =
IF(sales_pipeline[deal_stage] = "Engaging", INT(MAX(sales_pipeline[close_date]) - sales_pipeline[engage_date]))

Open Age Sort =
SWITCH(TRUE(), sales_pipeline[deal_stage] <> "Engaging", BLANK(), sales_pipeline[Days Open] <= 69, 1, sales_pipeline[Days Open] <= 138, 2, sales_pipeline[Days Open] <= 207, 3, 4)

Open Age =
SWITCH(TRUE(), sales_pipeline[deal_stage] <> "Engaging", BLANK(), sales_pipeline[Days Open] <= 69, "0-69 days", sales_pipeline[Days Open] <= 138, "70-138 days", sales_pipeline[Days Open] <= 207, "139-207 days", "208+ days")
```

</details>

<details>
<summary>Power Query for sales_pipeline</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("C:\<your folder>\sales_pipeline.csv"),[Delimiter=",", Columns=8, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"opportunity_id", type text}, {"sales_agent", type text}, {"product", type text}, {"account", type text}, {"deal_stage", type text}, {"engage_date", type date}, {"close_date", type date}, {"close_value", Int64.Type}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type","GTXPro","GTX Pro",Replacer.ReplaceText,{"product"}),
    #"Filtered Rows" = Table.SelectRows(#"Replaced Value", each true),
    #"Replaced Value1" = Table.ReplaceValue(#"Filtered Rows","",null,Replacer.ReplaceValue,{"account"})
in
    #"Replaced Value1"
```

</details>

### Calculated tables

#### Dim_Date

One row per day, 1 January 2016 to 31 December 2017 (731 rows). Calculated with `CALENDARAUTO` and marked as a date table.

| Column | Type | Description |
|---|---|---|
| `Date` | date | Key. Calendar date. |
| `Year` | int | Year. |
| `Month Number` | int | Month 1 to 12. |
| `Month Name` | string | Month name, sorted by Month Number. |
| `Month Name Short` | string | Short month name, sorted by Month Number. |
| `Quarter Number` | int | Quarter 1 to 4. |
| `Quarter` | string | Q1 to Q4, sorted by Quarter Number. |
| `Day of the Month` | int | Day of month. |
| `Year Month Sort` | int | Sort key for Year Month. *Calculated.* Hidden. |
| `Year Month` | string | Month label, for example Mar 17. Used on chart axes and the Month filter. *Calculated.* |
| `Year Quarter` | string | Quarter label, for example 2017 Q4. Used by the Quarter filter. *Calculated.* |

<details>
<summary>Calculated columns in Dim_Date (DAX)</summary>

```dax
Year Month Sort =
YEAR(Dim_Date[Date]) * 100 + MONTH(Dim_Date[Date])

Year Month =
FORMAT(Dim_Date[Date], "mmm yy")

Year Quarter =
YEAR(Dim_Date[Date]) & " Q" & QUARTER(Dim_Date[Date])
```

</details>

<details>
<summary>Dim_Date (DAX)</summary>

```dax
VAR base_calender = CALENDARAUTO()

RETURN(
    ADDCOLUMNS(base_calender,
    "Year",YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date],"mmmm"),
    "Month Name Short", FORMAT([Date],"mmm"),
    "Quarter Number", QUARTER([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Day of the Month", DAY([Date])
    ))
```

</details>

#### Sector VS. Product Switch

A field parameter that switched one chart between product and sector in the earlier design. No visual in the current design uses it. It has three columns; two of them are hidden.

<details>
<summary>Sector VS. Product Switch (DAX)</summary>

```dax
{
    ("Product", NAMEOF('products'[product]), 0),
    ("Sector", NAMEOF('accounts'[sector]), 1)
}
```

</details>

`_Measures` holds the measures and one hidden, empty column.

## Relationships

| From | To | Cardinality and filter direction | Status | Purpose |
|---|---|---|---|---|
| `sales_pipeline[engage_date]` | `Dim_Date[Date]` | Many to one, single | Active | Open deals by the date they were engaged |
| `sales_pipeline[close_date]` | `Dim_Date[Date]` | Many to one, single | **Inactive** | Won and lost deals by close date. Switched on with `USERELATIONSHIP` |
| `sales_pipeline[account]` | `accounts[account]` | Many to one, single | Active | Deals by account and sector |
| `sales_pipeline[product]` | `products[product]` | Many to one, single | Active | Deals by product |
| `sales_pipeline[sales_agent]` | `sales_teams[sales_agent]` | Many to one, single | Active | Deals by agent, manager and region |

## Measures

All 96 measures sit in `_Measures`. The 56 in the `Redesign` folders were written for the pages shown above. The other 40 come from the earlier design. The current pages use only one of them, `Name Placeholder`. The rest are kept for reference. The DAX is copied from the model unchanged.

### Redesign / Sales

Won revenue, win rate and the quarter-end pattern.

<details>
<summary>Show 9 measures</summary>

#### Won Revenue

Close value of won deals, dated by close date.

```dax
Won Revenue =
CALCULATE(SUM(sales_pipeline[close_value]), sales_pipeline[deal_stage] = "Won", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Deals Won

Won deals, dated by close date.

```dax
Deals Won =
CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] = "Won", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Deals Lost

Lost deals, dated by close date.

```dax
Deals Lost =
CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] = "Lost", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Win Rate

Won / (Won + Lost). Open deals are excluded.

```dax
Win Rate =
DIVIDE([Deals Won], [Deals Won] + [Deals Lost])
```

#### Average Won Deal

Average close value of a won deal.

```dax
Average Won Deal =
DIVIDE([Won Revenue], [Deals Won])
```

#### Sales Cycle Days

Average days from engage date to close date for won deals.

```dax
Sales Cycle Days =
CALCULATE(AVERAGEX(sales_pipeline, INT(sales_pipeline[close_date] - sales_pipeline[engage_date])), sales_pipeline[deal_stage] = "Won", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Quarter-End Win Rate

Win rate for deals closed in March, June, September and December.

```dax
Quarter-End Win Rate =
CALCULATE([Win Rate], KEEPFILTERS(Dim_Date[Month Number] IN {3, 6, 9, 12}))
```

#### Other Months Win Rate

Win rate for deals closed outside quarter-end months.

```dax
Other Months Win Rate =
CALCULATE([Win Rate], KEEPFILTERS(NOT Dim_Date[Month Number] IN {3, 6, 9, 12}))
```

#### Quarter-End Revenue Share

Share of won revenue closed in quarter-end months.

```dax
Quarter-End Revenue Share =
DIVIDE(CALCULATE([Won Revenue], KEEPFILTERS(Dim_Date[Month Number] IN {3, 6, 9, 12})), [Won Revenue])
```

</details>

### Redesign / Quarter change

The latest quarter against the one before, shown at the foot of the cards.

<details>
<summary>Show 6 measures</summary>

#### Latest Quarter Start

First day of the quarter of the latest close date in the selection.

```dax
Latest Quarter Start =
VAR LastClose = CALCULATE(MAX(sales_pipeline[close_date]), USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
RETURN IF(NOT ISBLANK(LastClose), DATE(YEAR(LastClose), 3 * QUARTER(LastClose) - 2, 1))
```

#### Won Revenue QoQ

Latest quarter's won revenue against the quarter before.

```dax
Won Revenue QoQ =
VAR qs = [Latest Quarter Start]
VAR cur = CALCULATE([Won Revenue], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], qs, EOMONTH(qs, 2)))
VAR prev = CALCULATE([Won Revenue], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], EDATE(qs, -3), qs - 1))
VAR chg = ROUND(DIVIDE(cur - prev, prev), 3)
RETURN IF(ISBLANK(qs) || ISBLANK(prev), "No earlier quarter", FORMAT(chg, "+0.0%;−0.0%;0.0%") & " vs Q" & QUARTER(qs - 1))
```

#### Deals Won QoQ

Latest quarter's won deals against the quarter before.

```dax
Deals Won QoQ =
VAR qs = [Latest Quarter Start]
VAR cur = CALCULATE([Deals Won], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], qs, EOMONTH(qs, 2)))
VAR prev = CALCULATE([Deals Won], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], EDATE(qs, -3), qs - 1))
VAR chg = ROUND(DIVIDE(cur - prev, prev), 3)
RETURN IF(ISBLANK(qs) || ISBLANK(prev), "No earlier quarter", FORMAT(chg, "+0.0%;−0.0%;0.0%") & " vs Q" & QUARTER(qs - 1))
```

#### Average Won Deal QoQ

Latest quarter's average won deal against the quarter before.

```dax
Average Won Deal QoQ =
VAR qs = [Latest Quarter Start]
VAR cur = CALCULATE([Average Won Deal], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], qs, EOMONTH(qs, 2)))
VAR prev = CALCULATE([Average Won Deal], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], EDATE(qs, -3), qs - 1))
VAR chg = ROUND(DIVIDE(cur - prev, prev), 3)
RETURN IF(ISBLANK(qs) || ISBLANK(prev), "No earlier quarter", FORMAT(chg, "+0.0%;−0.0%;0.0%") & " vs Q" & QUARTER(qs - 1))
```

#### Win Rate QoQ

Latest quarter's win rate against the quarter before, in percentage points.

```dax
Win Rate QoQ =
VAR qs = [Latest Quarter Start]
VAR cur = CALCULATE([Win Rate], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], qs, EOMONTH(qs, 2)))
VAR prev = CALCULATE([Win Rate], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], EDATE(qs, -3), qs - 1))
VAR chg = ROUND((cur - prev) * 100, 1)
RETURN IF(ISBLANK(qs) || ISBLANK(prev), "No earlier quarter", FORMAT(chg, "+0.0;−0.0;0.0") & " pts vs Q" & QUARTER(qs - 1))
```

#### Sales Cycle QoQ

Latest quarter's average sales cycle against the quarter before, in days.

```dax
Sales Cycle QoQ =
VAR qs = [Latest Quarter Start]
VAR cur = CALCULATE([Sales Cycle Days], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], qs, EOMONTH(qs, 2)))
VAR prev = CALCULATE([Sales Cycle Days], REMOVEFILTERS(Dim_Date), DATESBETWEEN(Dim_Date[Date], EDATE(qs, -3), qs - 1))
VAR chg = ROUND(cur - prev, 1)
RETURN IF(ISBLANK(qs) || ISBLANK(prev), "No earlier quarter", FORMAT(chg, "+0.0;−0.0;0.0") & " days vs Q" & QUARTER(qs - 1))
```

</details>

### Redesign / Accounts

Who buys, and how concentrated the revenue is.

<details>
<summary>Show 4 measures</summary>

#### Buying Accounts

Accounts with at least one won deal.

```dax
Buying Accounts =
CALCULATE(DISTINCTCOUNTNOBLANK(sales_pipeline[account]), sales_pipeline[deal_stage] = "Won", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Revenue per Account

Won revenue divided by buying accounts.

```dax
Revenue per Account =
DIVIDE([Won Revenue], [Buying Accounts])
```

#### Top 10 Account Share

Share of won revenue from the ten largest accounts.

```dax
Top 10 Account Share =
DIVIDE(SUMX(TOPN(10, VALUES(accounts[account]), [Won Revenue], DESC), [Won Revenue]), [Won Revenue])
```

#### Top Account

Account with the most won revenue.

```dax
Top Account =
IF(NOT ISBLANK([Won Revenue]), CONCATENATEX(TOPN(1, VALUES(accounts[account]), [Won Revenue], DESC, accounts[account], ASC), accounts[account]))
```

</details>

### Redesign / Team

Agents and managers.

<details>
<summary>Show 5 measures</summary>

#### Active Agents

Agents with at least one won deal.

```dax
Active Agents =
CALCULATE(DISTINCTCOUNT(sales_pipeline[sales_agent]), sales_pipeline[deal_stage] = "Won", USERELATIONSHIP(sales_pipeline[close_date], Dim_Date[Date]))
```

#### Revenue per Agent

Won revenue divided by active agents.

```dax
Revenue per Agent =
DIVIDE([Won Revenue], [Active Agents])
```

#### Top 5 Agent Share

Share of won revenue from the five largest agents.

```dax
Top 5 Agent Share =
DIVIDE(SUMX(TOPN(5, VALUES(sales_teams[sales_agent]), [Won Revenue], DESC), [Won Revenue]), [Won Revenue])
```

#### Win Rate vs Team

Win rate minus the win rate of the whole sales team, in percentage points.

```dax
Win Rate vs Team =
IF(NOT ISBLANK([Win Rate]), ROUND(([Win Rate] - CALCULATE([Win Rate], REMOVEFILTERS(sales_teams))) * 100, 1))
```

#### Top Agent

Agent with the most won revenue.

```dax
Top Agent =
IF(NOT ISBLANK([Won Revenue]), CONCATENATEX(TOPN(1, VALUES(sales_teams[sales_agent]), [Won Revenue], DESC, sales_teams[sales_agent], ASC), sales_teams[sales_agent]))
```

</details>

### Redesign / Pipeline

Open deals: how many, how old and what they are worth.

<details>
<summary>Show 9 measures</summary>

#### Open Deals

Prospecting and Engaging deals. Date filters use engage date.

```dax
Open Deals =
CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] IN {"Prospecting", "Engaging"})
```

#### Engaging Deals

Open deals that have an engage date.

```dax
Engaging Deals =
CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] = "Engaging")
```

#### Open Value (List Price)

Open deals valued at product list price, because open deals have no close value.

```dax
Open Value (List Price) =
CALCULATE(SUMX(sales_pipeline, RELATED(products[sales_price])), sales_pipeline[deal_stage] IN {"Prospecting", "Engaging"})
```

#### Longest Won Cycle

Longest time any won deal took to close, across all data.

```dax
Longest Won Cycle =
MAXX(FILTER(ALL(sales_pipeline), sales_pipeline[deal_stage] = "Won"), INT(sales_pipeline[close_date] - sales_pipeline[engage_date]))
```

#### Stale Deals

Engaging deals open longer than any won deal took to close.

```dax
Stale Deals =
VAR Limit = [Longest Won Cycle]
RETURN CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] = "Engaging", sales_pipeline[Days Open] > Limit)
```

#### Stale Share

Stale deals as a share of Engaging deals.

```dax
Stale Share =
DIVIDE([Stale Deals], [Engaging Deals])
```

#### Open Deals Without Account

Open deals with no account recorded.

```dax
Open Deals Without Account =
CALCULATE(COUNTROWS(sales_pipeline), sales_pipeline[deal_stage] IN {"Prospecting", "Engaging"}, ISBLANK(sales_pipeline[account]))
```

#### Without Account Share

Open deals with no account as a share of open deals.

```dax
Without Account Share =
DIVIDE([Open Deals Without Account], [Open Deals])
```

#### Average Open Value

Average list price of an open deal.

```dax
Average Open Value =
DIVIDE([Open Value (List Price)], [Open Deals])
```

</details>

### Redesign / Titles

Chart titles that state the finding and change with the filters.

<details>
<summary>Show 11 measures</summary>

#### Title Revenue Trend

Title of the monthly revenue chart. Names the quarter-end share.

```dax
Title Revenue Trend =
IF(ISBLANK([Quarter-End Revenue Share]), "Won revenue by month", "Quarter-end months bring in " & FORMAT([Quarter-End Revenue Share], "0%") & " of won revenue.")
```

#### Title Win Rate

Title of the monthly win rate chart. Compares quarter-end months with the rest.

```dax
Title Win Rate =
IF(ISBLANK([Quarter-End Win Rate]) || ISBLANK([Other Months Win Rate]), "Win rate by month", "Win rate is " & FORMAT([Quarter-End Win Rate], "0%") & " at quarter end, " & FORMAT([Other Months Win Rate], "0%") & " otherwise.")
```

#### Title Product

Title of the product chart. Names the leader and its share.

```dax
Title Product =
VAR Top1 = TOPN(1, ALLSELECTED(products[product]), [Won Revenue], DESC)
RETURN IF(ISBLANK([Won Revenue]), "Won revenue by product", CONCATENATEX(Top1, products[product]) & " brings in " & FORMAT(DIVIDE(SUMX(Top1, [Won Revenue]), [Won Revenue]), "0%") & " of revenue.")
```

#### Title Region

Title of the region chart. Names the leader and its share.

```dax
Title Region =
VAR Top1 = TOPN(1, ALLSELECTED(sales_teams[regional_office]), [Won Revenue], DESC)
RETURN IF(ISBLANK([Won Revenue]), "Won revenue by region", CONCATENATEX(Top1, sales_teams[regional_office]) & " brings in " & FORMAT(DIVIDE(SUMX(Top1, [Won Revenue]), [Won Revenue]), "0%") & " of revenue.")
```

#### Title Sector

Title of the sector chart. Names the leader and its share.

```dax
Title Sector =
VAR Top1 = TOPN(1, ALLSELECTED(accounts[Sector Name]), [Won Revenue], DESC)
RETURN IF(ISBLANK([Won Revenue]), "Won revenue by sector", CONCATENATEX(Top1, accounts[Sector Name]) & " is the largest sector, with " & FORMAT(DIVIDE(SUMX(Top1, [Won Revenue]), [Won Revenue]), "0%") & " of revenue.")
```

#### Title Agents

Title of the agent chart. Names the leader and their share.

```dax
Title Agents =
VAR Top1 = TOPN(1, ALLSELECTED(sales_teams[sales_agent]), [Won Revenue], DESC)
RETURN IF(ISBLANK([Won Revenue]), "Won revenue and win rate by agent", CONCATENATEX(Top1, sales_teams[sales_agent]) & " alone brings in " & FORMAT(DIVIDE(SUMX(Top1, [Won Revenue]), [Won Revenue]), "0.0%") & " of revenue.")
```

#### Title Open Age

Title of the open deal age chart. States the stale share.

```dax
Title Open Age =
IF(ISBLANK([Engaging Deals]), "Engaging deals by age", FORMAT([Stale Share], "0%") & " of engaging deals are past " & [Longest Won Cycle] & " days, longer than any deal we’ve won.")
```

#### Title Manager Revenue

Title of the manager revenue chart. Names the leader.

```dax
Title Manager Revenue =
VAR Managers = FILTER(ALLSELECTED(sales_teams[manager]), NOT ISBLANK([Won Revenue]))
RETURN IF(COUNTROWS(Managers) < 2, "Won revenue by manager", CONCATENATEX(TOPN(1, Managers, [Won Revenue], DESC), sales_teams[manager]) & "’s team leads.")
```

#### Title Manager Win Rate

Title of the manager win rate chart. States the gap between best and worst.

```dax
Title Manager Win Rate =
VAR Managers = FILTER(ALLSELECTED(sales_teams[manager]), NOT ISBLANK([Win Rate]))
VAR Gap = MAXX(Managers, [Win Rate]) - MINX(Managers, [Win Rate])
RETURN IF(COUNTROWS(Managers) < 2, "Win rate by manager", "Win rates are within " & FORMAT(Gap * 100, "0.0") & " points.")
```

#### Title Manager Stale

Title of the manager stale chart. Counts teams with at least 95% stale deals; otherwise names the highest.

```dax
Title Manager Stale =
VAR Managers = FILTER(ALLSELECTED(sales_teams[manager]), NOT ISBLANK([Stale Share]))
VAR AlmostAll = COUNTROWS(FILTER(Managers, [Stale Share] >= 0.95))
VAR Top1 = TOPN(1, Managers, [Stale Share], DESC, sales_teams[manager], ASC)
RETURN SWITCH(TRUE(),
    COUNTROWS(Managers) < 2, "Stale share by manager",
    AlmostAll = 1, "One team has almost nothing but stale deals.",
    AlmostAll > 1, SWITCH(AlmostAll, 2, "Two", 3, "Three", 4, "Four", 5, "Five", "Six") & " teams have almost nothing but stale deals.",
    CONCATENATEX(Top1, sales_teams[manager]) & " has the highest stale share, at " & FORMAT(MAXX(Top1, [Stale Share]), "0%") & ".")
```

#### Subtitle Agents

Names the dark dots in the agent chart.

```dax
Subtitle Agents =
VAR Agents = FILTER(ALLSELECTED(sales_teams[sales_agent]), NOT ISBLANK([Win Rate]))
VAR TopRevenue = TOPN(1, Agents, [Won Revenue], DESC, sales_teams[sales_agent], ASC)
VAR Best = TOPN(1, Agents, [Win Rate], DESC, sales_teams[sales_agent], ASC)
VAR Worst = TOPN(1, Agents, [Win Rate], ASC, sales_teams[sales_agent], ASC)
RETURN IF(COUNTROWS(Agents) < 3, "Each dot is an agent.",
    "Dark dots: " & CONCATENATEX(TopRevenue, sales_teams[sales_agent]) & " (top revenue), " & CONCATENATEX(Best, sales_teams[sales_agent]) & " (best win rate), " & CONCATENATEX(Worst, sales_teams[sales_agent]) & " (lowest).")
```

</details>

### Redesign / Colours

Hex colours for conditional formatting.

<details>
<summary>Show 8 measures</summary>

#### Month Colour

Pine for quarter-end months, stone for the rest.

```dax
Month Colour =
IF(MAX(Dim_Date[Month Number]) IN {3, 6, 9, 12}, "#0F261B", "#C5BFB8")
```

#### Product Colour

Pine for the leading product.

```dax
Product Colour =
IF([Won Revenue] = MAXX(ALLSELECTED(products[product]), [Won Revenue]), "#0F261B", "#C5BFB8")
```

#### Region Colour

Pine for the leading region.

```dax
Region Colour =
IF([Won Revenue] = MAXX(ALLSELECTED(sales_teams[regional_office]), [Won Revenue]), "#0F261B", "#C5BFB8")
```

#### Sector Colour

Pine for the leading sector.

```dax
Sector Colour =
IF([Won Revenue] = MAXX(ALLSELECTED(accounts[Sector Name]), [Won Revenue]), "#0F261B", "#C5BFB8")
```

#### Age Colour

Plum for age bands past the longest won cycle, canvas for the rest.

```dax
Age Colour =
IF(MAX(sales_pipeline[Open Age Sort]) >= 3, "#260F1A", "#F4EFEA")
```

#### Manager Colour

Pine for the leading manager.

```dax
Manager Colour =
IF([Won Revenue] = MAXX(ALLSELECTED(sales_teams[manager]), [Won Revenue]), "#0F261B", "#C5BFB8")
```

#### Manager Stale Colour

Plum where a manager's stale share is above the whole team's, canvas for the rest.

```dax
Manager Stale Colour =
IF([Stale Share] > CALCULATE([Stale Share], ALLSELECTED(sales_teams[manager])), "#260F1A", "#F4EFEA")
```

#### Agent Colour

Pine for the top-revenue agent and the best and worst win rates, slate for the rest.

```dax
Agent Colour =
VAR Agents = ALLSELECTED(sales_teams[sales_agent])
VAR Named = [Won Revenue] = MAXX(Agents, [Won Revenue]) || [Win Rate] = MAXX(Agents, [Win Rate]) || [Win Rate] = MINX(Agents, [Win Rate])
RETURN IF(Named, "#0F261B", "#5B6660")
```

</details>

### Redesign / Cover

Text on the cover and the greeting.

<details>
<summary>Show 4 measures</summary>

#### Greeting

Greeting in Pakistan time (UTC+5), correct in Desktop and in the service.

```dax
Greeting =
VAR h = HOUR(UTCNOW() + TIME(5, 0, 0))
RETURN SWITCH(TRUE(), h < 5 || h >= 20, "Good Night ", h < 12, "Good Morning ", h < 17, "Good Afternoon ", "Good Evening ")
```

#### Cover Revenue

Won revenue in millions, as text, for the cover.

```dax
Cover Revenue =
FORMAT([Won Revenue], "$0,,.00M")
```

#### Cover Top Sector

Sector with the most won revenue, for the cover.

```dax
Cover Top Sector =
CONCATENATEX(TOPN(1, ALLSELECTED(accounts[Sector Name]), [Won Revenue], DESC), accounts[Sector Name], ", ")
```

#### Cover Stale Count

Number of stale deals as text, for the cover.

```dax
Cover Stale Count =
FORMAT([Stale Deals], "#,0") & " deals"
```

</details>

### Core KPIs

From the earlier design.

<details>
<summary>Show 11 measures</summary>

#### Closed Deals

Total close value of all deals in the sales pipeline (sum of close_value).

```dax
Closed Deals =
SUM(sales_pipeline[close_value])
```

#### Total Opportunities Count

Total number of opportunities across all deal stages.

```dax
Total Opportunities Count =
COUNT(sales_pipeline[opportunity_id])
```

#### Closed Opportunities Count

Number of opportunities with a deal stage of 'Won'.

```dax
Closed Opportunities Count =
CALCULATE([Total Opportunities Count],sales_pipeline[deal_stage] = "won")
```

#### Avg Days to Close Deals

Average number of days from engagement date to close date for won deals.

```dax
Avg Days to Close Deals =
CALCULATE(AVERAGEX(sales_pipeline,sales_pipeline[close_date]-sales_pipeline[engage_date]),sales_pipeline[deal_stage] = "Won" )
```

#### Lost Deals Count

Number of opportunities with a deal stage of 'Lost'.

```dax
Lost Deals Count =
CALCULATE([Total Opportunities Count],sales_pipeline[deal_stage] = "Lost")
```

#### Total Discount Volume

Sum of `Discount Volume`. Negative when deals close below list price.

```dax
Total Discount Volume =
SUM(sales_pipeline[Discount Volume])
```

#### Average Sale Price

Average list price across opportunities.

```dax
Average Sale Price =
AVERAGEX(
    sales_pipeline,
    RELATED(products[sales_price])
)
```

#### Discount

List price of all opportunities less close value. Lost and open deals count at full list price.

```dax
Discount =
VAR expected_revenue = SUMX(
        sales_pipeline,
        RELATED(products[sales_price])
    )
VAR actual_revenue =
    SUM(sales_pipeline[close_value])

RETURN expected_revenue-actual_revenue
```

#### Average Deal Size

Average close value of a won deal.

```dax
Average Deal Size =
CALCULATE(
    AVERAGE(sales_pipeline[close_value]),
    sales_pipeline[deal_stage] = "Won"
)
```

#### Average Client Revenue Size

Average annual revenue of the customers themselves, in millions of USD.

```dax
Average Client Revenue Size =
AVERAGE(accounts[revenue])
```

#### Lost Deals Amount

List price of lost deals.

```dax
Lost Deals Amount =
CALCULATE(
    ABS([Total Discount Volume]),
    sales_pipeline[deal_stage] = "Lost")
```

</details>

### Period Comparison

From the earlier design. Month-over-month figures.

<details>
<summary>Show 7 measures</summary>

#### Closed Deals LM

Total closed deal value for the same period in the previous month, using DATEADD time intelligence.

```dax
Closed Deals LM =
CALCULATE([Closed Deals],DATEADD(Dim_Date[Date],-1,MONTH))
```

#### vs. LM

Month-over-month percentage change in closed deal value compared to last month.

```dax
vs. LM =
DIVIDE([Closed Deals]-[Closed Deals LM],[Closed Deals LM])
```

#### vs. LM Chart Label

Formatted MoM % change with an up (▲) or down (▼) arrow indicator, used as a chart data label.

```dax
vs. LM Chart Label =
VAR val = [vs. LM]
VAR valStr = FORMAT(ABS(val), "0.00%")
VAR icon = IF(val < 0, "▼", "▲")
RETURN
icon & " " & valStr
```

#### vs. LM Table Label

MoM label prefixed with 'MoM:' for display in tables and tooltips.

```dax
vs. LM Table Label =
"MoM: " & [vs. LM Chart Label]
```

#### vs. LM Top Sector Comparison

Top sector concentration in the previous month.

```dax
vs. LM Top Sector Comparison =
CALCULATE(
    [Top Sector Concentration %],
    DATEADD(Dim_Date[Date],-1,MONTH))
```

#### vs. LM Avg Client Revenue Size

Average client revenue size in the previous month.

```dax
vs. LM Avg Client Revenue Size =
 CALCULATE(
    [Average Client Revenue Size],
    DATEADD(Dim_Date[Date],-1,MONTH))
```

#### vs. LM Table Label 2

Last month's closed deals and the month-over-month label, joined.

```dax
vs. LM Table Label 2 =
FORMAT([Closed Deals LM],"0,,.0M") & " | " & [vs. LM Table Label]
```

</details>

### Ratios & Percentages

From the earlier design.

<details>
<summary>Show 5 measures</summary>

#### Closed Oppurtuinities Count as a % of Total

Win rate by count — closed (won) opportunities as a percentage of total opportunities.

```dax
Closed Oppurtuinities Count as a % of Total =
DIVIDE([Closed Opportunities Count],[Total Opportunities Count],0)
```

#### Lost Deals Count as a % of Total

Loss rate by count — lost opportunities as a percentage of total opportunities.

```dax
Lost Deals Count as a % of Total =
DIVIDE([Lost Deals Count],[Total Opportunities Count],0)
```

#### Max product amount as a % of whole

The top product's closed deal value as a percentage of total closed deals across all products.

```dax
Max product amount as a % of whole =
VAR max_amount = MAXX(ALL(products),[Closed Deals])

RETURN DIVIDE(max_amount,CALCULATE([Closed Deals],ALL(products[product])))
```

#### Discount Variance %

Discount divided by the sum of product list prices.

```dax
Discount Variance % =
DIVIDE([Discount],SUMX(products,products[sales_price]))
```

#### Top Sector Concentration %

Largest sector as a share of closed deal value.

```dax
Top Sector Concentration % =
VAR Top_Sector_Revenue = MAXX(
    VALUES(accounts[sector]),[Closed Deals])

RETURN
DIVIDE(
    Top_Sector_Revenue,[Closed Deals],0)
```

</details>

### Dynamic Visuals

From the earlier design.

<details>
<summary>Show 2 measures</summary>

#### Dynamic Title Waterfall

Generates a dynamic waterfall chart title — shows top product per manager when filtered by manager, or top product with its % share of total when unfiltered.

```dax
Dynamic Title Waterfall =
IF(ISFILTERED(sales_teams[manager]),
VAR TopProduct =
    CALCULATE(
        MAX('products'[product]),
        TOPN(1, ALLSELECTED('products'[product]), [Closed Deals], DESC)
    )
RETURN
    TopProduct & " contributed the most to closed deals for " & SELECTEDVALUE(sales_teams[manager]),

VAR TopProduct =
    CALCULATE(
        MAX('products'[product]),
        TOPN(1, ALLSELECTED('products'[product]), [Closed Deals], DESC)
    )
RETURN
    TopProduct & " contributed the most to closed deals representing " & FORMAT([Max product amount as a % of whole],"0.00%") &" of the total amount")
```

#### Dynamic Highlight Waterfall

Returns a hex color code to highlight the top-performing product in the waterfall chart — dark green (#606C38) for the max, light (#FEFAE0) for all others.

```dax
Dynamic Highlight Waterfall =
VAR maxamount = CALCULATE(MAXX(ALL(products[product]),[Closed Deals]))
RETURN IF([Closed Deals] < maxamount, "#FEFAE0", "#606C38")
```

</details>

### Labels & Formatting

From the earlier design.

<details>
<summary>Show 10 measures</summary>

#### Bar Chart Color

Returns a hex color code — dark green (#606C38) if closed deals are above the monthly average, light (#FEFAE0) if below. Used for conditional bar coloring.

```dax
Bar Chart Color =
VAR CurrentDeals = [closed deals]
VAR AverageDeals =
    CALCULATE(
        AVERAGEX(
            VALUES(Dim_Date[Month Name Short]),
            [closed deals]
        ),
        ALLSELECTED(Dim_Date)
    )
RETURN
    IF(CurrentDeals < AverageDeals, "#FEFAE0", "#606C38")
```

#### Avg Days to Close Deals Label

Formatted text label displaying average days to close as '0.00 days', for use in card visuals.

```dax
Avg Days to Close Deals Label =
FORMAT([Avg Days to Close Deals],"0.00") & " days"
```

#### Text_Win_Rate

Static text label returning 'Win Rate', used as a dynamic card title or visual annotation.

```dax
Text_Win_Rate =
"Win Rate"
```

#### Labels Placeholder

Returns 0; used as a placeholder measure to anchor or position labels in chart visuals.

```dax
Labels Placeholder =
0
```

#### Label Bar Chart - Sector

Composite bar chart label combining sector name, closed deal value (formatted in K), and MoM change for each bar.

```dax
Label Bar Chart - Sector =
SELECTEDVALUE(accounts[sector]) & " | " & FORMAT([Closed Deals], "0,,.00M") & " | " & [vs. LM Table Label]
```

#### Welcome Note Label

Greeting for the earlier design. Replaced by `Greeting`.

```dax
Welcome Note Label =
VAR LocalTime = NOW() + TIME(5, 0, 0)
VAR Hour = HOUR(LocalTime)
VAR Greeting =
    SWITCH(
        TRUE(),
        Hour >= 20 || Hour < 5, "Good Night",
        Hour >= 5 && Hour < 12, "Good Morning",
        Hour >= 12 && Hour < 17, "Good Afternoon",
        Hour >= 17 && Hour < 20, "Good Evening"
    )
RETURN
    Greeting & " "
```

#### Name Placeholder

Name shown beside the greeting.

```dax
Name Placeholder =
"Ahmed"
```

#### Absolute Discount Volume Label

Total discount volume without the sign.

```dax
Absolute Discount Volume Label =
ABS([Total Discount Volume] )
```

#### Absolute Discount Variance

Discount without the sign.

```dax
Absolute Discount Variance =
ABS([Discount] )
```

#### Dynamic Subtitle Bubble Chart

Chart subtitle that follows the sector or product switch.

```dax
Dynamic Subtitle Bubble Chart =
"by " & SWITCH(SELECTEDVALUE('Sector VS. Product Switch'[Sector VS. Product Switch Order]),0,"product","sector")
```

</details>

### Executive summary labels

From the earlier design. These five measures have no display folder.

<details>
<summary>Show 5 measures</summary>

#### Executive Summary Label (Closed deals)

Closed deal value in millions, as text.

```dax
Executive Summary Label (Closed deals) =
FORMAT([Closed Deals],"0,0,,.00M")
```

#### Executive Summary Label (Closed deals MOM)

Month-over-month change with the word increase or decrease.

```dax
Executive Summary Label (Closed deals MOM) =
VAR inc_or_dec =IF( [vs. LM] < 0, " decrease " & UNICHAR(129150) ," increase " & UNICHAR(129149) )

RETURN FORMAT([vs. LM],"0.00%") & inc_or_dec
```

#### Executive Summary Label (Best Performing Product)

Product with the most closed deal value.

```dax
Executive Summary Label (Best Performing Product) =
CALCULATE(
    MAX(products[product]),
    TOPN(1,products,[Closed Deals],DESC))
```

#### Executive Summary Label (Loss Rate)

Loss rate as text.

```dax
Executive Summary Label (Loss Rate) =
FORMAT(
    [Lost Deals Count as a % of Total],
    "0.00%")
```

#### Executive Summary Label (Peak Loss Rate Month)

Month with the most lost deals.

```dax
Executive Summary Label (Peak Loss Rate Month) =
CALCULATE(
    MAX(Dim_Date[Month Name]),
    TOPN(1,Dim_Date,[Lost Deals Count],DESC))
```

</details>

### Measure index

<details>
<summary>Show all measures, A to Z</summary>

| Measure | Folder | Format |
|---|---|---|
| Absolute Discount Variance | Labels & Formatting | General |
| Absolute Discount Volume Label | Labels & Formatting | `0` |
| Active Agents | Redesign / Team | `#,0` |
| Age Colour | Redesign / Colours | Text |
| Agent Colour | Redesign / Colours | Text |
| Average Client Revenue Size | Core KPIs | General |
| Average Deal Size | Core KPIs | Text |
| Average Open Value | Redesign / Pipeline | `$#,0` |
| Average Sale Price | Core KPIs | General |
| Average Won Deal | Redesign / Sales | `$#,0` |
| Average Won Deal QoQ | Redesign / Quarter change | Text |
| Avg Days to Close Deals | Core KPIs | Text |
| Avg Days to Close Deals Label | Labels & Formatting | Text |
| Bar Chart Color | Labels & Formatting | Text |
| Buying Accounts | Redesign / Accounts | `#,0` |
| Closed Deals | Core KPIs | `0` |
| Closed Deals LM | Period Comparison | `0` |
| Closed Opportunities Count | Core KPIs | `0` |
| Closed Oppurtuinities Count as a % of Total | Ratios & Percentages | `0.00%;-0.00%;0.00%` |
| Cover Revenue | Redesign / Cover | Text |
| Cover Stale Count | Redesign / Cover | Text |
| Cover Top Sector | Redesign / Cover | Text |
| Deals Lost | Redesign / Sales | `#,0` |
| Deals Won | Redesign / Sales | `#,0` |
| Deals Won QoQ | Redesign / Quarter change | Text |
| Discount | Core KPIs | `0` |
| Discount Variance % | Ratios & Percentages | `0.00%;-0.00%;0.00%` |
| Dynamic Highlight Waterfall | Dynamic Visuals | Text |
| Dynamic Subtitle Bubble Chart | Labels & Formatting | Text |
| Dynamic Title Waterfall | Dynamic Visuals | Text |
| Engaging Deals | Redesign / Pipeline | `#,0` |
| Executive Summary Label (Best Performing Product) | None | Text |
| Executive Summary Label (Closed deals MOM) | None | Text |
| Executive Summary Label (Closed deals) | None | Text |
| Executive Summary Label (Loss Rate) | None | Text |
| Executive Summary Label (Peak Loss Rate Month) | None | Text |
| Greeting | Redesign / Cover | Text |
| Label Bar Chart - Sector | Labels & Formatting | Text |
| Labels Placeholder | Labels & Formatting | `0` |
| Latest Quarter Start | Redesign / Quarter change | `Short Date` |
| Longest Won Cycle | Redesign / Pipeline | `0` |
| Lost Deals Amount | Core KPIs | `0` |
| Lost Deals Count | Core KPIs | `0` |
| Lost Deals Count as a % of Total | Ratios & Percentages | `0.00%;-0.00%;0.00%` |
| Manager Colour | Redesign / Colours | Text |
| Manager Stale Colour | Redesign / Colours | Text |
| Max product amount as a % of whole | Ratios & Percentages | `0.00%;-0.00%;0.00%` |
| Month Colour | Redesign / Colours | Text |
| Name Placeholder | Labels & Formatting | Text |
| Open Deals | Redesign / Pipeline | `#,0` |
| Open Deals Without Account | Redesign / Pipeline | `#,0` |
| Open Value (List Price) | Redesign / Pipeline | `$#,0` |
| Other Months Win Rate | Redesign / Sales | `0.0%` |
| Product Colour | Redesign / Colours | Text |
| Quarter-End Revenue Share | Redesign / Sales | `0.0%` |
| Quarter-End Win Rate | Redesign / Sales | `0.0%` |
| Region Colour | Redesign / Colours | Text |
| Revenue per Account | Redesign / Accounts | `$#,0` |
| Revenue per Agent | Redesign / Team | `$#,0` |
| Sales Cycle Days | Redesign / Sales | `0 "days"` |
| Sales Cycle QoQ | Redesign / Quarter change | Text |
| Sector Colour | Redesign / Colours | Text |
| Stale Deals | Redesign / Pipeline | `#,0` |
| Stale Share | Redesign / Pipeline | `0.0%` |
| Subtitle Agents | Redesign / Titles | Text |
| Text_Win_Rate | Labels & Formatting | Text |
| Title Agents | Redesign / Titles | Text |
| Title Manager Revenue | Redesign / Titles | Text |
| Title Manager Stale | Redesign / Titles | Text |
| Title Manager Win Rate | Redesign / Titles | Text |
| Title Open Age | Redesign / Titles | Text |
| Title Product | Redesign / Titles | Text |
| Title Region | Redesign / Titles | Text |
| Title Revenue Trend | Redesign / Titles | Text |
| Title Sector | Redesign / Titles | Text |
| Title Win Rate | Redesign / Titles | Text |
| Top 10 Account Share | Redesign / Accounts | `0.0%` |
| Top 5 Agent Share | Redesign / Team | `0.0%` |
| Top Account | Redesign / Accounts | General |
| Top Agent | Redesign / Team | General |
| Top Sector Concentration % | Ratios & Percentages | `0.00%;-0.00%;0.00%` |
| Total Discount Volume | Core KPIs | `0` |
| Total Opportunities Count | Core KPIs | `0` |
| vs. LM | Period Comparison | `0.00%;-0.00%;0.00%` |
| vs. LM Avg Client Revenue Size | Period Comparison | General |
| vs. LM Chart Label | Period Comparison | Text |
| vs. LM Table Label | Period Comparison | Text |
| vs. LM Table Label 2 | Period Comparison | Text |
| vs. LM Top Sector Comparison | Period Comparison | `0.00%;-0.00%;0.00%` |
| Welcome Note Label | Labels & Formatting | Text |
| Win Rate | Redesign / Sales | `0.0%` |
| Win Rate QoQ | Redesign / Quarter change | Text |
| Win Rate vs Team | Redesign / Team | `+0.0 "pts";−0.0 "pts";0.0 "pts"` |
| Without Account Share | Redesign / Pipeline | `0.0%` |
| Won Revenue | Redesign / Sales | `$#,0` |
| Won Revenue QoQ | Redesign / Quarter change | Text |

</details>

## Row-Level Security

No role is defined in this model, so every reader sees all deals. The data describes a fictitious company. A live version would need roles, for example by regional office or manager, before being shared.

## Design Notes

- **Won and lost deals are dated when they close.** The active relationship is on the engage date, so `Won Revenue`, `Deals Won`, `Deals Lost` and everything built on them use `USERELATIONSHIP` with the close date. Open deals have no close date and stay on the engage date.
- **The win rate leaves out open deals.** `Win Rate` is won divided by won plus lost. Dividing by all opportunities, as the earlier design did, makes the rate look worse whenever new deals are added.
- **"Stale" is taken from the data, not chosen.** The slowest deal ever won took 138 days. `Stale Deals` counts engaging deals that have been open longer than that.
- **Open deals are valued at list price.** They have no close value, so `Open Value (List Price)` uses the product price. It is a guide to size, not a forecast.
- **Solid means won, dashed means open.** Cards about open deals have a dashed outline, so $4.97M of open value is not mistaken for revenue.
- **Titles are measures.** Each chart title states its finding and changes with the filters. When a filter leaves too little to compare, it falls back to a plain description.
- **One accent per chart.** Dark green marks the bar the title is about. Plum marks stale deals. The other bars are grey or outlined.
- **The change on each card is quarter on quarter.** The latest quarter in the selection is compared with the one before it, and the card says so when there is no earlier quarter.

### Known limits

- The age bands in `Open Age` and some subtitles use 138 days as a fixed number. It matches this data and needs review if the data changes.
- The first deals closed in March 2017, so the first quarter has only its quarter-end month. Four of the ten months with closed deals are quarter ends, which lifts their share of revenue.
- The 500 prospecting deals have no engage date, so any Quarter or Month filter leaves them out of the open deal counts.
- There is no sales target or forecast in the data, so the report cannot say whether results were on plan.
- `Days Open` runs to the last close date in the data, not to today.
- Each analysis page has its own Ask Spot panel, and the sign-in is held only in that panel. A reader who changes page needs a new connection code there.

## Refresh Behavior

| Table | Refresh |
|---|---|
| `accounts`, `products`, `sales_teams`, `sales_pipeline` | Import. Reloaded in full from the CSV files. Incremental refresh is not set up |
| `Dim_Date` | Calculated. Rebuilt at every refresh to cover the dates in the data |
| `Sector VS. Product Switch`, `_Measures` | Fixed. They change only when edited |

Scheduled refresh in the Power BI service needs a gateway if the files stay on a local drive.

## Earlier Version

`PowerBI Project 1.pbix` is the first version of this report, with four pages and month-over-month comparisons.

<details>
<summary>Show the earlier pages</summary>

| Cover | Overview |
|---|---|
| ![Earlier cover page](assets/cover.png) | ![Earlier overview page](assets/overview.png) |
| **Regional Analysis** | **Manager Analysis** |
| ![Earlier regional analysis page](assets/regional-analysis.png) | ![Earlier manager analysis page](assets/manager-analysis.png) |

</details>

## Credits

Dataset: [CRM Sales Opportunities](https://mavenanalytics.io/data-playground/crm-sales-opportunities), by Maven Analytics, listed there as public domain. It describes a fictitious company that sells computer hardware.
