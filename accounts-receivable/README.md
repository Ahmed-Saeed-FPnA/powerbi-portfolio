# Accounts Receivable Dashboard | Power BI

A nine-page Power BI report on what customers owe, what is late and what has stopped moving. The page images below show the position at 30 September 2026, in USD, on synthetic data.

## Dashboard Preview

### Cover

Animated landing page. It states the as-of date and currency, and names the question each analysis page answers.

![Cover page](assets/previews/01-cover.png)

### 1. Position

What are we owed? Total receivables, the overdue share, DSO and collections against target, with the balance by age for 33 month ends, what moved it in the latest month, and three decisions for the month.

![1. Position page](assets/previews/02-position.png)

### 2. Cash vs. Target

Are we on target, and if not, why? The gap is split into a volume effect (cash that never fell due) and a timing effect (cash that fell due and was not collected).

![2. Cash vs. Target page](assets/previews/03-cash-vs-target.png)

### 3. Stuck Cash

What never clears? The build-up of the 90+ bucket, how long invoices take to be paid, where balances move a month later, and the largest stuck invoices beside what the same customer has paid since.

![3. Stuck Cash page](assets/previews/04-stuck-cash.png)

### 4. DSO

How fast do we collect? DSO with and without the customer who stopped buying, what DSO is made of, a test of whether any customer really pays later than the rest, and a what-if panel for releasing cash.

![4. DSO page](assets/previews/05-dso.png)

### 5. Exposure

Who is over limit? Credit limit use by customer, repeat breaches over twelve months, concentration now and two years ago, and the balance by segment, country or payment terms.

![5. Exposure page](assets/previews/06-exposure.png)

### 6. Outlook and Worklist

What is coming in, and who do we call first? A one-month cash forecast tested against actual collections, expected cash for three months, and every overdue invoice with its next step.

![6. Outlook and Worklist page](assets/previews/07-outlook-and-worklist.png)

### 7. Customer (drill-through)

One customer in full: balance against limit, age of the balance, days late on every paid invoice, and open invoices. It opens by right-clicking a customer on another page.

![7. Customer (drill-through) page](assets/previews/08-customer.png)

### 8. Method

Can the numbers be trusted? A receivables roll-forward that ties to the open invoices, six data checks, the definition of each measure, and what the data cannot answer.

![8. Method page](assets/previews/09-method.png)

### Report page tooltips

Two small pages open on hover. The customer tooltip shows the balance, limit use and the last twelve months. The month tooltip shows target, cash that fell due, collections and the two effects (November 2025 in this example).

| Customer tooltip | Month tooltip |
|---|---|
| ![Customer tooltip](assets/previews/10-customer-tooltip.png) | ![Month tooltip](assets/previews/11-month-tooltip.png) |

## Table of Contents

- [Dashboard Preview](#dashboard-preview)
- [Overview](#overview)
- [Repository Contents](#repository-contents)
- [Data Sources](#data-sources)
- [Data Model](#data-model)
- [Relationships](#relationships)
- [What-if Parameters](#what-if-parameters)
- [Measures](#measures)
- [Row-Level Security](#row-level-security)
- [Design Notes](#design-notes)
- [Refresh Behavior](#refresh-behavior)
- [Credits](#credits)

## Overview

This report reads an accounts receivable book the way a CFO and a credit control team would. It covers 60 business customers in the UAE and the Gulf on 30 to 90 days of credit, with invoices and receipts from January 2024 to September 2026 and monthly collection targets to December 2027. It is presented as the receivables dashboard of a company called Spot.

What it shows at 30 September 2026:

| Question | Answer in the report |
|---|---|
| What are we owed? | $12.25M, of which $2.21M (18.0%) is overdue |
| Are we on target? | Collected $52.73M of $56.72M (93.0%) this year. $3.55M of the $3.99M gap never fell due |
| What never clears? | $609K is more than 90 days overdue, and no invoice has been paid after day 79 |
| How fast do we collect? | DSO is 63.1 days, against 51.7 if nothing were overdue |
| Who is over limit? | 6 of 60 customers, by $202K in total |
| What comes next? | About $5.65M expected in October. The one-month forecast was 3.2% off on average over 21 months |

The model is a star schema. Three fact tables come from the source workbook and a fourth, `FactBalanceSnapshot`, is calculated: it holds one row per open invoice per month end, which is what makes ageing and limit use work at any past date. The facts share `DimCustomer` and `DimDate`. Small disconnected tables drive the as-of slicer, the what-if sliders, chart axes and text tables.

| Item | Count |
|---|---|
| Tables | 26 (5 imported, 20 calculated, 1 measure table) |
| Columns | 101 |
| Relationships | 11 (9 active, 2 inactive) |
| Measures | 296, in 14 display folders |
| Data sources | 1 Excel workbook with 5 sheets |
| Storage mode | Import |
| Row-level security | None |

## Repository Contents

```text
.
├── README.md
└── assets/
    ├── previews/      page images used in this file
    ├── *.svg          page backgrounds used in the report
    └── *.zip          the DD-ARC-001 dataset
```

## Data Sources

### Excel workbook

All data comes from one file, `DD-ARC-001_Receivables.xlsx`, in dataset DD-ARC-001 by Data Dare. The data dictionary describes it as fully synthetic.

| Sheet | Rows | Contents |
|---|---|---|
| `DimCustomer` | 60 | Customer, country, segment, payment terms, credit limit |
| `DimDate` | 1,826 | Calendar with weekend, month-end and Ramadan flags |
| `FactInvoices` | 16,150 | One row per invoice, including open invoices brought forward from 2023 |
| `FactReceipts` | 15,208 | One row per receipt. Each receipt pays one invoice in full |
| `FactCollectionTarget` | 48 | Monthly collection target, including 2027 |

The file path sits in one Power Query parameter, `SourceFile`. The path below is a placeholder, because the original points to a folder on the author's computer:

```powerquery
let
    Source = "C:\<your folder>\DD-ARC-001_Receivables.xlsx" meta [IsParameterQuery = true, IsParameterQueryRequired = false, Type = type text]
in
    Source
```

To refresh the report on another computer:

1. Unzip the dataset from `assets`.
2. In Power BI Desktop, open **Transform data > Edit parameters**.
3. Set `SourceFile` to the full path of `DD-ARC-001_Receivables.xlsx`.
4. Select **Apply changes**, or **Refresh** if it is not offered.

> **Security note:** a `.pbix` file keeps its own copy of `SourceFile`, including any user name in the folder path. Set it to a neutral path before sharing the file. The model has no server names, credentials or web connections.

## Data Model

```mermaid
erDiagram
    DimCustomer ||--o{ FactInvoices : "CustomerCode"
    DimCustomer ||--o{ FactReceipts : "CustomerCode"
    DimCustomer ||--o{ FactBalanceSnapshot : "CustomerCode"
    DimDate ||--o{ FactInvoices : "DateKey"
    DimDate ||--o{ FactReceipts : "DateKey"
    DimDate ||--o{ FactCollectionTarget : "DateKey"
    DimDate ||--o{ FactBalanceSnapshot : "DateKey"
    DimAgeBucket ||--o{ FactBalanceSnapshot : "BucketKey"
    DimNextState ||--o{ FactBalanceSnapshot : "NextStateKey"
    DimDate ||..o{ FactInvoices : "DueDateKey (inactive)"
    FactInvoices ||..o| FactReceipts : "InvoiceNumber (inactive)"
    DimCustomer {
        string CustomerCode PK
        string CustomerName
        string Country
        string Segment
        int PaymentTermsDays
        decimal CreditLimit
        date CustomerSince
    }
    DimDate {
        int DateKey PK
        date Date
        int Year
        int PeriodKey
        string IsWeekend
        string IsMonthEnd
        string IsRamadan
        date MonthStart
    }
    FactInvoices {
        int InvoiceID PK
        string InvoiceNumber
        string CustomerCode FK
        date InvoiceDate
        int DateKey FK
        decimal Amount
        date DueDate
        date PaidDate
        string PaidSource
        int DueDateKey FK
        int DaysLate
        date Due_point
    }
    FactReceipts {
        int ReceiptID PK
        string InvoiceNumber
        string CustomerCode FK
        date ReceiptDate
        int DateKey FK
        decimal Amount
        string ReceiptSource
    }
    FactCollectionTarget {
        int TargetID PK
        int PeriodKey
        int DateKey FK
        decimal TargetAmount
        string BasedOn
    }
    FactBalanceSnapshot {
        date SnapshotDate
        int DateKey FK
        string InvoiceNumber
        string CustomerCode FK
        date DueDate
        decimal Amount
        int DaysOverdue
        int BucketKey FK
        int NextStateKey FK
        string Queue
    }
    DimAgeBucket {
        int BucketKey PK
        string Bucket
        string ChartGroup
    }
    DimNextState {
        int NextStateKey PK
        string NextState
    }
```

Solid lines are active relationships and dotted lines are inactive. `DimDate` shows its main columns only.

### Imported tables

#### DimCustomer

One row per customer.

| Column | Type | Description |
|---|---|---|
| `CustomerCode` | string | Key. Customer code |
| `CustomerName` | string | Customer name. Drill-through field for the Customer page |
| `Country` | string | Customer's country |
| `Segment` | string | Key account, Retail chain, Distributor, Trade or Export |
| `PaymentTermsDays` | int | Credit terms in days |
| `CreditLimit` | decimal | Credit limit in USD. The data holds one limit per customer and no history |
| `CustomerSince` | date | Date of the customer's first invoice in the general ledger. It can be earlier than any invoice in this file |

<details>
<summary>Power Query for DimCustomer</summary>

```powerquery
let
  Source = Excel.Workbook(File.Contents(SourceFile), null, true),
  #"Navigation 1" = Source{[Item = "DimCustomer", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"CustomerCode", type text}, {"CustomerName", type text}, {"Country", type text}, {"Segment", type text}, {"PaymentTermsDays", Int64.Type}, {"CreditLimit", type number}, {"CustomerSince", type date}})
in
  #"Changed column type"
```

</details>

#### DimDate

One row per day. Four columns are added in DAX.

| Column | Type | Description |
|---|---|---|
| `DateKey` | int | Key. Date as yyyymmdd |
| `Date` | date | Calendar date |
| `Year` | int | Year |
| `Quarter` | string | Quarter |
| `MonthNumber` | int | Month 1 to 12 |
| `MonthName` | string | Month name |
| `PeriodKey` | int | Month as yyyymm |
| `DayOfMonth` | int | Day of month |
| `DayName` | string | Day name |
| `IsWeekend` | string | Y on Saturday and Sunday |
| `IsMonthEnd` | string | Y on the last day of the month |
| `IsRamadan` | string | Y on the days of Ramadan |
| `MonthStart` | date | First day of the month. Use on chart axes. *Calculated.* |
| `MonthLabel` | string | Month label, sorted by PeriodKey. *Calculated.* |
| `QuarterKey` | int | Sort key for QuarterLabel. *Calculated.* Hidden. |
| `QuarterLabel` | string | Quarter and year, for example Q3 26. *Calculated.* |

<details>
<summary>Calculated columns in DimDate (DAX)</summary>

```dax
MonthStart = DATE ( DimDate[Year], DimDate[MonthNumber], 1 )

MonthLabel = FORMAT ( DimDate[Date], "mmm yy", "en-US" )

QuarterKey = DimDate[Year] * 10 + ROUNDUP ( DimDate[MonthNumber] / 3, 0 )

QuarterLabel = DimDate[Quarter] & " " & RIGHT ( DimDate[Year], 2 )
```

</details>

<details>
<summary>Power Query for DimDate</summary>

```powerquery
let
  Source = Excel.Workbook(File.Contents(SourceFile), null, true),
  #"Navigation 1" = Source{[Item = "DimDate", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"DateKey", Int64.Type}, {"PeriodKey", Int64.Type}, {"Year", Int64.Type}, {"MonthNumber", Int64.Type}, {"DayOfMonth", Int64.Type}, {"Date", type date}, {"MonthName", type text}, {"DayName", type text}, {"IsWeekend", type text}, {"IsMonthEnd", type text}, {"IsRamadan", type text}, {"Quarter", type text}})
in
  #"Changed column type"
```

</details>

#### FactInvoices

One row per invoice. Six columns are added in DAX, including the due date, the paid date and days late.

| Column | Type | Description |
|---|---|---|
| `InvoiceID` | int | Key. Row number |
| `InvoiceNumber` | string | Invoice number |
| `CustomerCode` | string | Customer |
| `InvoiceDate` | date | Invoice date |
| `DateKey` | int | Invoice date as yyyymmdd |
| `Amount` | decimal | Amount in USD |
| `DueDate` | date | InvoiceDate plus the customer's PaymentTermsDays. *Calculated.* |
| `PaidDate` | date | Date of the receipt that settled the invoice. Blank while the invoice is open. *Calculated.* |
| `PaidSource` | string | Bank, or Suspense clearing when the cash was matched late. *Calculated.* |
| `DueDateKey` | int | Due date as yyyymmdd, for the inactive relationship to DimDate. *Calculated.* Hidden. |
| `DaysLate` | int | Paid date less due date. Negative means paid early. Blank while open. *Calculated.* |
| `Due point` | date | Due date plus a time of day that is unique per invoice, so 7.3 draws one point per invoice. Same calendar day as DueDate. *Calculated.* Hidden. |

<details>
<summary>Calculated columns in FactInvoices (DAX)</summary>

```dax
DueDate = FactInvoices[InvoiceDate] + RELATED ( DimCustomer[PaymentTermsDays] )

PaidDate = LOOKUPVALUE ( FactReceipts[ReceiptDate], FactReceipts[InvoiceNumber], FactInvoices[InvoiceNumber] )

PaidSource = LOOKUPVALUE ( FactReceipts[ReceiptSource], FactReceipts[InvoiceNumber], FactInvoices[InvoiceNumber] )

DueDateKey = YEAR ( FactInvoices[DueDate] ) * 10000 + MONTH ( FactInvoices[DueDate] ) * 100 + DAY ( FactInvoices[DueDate] )

DaysLate = IF ( NOT ISBLANK ( FactInvoices[PaidDate] ), INT ( FactInvoices[PaidDate] - FactInvoices[DueDate] ) )

Due point = FactInvoices[DueDate] + DIVIDE ( MOD ( FactInvoices[InvoiceID], 1440 ), 1440 )
```

</details>

<details>
<summary>Power Query for FactInvoices</summary>

```powerquery
let
  Source = Excel.Workbook(File.Contents(SourceFile), null, true),
  #"Navigation 1" = Source{[Item = "FactInvoices", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"InvoiceID", Int64.Type}, {"InvoiceNumber", type text}, {"CustomerCode", type text}, {"InvoiceDate", type date}, {"DateKey", Int64.Type}, {"Amount", type number}})
in
  #"Changed column type"
```

</details>

#### FactReceipts

One row per receipt.

| Column | Type | Description |
|---|---|---|
| `ReceiptID` | int | Key. Row number |
| `InvoiceNumber` | string | Invoice the receipt pays |
| `CustomerCode` | string | Customer |
| `ReceiptDate` | date | Date the receipt was applied to the invoice |
| `DateKey` | int | Receipt date as yyyymmdd |
| `Amount` | decimal | Amount in USD |
| `ReceiptSource` | string | Bank (received with the invoice number) or Suspense clearing (identified later) |

<details>
<summary>Power Query for FactReceipts</summary>

```powerquery
let
  Source = Excel.Workbook(File.Contents(SourceFile), null, true),
  #"Navigation 1" = Source{[Item = "FactReceipts", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"ReceiptID", Int64.Type}, {"InvoiceNumber", type text}, {"CustomerCode", type text}, {"ReceiptDate", type date}, {"DateKey", Int64.Type}, {"Amount", type number}, {"ReceiptSource", type text}})
in
  #"Changed column type"
```

</details>

#### FactCollectionTarget

One row per month. Targets are company-wide, so they cannot be split by customer, segment or country.

| Column | Type | Description |
|---|---|---|
| `TargetID` | int | Key. Row number |
| `PeriodKey` | int | Month as yyyymm |
| `DateKey` | int | Month end as yyyymmdd |
| `TargetAmount` | decimal | Collections expected in the month, USD |
| `BasedOn` | string | Budget or plan behind the target |

<details>
<summary>Power Query for FactCollectionTarget</summary>

```powerquery
let
  Source = Excel.Workbook(File.Contents(SourceFile), null, true),
  #"Navigation 1" = Source{[Item = "FactCollectionTarget", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"TargetID", Int64.Type}, {"PeriodKey", Int64.Type}, {"DateKey", Int64.Type}, {"TargetAmount", type number}, {"BasedOn", type text}})
in
  #"Changed column type"
```

</details>

### Calculated tables

#### FactBalanceSnapshot

One row per open invoice per month end, from 31 Dec 2023. Month-end balances: never add across months.

| Column | Description |
|---|---|
| `SnapshotDate` | Month end. |
| `DateKey` | Month end as yyyymmdd. Hidden. |
| `InvoiceNumber` | Open invoice. |
| `CustomerCode` | Customer. |
| `InvoiceDate` | Invoice date. |
| `DueDate` | Due date. |
| `Amount` | Open amount in USD. |
| `DaysOverdue` | Snapshot date less due date. Zero or below means not due. |
| `BucketKey` | Age bucket. Hidden. |
| `NextStateKey` | Where the balance sits one month later, including Paid. Hidden. |
| `Queue` | Trace (more than 46 days overdue), Chase (1 to 46) or Not due. |
| `ExpectedMonth1` | Cash expected from this invoice in the month after the snapshot, from the payment curve known at that date. *Calculated column.* Hidden. |
| `ExpectedMonth2` | As ExpectedMonth1, for the second month after the snapshot. *Calculated column.* Hidden. |
| `ExpectedMonth3` | As ExpectedMonth1, for the third month after the snapshot. *Calculated column.* Hidden. |

<details>
<summary>FactBalanceSnapshot (DAX)</summary>

```dax
VAR DataEnd = MAX ( FactInvoices[InvoiceDate] )
RETURN
    GENERATE (
        SELECTCOLUMNS (
            FILTER (
                DimDate,
                DimDate[IsMonthEnd] = "Y"
                    && DimDate[Date] >= DATE ( 2023, 12, 31 )
                    && DimDate[Date] <= DataEnd
            ),
            "SnapshotDate", DimDate[Date],
            "DateKey", DimDate[DateKey]
        ),
        VAR SnapDate = [SnapshotDate]
        VAR NextMonthEnd = EOMONTH ( SnapDate, 1 )
        RETURN
            SELECTCOLUMNS (
                FILTER (
                    FactInvoices,
                    FactInvoices[InvoiceDate] <= SnapDate
                        && ( ISBLANK ( FactInvoices[PaidDate] ) || FactInvoices[PaidDate] > SnapDate )
                ),
                "InvoiceNumber", FactInvoices[InvoiceNumber],
                "CustomerCode", FactInvoices[CustomerCode],
                "InvoiceDate", FactInvoices[InvoiceDate],
                "DueDate", FactInvoices[DueDate],
                "Amount", FactInvoices[Amount],
                "DaysOverdue", INT ( SnapDate - FactInvoices[DueDate] ),
                "BucketKey",
                    VAR AgeNow = INT ( SnapDate - FactInvoices[DueDate] )
                    RETURN SWITCH ( TRUE (), AgeNow <= 0, 1, AgeNow <= 30, 2, AgeNow <= 60, 3, AgeNow <= 90, 4, 5 ),
                "NextStateKey",
                    VAR AgeNext = INT ( NextMonthEnd - FactInvoices[DueDate] )
                    RETURN
                        SWITCH (
                            TRUE (),
                            NextMonthEnd > DataEnd, BLANK (),
                            NOT ISBLANK ( FactInvoices[PaidDate] ) && FactInvoices[PaidDate] <= NextMonthEnd, 6,
                            AgeNext <= 0, 1,
                            AgeNext <= 30, 2,
                            AgeNext <= 60, 3,
                            AgeNext <= 90, 4,
                            5
                        ),
                "Queue",
                    VAR AgeQueue = INT ( SnapDate - FactInvoices[DueDate] )
                    RETURN SWITCH ( TRUE (), AgeQueue > 46, "Trace", AgeQueue > 0, "Chase", "Not due" )
            )
    )
```

</details>

<details>
<summary>Calculated columns in FactBalanceSnapshot (DAX)</summary>

```dax
ExpectedMonth1 =
VAR SnapDate = FactBalanceSnapshot[SnapshotDate]
VAR Age0 = FactBalanceSnapshot[DaysOverdue]
VAR Age1 = Age0 + INT ( EOMONTH ( SnapDate, 1 ) - SnapDate )
VAR S0 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age0 ) ) )
VAR S1 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age1 ) ) )
RETURN IF ( NOT ISBLANK ( S0 ), FactBalanceSnapshot[Amount] * DIVIDE ( S0 - S1, S0 ) )

ExpectedMonth2 =
VAR SnapDate = FactBalanceSnapshot[SnapshotDate]
VAR Age0 = FactBalanceSnapshot[DaysOverdue]
VAR Age1 = Age0 + INT ( EOMONTH ( SnapDate, 1 ) - SnapDate )
VAR Age2 = Age0 + INT ( EOMONTH ( SnapDate, 2 ) - SnapDate )
VAR S0 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age0 ) ) )
VAR S1 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age1 ) ) )
VAR S2 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age2 ) ) )
RETURN IF ( NOT ISBLANK ( S0 ), FactBalanceSnapshot[Amount] * DIVIDE ( S1 - S2, S0 ) )

ExpectedMonth3 =
VAR SnapDate = FactBalanceSnapshot[SnapshotDate]
VAR Age0 = FactBalanceSnapshot[DaysOverdue]
VAR Age2 = Age0 + INT ( EOMONTH ( SnapDate, 2 ) - SnapDate )
VAR Age3 = Age0 + INT ( EOMONTH ( SnapDate, 3 ) - SnapDate )
VAR S0 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age0 ) ) )
VAR S2 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age2 ) ) )
VAR S3 = LOOKUPVALUE ( PaymentCurve[ShareUnpaid], PaymentCurve[CurveDate], SnapDate, PaymentCurve[DaysOverdue], MAX ( -4, MIN ( 80, Age3 ) ) )
RETURN IF ( NOT ISBLANK ( S0 ), FactBalanceSnapshot[Amount] * DIVIDE ( S2 - S3, S0 ) )
```

</details>

#### Supporting tables

| Table | Purpose | Columns |
|---|---|---|
| `AsOf` | Month ends the report can be viewed at. Disconnected on purpose: it drives the As-of slicer. | `MonthEnd`, `AsOfMonth`, `PeriodKey` |
| `DimAgeBucket` | Ageing buckets. ChartGroup merges 31-60 and 61-90 for stacked charts. | `BucketKey`, `Bucket`, `ChartGroupKey`, `ChartGroup` |
| `DimNextState` | Where a balance sits one month later, including Paid. Columns of the roll matrix. | `NextStateKey`, `NextState` |
| `PaymentCurve` | Share of invoices still unpaid by days overdue, measured only with what was known at each month end. Feeds the cash forecast. Hidden. | `CurveDate`, `DaysOverdue`, `ShareUnpaid` |
| `BridgeStep` | Steps of the monthly balance waterfall. The visual adds the closing total itself. | `StepKey`, `Step` |
| `GapDriver` | The two causes of the gap to target, for the page 2 waterfall. | `DriverKey`, `Driver` |
| `DataCheck` | The data checks shown on the Method page. | `CheckKey`, `Check` |
| `OverdueDay` | Axis for the unpaid-invoices curve on page 3. | `DaysOverdue` |
| `CustomerRank` | Axis for the concentration curve on page 5. | `Rank` |
| `DaysLateSeries` | Series for visual 4.3: customers inside and outside the range chance explains, and the two limits. | `Series`, `SeriesKey` |
| `Balance by` | Field parameter: switches visual 5.4 between segment, country and payment terms. | `Balance by`, `Balance by Fields`, `Balance by Order` |
| `Definition` | Wording for 8.3 on the Method page. | `DefinitionKey`, `Term`, `How it is built` |
| `Finding` | Wording for 8.4 on the Method page. Keys 1 to 3 are replaced by live results in the measure Finding text. | `FindingKey`, `Topic`, `Finding` |
| `RollForwardLine` | Lines of the receivables roll-forward, 8.1 on the Method page. | `LineKey`, `Line` |
| `MonthLine` | Rows of the month tooltip. | `LineKey`, `Line` |
| `HistoryMonth` | Unrelated list of month ends for the customer tooltip chart, so a hovered month does not cut the 12-month history. | `MonthEnd` |
| `_Measures` | All report measures, grouped in display folders. | `Placeholder` (hidden) |

<details>
<summary>Supporting tables (DAX)</summary>

**AsOf**

```dax
SELECTCOLUMNS (
    FILTER (
        DimDate,
        DimDate[IsMonthEnd] = "Y"
            && DimDate[Date] >= DATE ( 2024, 1, 31 )
            && DimDate[Date] <= MAX ( FactInvoices[InvoiceDate] )
    ),
    "MonthEnd", DimDate[Date],
    "AsOfMonth", DimDate[MonthLabel],
    "PeriodKey", DimDate[PeriodKey]
)
```

**DimAgeBucket**

```dax
DATATABLE (
    "BucketKey", INTEGER,
    "Bucket", STRING,
    "ChartGroupKey", INTEGER,
    "ChartGroup", STRING,
    {
        { 1, "Not due", 1, "Not due" },
        { 2, "1–30", 2, "1–30 days" },
        { 3, "31–60", 3, "31–90 days" },
        { 4, "61–90", 3, "31–90 days" },
        { 5, "90+", 4, "90+ days" }
    }
)
```

**DimNextState**

```dax
DATATABLE (
    "NextStateKey", INTEGER,
    "NextState", STRING,
    {
        { 1, "Not due" },
        { 2, "1–30" },
        { 3, "31–60" },
        { 4, "61–90" },
        { 5, "90+" },
        { 6, "Paid" }
    }
)
```

**PaymentCurve**

```dax
GENERATE (
    SELECTCOLUMNS (
        FILTER (
            DimDate,
            DimDate[IsMonthEnd] = "Y"
                && DimDate[Date] >= DATE ( 2024, 12, 31 )
                && DimDate[Date] <= MAX ( FactInvoices[InvoiceDate] )
        ),
        "CurveDate", DimDate[Date]
    ),
    VAR AsAt = [CurveDate]
    VAR Matured =
        SELECTCOLUMNS (
            FILTER (
                FactInvoices,
                FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 )
                    && FactInvoices[DueDate] < AsAt - 80
            ),
            "Late", IF ( ISBLANK ( FactInvoices[PaidDate] ) || FactInvoices[PaidDate] > AsAt, 9999, FactInvoices[DaysLate] )
        )
    VAR N = COUNTROWS ( Matured )
    RETURN
        SELECTCOLUMNS (
            GENERATESERIES ( -4, 80, 1 ),
            "DaysOverdue", [Value],
            "ShareUnpaid",
                VAR K = [Value]
                RETURN DIVIDE ( COUNTROWS ( FILTER ( Matured, [Late] > K ) ), N )
        )
)
```

**BridgeStep**

```dax
DATATABLE ( "StepKey", INTEGER, "Step", STRING, { { 1, "Opening" }, { 2, "Invoiced" }, { 3, "Collected" } } )
```

**GapDriver**

```dax
DATATABLE ( "DriverKey", INTEGER, "Driver", STRING, { { 1, "Volume" }, { 2, "Timing" } } )
```

**DataCheck**

```dax
DATATABLE (
    "CheckKey", INTEGER,
    "Check", STRING,
    {
        { 1, "Receipt matches an invoice" },
        { 2, "Receipt amount equals invoice amount" },
        { 3, "Receipt customer equals invoice customer" },
        { 4, "Receipt dated before its invoice" },
        { 5, "Duplicate invoice numbers" },
        { 6, "Open invoices equal ledger balance (month ends)" }
    }
)
```

**OverdueDay**

```dax
SELECTCOLUMNS ( GENERATESERIES ( -3, MAX ( 100, CEILING ( MAX ( FactInvoices[DaysLate] ) + 10, 10 ) ), 1 ), "DaysOverdue", [Value] )
```

**CustomerRank**

```dax
SELECTCOLUMNS ( GENERATESERIES ( 1, COUNTROWS ( DimCustomer ), 1 ), "Rank", [Value] )
```

**DaysLateSeries**

```dax
DATATABLE ( "Series", STRING, "SeriesKey", INTEGER, { { "Within the range", 1 }, { "Outside the range", 2 }, { "Upper limit of chance", 3 }, { "Lower limit of chance", 4 } } )
```

**Balance by**

```dax
SELECTCOLUMNS ( { ( "Segment", NAMEOF ( 'DimCustomer'[Segment] ), 0 ), ( "Country", NAMEOF ( 'DimCustomer'[Country] ), 1 ), ( "Payment terms", NAMEOF ( 'DimCustomer'[PaymentTermsDays] ), 2 ) }, "Balance by", [Value1], "Balance by Fields", [Value2], "Balance by Order", [Value3] )
```

**Definition**

```dax
DATATABLE (
    "DefinitionKey", INTEGER,
    "Term", STRING,
    "How it is built", STRING,
    {
        { 1, "Open at a date", "Invoiced on or before the date, not yet receipted by it" },
        { 2, "Due date", "Invoice date + the customer's payment terms" },
        { 3, "Days overdue", "As-of date less due date. Day 0 counts as not due" },
        { 4, "DSO", "Receivables ÷ sales of the last 3 months × days in those months" },
        { 5, "Best possible DSO", "Balance not yet due ÷ the same sales × the same days" },
        { 6, "Volume effect", "Invoices falling due in the month less target" },
        { 7, "Timing effect", "Cash collected in the month less invoices falling due" },
        { 8, "Average days late", "Direct bank receipts, invoices since Jan 2024, latest 4 months left out" },
        { 9, "Trace queue", "More than 46 days overdue" },
        { 10, "Chase queue", "1 to 46 days overdue" },
        { 11, "Limit used", "Receivables ÷ credit limit" }
    }
)
```

**Finding**

```dax
DATATABLE (
    "FindingKey", INTEGER,
    "Topic", STRING,
    "Finding", STRING,
    {
        { 1, "Ramadan", "Live result" },
        { 2, "Customer behaviour", "Live result" },
        { 3, "Invoice size", "Live result" },
        { 4, "2023 sales", "Only unpaid invoices were kept, so DSO starts in March 2024" },
        { 5, "Suspense balance", "Not supplied. The stuck-cash reading is inferred" },
        { 6, "Disputes", "No dispute or credit note field" },
        { 7, "Budgeted sales", "Not supplied. Volume effect uses invoices falling due" },
        { 8, "Currency", "USD only" }
    }
)
```

**RollForwardLine**

```dax
DATATABLE (
    "LineKey", INTEGER,
    "Line", STRING,
    {
        { 1, "Opening receivables" },
        { 2, "+ Invoiced" },
        { 3, "− Collected" },
        { 4, "= Closing receivables" },
        { 5, "Sum of open invoices" },
        { 6, "Difference" }
    }
)
```

**MonthLine**

```dax
DATATABLE (
    "LineKey", INTEGER,
    "Line", STRING,
    {
        { 1, "Target" },
        { 2, "Fell due" },
        { 3, "Collected" },
        { 4, "Volume effect" },
        { 5, "Timing effect" },
        { 6, "Owed at month end" }
    }
)
```

**HistoryMonth**

```dax
SELECTCOLUMNS ( ALL ( AsOf[MonthEnd] ), "MonthEnd", AsOf[MonthEnd] )
```

</details>

## Relationships

| From | To | Cardinality and filter direction | Status | Purpose |
|---|---|---|---|---|
| `FactInvoices[DateKey]` | `DimDate[DateKey]` | Many to one, single | Active | Invoices by invoice date |
| `FactReceipts[DateKey]` | `DimDate[DateKey]` | Many to one, single | Active | Collections by receipt date |
| `FactCollectionTarget[DateKey]` | `DimDate[DateKey]` | Many to one, single | Active | Targets by month |
| `FactBalanceSnapshot[DateKey]` | `DimDate[DateKey]` | Many to one, single | Active | Balances by month end |
| `FactInvoices[CustomerCode]` | `DimCustomer[CustomerCode]` | Many to one, single | Active | Invoices by customer |
| `FactReceipts[CustomerCode]` | `DimCustomer[CustomerCode]` | Many to one, single | Active | Receipts by customer |
| `FactBalanceSnapshot[CustomerCode]` | `DimCustomer[CustomerCode]` | Many to one, single | Active | Balances by customer |
| `FactBalanceSnapshot[BucketKey]` | `DimAgeBucket[BucketKey]` | Many to one, single | Active | Balances by age |
| `FactBalanceSnapshot[NextStateKey]` | `DimNextState[NextStateKey]` | Many to one, single | Active | Where each balance sits a month later |
| `FactInvoices[DueDateKey]` | `DimDate[DateKey]` | Many to one, single | **Inactive** | Invoices by due date. Only `Fell due` switches it on, with `USERELATIONSHIP` |
| `FactReceipts[InvoiceNumber]` | `FactInvoices[InvoiceNumber]` | One to one, both | **Inactive** | Detected automatically by Power BI. No measure activates it; the paid date is looked up instead |

Each fact has one active path to `DimDate`, on its own date. For invoices that is the invoice date. Auto date/time is off, so there are no hidden date tables.

## What-if Parameters

Three disconnected tables feed the sliders on the DSO page. `Cash released` reads them.

| Table | Range | Meaning |
|---|---|---|
| `WhatIf Days sooner` | 0 to 8 days | Days sooner that customers pay |
| `WhatIf Share matched` | 0% to 100%, in steps of 5% | Share of the trace queue matched to cash |
| `WhatIf Terms change` | 0 to 10 days | Days taken off payment terms |

<details>
<summary>What-if tables (DAX)</summary>

**WhatIf Days sooner**

```dax
SELECTCOLUMNS ( GENERATESERIES ( 0, 8, 1 ), "Days sooner", [Value] )
```

**WhatIf Share matched**

```dax
SELECTCOLUMNS ( GENERATESERIES ( 0, 20, 1 ), "Share matched", [Value] / 20 )
```

**WhatIf Terms change**

```dax
SELECTCOLUMNS ( GENERATESERIES ( 0, 10, 1 ), "Terms change", [Value] )
```

</details>

`Balance by` is a field parameter, not a what-if parameter. It changes the axis of one chart.

## Measures

All 296 measures sit in `_Measures`, in 14 numbered display folders. The DAX is copied from the model unchanged. Descriptions come from the model where it has one.

Visual numbers such as 4.3 mean page 4, visual 3. Pages are numbered as in the preview above: 1 Position, 2 Cash vs. Target, 3 Stuck Cash, 4 DSO, 5 Exposure, 6 Outlook and Worklist, 7 Customer, 8 Method.

### 01 Dates

Which date and period every other measure uses.

<details>
<summary>Show 3 measures</summary>

#### As-of date

Month end picked in the As-of slicer. Latest month end when nothing is picked. Never uses TODAY.

```dax
As-of date =
MAX ( AsOf[MonthEnd] )
```

#### Report date

Balance date in use. With a date on the axis: the end of that period, capped at the as-of date. Without one: the as-of date.

```dax
Report date =
VAR AsOfDate = [As-of date]
RETURN
    IF (
        ISFILTERED ( DimDate ),
        IF ( MIN ( DimDate[Date] ) <= AsOfDate, MIN ( MAX ( DimDate[Date] ), AsOfDate ) ),
        AsOfDate
    )
```

#### Period start

First day of the period in use. Without a date on the axis: the first day of the as-of month.

```dax
Period start =
VAR AsOfDate = [As-of date]
RETURN
    IF (
        ISFILTERED ( DimDate ),
        IF ( MIN ( DimDate[Date] ) <= AsOfDate, MIN ( DimDate[Date] ) ),
        EOMONTH ( AsOfDate, -1 ) + 1
    )
```

</details>

### 02 Balances

Open invoices, by age.

<details>
<summary>Show 17 measures</summary>

#### Receivables

Open invoices at the report date.

```dax
Receivables =
VAR D = [Report date]
RETURN
    IF (
        NOT ISBLANK ( D ),
        CALCULATE (
            SUM ( FactBalanceSnapshot[Amount] ),
            REMOVEFILTERS ( DimDate ),
            FactBalanceSnapshot[SnapshotDate] = D
        )
    )
```

#### Receivables last year

Receivables twelve months before the report date.

```dax
Receivables last year =
VAR D = EOMONTH ( [Report date], -12 )
RETURN CALCULATE ( [Receivables], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Receivables change %

Change on the same month last year.

```dax
Receivables change % =
VAR LastYear = [Receivables last year]
RETURN IF ( NOT ISBLANK ( LastYear ), DIVIDE ( [Receivables] - LastYear, LastYear ) )
```

#### Not due

Open and not past the due date. Day 0 counts as not due.

```dax
Not due =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] = 1 ) )
```

#### Overdue

Open and past the due date.

```dax
Overdue =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] > 1 ) )
```

#### Overdue 1-30

1 to 30 days overdue.

```dax
Overdue 1-30 =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] = 2 ) )
```

#### Overdue 31-60

31 to 60 days overdue.

```dax
Overdue 31-60 =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] = 3 ) )
```

#### Overdue 61-90

61 to 90 days overdue.

```dax
Overdue 61-90 =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] = 4 ) )
```

#### Overdue 31-90

31 to 90 days overdue, for stacked charts.

```dax
Overdue 31-90 =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] IN { 3, 4 } ) )
```

#### Overdue 90+

More than 90 days overdue.

```dax
Overdue 90+ =
CALCULATE ( [Receivables], KEEPFILTERS ( DimAgeBucket[BucketKey] = 5 ) )
```

#### Overdue %

Overdue as a share of receivables.

```dax
Overdue % =
DIVIDE ( [Overdue], [Receivables] )
```

#### Overdue % last year

Overdue share twelve months earlier.

```dax
Overdue % last year =
VAR D = EOMONTH ( [Report date], -12 )
RETURN CALCULATE ( [Overdue %], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Overdue 90+ %

The 90+ bucket as a share of receivables.

```dax
Overdue 90+ % =
DIVIDE ( [Overdue 90+], [Receivables] )
```

#### Overdue 90+ change %

Change in the 90+ bucket on the same month last year.

```dax
Overdue 90+ change % =
VAR D = EOMONTH ( [Report date], -12 )
VAR LastYear = CALCULATE ( [Overdue 90+], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
RETURN IF ( NOT ISBLANK ( LastYear ), DIVIDE ( [Overdue 90+] - LastYear, LastYear ) )
```

#### Open invoices

Number of open invoices at the report date.

```dax
Open invoices =
VAR D = [Report date]
RETURN
    IF (
        NOT ISBLANK ( D ),
        CALCULATE (
            COUNTROWS ( FactBalanceSnapshot ),
            REMOVEFILTERS ( DimDate ),
            FactBalanceSnapshot[SnapshotDate] = D
        )
    )
```

#### Customers with a balance

Customers with at least one open invoice at the report date.

```dax
Customers with a balance =
VAR D = [Report date]
RETURN
    IF (
        NOT ISBLANK ( D ),
        CALCULATE (
            DISTINCTCOUNT ( FactBalanceSnapshot[CustomerCode] ),
            REMOVEFILTERS ( DimDate ),
            FactBalanceSnapshot[SnapshotDate] = D
        )
    )
```

#### Opening receivables

Open invoices on the day before the period starts.

```dax
Opening receivables =
VAR S = [Period start]
RETURN
    IF (
        NOT ISBLANK ( S ),
        CALCULATE (
            SUM ( FactBalanceSnapshot[Amount] ),
            REMOVEFILTERS ( DimDate ),
            FactBalanceSnapshot[SnapshotDate] = S - 1
        )
    )
```

</details>

### 03 Flows

Invoiced, collected, fell due and target.

<details>
<summary>Show 6 measures</summary>

#### Invoiced

Invoices dated in the period, up to the as-of date.

```dax
Invoiced =
VAR S = [Period start]
VAR E = [Report date]
RETURN
    IF (
        NOT ISBLANK ( E ),
        CALCULATE ( SUM ( FactInvoices[Amount] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], S, E ) )
    )
```

#### Collected

Receipts dated in the period, up to the as-of date.

```dax
Collected =
VAR S = [Period start]
VAR E = [Report date]
RETURN
    IF (
        NOT ISBLANK ( E ),
        CALCULATE ( SUM ( FactReceipts[Amount] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], S, E ) )
    )
```

#### Fell due

Invoices whose due date is in the period, up to the as-of date.

```dax
Fell due =
VAR S = [Period start]
VAR E = [Report date]
RETURN
    IF (
        NOT ISBLANK ( E ),
        CALCULATE (
            SUM ( FactInvoices[Amount] ),
            USERELATIONSHIP ( FactInvoices[DueDateKey], DimDate[DateKey] ),
            REMOVEFILTERS ( DimDate ),
            DATESBETWEEN ( DimDate[Date], S, E )
        )
    )
```

#### Target

Collection target for the period, up to the as-of date. Company-wide: do not split by segment, country or customer.

```dax
Target =
VAR S = [Period start]
VAR E = [Report date]
RETURN
    IF (
        NOT ISBLANK ( E ),
        CALCULATE (
            SUM ( FactCollectionTarget[TargetAmount] ),
            REMOVEFILTERS ( DimDate ),
            DATESBETWEEN ( DimDate[Date], S, E )
        )
    )
```

#### Balance bridge

Page 1 waterfall. Opening, plus invoiced, less collected.

```dax
Balance bridge =
SWITCH (
    SELECTEDVALUE ( BridgeStep[StepKey] ),
    1, [Opening receivables],
    2, [Invoiced],
    3, - [Collected],
    [Opening receivables] + [Invoiced] - [Collected]
)
```

#### Balance bridge, two months

For the waterfall on Position. Category is month, breakdown is BridgeStep. Each step is a running total, so the change between two month ends is that month's invoicing or collections, and the total is receivables.

```dax
Balance bridge, two months =
VAR D = [Report date]
VAR InWindow = D >= EOMONTH ( [As-of date], -1 )
VAR InvoicedToDate = CALCULATE ( SUM ( FactInvoices[Amount] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= D )
VAR CollectedToDate = CALCULATE ( SUM ( FactReceipts[Amount] ), REMOVEFILTERS ( DimDate ), FactReceipts[ReceiptDate] <= D )
RETURN
    IF (
        NOT ISBLANK ( D ) && InWindow,
        SWITCH (
            SELECTEDVALUE ( BridgeStep[Step] ),
            "Invoiced", InvoicedToDate,
            "Collected", - CollectedToDate,
            "Opening", BLANK (),
            InvoicedToDate - CollectedToDate
        )
    )
```

</details>

### 04 Cash vs target

The gap to target and its two causes.

<details>
<summary>Show 23 measures</summary>

#### Collected less target

Negative when collections missed the target.

```dax
Collected less target =
IF ( NOT ISBLANK ( [Target] ), [Collected] - [Target] )
```

#### Collected less target, last 12 months

Same, shown only for the twelve months to the as-of date.

```dax
Collected less target, last 12 months =
IF ( [Report date] > EOMONTH ( [As-of date], -12 ), [Collected less target] )
```

#### Volume effect

Cash that fell due less target. Outside the collections team's control.

```dax
Volume effect =
IF ( NOT ISBLANK ( [Target] ), [Fell due] - [Target] )
```

#### Timing effect

Collected less cash that fell due. The part collections can influence.

```dax
Timing effect =
IF ( NOT ISBLANK ( [Target] ), [Collected] - [Fell due] )
```

#### Attainment %

Collected as a share of target.

```dax
Attainment % =
DIVIDE ( [Collected], [Target] )
```

#### Collected YTD

Collected from 1 January to the report date.

```dax
Collected YTD =
VAR E = [Report date]
RETURN CALCULATE ( [Collected], REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], DATE ( YEAR ( E ), 1, 1 ), E ) )
```

#### Target YTD

Target from January to the report month.

```dax
Target YTD =
VAR E = [Report date]
RETURN CALCULATE ( [Target], REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], DATE ( YEAR ( E ), 1, 1 ), E ) )
```

#### Volume effect YTD

Volume effect from January to the report month.

```dax
Volume effect YTD =
VAR E = [Report date]
RETURN CALCULATE ( [Volume effect], REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], DATE ( YEAR ( E ), 1, 1 ), E ) )
```

#### Timing effect YTD

Timing effect from January to the report month.

```dax
Timing effect YTD =
VAR E = [Report date]
RETURN CALCULATE ( [Timing effect], REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], DATE ( YEAR ( E ), 1, 1 ), E ) )
```

#### Attainment YTD %

Collected as a share of target, year to date.

```dax
Attainment YTD % =
DIVIDE ( [Collected YTD], [Target YTD] )
```

#### Attainment last year %

Full previous calendar year. Blank before 2024, when no targets exist.

```dax
Attainment last year % =
VAR Y = YEAR ( [Report date] ) - 1
RETURN CALCULATE ( [Attainment %], REMOVEFILTERS ( DimDate ), DimDate[Year] = Y )
```

#### Attainment two years ago %

Full calendar year before last.

```dax
Attainment two years ago % =
VAR Y = YEAR ( [Report date] ) - 2
RETURN CALCULATE ( [Attainment %], REMOVEFILTERS ( DimDate ), DimDate[Year] = Y )
```

#### Gap bridge YTD

Page 2 waterfall, current year to date.

```dax
Gap bridge YTD =
SWITCH (
    SELECTEDVALUE ( GapDriver[DriverKey] ),
    1, [Volume effect YTD],
    2, [Timing effect YTD],
    [Volume effect YTD] + [Timing effect YTD]
)
```

#### Gap bridge last year

Page 2 waterfall, full previous year.

```dax
Gap bridge last year =
VAR Y = YEAR ( [Report date] ) - 1
VAR Vol = CALCULATE ( [Volume effect], REMOVEFILTERS ( DimDate ), DimDate[Year] = Y )
VAR Tim = CALCULATE ( [Timing effect], REMOVEFILTERS ( DimDate ), DimDate[Year] = Y )
RETURN SWITCH ( SELECTEDVALUE ( GapDriver[DriverKey] ), 1, Vol, 2, Tim, Vol + Tim )
```

#### Collected to due %

Collected as a share of cash that fell due in the same period.

```dax
Collected to due % =
IF ( NOT ISBLANK ( [Target] ), DIVIDE ( [Collected], [Fell due] ) )
```

#### Collected to due %, weekend month end

Only for months that end on a Saturday or Sunday.

```dax
Collected to due %, weekend month end =
IF ( WEEKDAY ( [Report date], 2 ) > 5, [Collected to due %] )
```

#### Collected to due %, other months

Only for months that end on a weekday.

```dax
Collected to due %, other months =
IF ( WEEKDAY ( [Report date], 2 ) <= 5, [Collected to due %] )
```

#### Collection effectiveness

CEI: (opening + invoiced - closing) / (opening + invoiced - closing not due).

```dax
Collection effectiveness =
VAR Opening = [Opening receivables]
VAR Available = Opening + [Invoiced]
RETURN IF ( NOT ISBLANK ( Opening ), DIVIDE ( Available - [Receivables], Available - [Not due] ) )
```

#### Collection effectiveness, 12-month average

Average of the twelve monthly CEI values to the report date.

```dax
Collection effectiveness, 12-month average =
VAR E = [Report date]
VAR MonthEnds = FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] > EOMONTH ( E, -12 ) && AsOf[MonthEnd] <= E )
RETURN
    AVERAGEX (
        MonthEnds,
        VAR M = AsOf[MonthEnd]
        VAR S = EOMONTH ( M, -1 ) + 1
        RETURN
            CALCULATE (
                [Collection effectiveness],
                REMOVEFILTERS ( AsOf ),
                REMOVEFILTERS ( DimDate ),
                DATESBETWEEN ( DimDate[Date], S, M )
            )
    )
```

#### Fell due, customers who stopped

Cash falling due from customers with no invoice in the 90 days before the as-of date.

```dax
Fell due, customers who stopped =
VAR A = [As-of date]
VAR Stopped =
    FILTER (
        VALUES ( DimCustomer[CustomerCode] ),
        VAR LastInvoice = CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A )
        RETURN NOT ISBLANK ( LastInvoice ) && LastInvoice < A - 90
    )
RETURN IF ( NOT ISBLANK ( [Target] ) && NOT ISEMPTY ( Stopped ), CALCULATE ( [Fell due], Stopped ) )
```

#### Fell due, all other customers

Cash falling due from customers still buying.

```dax
Fell due, all other customers =
IF ( NOT ISBLANK ( [Target] ), [Fell due] - [Fell due, customers who stopped] )
```

#### Fell due, last 12 months

Cash that fell due in the twelve months to the report date.

```dax
Fell due, last 12 months =
VAR E = [Report date]
RETURN CALCULATE ( [Fell due], REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], EOMONTH ( E, -12 ) + 1, E ) )
```

#### Target next year

Full target for the calendar year after the report date.

```dax
Target next year =
VAR Y = YEAR ( [Report date] ) + 1
RETURN CALCULATE ( SUM ( FactCollectionTarget[TargetAmount] ), REMOVEFILTERS ( DimDate ), DimDate[Year] = Y )
```

</details>

### 05 Stuck cash

The 90+ bucket, the trace queue and how long invoices take to be paid.

<details>
<summary>Show 16 measures</summary>

#### Customers with 90+

Customers with at least one invoice more than 90 days overdue.

```dax
Customers with 90+ =
CALCULATE ( [Customers with a balance], KEEPFILTERS ( DimAgeBucket[BucketKey] = 5 ) )
```

#### Invoices 90+

Invoices more than 90 days overdue.

```dax
Invoices 90+ =
CALCULATE ( [Open invoices], KEEPFILTERS ( DimAgeBucket[BucketKey] = 5 ) )
```

#### Receipts to date

Number of receipts up to the as-of date.

```dax
Receipts to date =
VAR A = [As-of date]
RETURN CALCULATE ( COUNTROWS ( FactReceipts ), REMOVEFILTERS ( DimDate ), DimDate[Date] <= A )
```

#### Receipts after day 79

Receipts that arrived more than 79 days after the due date. Zero in this data.

```dax
Receipts after day 79 =
VAR A = [As-of date]
RETURN
    COUNTROWS (
        FILTER ( FactInvoices, FactInvoices[DaysLate] > 79 && FactInvoices[PaidDate] <= A && NOT ISBLANK ( FactInvoices[PaidDate] ) )
    ) + 0
```

#### Latest payment, days overdue

The latest any invoice has been paid, in days after its due date, up to the as-of date.

```dax
Latest payment, days overdue =
VAR A = [As-of date]
RETURN CALCULATE ( MAX ( FactInvoices[DaysLate] ), REMOVEFILTERS ( DimDate ), FactInvoices[PaidDate] <= A )
```

#### Trace queue

Open more than 46 days after the due date: later than any direct bank payment on record. Ask treasury first.

```dax
Trace queue =
CALCULATE ( [Receivables], KEEPFILTERS ( FactBalanceSnapshot[Queue] = "Trace" ) )
```

#### Trace invoices

Number of invoices in the trace queue.

```dax
Trace invoices =
CALCULATE ( [Open invoices], KEEPFILTERS ( FactBalanceSnapshot[Queue] = "Trace" ) )
```

#### Trace customers

Customers with an invoice in the trace queue.

```dax
Trace customers =
CALCULATE ( [Customers with a balance], KEEPFILTERS ( FactBalanceSnapshot[Queue] = "Trace" ) )
```

#### Suspense cleared, last 12 months

Receipts first held in suspense, then matched, in the twelve months to the report date.

```dax
Suspense cleared, last 12 months =
VAR E = [Report date]
RETURN
    CALCULATE (
        SUM ( FactReceipts[Amount] ),
        REMOVEFILTERS ( DimDate ),
        DATESBETWEEN ( DimDate[Date], EOMONTH ( E, -12 ) + 1, E ),
        FactReceipts[ReceiptSource] = "Suspense clearing"
    )
```

#### Suspense receipts, last 12 months

Number of receipts cleared from suspense in the last twelve months.

```dax
Suspense receipts, last 12 months =
VAR E = [Report date]
RETURN
    CALCULATE (
        COUNTROWS ( FactReceipts ),
        REMOVEFILTERS ( DimDate ),
        DATESBETWEEN ( DimDate[Date], EOMONTH ( E, -12 ) + 1, E ),
        FactReceipts[ReceiptSource] = "Suspense clearing"
    )
```

#### Invoices still unpaid %

Page 3 curve. Share of invoices still unpaid at each number of days overdue. Uses invoices from 2024 whose due date is more than 90 days before the as-of date.

```dax
Invoices still unpaid % =
VAR A = [As-of date]
VAR K = MAX ( OverdueDay[DaysOverdue] )
VAR Matured =
    CALCULATETABLE (
        SELECTCOLUMNS ( FactInvoices, "@Late", IF ( ISBLANK ( FactInvoices[PaidDate] ) || FactInvoices[PaidDate] > A, 9999, FactInvoices[DaysLate] ) ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ),
        FactInvoices[DueDate] < A - 90
    )
RETURN DIVIDE ( COUNTROWS ( FILTER ( Matured, [@Late] > K ) ), COUNTROWS ( Matured ) )
```

#### Roll share

Page 3 matrix. Share of each bucket's balance found in each state one month later, over the last twelve month-to-month moves.

```dax
Roll share =
VAR E = [Report date]
VAR FirstSnap = EOMONTH ( E, -12 )
VAR LastSnap = EOMONTH ( E, -1 )
VAR Moved =
    CALCULATE (
        SUM ( FactBalanceSnapshot[Amount] ),
        REMOVEFILTERS ( DimDate ),
        FactBalanceSnapshot[SnapshotDate] >= FirstSnap && FactBalanceSnapshot[SnapshotDate] <= LastSnap
    )
VAR StartBalance =
    CALCULATE (
        SUM ( FactBalanceSnapshot[Amount] ),
        REMOVEFILTERS ( DimDate ),
        REMOVEFILTERS ( DimNextState ),
        FactBalanceSnapshot[SnapshotDate] >= FirstSnap && FactBalanceSnapshot[SnapshotDate] <= LastSnap
    )
RETURN DIVIDE ( Moved, StartBalance )
```

#### Later invoices paid

For one invoice in a table: how many newer invoices the same customer has paid by the as-of date.

```dax
Later invoices paid =
VAR A = [As-of date]
VAR Cust = SELECTEDVALUE ( FactBalanceSnapshot[CustomerCode] )
VAR InvDate = MAX ( FactBalanceSnapshot[InvoiceDate] )
RETURN
    IF (
        NOT ISBLANK ( [Receivables] ) && HASONEVALUE ( FactBalanceSnapshot[InvoiceNumber] ),
        CALCULATE (
            COUNTROWS ( FactInvoices ),
            REMOVEFILTERS ( DimDate ),
            FactInvoices[CustomerCode] = Cust,
            FactInvoices[InvoiceDate] > InvDate,
            FactInvoices[PaidDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[PaidDate] <= A
        ) + 0
    )
```

#### Axis max 90+

Top of the axis in the 90+ balance chart: 15% above the highest month shown, so the label fits under any slicer.

```dax
Axis max 90+ =
VAR Peak = MAXX ( ALL ( DimDate[MonthStart] ), [Overdue 90+] )
RETURN IF ( Peak > 0, Peak * 1.15 )
```

#### Latest bank payment, days overdue

Most days overdue at which an invoice was paid directly by bank, up to the as-of date. Moves with the slicers.

```dax
Latest bank payment, days overdue =
VAR A = [As-of date]
RETURN
    CALCULATE (
        MAX ( FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[PaidDate] <= A
    )
```

#### Axis max days overdue

Right end of the days axis on visual 3.2: 100, or further if a payment arrives later than that.

```dax
Axis max days overdue =
MAX ( 100, CEILING ( [Latest payment, days overdue] + 10, 10 ) )
```

</details>

### 06 DSO

DSO, its parts, payment behaviour and the what-if result.

<details>
<summary>Show 31 measures</summary>

#### Sales, last 3 months

Invoiced in the three calendar months ending at the report date. Starts March 2024, because 2023 holds only unpaid invoices.

```dax
Sales, last 3 months =
VAR E = [Report date]
RETURN
    IF (
        E >= DATE ( 2024, 3, 31 ),
        CALCULATE (
            SUM ( FactInvoices[Amount] ),
            REMOVEFILTERS ( DimDate ),
            DATESBETWEEN ( DimDate[Date], EOMONTH ( E, -3 ) + 1, E )
        )
    )
```

#### Days in last 3 months

Number of days in those three months.

```dax
Days in last 3 months =
VAR E = [Report date]
RETURN IF ( NOT ISBLANK ( E ), INT ( E - EOMONTH ( E, -3 ) ) )
```

#### DSO

Case definition: receivables / sales of the last three calendar months x days in those months.

```dax
DSO =
VAR Sales = [Sales, last 3 months]
RETURN IF ( NOT ISBLANK ( Sales ), DIVIDE ( [Receivables], Sales ) * [Days in last 3 months] )
```

#### Best possible DSO

DSO if nothing were overdue.

```dax
Best possible DSO =
VAR Sales = [Sales, last 3 months]
RETURN IF ( NOT ISBLANK ( Sales ), DIVIDE ( [Not due], Sales ) * [Days in last 3 months] )
```

#### Average days delinquent

DSO less best possible DSO.

```dax
Average days delinquent =
[DSO] - [Best possible DSO]
```

#### DSO from 1-90 overdue

Days of DSO caused by balances 1 to 90 days overdue.

```dax
DSO from 1-90 overdue =
[Average days delinquent] - [DSO from 90+]
```

#### DSO from 90+

Days of DSO caused by the 90+ bucket.

```dax
DSO from 90+ =
VAR Sales = [Sales, last 3 months]
RETURN IF ( NOT ISBLANK ( Sales ), DIVIDE ( [Overdue 90+], Sales ) * [Days in last 3 months] )
```

#### DSO last year

DSO twelve months earlier.

```dax
DSO last year =
VAR D = EOMONTH ( [Report date], -12 )
RETURN CALCULATE ( [DSO], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### DSO two years ago

DSO twenty-four months earlier. Blank before March 2024.

```dax
DSO two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [DSO], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### DSO without customers who stopped

DSO excluding customers with no invoice in the 90 days before the as-of date.

```dax
DSO without customers who stopped =
VAR A = [As-of date]
VAR StillBuying =
    FILTER (
        VALUES ( DimCustomer[CustomerCode] ),
        CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A ) >= A - 90
    )
RETURN CALCULATE ( [DSO], StillBuying )
```

#### DSO without customers who stopped, two years ago

Same measure twenty-four months earlier, for the same group of customers.

```dax
DSO without customers who stopped, two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [DSO without customers who stopped], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Customers who stopped

Names of customers with no invoice in the 90 days before the as-of date.

```dax
Customers who stopped =
VAR A = [As-of date]
RETURN
    CONCATENATEX (
        FILTER (
            DimCustomer,
            VAR LastInvoice = CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A )
            RETURN NOT ISBLANK ( LastInvoice ) && LastInvoice < A - 90
        ),
        DimCustomer[CustomerName],
        ", "
    )
```

#### Sales-weighted terms

Average payment terms, weighted by sales of the last three months.

```dax
Sales-weighted terms =
DIVIDE (
    SUMX ( DimCustomer, DimCustomer[PaymentTermsDays] * [Sales, last 3 months] ),
    [Sales, last 3 months]
)
```

#### Sales-weighted terms two years ago

Same measure twenty-four months earlier.

```dax
Sales-weighted terms two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [Sales-weighted terms], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Cash in one DSO day

Average daily sales over the last three months. A one-off release, not yearly income.

```dax
Cash in one DSO day =
DIVIDE ( [Sales, last 3 months], [Days in last 3 months] )
```

#### Average days late

Average days between due date and direct bank payment. Uses invoices from 2024 that have had four months to be paid, so slow payers are not missed.

```dax
Average days late =
VAR A = [As-of date]
RETURN
    CALCULATE (
        AVERAGE ( FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
```

#### Invoices paid

Number of invoices behind Average days late.

```dax
Invoices paid =
VAR A = [As-of date]
RETURN
    CALCULATE (
        COUNT ( FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
```

#### Average days late, all customers

Average days late for the whole book, ignoring customer filters.

```dax
Average days late, all customers =
CALCULATE ( [Average days late], REMOVEFILTERS ( DimCustomer ) )
```

#### Days late spread, all customers

Standard deviation of days late for the whole book.

```dax
Days late spread, all customers =
VAR A = [As-of date]
RETURN
    CALCULATE (
        STDEV.S ( FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        REMOVEFILTERS ( DimCustomer ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
```

#### Days late upper limit

Average plus three standard errors for this number of invoices. Above it, lateness is more than chance.

```dax
Days late upper limit =
VAR N = [Invoices paid]
RETURN IF ( N > 0, [Average days late, all customers] + 3 * [Days late spread, all customers] / SQRT ( N ) )
```

#### Days late lower limit

Average less three standard errors for this number of invoices.

```dax
Days late lower limit =
VAR N = [Invoices paid]
RETURN IF ( N > 0, [Average days late, all customers] - 3 * [Days late spread, all customers] / SQRT ( N ) )
```

#### Cash released

Page 4 what-if. Days sooner and shorter terms x cash in one DSO day, plus the share of the trace queue matched. One-off.

```dax
Cash released =
VAR DaysSooner = SELECTEDVALUE ( 'WhatIf Days sooner'[Days sooner], 0 )
VAR Matched = SELECTEDVALUE ( 'WhatIf Share matched'[Share matched], 0 )
VAR TermsCut = SELECTEDVALUE ( 'WhatIf Terms change'[Terms change], 0 )
RETURN ( DaysSooner + TermsCut ) * [Cash in one DSO day] + Matched * [Trace queue]
```

#### DSO line without customers who stopped

Second line on visual 4.1. Blank when nobody in the selection has stopped buying.

```dax
DSO line without customers who stopped =
IF ( [Customers who stopped] <> "", [DSO without customers who stopped] )
```

#### Axis min DSO

Lower end of the axis on visual 4.1, from the data in view.

```dax
Axis min DSO =
VAR LowAll = MINX ( ALL ( DimDate[MonthStart] ), [DSO] )
VAR LowWithout = MINX ( ALL ( DimDate[MonthStart] ), [DSO line without customers who stopped] )
VAR Low = MINX ( FILTER ( { LowAll, LowWithout }, NOT ISBLANK ( [Value] ) ), [Value] )
RETURN IF ( NOT ISBLANK ( Low ), MAX ( 0, FLOOR ( Low - 1, 5 ) ) )
```

#### Axis max DSO

Upper end of the axis on visual 4.1, from the data in view.

```dax
Axis max DSO =
VAR High =
    MAX (
        MAXX ( ALL ( DimDate[MonthStart] ), [DSO] ),
        MAXX ( ALL ( DimDate[MonthStart] ), [DSO line without customers who stopped] )
    )
RETURN IF ( High > 0, CEILING ( High + 1, 5 ) )
```

#### Last invoice to customers who stopped

Latest invoice date among customers with no invoice in the 90 days to the as-of date.

```dax
Last invoice to customers who stopped =
VAR A = [As-of date]
RETURN
    MAXX (
        ADDCOLUMNS (
            DimCustomer,
            "@Last", CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A )
        ),
        IF ( NOT ISBLANK ( [@Last] ) && [@Last] < A - 90, [@Last] )
    )
```

#### Last invoice month, customers who stopped

Position of the vertical line on visual 4.1. The axis uses month starts, so this is the start of the last invoice month.

```dax
Last invoice month, customers who stopped =
VAR D = [Last invoice to customers who stopped]
RETURN IF ( NOT ISBLANK ( D ), DATE ( YEAR ( D ), MONTH ( D ), 1 ) )
```

#### Half-year point

1 for the as-of month and each sixth month before it, six points in all. Filter for visual 4.2.

```dax
Half-year point =
VAR D = [Report date]
VAR Gap = DATEDIFF ( D, [As-of date], MONTH )
RETURN IF ( NOT ISBLANK ( D ) && NOT ISBLANK ( [DSO] ) && MOD ( Gap, 6 ) = 0 && Gap <= 30, 1 )
```

#### Days late plot

Vertical position on visual 4.3, by series.

```dax
Days late plot =
VAR D = [Average days late]
VAR Hi = [Days late upper limit]
VAR Lo = [Days late lower limit]
VAR IsOutside = D > Hi || D < Lo
RETURN
    IF (
        NOT ISBLANK ( D ),
        SWITCH (
            SELECTEDVALUE ( DaysLateSeries[SeriesKey] ),
            1, IF ( NOT IsOutside, D ),
            2, IF ( IsOutside, D ),
            3, Hi,
            4, Lo
        )
    )
```

#### Axis min invoices paid

Left end of the axis on visual 4.3, from the customers in view.

```dax
Axis min invoices paid =
VAR Low = MINX ( VALUES ( DimCustomer[CustomerCode] ), [Invoices paid] )
RETURN IF ( Low > 0, MAX ( 1, FLOOR ( Low * 0.8, 1 ) ) )
```

#### Axis max invoices paid

Right end of the axis on visual 4.3, from the customers in view.

```dax
Axis max invoices paid =
VAR High = MAXX ( VALUES ( DimCustomer[CustomerCode] ), [Invoices paid] )
RETURN IF ( High > 0, CEILING ( High * 1.2, 1 ) )
```

</details>

### 07 Exposure

Credit limits, breaches and concentration.

<details>
<summary>Show 18 measures</summary>

#### Credit limit

Credit limit on file. The data holds no limit history.

```dax
Credit limit =
SUM ( DimCustomer[CreditLimit] )
```

#### Limit used %

Receivables as a share of the credit limit.

```dax
Limit used % =
DIVIDE ( [Receivables], [Credit limit] )
```

#### Customers

Customers in the current selection.

```dax
Customers =
COUNTROWS ( DimCustomer )
```

#### Customers over limit

Customers who owe more than their credit limit.

```dax
Customers over limit =
COUNTROWS ( FILTER ( VALUES ( DimCustomer[CustomerCode] ), [Receivables] > [Credit limit] ) ) + 0
```

#### Amount above limit

Total owed beyond the limits of the customers who are over.

```dax
Amount above limit =
SUMX ( VALUES ( DimCustomer[CustomerCode] ), MAX ( [Receivables] - [Credit limit], 0 ) )
```

#### Dormant limit

Credit limits of customers with no invoice in the 90 days before the as-of date.

```dax
Dormant limit =
VAR A = [As-of date]
RETURN
    SUMX (
        FILTER (
            DimCustomer,
            VAR LastInvoice = CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A )
            RETURN NOT ISBLANK ( LastInvoice ) && LastInvoice < A - 90
        ),
        DimCustomer[CreditLimit]
    ) + 0
```

#### Limit used %, active customers

Same as Limit used %, without customers who stopped buying.

```dax
Limit used %, active customers =
VAR A = [As-of date]
VAR StillBuying =
    FILTER (
        VALUES ( DimCustomer[CustomerCode] ),
        CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A ) >= A - 90
    )
RETURN CALCULATE ( [Limit used %], StillBuying )
```

#### Months over limit

For one customer: month ends above the limit in the twelve months to the as-of date.

```dax
Months over limit =
VAR A = [As-of date]
VAR Limit = [Credit limit]
VAR MonthEnds = FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] > EOMONTH ( A, -12 ) && AsOf[MonthEnd] <= A )
RETURN
    IF (
        HASONEVALUE ( DimCustomer[CustomerCode] ),
        COUNTROWS (
            FILTER (
                MonthEnds,
                VAR M = AsOf[MonthEnd]
                RETURN
                    CALCULATE (
                        SUM ( FactBalanceSnapshot[Amount] ),
                        REMOVEFILTERS ( DimDate ),
                        FactBalanceSnapshot[SnapshotDate] = M
                    ) > Limit
            )
        ) + 0
    )
```

#### Breach grid

Page 5 matrix. Limit used by month for the last twelve months, and months over limit in the total column.

```dax
Breach grid =
VAR FirstMonth = MINX ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] )
VAR D = [Report date]
RETURN
    IF (
        ISINSCOPE ( DimDate[MonthLabel] ),
        IF ( D > EOMONTH ( [As-of date], -12 ) && D >= FirstMonth, [Limit used %] ),
        [Breach order]
    )
```

#### Top 5 share

Share of receivables owed by the five largest balances.

```dax
Top 5 share =
VAR Balances = ADDCOLUMNS ( VALUES ( DimCustomer[CustomerCode] ), "@Bal", [Receivables] )
RETURN DIVIDE ( SUMX ( TOPN ( 5, Balances, [@Bal] ), [@Bal] ), SUMX ( Balances, [@Bal] ) )
```

#### Top 5 share two years ago

Top 5 share twenty-four months earlier.

```dax
Top 5 share two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [Top 5 share], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Concentration index

HHI: sum of squared shares of receivables x 10,000. Compare with our own history only.

```dax
Concentration index =
VAR Total = [Receivables]
RETURN IF ( NOT ISBLANK ( Total ), SUMX ( VALUES ( DimCustomer[CustomerCode] ), DIVIDE ( [Receivables], Total ) ^ 2 ) * 10000 )
```

#### Concentration index two years ago

Concentration index twenty-four months earlier.

```dax
Concentration index two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [Concentration index], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Cumulative share

Page 5 curve. Share of receivables owed by the largest N customers.

```dax
Cumulative share =
VAR N = MAX ( CustomerRank[Rank] )
VAR Balances = ADDCOLUMNS ( VALUES ( DimCustomer[CustomerCode] ), "@Bal", [Receivables] )
RETURN
    IF (
        N <= COUNTROWS ( Balances ),
        DIVIDE ( SUMX ( TOPN ( N, Balances, [@Bal] ), [@Bal] ), SUMX ( Balances, [@Bal] ) )
    )
```

#### Cumulative share two years ago

The same curve twenty-four months earlier.

```dax
Cumulative share two years ago =
VAR D = EOMONTH ( [Report date], -24 )
RETURN CALCULATE ( [Cumulative share], REMOVEFILTERS ( DimDate ), DimDate[Date] = D )
```

#### Months in breach window

Month ends counted by Months over limit. 12, or fewer near the start of the data.

```dax
Months in breach window =
VAR A = [As-of date]
RETURN COUNTROWS ( FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] > EOMONTH ( A, -12 ) && AsOf[MonthEnd] <= A ) )
```

#### Breach order

Months over limit, with the highest limit use as a tie-break in the decimals. Shown as a whole number.

```dax
Breach order =
VAR MonthsOver = [Months over limit]
VAR A = [As-of date]
VAR Peak =
    MAXX (
        FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] > EOMONTH ( A, -12 ) && AsOf[MonthEnd] <= A ),
        VAR M = AsOf[MonthEnd]
        RETURN CALCULATE ( SUM ( FactBalanceSnapshot[Amount] ), REMOVEFILTERS ( DimDate ), FactBalanceSnapshot[SnapshotDate] = M )
    )
RETURN IF ( MonthsOver > 0, MonthsOver + MIN ( DIVIDE ( Peak, [Credit limit] ), 40 ) / 100 )
```

#### Axis max balance by

Leaves room for the labels beside the longest bar.

```dax
Axis max balance by =
SWITCH (
    MINX ( 'Balance by', 'Balance by'[Balance by Order] ),
    1, 2.2 * MAXX ( VALUES ( DimCustomer[Country] ), [Receivables] ),
    2, 1.7 * MAXX ( VALUES ( DimCustomer[PaymentTermsDays] ), [Receivables] ),
    1.7 * MAXX ( VALUES ( DimCustomer[Segment] ), [Receivables] )
)
```

</details>

### 08 Forecast and queues

Expected cash, the forecast test and the worklist.

<details>
<summary>Show 17 measures</summary>

#### Expected cash

Estimate. Cash expected from invoices already open, for each of the three months after the as-of date. Without a month: next month.

```dax
Expected cash =
VAR A = [As-of date]
VAR MonthsAhead = IF ( ISFILTERED ( DimDate ), DATEDIFF ( A, MAX ( DimDate[Date] ), MONTH ), 1 )
RETURN
    CALCULATE (
        SWITCH (
            MonthsAhead,
            1, SUM ( FactBalanceSnapshot[ExpectedMonth1] ),
            2, SUM ( FactBalanceSnapshot[ExpectedMonth2] ),
            3, SUM ( FactBalanceSnapshot[ExpectedMonth3] )
        ),
        REMOVEFILTERS ( DimDate ),
        FactBalanceSnapshot[SnapshotDate] = A
    )
```

#### Target, next 3 months

Target for the three months after the as-of date.

```dax
Target, next 3 months =
VAR A = [As-of date]
VAR MonthsAhead = DATEDIFF ( A, MAX ( DimDate[Date] ), MONTH )
RETURN IF ( ISFILTERED ( DimDate ) && MonthsAhead >= 1 && MonthsAhead <= 3, SUM ( FactCollectionTarget[TargetAmount] ) )
```

#### Forecast, one month ahead

Estimate for each month, made one month earlier with only what was known then. Runs from January 2025 to the month after the as-of date.

```dax
Forecast, one month ahead =
VAR A = [As-of date]
VAR MonthEnd = EOMONTH ( MAX ( DimDate[Date] ), 0 )
RETURN
    IF (
        ISFILTERED ( DimDate ) && MonthEnd <= EOMONTH ( A, 1 ),
        CALCULATE (
            SUM ( FactBalanceSnapshot[ExpectedMonth1] ),
            REMOVEFILTERS ( DimDate ),
            FactBalanceSnapshot[SnapshotDate] = EOMONTH ( MonthEnd, -1 )
        )
    )
```

#### Collected, forecast period

Collected, shown only for months that have a forecast.

```dax
Collected, forecast period =
IF ( NOT ISBLANK ( [Forecast, one month ahead] ), [Collected] )
```

#### Target, forecast period

Target, shown only for months that have a forecast, including next month.

```dax
Target, forecast period =
IF ( NOT ISBLANK ( [Forecast, one month ahead] ), SUM ( FactCollectionTarget[TargetAmount] ) )
```

#### Target next month

Collection target for the month after the as-of date.

```dax
Target next month =
VAR A = [As-of date]
RETURN
    CALCULATE (
        SUM ( FactCollectionTarget[TargetAmount] ),
        REMOVEFILTERS ( DimDate ),
        DATESBETWEEN ( DimDate[Date], A + 1, EOMONTH ( A, 1 ) )
    )
```

#### Forecast error %

Average size of the one-month forecast error, from January 2025 to the as-of month.

```dax
Forecast error % =
VAR A = [As-of date]
RETURN
    AVERAGEX (
        FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] >= DATE ( 2025, 1, 31 ) && AsOf[MonthEnd] <= A ),
        VAR M = AsOf[MonthEnd]
        VAR Actual = CALCULATE ( SUM ( FactReceipts[Amount] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], EOMONTH ( M, -1 ) + 1, M ) )
        VAR Forecast = CALCULATE ( SUM ( FactBalanceSnapshot[ExpectedMonth1] ), REMOVEFILTERS ( DimDate ), FactBalanceSnapshot[SnapshotDate] = EOMONTH ( M, -1 ) )
        RETURN ABS ( DIVIDE ( Forecast - Actual, Actual ) )
    )
```

#### Chase queue

Open 1 to 46 days after the due date. Normal credit control work.

```dax
Chase queue =
CALCULATE ( [Receivables], KEEPFILTERS ( FactBalanceSnapshot[Queue] = "Chase" ) )
```

#### Chase invoices

Number of invoices in the chase queue.

```dax
Chase invoices =
CALCULATE ( [Open invoices], KEEPFILTERS ( FactBalanceSnapshot[Queue] = "Chase" ) )
```

#### Customer limit used %

For invoice tables: limit used by the invoice's customer, counting all of that customer's open invoices.

```dax
Customer limit used % =
VAR D = [Report date]
VAR Cust = SELECTEDVALUE ( FactBalanceSnapshot[CustomerCode] )
VAR Owed =
    CALCULATE (
        SUM ( FactBalanceSnapshot[Amount] ),
        ALL ( FactBalanceSnapshot ),
        FactBalanceSnapshot[CustomerCode] = Cust,
        FactBalanceSnapshot[SnapshotDate] = D
    )
RETURN
    IF (
        NOT ISBLANK ( [Receivables] ) && NOT ISBLANK ( Cust ),
        DIVIDE ( Owed, LOOKUPVALUE ( DimCustomer[CreditLimit], DimCustomer[CustomerCode], Cust ) )
    )
```

#### Next step

Action for each overdue invoice, from its queue and the customer's limit.

```dax
Next step =
VAR InQueue = SELECTEDVALUE ( FactBalanceSnapshot[Queue] )
RETURN
    IF (
        NOT ISBLANK ( [Overdue] ) && HASONEVALUE ( FactBalanceSnapshot[InvoiceNumber] ),
        SWITCH (
            TRUE (),
            InQueue = "Trace", "Ask treasury to search suspense for this amount",
            [Customer limit used %] > 1, "Call, and hold new orders until under limit",
            "Call: due date passed"
        )
    )
```

#### Target error %

Average error if the target had been used as the forecast, over the same months.

```dax
Target error % =
VAR A = [As-of date]
RETURN
    AVERAGEX (
        FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] >= DATE ( 2025, 1, 31 ) && AsOf[MonthEnd] <= A ),
        VAR M = AsOf[MonthEnd]
        VAR ActualCash = CALCULATE ( SUM ( FactReceipts[Amount] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], EOMONTH ( M, -1 ) + 1, M ) )
        VAR TargetCash = CALCULATE ( SUM ( FactCollectionTarget[TargetAmount] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], EOMONTH ( M, -1 ) + 1, M ) )
        RETURN ABS ( DIVIDE ( TargetCash - ActualCash, ActualCash ) )
    )
```

#### Forecast, open month

The forecast for the month after the as-of date, drawn as a marker.

```dax
Forecast, open month =
IF ( EOMONTH ( MAX ( DimDate[Date] ), 0 ) = EOMONTH ( [As-of date], 1 ), [Forecast, one month ahead] )
```

#### Axis min forecast

Lower end of the axis on visual 6.1, from the lowest value shown.

```dax
Axis min forecast =
VAR Lowest = MINX ( ALL ( DimDate[MonthStart] ), VAR F = [Forecast, one month ahead] VAR C = [Collected, forecast period] VAR T = [Target, forecast period] RETURN IF ( NOT ISBLANK ( F ), MIN ( F, MIN ( COALESCE ( C, F ), COALESCE ( T, F ) ) ) ) )
RETURN FLOOR ( Lowest * 0.97, 500000 )
```

#### Axis max forecast

Upper end of the axis on visual 6.1, from the highest value shown.

```dax
Axis max forecast =
VAR Highest = MAXX ( ALL ( DimDate[MonthStart] ), VAR F = [Forecast, one month ahead] VAR C = [Collected, forecast period] VAR T = [Target, forecast period] RETURN MAX ( F, MAX ( C, T ) ) )
RETURN CEILING ( Highest * 1.01, 500000 )
```

#### Axis max next 3 months

Leaves room for the labels beside the longest bar.

```dax
Axis max next 3 months =
VAR A = [As-of date]
RETURN
    1.3
        * MAXX (
            FILTER ( ALL ( DimDate[MonthStart] ), DimDate[MonthStart] > A && DimDate[MonthStart] <= EOMONTH ( A, 3 ) ),
            MAX ( [Target, next 3 months], [Expected cash] )
        )
```

#### Limit bar

Bar drawn as an image: share of the credit limit used, up to 150%. The tick marks 100%.

```dax
Limit bar =
VAR Used = [Customer limit used %]
VAR W = ROUND ( MIN ( Used, 1.5 ) / 1.5 * 150, 0 )
VAR Fill = IF ( Used > 1, "%23260F1A", "%238A948E" )
RETURN
    IF (
        NOT ISBLANK ( [Overdue] ) && NOT ISBLANK ( Used ),
        "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='150' height='20' viewBox='0 0 150 20'><rect x='0' y='5' width='150' height='10' rx='2' fill='%23F4EFEA'/><rect x='0' y='5' width='" & W & "' height='10' rx='2' fill='" & Fill & "'/><rect x='99' y='2' width='1.5' height='16' fill='%2315080E'/></svg>"
    )
```

</details>

### 09 Customer page

Measures used on the drill-through page.

<details>
<summary>Show 19 measures</summary>

#### Share of all receivables

This customer's receivables as a share of the whole book.

```dax
Share of all receivables =
DIVIDE ( [Receivables], CALCULATE ( [Receivables], REMOVEFILTERS ( DimCustomer ) ) )
```

#### Limit used % without 90+

Limit used if every invoice more than 90 days overdue were matched to cash.

```dax
Limit used % without 90+ =
DIVIDE ( [Receivables] - [Overdue 90+], [Credit limit] )
```

#### Oldest 90+ due date

Earliest due date among invoices more than 90 days overdue.

```dax
Oldest 90+ due date =
VAR D = [Report date]
RETURN
    CALCULATE (
        MIN ( FactBalanceSnapshot[DueDate] ),
        REMOVEFILTERS ( DimDate ),
        FactBalanceSnapshot[SnapshotDate] = D,
        KEEPFILTERS ( DimAgeBucket[BucketKey] = 5 )
    )
```

#### Label customer owed

Card text, thousands.

```dax
Label customer owed =
FORMAT ( [Receivables] + 0, "$#,0,\k" )
```

#### Label customer overdue

Card text, thousands with one decimal.

```dax
Label customer overdue =
VAR V = [Overdue] + 0
RETURN IF ( V = 0, "$0", FORMAT ( V, "$#,0,.0\k" ) )
```

#### Label customer 90+

Card text, thousands with one decimal.

```dax
Label customer 90+ =
VAR V = [Overdue 90+] + 0
RETURN SWITCH ( TRUE (), V = 0, "$0", V < 10000, FORMAT ( V, "$#,0,.0\k" ), FORMAT ( V, "$#,0,\k" ) )
```

#### Customer profile

Segment and country beside the Back button.

```dax
Customer profile =
IF (
    HASONEVALUE ( DimCustomer[CustomerCode] ),
    SELECTEDVALUE ( DimCustomer[Segment] ) & " · " & SELECTEDVALUE ( DimCustomer[Country] ),
    "Right-click a customer on another page to open this one"
)
```

#### Customer since label

Customer page: month the customer started.

```dax
Customer since label =
IF ( HASONEVALUE ( DimCustomer[CustomerCode] ), "Customer since " & FORMAT ( SELECTEDVALUE ( DimCustomer[CustomerSince] ), "mmm yyyy", "en-US" ), " " )
```

#### Customer balance line

Month-end balance, with zero months kept so the line has no gaps.

```dax
Customer balance line =
VAR D = [Report date]
VAR FirstMonth = CALCULATE ( MIN ( AsOf[MonthEnd] ), REMOVEFILTERS ( AsOf ) )
RETURN IF ( NOT ISBLANK ( D ) && D >= FirstMonth, [Receivables] + 0 )
```

#### Customer limit line

The limit on file today, drawn for every month. The data holds no limit history.

```dax
Customer limit line =
IF ( NOT ISBLANK ( [Customer balance line] ), [Credit limit] )
```

#### Customer balance over limit

Marks the months above the limit.

```dax
Customer balance over limit =
VAR B = [Customer balance line]
RETURN IF ( B > [Credit limit], B )
```

#### Customer balance by age

Keeps empty age buckets on the chart.

```dax
Customer balance by age =
[Receivables] + 0
```

#### Label balance by age

Bar label on visual 7.2.

```dax
Label balance by age =
VAR V = [Receivables] + 0
RETURN SWITCH ( TRUE (), V = 0, "$0", V < 1000, "<$1k", FORMAT ( V, "$#,0,\k" ) )
```

#### Axis max balance by age

Leaves room for the label at the end of the longest bar.

```dax
Axis max balance by age =
1.15 * MAXX ( ALL ( DimAgeBucket ), [Receivables] )
```

#### Paid invoice, days late

Vertical position on 7.3.

```dax
Paid invoice, days late =
VAR A = [As-of date]
RETURN
    CALCULATE (
        MAX ( FactInvoices[DaysLate] ),
        KEEPFILTERS ( FactInvoices[PaidDate] <= A && NOT ISBLANK ( FactInvoices[PaidDate] ) ),
        KEEPFILTERS ( FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) )
    )
```

#### Days overdue, open invoice

Shows a dash for invoices not yet due.

```dax
Days overdue, open invoice =
VAR D = [Report date]
RETURN
    IF (
        NOT ISBLANK ( [Receivables] ),
        MAX (
            CALCULATE (
                MAX ( FactBalanceSnapshot[DaysOverdue] ),
                REMOVEFILTERS ( DimDate ),
                FactBalanceSnapshot[SnapshotDate] = D
            ),
            0
        )
    )
```

#### Alert card, limit

Card background: plum gradient when the customer is over limit, white otherwise.

```dax
Alert card, limit =
VAR Fill = IF ( [Limit used %] > 1, "url(%23g)", "%23FFFFFF" )
RETURN
    "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='340' height='138' viewBox='0 0 340 138'><defs><linearGradient id='g' x1='0' y1='0' x2='0' y2='1'><stop offset='0.447' stop-color='%238C3760'/><stop offset='1' stop-color='%23260F1A'/></linearGradient></defs><rect width='340' height='138' rx='20' fill='" & Fill & "'/></svg>"
```

#### Alert card, 90+

Card background: plum gradient when anything is more than 90 days overdue, white otherwise.

```dax
Alert card, 90+ =
VAR Fill = IF ( [Overdue 90+] > 0, "url(%23g)", "%23FFFFFF" )
RETURN
    "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='340' height='138' viewBox='0 0 340 138'><defs><linearGradient id='g' x1='0' y1='0' x2='0' y2='1'><stop offset='0.447' stop-color='%238C3760'/><stop offset='1' stop-color='%23260F1A'/></linearGradient></defs><rect width='340' height='138' rx='20' fill='" & Fill & "'/></svg>"
```

#### Paid invoice, numbers

Invoice numbers behind a point on 7.3, for the tooltip. Follows the as-of date.

```dax
Paid invoice, numbers =
VAR A = [As-of date]
RETURN
    CALCULATE (
        CONCATENATEX ( FactInvoices, FactInvoices[InvoiceNumber], ", ", FactInvoices[InvoiceNumber] ),
        KEEPFILTERS ( FactInvoices[PaidDate] <= A && NOT ISBLANK ( FactInvoices[PaidDate] ) ),
        KEEPFILTERS ( FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) )
    )
```

</details>

### 10 Method

Reconciliation, data checks and statistical tests.

<details>
<summary>Show 14 measures</summary>

#### Ledger receivables

All invoices less all receipts up to the report date. Independent of the snapshot.

```dax
Ledger receivables =
VAR D = [Report date]
RETURN
    IF (
        NOT ISBLANK ( D ),
        CALCULATE ( SUM ( FactInvoices[Amount] ), REMOVEFILTERS ( DimDate ), DimDate[Date] <= D )
            - CALCULATE ( SUM ( FactReceipts[Amount] ), REMOVEFILTERS ( DimDate ), DimDate[Date] <= D )
    )
```

#### Roll-forward closing

Opening plus invoiced less collected.

```dax
Roll-forward closing =
[Opening receivables] + [Invoiced] - [Collected]
```

#### Roll-forward difference

Should be zero: roll-forward closing less the sum of open invoices.

```dax
Roll-forward difference =
ROUND ( [Roll-forward closing] - [Receivables], 2 )
```

#### Rows tested

Rows covered by each data check.

```dax
Rows tested =
SWITCH (
    SELECTEDVALUE ( DataCheck[CheckKey] ),
    1, COUNTROWS ( ALLNOBLANKROW ( FactReceipts ) ),
    2, COUNTROWS ( ALLNOBLANKROW ( FactReceipts ) ),
    3, COUNTROWS ( ALLNOBLANKROW ( FactReceipts ) ),
    4, COUNTROWS ( ALLNOBLANKROW ( FactReceipts ) ),
    5, COUNTROWS ( ALLNOBLANKROW ( FactInvoices ) ),
    6, COUNTROWS ( ALLNOBLANKROW ( AsOf ) )
)
```

#### Failures

Rows that fail each data check. Recalculated at every refresh.

```dax
Failures =
VAR Joined =
    ADDCOLUMNS (
        ALLNOBLANKROW ( FactReceipts ),
        "@InvAmount", LOOKUPVALUE ( FactInvoices[Amount], FactInvoices[InvoiceNumber], FactReceipts[InvoiceNumber] ),
        "@InvCustomer", LOOKUPVALUE ( FactInvoices[CustomerCode], FactInvoices[InvoiceNumber], FactReceipts[InvoiceNumber] ),
        "@InvDate", LOOKUPVALUE ( FactInvoices[InvoiceDate], FactInvoices[InvoiceNumber], FactReceipts[InvoiceNumber] )
    )
RETURN
    SWITCH (
        SELECTEDVALUE ( DataCheck[CheckKey] ),
        1, COUNTROWS ( FILTER ( Joined, ISBLANK ( [@InvAmount] ) ) ) + 0,
        2, COUNTROWS ( FILTER ( Joined, ABS ( [@InvAmount] - FactReceipts[Amount] ) > 0.005 ) ) + 0,
        3, COUNTROWS ( FILTER ( Joined, [@InvCustomer] <> FactReceipts[CustomerCode] ) ) + 0,
        4, COUNTROWS ( FILTER ( Joined, FactReceipts[ReceiptDate] < [@InvDate] ) ) + 0,
        5, COUNTROWS ( ALLNOBLANKROW ( FactInvoices ) ) - COUNTROWS ( ALLNOBLANKROW ( FactInvoices[InvoiceNumber] ) ),
        6,
            COUNTROWS (
                FILTER (
                    ALLNOBLANKROW ( AsOf[MonthEnd] ),
                    VAR M = AsOf[MonthEnd]
                    RETURN
                        ABS (
                            CALCULATE ( [Receivables], REMOVEFILTERS ( AsOf ), REMOVEFILTERS ( DimDate ), DimDate[Date] = M )
                                - CALCULATE ( [Ledger receivables], REMOVEFILTERS ( AsOf ), REMOVEFILTERS ( DimDate ), DimDate[Date] = M )
                        ) > 0.005
                )
            ) + 0
    )
```

#### Days late, due in Ramadan

Same basis as Average days late, for invoices due in Ramadan.

```dax
Days late, due in Ramadan =
CALCULATE ( [Average days late], KEEPFILTERS ( TREATAS ( CALCULATETABLE ( VALUES ( DimDate[DateKey] ), REMOVEFILTERS ( DimDate ), DimDate[IsRamadan] = "Y" ), FactInvoices[DueDateKey] ) ) )
```

#### Days late, due outside Ramadan

Same basis as Average days late, for invoices due outside Ramadan.

```dax
Days late, due outside Ramadan =
CALCULATE ( [Average days late], KEEPFILTERS ( TREATAS ( CALCULATETABLE ( VALUES ( DimDate[DateKey] ), REMOVEFILTERS ( DimDate ), DimDate[IsRamadan] <> "Y" ), FactInvoices[DueDateKey] ) ) )
```

#### Days late by size, note

Average days late in five equal groups by invoice size.

```dax
Days late by size, note =
VAR A = [As-of date]
VAR Base =
    CALCULATETABLE (
        SELECTCOLUMNS ( FactInvoices, "@Id", FactInvoices[InvoiceID], "@Amt", FactInvoices[Amount], "@Late", FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
VAR Cut1 = PERCENTILEX.INC ( Base, [@Amt], 0.2 )
VAR Cut2 = PERCENTILEX.INC ( Base, [@Amt], 0.4 )
VAR Cut3 = PERCENTILEX.INC ( Base, [@Amt], 0.6 )
VAR Cut4 = PERCENTILEX.INC ( Base, [@Amt], 0.8 )
VAR Fifths = {
    AVERAGEX ( FILTER ( Base, [@Amt] <= Cut1 ), [@Late] ),
    AVERAGEX ( FILTER ( Base, [@Amt] > Cut1 && [@Amt] <= Cut2 ), [@Late] ),
    AVERAGEX ( FILTER ( Base, [@Amt] > Cut2 && [@Amt] <= Cut3 ), [@Late] ),
    AVERAGEX ( FILTER ( Base, [@Amt] > Cut3 && [@Amt] <= Cut4 ), [@Late] ),
    AVERAGEX ( FILTER ( Base, [@Amt] > Cut4 ), [@Late] )
}
RETURN
    IF (
        NOT ISEMPTY ( Base ),
        "Average lateness " & FORMAT ( MINX ( Fifths, [Value] ), "0.0" ) & " to " & FORMAT ( MAXX ( Fifths, [Value] ), "0.0" ) & " days across size fifths"
    )
```

#### Customer lateness, F statistic

One-way analysis of variance of days late by customer. Near 1 means customers differ no more than chance.

```dax
Customer lateness, F statistic =
VAR A = [As-of date]
VAR Base =
    CALCULATETABLE (
        SELECTCOLUMNS ( FactInvoices, "@Cust", FactInvoices[CustomerCode], "@Late", FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
VAR N = COUNTROWS ( Base )
VAR AvgAll = AVERAGEX ( Base, [@Late] )
VAR ByCust = GROUPBY ( Base, [@Cust], "@N", COUNTX ( CURRENTGROUP (), [@Late] ), "@M", AVERAGEX ( CURRENTGROUP (), [@Late] ) )
VAR K = COUNTROWS ( ByCust )
VAR Between = SUMX ( ByCust, [@N] * ( [@M] - AvgAll ) ^ 2 )
VAR Total = SUMX ( Base, ( [@Late] - AvgAll ) ^ 2 )
RETURN DIVIDE ( DIVIDE ( Between, K - 1 ), DIVIDE ( Total - Between, N - K ) )
```

#### Customer lateness, p-value

Chance of an F statistic this large if customers do not really differ. Below 0.05 means they do.

```dax
Customer lateness, p-value =
VAR A = [As-of date]
VAR F = [Customer lateness, F statistic]
VAR N =
    CALCULATE (
        COUNT ( FactInvoices[DaysLate] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
VAR K =
    CALCULATE (
        DISTINCTCOUNT ( FactInvoices[CustomerCode] ),
        REMOVEFILTERS ( DimDate ),
        FactInvoices[PaidSource] = "Bank",
        FactInvoices[InvoiceDate] >= DATE ( 2024, 1, 1 ) && FactInvoices[InvoiceDate] <= EOMONTH ( A, -4 ),
        FactInvoices[PaidDate] <= A
    )
RETURN IF ( NOT ISBLANK ( F ) && K > 1 && N > K, 1 - BETA.DIST ( DIVIDE ( ( K - 1 ) * F, ( K - 1 ) * F + N - K ), ( K - 1 ) / 2, ( N - K ) / 2, TRUE () ) )
```

#### Definition text

Text for 8.3. The Trace queue line checks its own claim against the receipts.

```dax
Definition text =
VAR T = SELECTEDVALUE ( Definition[How it is built] )
VAR MaxBank = [Latest bank payment, days overdue]
RETURN
    IF (
        SELECTEDVALUE ( Definition[DefinitionKey] ) = 9,
        T & IF ( MaxBank <= 46, ": later than any direct bank receipt", ". The latest direct bank receipt took " & MaxBank & " days" ),
        T
    )
```

#### Finding text

Text for 8.4. The three tests are recalculated at every refresh.

```dax
Finding text =
VAR InR = [Days late, due in Ramadan]
VAR OutR = [Days late, due outside Ramadan]
VAR F = [Customer lateness, F statistic]
RETURN
    SWITCH (
        SELECTEDVALUE ( Finding[FindingKey] ),
        1, FORMAT ( InR, "0.0" ) & " days late when due in Ramadan, " & FORMAT ( OutR, "0.0" ) & " outside it",
        2,
            IF (
                [Customer lateness, p-value] >= 0.05,
                "Customers differ in lateness no more than chance would (F = " & FORMAT ( F, "0.00" ) & ")",
                "Customers differ in lateness by more than chance (F = " & FORMAT ( F, "0.00" ) & ")"
            ),
        3, [Days late by size, note],
        SELECTEDVALUE ( Finding[Finding] )
    )
```

#### Checks failing

Number of data checks with at least one failing row.

```dax
Checks failing =
COUNTROWS ( FILTER ( ALL ( DataCheck[CheckKey], DataCheck[Check] ), [Failures] > 0 ) ) + 0
```

#### Roll-forward line

Value of one roll-forward line, 8.1. Years without an opening balance stay blank.

```dax
Roll-forward line =
IF (
    NOT ISBLANK ( [Opening receivables] ),
    SWITCH (
        SELECTEDVALUE ( RollForwardLine[LineKey] ),
        1, [Opening receivables],
        2, [Invoiced],
        3, [Collected],
        4, [Roll-forward closing],
        5, [Receivables],
        6, [Roll-forward difference]
    )
)
```

</details>

### 11 Titles

Titles and labels that are recalculated with the data.

<details>
<summary>Show 21 measures</summary>

#### Title Position

Page 1 title.

```dax
Title Position =
"Customers owe " & FORMAT ( [Receivables], "$0,,.00\M" ) & ". "
    & IF (
        [Overdue 90+] > 0 && [Receipts after day 79] = 0,
        "Most overdue invoices clear within weeks, but none has cleared after passing 90 days.",
        FORMAT ( [Overdue %], "0.0%" ) & " of it is overdue."
    )
```

#### Title Stuck cash

Page 3 title. Says 'points to' because the suspense ledger is not in the data.

```dax
Title Stuck cash =
IF (
    [Overdue 90+] > 0 && [Receipts after day 79] = 0,
    "Once an invoice is " & ( MAX ( [Latest payment, days overdue], 79 ) + 1 ) & " days overdue it has never been paid. That points to unmatched cash, not bad debt.",
    IF ( [Overdue 90+] > 0, FORMAT ( [Overdue 90+], "$#,0,\k" ) & " is more than 90 days overdue.", "Nothing is more than 90 days overdue." )
)
```

#### Title DSO

Page 4 title. Compares the two-year change with and without customers who stopped buying.

```dax
Title DSO =
VAR Change = ROUND ( [DSO] - [DSO two years ago], 1 )
VAR ChangeWithout = ROUND ( [DSO without customers who stopped] - [DSO without customers who stopped, two years ago], 1 )
VAR Stopped = [Customers who stopped]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( [DSO] ), "DSO needs three full months of sales, so it starts in March 2024.",
        ISBLANK ( [DSO two years ago] ), "DSO is " & FORMAT ( [DSO], "0.0" ) & " days. " & FORMAT ( [Average days delinquent], "0.0" ) & " of them are overdue balances.",
        Change < 0 && Stopped <> "" && ChangeWithout > Change,
            "DSO fell " & FORMAT ( ABS ( Change ), "0.0" ) & " days in two years because " & Stopped & " stopped buying. Without them it "
                & IF ( ChangeWithout >= 0, "rose ", "fell " ) & FORMAT ( ABS ( ChangeWithout ), "0.0" ) & ".",
        "DSO " & IF ( Change < 0, "fell ", "rose " ) & FORMAT ( ABS ( Change ), "0.0" ) & " days in two years, to " & FORMAT ( [DSO], "0.0" ) & " days."
    )
```

#### Title Exposure

Page 5 title. Checks whether the most frequent breacher is over limit now.

```dax
Title Exposure =
VAR NowOver = [Customers over limit]
VAR Window = [Months in breach window]
VAR Ranked = ADDCOLUMNS ( DimCustomer, "@Months", [Months over limit], "@Over", INT ( [Receivables] > [Credit limit] ) )
VAR MostMonths = MAXX ( Ranked, [@Months] )
VAR Worst = FILTER ( Ranked, [@Months] = MostMonths )
VAR WorstCount = COUNTROWS ( Worst )
VAR WorstName = MAXX ( Worst, DimCustomer[CustomerName] )
VAR WorstIsOver = MAXX ( Worst, [@Over] )
VAR Span = MostMonths & " of the last " & Window & " months"
RETURN
    SWITCH ( NowOver, 0, "No customer is over limit. ", 1, "1 customer is over limit. ", NowOver & " customers are over limit. " )
        & SWITCH (
            TRUE (),
            MostMonths <= 1, "No one breaches repeatedly.",
            WorstCount > 1, WorstCount & " customers breach most often, in " & Span & ".",
            NowOver > 0 && WorstIsOver = 0, WorstName & ", over in " & Span & ", is not among them.",
            WorstName & " was over most often, in " & Span & "."
        )
```

#### Title Customer

Page 7 title. Three versions: over limit because of stuck cash, over limit in full, or within limit.

```dax
Title Customer =
VAR Cust = SELECTEDVALUE ( DimCustomer[CustomerName], "This selection" )
RETURN
    SWITCH (
        TRUE (),
        [Limit used %] > 1 && [Limit used % without 90+] <= 1,
            Cust & " is over limit only because " & FORMAT ( [Overdue 90+], "$#,0,\k" ) & " is stuck in the 90+ bucket.",
        [Limit used %] > 1,
            Cust & " is over limit by " & FORMAT ( [Receivables] - [Credit limit], "$#,0,\k" ) & ".",
        Cust & " is within limit, using " & FORMAT ( [Limit used %], "0%" ) & " of it."
    )
```

#### Title bridge

Title of visual 1.2.

```dax
Title bridge =
"What moved the balance in " & FORMAT ( [Report date], "mmmm", "en-US" )
```

#### Title DSO lines

Title of visual 4.1.

```dax
Title DSO lines =
VAR Stopped = [Customers who stopped]
RETURN IF ( Stopped = "", "DSO by month", "DSO with and without " & Stopped )
```

#### As-of label

Right side of the page band.

```dax
As-of label =
"As of " & FORMAT ( [As-of date], "d mmm yyyy", "en-US" ) & " · USD"
```

#### Title Cash vs target

Page 2 title. Names the larger cause of the gap.

```dax
Title Cash vs target =
VAR Vol = [Volume effect YTD]
VAR Tim = [Timing effect YTD]
VAR Gap = Vol + Tim
VAR Opener =
    "Collections are " & FORMAT ( ABS ( Gap ), "$0,,.00\M" ) & IF ( Gap < 0, " behind", " ahead of" ) & " target this year. "
RETURN
    Opener
        & SWITCH (
            TRUE (),
            Gap < 0 && Vol < 0 && Vol <= Tim && Tim < 0, FORMAT ( ABS ( Vol ), "$0,,.00\M" ) & " of that never fell due.",
            Gap < 0 && Vol < 0 && Vol <= Tim, FORMAT ( ABS ( Vol ), "$0,,.00\M" ) & " less fell due than the target assumed.",
            Gap < 0, FORMAT ( ABS ( Tim ), "$0,,.00\M" ) & " fell due but was not collected in time.",
            Vol >= Tim, "More cash fell due than the target assumed.",
            "Cash came in faster than it fell due."
        )
```

#### Title Outlook

Page 6 title.

```dax
Title Outlook =
VAR Gap = [Expected cash] - [Target next month]
VAR MonthText = FORMAT ( EOMONTH ( [As-of date], 1 ), "mmmm", "en-US" )
RETURN
    IF (
        ISBLANK ( [Expected cash] ),
        "The forecast starts in December 2024, once enough payment history exists.",
        MonthText & " should bring in about " & FORMAT ( [Expected cash], "$0,,.00\M" ) & ", " & FORMAT ( ABS ( Gap ), "$0,,.00\M" )
            & IF ( Gap < 0, " short of target.", " above target." )
    )
```

#### Title gap last year

Cash vs target 2.1, left chart title.

```dax
Title gap last year =
"FY " & ( YEAR ( [As-of date] ) - 1 ) & IF ( ISBLANK ( [Gap bridge last year] ), ": no target" )
```

#### Title gap YTD

Cash vs target 2.1, right chart title.

```dax
Title gap YTD =
VAR A = [As-of date]
RETURN IF ( MONTH ( A ) = 12, "FY " & YEAR ( A ), YEAR ( A ) & " to " & FORMAT ( A, "mmmm", "en-US" ) )
```

#### Label 90+ latest

Data label for visual 3.1. Returns text for the as-of month only, so only the last point is labelled.

```dax
Label 90+ latest =
IF (
    [Report date] = [As-of date] && [Overdue 90+] > 0,
    FORMAT ( [Overdue 90+], "$#,0,\K" )
)
```

#### Label roll share

Text shown in the month-later matrix: a dash where nothing moved, &lt;1% for tiny shares.

```dax
Label roll share =
VAR R = [Roll share]
VAR State = SELECTEDVALUE ( DimNextState[NextStateKey] )
VAR FromBucket = SELECTEDVALUE ( DimAgeBucket[BucketKey] )
RETURN
    IF (
        NOT ISBLANK ( State ) && NOT ISBLANK ( FromBucket ),
        SWITCH (
            TRUE (),
            ISBLANK ( R ) || R = 0, "–",
            R < 0.005, "<1%",
            FORMAT ( R, "0%" )
        )
    )
```

#### Label last bank payment

Label for the first line on visual 3.2.

```dax
Label last bank payment =
VAR D = [Latest bank payment, days overdue]
RETURN
    IF ( NOT ISBLANK ( D ), "Day " & D & ": last direct bank payment" )
```

#### Label last payment

Label for the second line on visual 3.2.

```dax
Label last payment =
VAR D = [Latest payment, days overdue]
RETURN
    IF ( NOT ISBLANK ( D ), "Day " & D & ": last payment" )
```

#### Label last invoice

Label for the vertical line on visual 4.1.

```dax
Label last invoice =
VAR D = [Last invoice to customers who stopped]
RETURN IF ( NOT ISBLANK ( D ), "Last invoice to them, " & FORMAT ( D, "d mmm yyyy", "en-US" ) )
```

#### Label cash released

What-if result as text, in thousands or millions.

```dax
Label cash released =
VAR V = [Cash released] + 0
RETURN IF ( V >= 1000000, FORMAT ( V, "$0,,.00\M" ), FORMAT ( V, "$#,0,\K" ) )
```

#### Title Breach grid

Title of visual 5.2, with the number of months covered.

```dax
Title Breach grid =
VAR N = [Months in breach window]
RETURN "Repeat breaches at month end, " & IF ( N = 1, "first month of data", "last " & N & " months" )
```

#### Title Balance by

Title of visual 5.4, following the field picked in the slicer.

```dax
Title Balance by =
"Balance by " & SWITCH ( MINX ( 'Balance by', 'Balance by'[Balance by Order] ), 1, "country", 2, "payment terms, days", "segment" )
```

#### Title Method

Page 8 title. Changes if the balance does not tie to the ledgers or a check fails.

```dax
Title Method =
VAR Failing = [Checks failing]
VAR Gap = ABS ( [Ledger receivables] - [Receivables] )
RETURN
    SWITCH (
        TRUE (),
        Gap > 0.005, "The open invoices do not tie to the ledgers: " & FORMAT ( Gap, "$#,0" ) & " is unexplained.",
        Failing > 0, "The balances tie to the ledgers, but " & Failing & IF ( Failing = 1, " data check fails.", " data checks fail." ),
        "Every figure ties back to the invoice and receipt ledgers."
    )
```

</details>

### 12 Card notes

Subtitles, card text and decision wording.

<details>
<summary>Show 74 measures</summary>

#### Note Receivables

Card subtitle: change on the same month last year, or a message when there is no earlier balance.

```dax
Note Receivables =
IF (
    ISBLANK ( [Receivables change %] ),
    "No balance a year earlier",
    FORMAT ( [Receivables change %], "+0.0%;-0.0%;0.0%" ) & " on " & FORMAT ( EOMONTH ( [As-of date], -12 ), "mmm yyyy", "en-US" )
)
```

#### Note Overdue

Card subtitle: overdue share now and a year ago.

```dax
Note Overdue =
FORMAT ( [Overdue %], "0.0%" ) & " of AR"
    & IF ( NOT ISBLANK ( [Overdue % last year] ), " · " & FORMAT ( [Overdue % last year], "0.0%" ) & " a year ago" )
```

#### Note DSO

Card subtitle: DSO a year ago.

```dax
Note DSO =
IF ( ISBLANK ( [DSO last year] ), "No figure a year earlier", FORMAT ( [DSO last year], "0.0" ) & " a year ago" )
```

#### Note Attainment

Card subtitle: collected and target, year to date.

```dax
Note Attainment =
FORMAT ( [Collected YTD], "$0,,.00\M" ) & " of " & FORMAT ( [Target YTD], "$0,,.00\M" )
```

#### Note 90+

Card subtitle: yearly change in the 90+ bucket and its invoice count.

```dax
Note 90+ =
IF (
    NOT ISBLANK ( [Overdue 90+ change %] ),
    FORMAT ( [Overdue 90+ change %], "+0%;-0%;0%" ) & " on " & FORMAT ( EOMONTH ( [As-of date], -12 ), "mmm yyyy", "en-US" ) & " · "
) & ( [Invoices 90+] + 0 ) & " invoices"
```

#### Note Collected

Card subtitle: year-to-date target.

```dax
Note Collected =
"Target " & FORMAT ( [Target YTD], "$0,,.00\M" )
```

#### Note Volume

Card subtitle: fixed wording for how the volume effect is built.

```dax
Note Volume =
"Cash that fell due, less target"
```

#### Note Timing

Card subtitle: fixed wording for how the timing effect is built.

```dax
Note Timing =
"Collected, less cash that fell due"
```

#### Note Effectiveness

Card subtitle: 12-month average of collection effectiveness.

```dax
Note Effectiveness =
"12-month average " & FORMAT ( [Collection effectiveness, 12-month average], "0.0%" )
```

#### Note Fell due

Subtitle of visual 2.4.

```dax
Note Fell due =
IF (
    [As-of date] < DATE ( 2024, 12, 31 ),
    "A full 12 months of due dates starts in December 2024.",
    FORMAT ( [Fell due, last 12 months], "$0,,.00\M" ) & " fell due in the last 12 months. The " & ( YEAR ( [As-of date] ) + 1 ) & " target is " & FORMAT ( [Target next year], "$0,,.00\M" ) & "."
)
```

#### Note 90+ share

90+ share of receivables and its invoice count.

```dax
Note 90+ share =
VAR N = [Invoices 90+] + 0
RETURN
    FORMAT ( [Overdue 90+ %] + 0, "0.0%" ) & " of AR · " & N & IF ( N = 1, " invoice", " invoices" )
```

#### Note Customers affected

Card subtitle: number of customers in the selection.

```dax
Note Customers affected =
VAR N = [Customers] + 0
RETURN "of " & N & IF ( N = 1, " customer", " customers" )
```

#### Note Receipts after day 79

Card subtitle: number of receipts to date.

```dax
Note Receipts after day 79 =
"of " & FORMAT ( [Receipts to date], "#,0" ) & " receipts"
```

#### Note Trace

Card subtitle: invoices and customers in the trace queue.

```dax
Note Trace =
VAR I = [Trace invoices] + 0
VAR C = [Trace customers] + 0
RETURN
    I & IF ( I = 1, " invoice · ", " invoices · " ) & C & IF ( C = 1, " customer", " customers" )
```

#### Note Suspense

Card subtitle: receipts cleared from suspense in the last twelve months.

```dax
Note Suspense =
VAR N = [Suspense receipts, last 12 months] + 0
RETURN FORMAT ( N, "#,0" ) & IF ( N = 1, " receipt", " receipts" ) & " identified late"
```

#### Note DSO two years

Card subtitle: DSO two years ago, falling back to one year ago near the start of the data.

```dax
Note DSO two years =
SWITCH (
    TRUE (),
    NOT ISBLANK ( [DSO two years ago] ), FORMAT ( [DSO two years ago], "0.0" ) & " in " & FORMAT ( EOMONTH ( [As-of date], -24 ), "mmm yyyy", "en-US" ),
    NOT ISBLANK ( [DSO last year] ), FORMAT ( [DSO last year], "0.0" ) & " a year ago",
    "No figure a year earlier"
)
```

#### Note Best possible DSO

Card subtitle: fixed wording.

```dax
Note Best possible DSO =
"If nothing were overdue"
```

#### Note Days delinquent

Card subtitle: how many of the delinquent days come from the 90+ bucket.

```dax
Note Days delinquent =
IF (
    NOT ISBLANK ( [DSO] ),
    FORMAT ( [DSO from 90+] + 0, "0.0" ) & " of them are the 90+ bucket",
    "Starts in March 2024"
)
```

#### Note Terms

Card subtitle: sales-weighted terms two years ago.

```dax
Note Terms =
IF ( NOT ISBLANK ( [Sales-weighted terms two years ago] ), FORMAT ( [Sales-weighted terms two years ago], "0.0" ) & " in " & FORMAT ( EOMONTH ( [As-of date], -24 ), "mmm yyyy", "en-US" ), "Days of credit granted" )
```

#### Note DSO day

Card subtitle: fixed wording.

```dax
Note DSO day =
"Average daily sales, last 3 months"
```

#### Note Cash released

Working shown under the what-if result on page 4.

```dax
Note Cash released =
VAR DaysTotal = SELECTEDVALUE ( 'WhatIf Days sooner'[Days sooner], 0 ) + SELECTEDVALUE ( 'WhatIf Terms change'[Terms change], 0 )
VAR Matched = SELECTEDVALUE ( 'WhatIf Share matched'[Share matched], 0 )
RETURN
    DaysTotal & IF ( DaysTotal = 1, " day × ", " days × " ) & FORMAT ( [Cash in one DSO day], "$#,0,\K" ) & " = " & FORMAT ( DaysTotal * [Cash in one DSO day], "$#,0,\K" )
        & UNICHAR ( 10 ) & FORMAT ( Matched, "0%" ) & " × " & FORMAT ( [Trace queue], "$#,0,\K" ) & " = " & FORMAT ( Matched * [Trace queue], "$#,0,\K" )
```

#### Note Over limit

Number of customers in the selection and the total owed above limit.

```dax
Note Over limit =
"of " & [Customers] & " · " & FORMAT ( [Amount above limit], "$#,0,\k" ) & " above limit in total"
```

#### Note Limit used

Card subtitle: limit use when dormant limits are counted.

```dax
Note Limit used =
IF ( [Dormant limit] = 0, "No dormant limits in this selection", FORMAT ( [Limit used %], "0.0%" ) & " if dormant limits are counted" )
```

#### Note Dormant limit

Card subtitle: which customers stopped buying, and since when.

```dax
Note Dormant limit =
VAR A = [As-of date]
VAR Stopped =
    FILTER (
        DimCustomer,
        VAR LastInvoice = CALCULATE ( MAX ( FactInvoices[InvoiceDate] ), REMOVEFILTERS ( DimDate ), FactInvoices[InvoiceDate] <= A )
        RETURN NOT ISBLANK ( LastInvoice ) && LastInvoice < A - 90
    )
VAR N = COUNTROWS ( Stopped )
RETURN
    SWITCH (
        TRUE (),
        N = 0, "Every customer bought in 90 days",
        N = 1, MAXX ( Stopped, DimCustomer[CustomerName] ) & ", since " & FORMAT ( [Last invoice to customers who stopped], "mmm yyyy", "en-US" ),
        N & " customers, no invoice in 90 days"
    )
```

#### Note Top 5

Card subtitle: top 5 share two years ago.

```dax
Note Top 5 =
"of AR" & IF ( NOT ISBLANK ( [Top 5 share two years ago] ), " · " & FORMAT ( [Top 5 share two years ago], "0.0%" ) & " in " & FORMAT ( EOMONTH ( [As-of date], -24 ), "mmm yyyy", "en-US" ) )
```

#### Note Concentration

Card subtitle: concentration index two years ago.

```dax
Note Concentration =
IF ( NOT ISBLANK ( [Concentration index two years ago] ), FORMAT ( [Concentration index two years ago], "0" ) & " in " & FORMAT ( EOMONTH ( [As-of date], -24 ), "mmm yyyy", "en-US" ), "Compare with our own history" )
```

#### Note Expected cash

Card subtitle: names the month being estimated.

```dax
Note Expected cash =
"Estimate for " & FORMAT ( EOMONTH ( [As-of date], 1 ), "mmmm", "en-US" ) & ", from open invoices"
```

#### Note Target basis

Budget or plan behind next month's target.

```dax
Note Target basis =
VAR A = [As-of date]
RETURN CALCULATE ( MAX ( FactCollectionTarget[BasedOn] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], A + 1, EOMONTH ( A, 1 ) ) )
```

#### Note Forecast error

Card subtitle: number of months tested, and the error of the target over the same months.

```dax
Note Forecast error =
VAR A = [As-of date]
VAR N = COUNTROWS ( FILTER ( ALL ( AsOf[MonthEnd] ), AsOf[MonthEnd] >= DATE ( 2025, 1, 31 ) && AsOf[MonthEnd] <= A ) )
RETURN IF ( N > 0, N & "-month test · targets were " & FORMAT ( [Target error %], "0.0%" ) & " off", "Testing starts in January 2025" )
```

#### Note Trace age

Card subtitle: invoice count and age rule of the trace queue.

```dax
Note Trace age =
VAR I = [Trace invoices] + 0
RETURN I & IF ( I = 1, " invoice", " invoices" ) & " · over 46 days"
```

#### Note Chase

Card subtitle: invoice count and age rule of the chase queue.

```dax
Note Chase =
VAR I = [Chase invoices] + 0
RETURN I & IF ( I = 1, " invoice", " invoices" ) & " · 1 to 46 days"
```

#### Note Customer owed

Customer page: share of all receivables and number of open invoices.

```dax
Note Customer owed =
VAR N = [Open invoices] + 0
RETURN FORMAT ( [Share of all receivables] + 0, "0.0%" ) & " of all AR · " & N & IF ( N = 1, " open invoice", " open invoices" )
```

#### Note Customer limit

Customer page: the limit, and limit use without the 90+ invoices.

```dax
Note Customer limit =
FORMAT ( [Credit limit], "$#,0,\k" ) & " limit · "
    & IF ( [Overdue 90+] > 0, FORMAT ( [Limit used % without 90+], "0.0%" ) & " without stuck items", "nothing stuck" )
```

#### Note Customer overdue

Customer page: overdue share of the balance.

```dax
Note Customer overdue =
FORMAT ( [Overdue %] + 0, "0.0%" ) & " of balance"
```

#### Note Customer days late

Customer page: average for the whole book and the customer's payment terms.

```dax
Note Customer days late =
"Book average " & FORMAT ( [Average days late, all customers], "0.0" ) & " · " & SELECTEDVALUE ( DimCustomer[PaymentTermsDays] ) & "-day terms"
```

#### Note Customer 90+

Customer page: number of 90+ invoices and the oldest due date.

```dax
Note Customer 90+ =
VAR N = [Invoices 90+]
RETURN
    IF (
        N > 0,
        N & IF ( N = 1, " invoice, due ", " invoices, oldest due " ) & FORMAT ( [Oldest 90+ due date], "mmm yyyy", "en-US" ),
        "None"
    )
```

#### Note Weekend

Month tooltip. Explains months that end on a weekend.

```dax
Note Weekend =
VAR D = [Report date]
RETURN
    IF (
        WEEKDAY ( D, 2 ) > 5,
        "Month ended on a " & FORMAT ( D, "dddd", "en-US" ) & ". Weekend receipts post the following week.",
        "Month ended on a weekday."
    )
```

#### Decision trace

Page 1 decisions card, first item.

```dax
Decision trace =
"Trace " & FORMAT ( [Trace queue], "$#,0,\k" ) & " with treasury: " & [Trace invoices] & " invoices are later than any direct payment on record."
```

#### Decision limits

Page 1 decisions card, second item. Names the two highest customers above 125% of limit.

```dax
Decision limits =
VAR FarOver = FILTER ( ADDCOLUMNS ( DimCustomer, "@Used", [Limit used %] ), [@Used] > 1.25 )
VAR N = COUNTROWS ( FarOver )
RETURN
    IF (
        N > 0,
        "Review " & N & IF ( N = 1, " credit limit: ", " credit limits: " )
            & CONCATENATEX ( TOPN ( 2, FarOver, [@Used] ), DimCustomer[CustomerName] & " at " & FORMAT ( [@Used], "0%" ), ", ", [@Used], DESC ) & ".",
        "No customer is more than 25% above limit."
    )
```

#### Decision target

Page 1 decisions card, third item.

```dax
Decision target =
IF (
    [Volume effect YTD] < 0,
    "Restate the cash target: it sits " & FORMAT ( ABS ( [Volume effect YTD] ), "$0,,.00\M" ) & " above what actually fell due this year.",
    "The cash target is in line with what fell due this year."
)
```

#### Note Attainment history

Card subtitle: attainment in the previous full years.

```dax
Note Attainment history =
VAR Y = YEAR ( [As-of date] )
VAR LastFY = [Attainment last year %]
VAR EarlierFY = [Attainment two years ago %]
RETURN
    IF ( ISBLANK ( LastFY ), "First year with a target", FORMAT ( LastFY, "0.0%" ) & " in FY " & ( Y - 1 ) )
        & IF ( NOT ISBLANK ( EarlierFY ), " · " & FORMAT ( EarlierFY, "0.0%" ) & " in FY " & ( Y - 2 ) )
```

#### Decision 1 title

Position 1.5, bold line of the trace decision.

```dax
Decision 1 title =
"Trace " & FORMAT ( [Trace queue], "$#,0,\k" ) & " with treasury"
```

#### Decision 1 detail

Position 1.5, small line of the trace decision.

```dax
Decision 1 detail =
[Trace invoices] & " invoices are later than any direct payment on record."
```

#### Decision 2 title

Position 1.5, bold line of the credit limit decision. Counts customers more than 25% above limit.

```dax
Decision 2 title =
VAR N = COUNTROWS ( FILTER ( DimCustomer, [Limit used %] > 1.25 ) ) + 0
RETURN
    SWITCH ( N, 0, "Credit limits need no review", 1, "Review one credit limit", 2, "Review two credit limits", "Review " & N & " credit limits" )
```

#### Decision 2 detail

Position 1.5, small line of the credit limit decision. Names the two customers furthest above limit.

```dax
Decision 2 detail =
VAR FarOver = FILTER ( ADDCOLUMNS ( DimCustomer, "@Used", [Limit used %] ), [@Used] > 1.25 )
VAR N = COUNTROWS ( FarOver )
RETURN
    IF (
        N > 0,
        CONCATENATEX ( TOPN ( 2, FarOver, [@Used] ), DimCustomer[CustomerName] & " at " & FORMAT ( [@Used], "0%" ), ", ", [@Used], DESC )
            & IF ( N > 2, " and others.", "." ),
        "No customer is more than 25% above limit."
    )
```

#### Decision 3 title

Position 1.5, bold line of the target decision.

```dax
Decision 3 title =
IF ( [Volume effect YTD] < 0, "Restate the cash target", "Keep the cash target" )
```

#### Decision 3 detail

Position 1.5, small line of the target decision.

```dax
Decision 3 detail =
IF (
    [Volume effect YTD] < 0,
    "YTD target sits " & FORMAT ( ABS ( [Volume effect YTD] ), "$0,,.00\M" ) & " above what actually fell due.",
    "It is in line with what fell due this year."
)
```

#### Note days late

Answer line for visual 4.3.

```dax
Note days late =
VAR Paid = FILTER ( DimCustomer, [Invoices paid] > 0 )
VAR Slower = FILTER ( Paid, [Average days late] > [Days late upper limit] )
VAR Faster = FILTER ( Paid, [Average days late] < [Days late lower limit] )
VAR N = COUNTROWS ( Paid ) + 0
VAR S = COUNTROWS ( Slower ) + 0
VAR F = COUNTROWS ( Faster ) + 0
RETURN
    SWITCH (
        TRUE (),
        N = 0, "No payment history yet.",
        S = 1, "One of " & N & " pays later than chance explains: " & CONCATENATEX ( Slower, DimCustomer[CustomerName] ),
        S > 1, S & " of " & N & " customers pay later than chance explains",
        F > 0, "No. " & F & " of " & N & " pay earlier than chance explains",
        N = 1, "No. This customer is within the range that chance explains",
        "No. All " & N & " customers are within the range that chance explains"
    )
```

#### Note DSO parts

Subtitle of visual 4.2.

```dax
Note DSO parts =
"Days, every six months back from " & FORMAT ( [As-of date], "mmm yyyy", "en-US" )
```

#### Note release from days

What-if working: days moved × cash in one DSO day.

```dax
Note release from days =
VAR D = SELECTEDVALUE ( 'WhatIf Days sooner'[Days sooner], 0 ) + SELECTEDVALUE ( 'WhatIf Terms change'[Terms change], 0 )
RETURN D & IF ( D = 1, " day × ", " days × " ) & FORMAT ( [Cash in one DSO day] + 0, "$#,0,\K" ) & " = " & FORMAT ( D * [Cash in one DSO day] + 0, "$#,0,\K" )
```

#### Note release from trace queue

What-if working: share matched × trace queue.

```dax
Note release from trace queue =
VAR S = SELECTEDVALUE ( 'WhatIf Share matched'[Share matched], 0 )
RETURN FORMAT ( S, "0%" ) & " × " & FORMAT ( [Trace queue] + 0, "$#,0,\K" ) & " = " & FORMAT ( S * [Trace queue] + 0, "$#,0,\K" )
```

#### Note DSO lines

Latest values for visual 4.1.

```dax
Note DSO lines =
VAR WithoutThem = [DSO line without customers who stopped]
RETURN
    IF (
        ISBLANK ( [DSO] ),
        "Starts in March 2024",
        FORMAT ( [As-of date], "mmm yyyy", "en-US" ) & ": " & FORMAT ( [DSO], "0.0" ) & " days"
            & IF ( NOT ISBLANK ( WithoutThem ), ", or " & FORMAT ( WithoutThem, "0.0" ) & " without them" )
    )
```

#### Label customers over limit

Card text, for example "6 of 60".

```dax
Label customers over limit =
[Customers over limit] & " of " & [Customers]
```

#### Note Amount above limit

Card subtitle: total owed above limit, or a message when nobody is over.

```dax
Note Amount above limit =
IF ( [Customers over limit] = 0, "Every balance is within its limit", FORMAT ( [Amount above limit], "$#,0,\K" ) & " above limit in total" )
```

#### Note Limit bars

Subtitle of visual 5.1. Says when only the top 16 are shown.

```dax
Note Limit bars =
VAR N = CALCULATE ( [Customers], REMOVEFILTERS ( DimCustomer[CustomerName] ) )
RETURN "Balance as a share of the limit on file. The line marks 100%" & IF ( N > 16, ". Top 16 of " & N & " customers" )
```

#### Note Breach grid

Subtitle of visual 5.2: how many customers ended a month over limit.

```dax
Note Breach grid =
VAR Repeat = CALCULATE ( COUNTROWS ( FILTER ( VALUES ( DimCustomer[CustomerCode] ), [Months over limit] > 0 ) ) + 0, REMOVEFILTERS ( DimCustomer[CustomerName] ) )
RETURN
    IF (
        Repeat = 0,
        "No customer ended a month over limit",
        Repeat & IF ( Repeat = 1, " customer", " customers" ) & " ended at least one month over limit" & IF ( Repeat > 8, ". The 8 most frequent are shown" ) & ". Limits are the ones on file now"
    )
```

#### Note Concentration curve

Subtitle of visual 5.3: share of the largest five now and two years ago.

```dax
Note Concentration curve =
VAR A = [As-of date]
VAR N = MIN ( 5, [Customers] )
RETURN
    "Largest " & N & " hold " & FORMAT ( [Top 5 share], "0%" ) & " in " & FORMAT ( A, "mmm yyyy", "en-US" )
        & IF ( NOT ISBLANK ( [Top 5 share two years ago] ), ", " & FORMAT ( [Top 5 share two years ago], "0%" ) & " in " & FORMAT ( EOMONTH ( A, -24 ), "mmm yyyy", "en-US" ) )
```

#### Label balance and overdue

Bar label on visual 5.4: balance and overdue share.

```dax
Label balance and overdue =
VAR R = [Receivables]
RETURN IF ( NOT ISBLANK ( R ), FORMAT ( R, IF ( R >= 1000000, "$0,,.00\M", "$#,0,\K" ) ) & " · " & FORMAT ( COALESCE ( [Overdue %], 0 ), "0%" ) & " overdue" )
```

#### Label dormant limit

Card text, in thousands or millions.

```dax
Label dormant limit =
VAR D = [Dormant limit]
RETURN IF ( D = 0, "None", FORMAT ( D, IF ( D >= 1000000, "$0,,.00\M", "$#,0,\K" ) ) )
```

#### Label concentration index

Card text without unit shortening.

```dax
Label concentration index =
FORMAT ( [Concentration index], "#,0" )
```

#### Label expected cash

Card text, in millions.

```dax
Label expected cash =
IF ( ISBLANK ( [Expected cash] ), "n/a", FORMAT ( [Expected cash], "$0,,.00\M" ) )
```

#### Label target next month

Card text, in millions.

```dax
Label target next month =
IF ( ISBLANK ( [Target next month] ), "n/a", FORMAT ( [Target next month], "$0,,.00\M" ) )
```

#### Note Target next month

Card subtitle: the month, and the budget or plan behind it.

```dax
Note Target next month =
VAR A = [As-of date]
VAR Basis = CALCULATE ( MAX ( FactCollectionTarget[BasedOn] ), REMOVEFILTERS ( DimDate ), DATESBETWEEN ( DimDate[Date], A + 1, EOMONTH ( A, 1 ) ) )
RETURN FORMAT ( EOMONTH ( A, 1 ), "mmmm", "en-US" ) & IF ( NOT ISBLANK ( Basis ), ", from " & Basis )
```

#### Label trace queue

Card text, in thousands or millions.

```dax
Label trace queue =
VAR T = [Trace queue] + 0
RETURN IF ( T = 0, "None", FORMAT ( T, IF ( T >= 1000000, "$0,,.00\M", "$#,0,\K" ) ) )
```

#### Label chase queue

Card text, in thousands or millions.

```dax
Label chase queue =
VAR T = [Chase queue] + 0
RETURN IF ( T = 0, "None", FORMAT ( T, IF ( T >= 1000000, "$0,,.00\M", "$#,0,\K" ) ) )
```

#### Label forecast, open month

Data label for the forecast marker on visual 6.1.

```dax
Label forecast, open month =
IF ( NOT ISBLANK ( [Forecast, open month] ), FORMAT ( [Forecast, open month], "$0,,.00\M" ) )
```

#### Note Forecast chart

Subtitle of visual 6.1: average forecast error.

```dax
Note Forecast chart =
IF ( ISBLANK ( [Forecast error %] ), "Testing starts in January 2025", "The forecast was " & FORMAT ( [Forecast error %], "0.0%" ) & " off in an average month. Company-wide, so the slicers do not change it" )
```

#### Note Pipeline

Subtitle of visual 6.2. Warns that months two and three also depend on invoices not yet raised.

```dax
Note Pipeline =
VAR A = [As-of date]
RETURN FORMAT ( EOMONTH ( A, 2 ), "mmmm", "en-US" ) & " and " & FORMAT ( EOMONTH ( A, 3 ), "mmmm", "en-US" ) & " need new invoices too, so their gap is not a shortfall"
```

#### Note Worklist

Subtitle of visual 6.3: invoices, amount and the queue rules.

```dax
Note Worklist =
VAR N = [Trace invoices] + [Chase invoices]
VAR T = [Trace queue] + [Chase queue]
RETURN
    IF (
        N = 0,
        "Nothing is overdue in this selection",
        N & IF ( N = 1, " invoice, ", " invoices, " ) & FORMAT ( T, IF ( T >= 1000000, "$0,,.00\M", "$#,0,\K" ) )
            & ". Chase is up to 46 days late. Trace is later than that, so the cash may already be in suspense"
    )
```

#### Note Customer breaches

Subtitle of visual 7.1: months over limit.

```dax
Note Customer breaches =
VAR N = [Months over limit]
RETURN
    "Month-end balance against today's limit. "
        & IF ( N = 0, "Never over it in the last 12 months.", "Over it in " & N & " of the last 12 months." )
```

#### Note Customer payments

Subtitle of visual 7.3: the customer's average lateness against the whole book.

```dax
Note Customer payments =
IF (
    ISBLANK ( [Average days late] ),
    "By due date",
    "By due date. Average " & FORMAT ( [Average days late], "0.0" ) & " days late, against " & FORMAT ( [Average days late, all customers], "0.0" ) & " for all customers."
)
```

#### Note Customer open invoices

Subtitle of visual 7.4: how many open invoices are overdue.

```dax
Note Customer open invoices =
VAR N = [Open invoices] + 0
VAR O = CALCULATE ( [Open invoices], KEEPFILTERS ( DimAgeBucket[BucketKey] > 1 ) ) + 0
RETURN SWITCH ( TRUE (), N = 0, "Nothing is open", O = 0, N & " open, none overdue", O & " of " & N & IF ( O = 1, " is overdue", " are overdue" ) )
```

#### Note Data checks

Subtitle of visual 8.2: how many checks pass.

```dax
Note Data checks =
VAR AllChecks = COUNTROWS ( ALL ( DataCheck ) )
RETURN AllChecks - [Checks failing] & " of " & AllChecks & " checks pass. Rerun at every refresh."
```

#### Note Roll-forward

Subtitle of visual 8.1. Says when the current year is partial.

```dax
Note Roll-forward =
VAR A = [As-of date]
RETURN "USD. Rebuilt from the ledgers, then compared with the open invoices." & IF ( MONTH ( A ) < 12, " " & YEAR ( A ) & " runs to " & FORMAT ( A, "d mmm", "en-US" ) & "." )
```

</details>

### 13 Colours

Conditional colours.

<details>
<summary>Show 24 measures</summary>

#### Colour limit used

Bars: dark above the limit, slate below. For tables, use with Customer limit used %.

```dax
Colour limit used =
IF ( COALESCE ( [Customer limit used %], [Limit used %] ) > 1, "#260F1A", "#8A948E" )
```

#### Colour variance

Collected less target: pine when ahead, slate when behind.

```dax
Colour variance =
VAR V = [Collected less target]
RETURN
    IF ( NOT ISBLANK ( V ), IF ( V >= 0, "#2E6B4F", "#8A948E" ) )
```

#### Colour breach cell

Background of the page 5 matrix.

```dax
Colour breach cell =
IF (
    ISINSCOPE ( DimDate[MonthLabel] ),
    SWITCH ( TRUE (), [Breach grid] > 1.25, "#260F1A", [Breach grid] > 1, "#2E6B4F", "#E9E3DC" ),
    "#F4EFEA"
)
```

#### Colour breach text

Font colour of the page 5 matrix.

```dax
Colour breach text =
IF ( ISINSCOPE ( DimDate[MonthLabel] ) && [Breach grid] > 1, "#F4EFEA", "#15080E" )
```

#### Colour roll cell

Background of the page 3 matrix. Dark when most of a balance moves into or stays in 90+.

```dax
Colour roll cell =
VAR R = [Roll share]
VAR State = SELECTEDVALUE ( DimNextState[NextStateKey] )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( State ), BLANK (),
        State = 5 && R > 0.5, "#260F1A",
        R > 0.5, "#2E6B4F",
        R > 0.25, "#8A948E",
        R >= 0.005, "#C5BFB8",
        "#E9E3DC"
    )
```

#### Colour roll text

Font colour of the page 3 matrix.

```dax
Colour roll text =
IF (
    NOT ISBLANK ( SELECTEDVALUE ( DimNextState[NextStateKey] ) ),
    IF ( [Roll share] > 0.5, "#F4EFEA", "#15080E" )
)
```

#### Colour queue

Text colour for the queue column: ink for Trace, pine for Chase.

```dax
Colour queue =
SWITCH ( SELECTEDVALUE ( FactBalanceSnapshot[Queue] ), "Trace", "#260F1A", "Not due", "#3A4A42", "#2E6B4F" )
```

#### Colour days late

Page 4 scatter: dark when a customer is outside the range that chance explains.

```dax
Colour days late =
IF ( [Average days late] > [Days late upper limit] || [Average days late] < [Days late lower limit], "#260F1A", "#2E6B4F" )
```

#### Colour alert card

Customer page limit card: filled when over limit.

```dax
Colour alert card =
IF ( [Limit used %] > 1, "#260f1a", "#F4EFEA" )
```

#### Colour alert card text

Text on the customer page limit card.

```dax
Colour alert card text =
IF ( [Limit used %] > 1, "#F4EFEA", "#15080E" )
```

#### Colour 90+ card

Customer page 90+ card: filled when anything is stuck.

```dax
Colour 90+ card =
IF ( [Overdue 90+] > 0, "#260F1A", "#F4EFEA" )
```

#### Colour 90+ card text

Text on the customer page 90+ card.

```dax
Colour 90+ card text =
IF ( [Overdue 90+] > 0, "#F4EFEA", "#15080E" )
```

#### Colour failures

Method page: dark only when a check fails.

```dax
Colour failures =
IF ( [Failures] > 0, "#260F1A", "#FFFFFF" )
```

#### Colour limit label

Label colour on the limit bars: white on dark bars.

```dax
Colour limit label =
IF ( [Limit used %] > 1, "#FFFFFF", "#15080E" )
```

#### Colour limit text

Worklist text colour: plum when the customer is over limit.

```dax
Colour limit text =
IF ( [Customer limit used %] > 1, "#8C3760", "#15080E" )
```

#### Colour age bucket

Bar colour for each age bucket.

```dax
Colour age bucket =
SWITCH (
    SELECTEDVALUE ( DimAgeBucket[BucketKey] ),
    1, "#C5BFB8",
    2, "#8A948E",
    3, "#5C8070",
    4, "#2E6B4F",
    5, "#260F1A"
)
```

#### Colour limit card value

Value colour on the customer limit card.

```dax
Colour limit card value =
IF ( [Limit used %] > 1, "#FFFFFF", "#15080E" )
```

#### Colour limit card label

Label colour on the customer limit card.

```dax
Colour limit card label =
IF ( [Limit used %] > 1, "#F4EFEA", "#3A4A42" )
```

#### Colour 90+ card value

Value colour on the customer 90+ card.

```dax
Colour 90+ card value =
IF ( [Overdue 90+] > 0, "#FFFFFF", "#15080E" )
```

#### Colour 90+ card label

Label colour on the customer 90+ card.

```dax
Colour 90+ card label =
IF ( [Overdue 90+] > 0, "#F4EFEA", "#3A4A42" )
```

#### Colour failures text

Text colour in the failures column.

```dax
Colour failures text =
IF ( [Failures] > 0, "#FFFFFF", "#15080E" )
```

#### Colour difference

Roll-forward: fills the difference line only when it is not zero.

```dax
Colour difference =
IF ( SELECTEDVALUE ( RollForwardLine[LineKey] ) = 6 && ABS ( [Roll-forward difference] ) > 0, "#260F1A", "#FFFFFF" )
```

#### Colour difference text

Text colour for the difference line.

```dax
Colour difference text =
IF ( SELECTEDVALUE ( RollForwardLine[LineKey] ) = 6 && ABS ( [Roll-forward difference] ) > 0, "#FFFFFF", "#15080E" )
```

#### Colour tooltip limit

Tooltip columns: dark for months over limit.

```dax
Colour tooltip limit =
IF ( [Tooltip limit history] > 1, "#260F1A", "#8A948E" )
```

</details>

### 14 Tooltips

Measures behind the two tooltip pages.

<details>
<summary>Show 13 measures</summary>

#### Month line

Value of one row in the month tooltip.

```dax
Month line =
SWITCH (
    SELECTEDVALUE ( MonthLine[LineKey] ),
    1, [Target],
    2, [Fell due],
    3, [Collected],
    4, [Volume effect],
    5, [Timing effect],
    6, CALCULATE ( [Receivables], REMOVEFILTERS ( DimAgeBucket ) )
)
```

#### Title month tooltip

Month tooltip header.

```dax
Title month tooltip =
FORMAT ( [Report date], "mmmm yyyy", "en-US" )
```

#### Title customer tooltip

Customer tooltip header.

```dax
Title customer tooltip =
SELECTEDVALUE ( DimCustomer[CustomerName], "Several customers" )
```

#### Tooltip month

Month the customer tooltip describes.

```dax
Tooltip month =
FORMAT ( [Report date], "mmm yyyy", "en-US" )
```

#### Tooltip owed

Customer balance at the hovered month, whatever invoice, queue or age bucket is being hovered.

```dax
Tooltip owed =
VAR D = [Report date]
RETURN
    CALCULATE (
        SUM ( FactBalanceSnapshot[Amount] ),
        REMOVEFILTERS ( FactBalanceSnapshot ),
        VALUES ( DimCustomer[CustomerCode] ),
        FactBalanceSnapshot[SnapshotDate] = D
    ) + 0
```

#### Tooltip overdue

Customer overdue balance at the hovered month.

```dax
Tooltip overdue =
VAR D = [Report date]
RETURN
    CALCULATE (
        SUM ( FactBalanceSnapshot[Amount] ),
        REMOVEFILTERS ( FactBalanceSnapshot ),
        VALUES ( DimCustomer[CustomerCode] ),
        FactBalanceSnapshot[SnapshotDate] = D,
        DimAgeBucket[BucketKey] > 1
    ) + 0
```

#### Tooltip limit used %

Customer limit use at the hovered month.

```dax
Tooltip limit used % =
DIVIDE ( [Tooltip owed], [Credit limit] )
```

#### Label tooltip owed

Tooltip text, in thousands.

```dax
Label tooltip owed =
VAR V = [Tooltip owed]
RETURN SWITCH ( TRUE (), V = 0, "$0", V < 10000, FORMAT ( V, "$#,0,.0\k" ), FORMAT ( V, "$#,0,\k" ) )
```

#### Label tooltip overdue

Tooltip text, in thousands.

```dax
Label tooltip overdue =
VAR V = [Tooltip overdue]
RETURN SWITCH ( TRUE (), V = 0, "$0", V < 10000, FORMAT ( V, "$#,0,.0\k" ), FORMAT ( V, "$#,0,\k" ) )
```

#### Tooltip limit history

Limit used at each of the 12 month ends up to the hovered month.

```dax
Tooltip limit history =
VAR D = [Report date]
VAR M = SELECTEDVALUE ( HistoryMonth[MonthEnd] )
VAR Limit = [Credit limit]
RETURN
    IF (
        M > EOMONTH ( D, -12 ) && M <= D,
        DIVIDE (
            CALCULATE (
                SUM ( FactBalanceSnapshot[Amount] ),
                REMOVEFILTERS ( FactBalanceSnapshot ),
                VALUES ( DimCustomer[CustomerCode] ),
                FactBalanceSnapshot[SnapshotDate] = M
            ) + 0,
            Limit
        )
    )
```

#### Axis max tooltip limit

Top of the tooltip axis, never below the 100% line.

```dax
Axis max tooltip limit =
1.15 * MAX ( 1, MAXX ( ALL ( HistoryMonth[MonthEnd] ), [Tooltip limit history] ) )
```

#### Tooltip first month

First month on the tooltip axis.

```dax
Tooltip first month =
FORMAT ( MAX ( EOMONTH ( [Report date], -11 ), MINX ( ALL ( HistoryMonth[MonthEnd] ), HistoryMonth[MonthEnd] ) ), "mmm yy", "en-US" )
```

#### Tooltip last month

Last month on the tooltip axis.

```dax
Tooltip last month =
FORMAT ( [Report date], "mmm yy", "en-US" )
```

</details>

### Measure index

<details>
<summary>All 296 measures, A to Z</summary>

| Measure | Folder | Format |
|---|---|---|
| Alert card, 90+ | 09 Customer page | Image URL |
| Alert card, limit | 09 Customer page | Image URL |
| Amount above limit | 07 Exposure | `$#,0` |
| As-of date | 01 Dates | `dd mmm yyyy` |
| As-of label | 11 Titles | Text |
| Attainment % | 04 Cash vs target | `0.0%` |
| Attainment last year % | 04 Cash vs target | `0.0%` |
| Attainment two years ago % | 04 Cash vs target | `0.0%` |
| Attainment YTD % | 04 Cash vs target | `0.0%` |
| Average days delinquent | 06 DSO | `0.0` |
| Average days late | 06 DSO | `0.0` |
| Average days late, all customers | 06 DSO | `0.0` |
| Axis max 90+ | 05 Stuck cash | Text |
| Axis max balance by | 07 Exposure | Text |
| Axis max balance by age | 09 Customer page | Text |
| Axis max days overdue | 05 Stuck cash | `0` |
| Axis max DSO | 06 DSO | `0` |
| Axis max forecast | 08 Forecast and queues | Text |
| Axis max invoices paid | 06 DSO | `0` |
| Axis max next 3 months | 08 Forecast and queues | Text |
| Axis max tooltip limit | 14 Tooltips | `0%` |
| Axis min DSO | 06 DSO | `0` |
| Axis min forecast | 08 Forecast and queues | Text |
| Axis min invoices paid | 06 DSO | `0` |
| Balance bridge | 03 Flows | `$#,0` |
| Balance bridge, two months | 03 Flows | `$#,0;-$#,0;$0` |
| Best possible DSO | 06 DSO | `0.0` |
| Breach grid | 07 Exposure | Text |
| Breach order | 07 Exposure | `0` |
| Cash in one DSO day | 06 DSO | `$#,0` |
| Cash released | 06 DSO | `$#,0` |
| Chase invoices | 08 Forecast and queues | `#,0` |
| Chase queue | 08 Forecast and queues | `$#,0` |
| Checks failing | 10 Method | `0` |
| Collected | 03 Flows | `$#,0` |
| Collected less target | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Collected less target, last 12 months | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Collected to due % | 04 Cash vs target | `0.0%` |
| Collected to due %, other months | 04 Cash vs target | `0.0%` |
| Collected to due %, weekend month end | 04 Cash vs target | `0.0%` |
| Collected YTD | 04 Cash vs target | `$#,0` |
| Collected, forecast period | 08 Forecast and queues | `$#,0` |
| Collection effectiveness | 04 Cash vs target | `0.0%` |
| Collection effectiveness, 12-month average | 04 Cash vs target | `0.0%` |
| Colour 90+ card | 13 Colours | Text |
| Colour 90+ card label | 13 Colours | Text |
| Colour 90+ card text | 13 Colours | Text |
| Colour 90+ card value | 13 Colours | Text |
| Colour age bucket | 13 Colours | Text |
| Colour alert card | 13 Colours | Text |
| Colour alert card text | 13 Colours | Text |
| Colour breach cell | 13 Colours | Text |
| Colour breach text | 13 Colours | Text |
| Colour days late | 13 Colours | Text |
| Colour difference | 13 Colours | Text |
| Colour difference text | 13 Colours | Text |
| Colour failures | 13 Colours | Text |
| Colour failures text | 13 Colours | Text |
| Colour limit card label | 13 Colours | Text |
| Colour limit card value | 13 Colours | Text |
| Colour limit label | 13 Colours | Text |
| Colour limit text | 13 Colours | Text |
| Colour limit used | 13 Colours | Text |
| Colour queue | 13 Colours | Text |
| Colour roll cell | 13 Colours | Text |
| Colour roll text | 13 Colours | Text |
| Colour tooltip limit | 13 Colours | Text |
| Colour variance | 13 Colours | Text |
| Concentration index | 07 Exposure | `#,0` |
| Concentration index two years ago | 07 Exposure | `#,0` |
| Credit limit | 07 Exposure | `$#,0` |
| Cumulative share | 07 Exposure | `0%` |
| Cumulative share two years ago | 07 Exposure | `0%` |
| Customer balance by age | 09 Customer page | `$#,0` |
| Customer balance line | 09 Customer page | `$#,0` |
| Customer balance over limit | 09 Customer page | `$#,0` |
| Customer lateness, F statistic | 10 Method | `0.00` |
| Customer lateness, p-value | 10 Method | `0.000` |
| Customer limit line | 09 Customer page | `$#,0` |
| Customer limit used % | 08 Forecast and queues | `0%` |
| Customer profile | 09 Customer page | Text |
| Customer since label | 09 Customer page | Text |
| Customers | 07 Exposure | `#,0` |
| Customers over limit | 07 Exposure | `#,0` |
| Customers who stopped | 06 DSO | Text |
| Customers with 90+ | 05 Stuck cash | `#,0` |
| Customers with a balance | 02 Balances | `#,0` |
| Days in last 3 months | 06 DSO | `0` |
| Days late by size, note | 10 Method | Text |
| Days late lower limit | 06 DSO | `0.0` |
| Days late plot | 06 DSO | `0.0` |
| Days late spread, all customers | 06 DSO | `0.0` |
| Days late upper limit | 06 DSO | `0.0` |
| Days late, due in Ramadan | 10 Method | `0.0` |
| Days late, due outside Ramadan | 10 Method | `0.0` |
| Days overdue, open invoice | 09 Customer page | `#,0;-#,0;–` |
| Decision 1 detail | 12 Card notes | Text |
| Decision 1 title | 12 Card notes | Text |
| Decision 2 detail | 12 Card notes | Text |
| Decision 2 title | 12 Card notes | Text |
| Decision 3 detail | 12 Card notes | Text |
| Decision 3 title | 12 Card notes | Text |
| Decision limits | 12 Card notes | Text |
| Decision target | 12 Card notes | Text |
| Decision trace | 12 Card notes | Text |
| Definition text | 10 Method | Text |
| Dormant limit | 07 Exposure | `$#,0` |
| DSO | 06 DSO | `0.0` |
| DSO from 1-90 overdue | 06 DSO | `0.0` |
| DSO from 90+ | 06 DSO | `0.0` |
| DSO last year | 06 DSO | `0.0` |
| DSO line without customers who stopped | 06 DSO | `0.0` |
| DSO two years ago | 06 DSO | `0.0` |
| DSO without customers who stopped | 06 DSO | `0.0` |
| DSO without customers who stopped, two years ago | 06 DSO | `0.0` |
| Expected cash | 08 Forecast and queues | `$#,0` |
| Failures | 10 Method | `0` |
| Fell due | 03 Flows | `$#,0` |
| Fell due, all other customers | 04 Cash vs target | `$#,0` |
| Fell due, customers who stopped | 04 Cash vs target | `$#,0` |
| Fell due, last 12 months | 04 Cash vs target | `$#,0` |
| Finding text | 10 Method | Text |
| Forecast error % | 08 Forecast and queues | `0.0%` |
| Forecast, one month ahead | 08 Forecast and queues | `$#,0` |
| Forecast, open month | 08 Forecast and queues | `$#,0` |
| Gap bridge last year | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Gap bridge YTD | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Half-year point | 06 DSO | `0` |
| Invoiced | 03 Flows | `$#,0` |
| Invoices 90+ | 05 Stuck cash | `#,0` |
| Invoices paid | 06 DSO | `#,0` |
| Invoices still unpaid % | 05 Stuck cash | `0.0%` |
| Label 90+ latest | 11 Titles | Text |
| Label balance and overdue | 12 Card notes | Text |
| Label balance by age | 09 Customer page | Text |
| Label cash released | 11 Titles | Text |
| Label chase queue | 12 Card notes | Text |
| Label concentration index | 12 Card notes | Text |
| Label customer 90+ | 09 Customer page | Text |
| Label customer overdue | 09 Customer page | Text |
| Label customer owed | 09 Customer page | Text |
| Label customers over limit | 12 Card notes | Text |
| Label dormant limit | 12 Card notes | Text |
| Label expected cash | 12 Card notes | Text |
| Label forecast, open month | 12 Card notes | Text |
| Label last bank payment | 11 Titles | Text |
| Label last invoice | 11 Titles | Text |
| Label last payment | 11 Titles | Text |
| Label roll share | 11 Titles | Text |
| Label target next month | 12 Card notes | Text |
| Label tooltip overdue | 14 Tooltips | Text |
| Label tooltip owed | 14 Tooltips | Text |
| Label trace queue | 12 Card notes | Text |
| Last invoice month, customers who stopped | 06 DSO | `mmm yy` |
| Last invoice to customers who stopped | 06 DSO | `d mmm yyyy` |
| Later invoices paid | 05 Stuck cash | `#,0` |
| Latest bank payment, days overdue | 05 Stuck cash | `0` |
| Latest payment, days overdue | 05 Stuck cash | `0` |
| Ledger receivables | 10 Method | `#,0` |
| Limit bar | 08 Forecast and queues | Image URL |
| Limit used % | 07 Exposure | `0%` |
| Limit used % without 90+ | 09 Customer page | `0.0%` |
| Limit used %, active customers | 07 Exposure | `0.0%` |
| Month line | 14 Tooltips | `#,0;−#,0;0` |
| Months in breach window | 07 Exposure | `0` |
| Months over limit | 07 Exposure | `0` |
| Next step | 08 Forecast and queues | Text |
| Not due | 02 Balances | `$#,0` |
| Note 90+ | 12 Card notes | Text |
| Note 90+ share | 12 Card notes | Text |
| Note Amount above limit | 12 Card notes | Text |
| Note Attainment | 12 Card notes | Text |
| Note Attainment history | 12 Card notes | Text |
| Note Best possible DSO | 12 Card notes | Text |
| Note Breach grid | 12 Card notes | Text |
| Note Cash released | 12 Card notes | Text |
| Note Chase | 12 Card notes | Text |
| Note Collected | 12 Card notes | Text |
| Note Concentration | 12 Card notes | Text |
| Note Concentration curve | 12 Card notes | Text |
| Note Customer 90+ | 12 Card notes | Text |
| Note Customer breaches | 12 Card notes | Text |
| Note Customer days late | 12 Card notes | Text |
| Note Customer limit | 12 Card notes | Text |
| Note Customer open invoices | 12 Card notes | Text |
| Note Customer overdue | 12 Card notes | Text |
| Note Customer owed | 12 Card notes | Text |
| Note Customer payments | 12 Card notes | Text |
| Note Customers affected | 12 Card notes | Text |
| Note Data checks | 12 Card notes | Text |
| Note Days delinquent | 12 Card notes | Text |
| Note days late | 12 Card notes | Text |
| Note Dormant limit | 12 Card notes | Text |
| Note DSO | 12 Card notes | Text |
| Note DSO day | 12 Card notes | Text |
| Note DSO lines | 12 Card notes | Text |
| Note DSO parts | 12 Card notes | Text |
| Note DSO two years | 12 Card notes | Text |
| Note Effectiveness | 12 Card notes | Text |
| Note Expected cash | 12 Card notes | Text |
| Note Fell due | 12 Card notes | Text |
| Note Forecast chart | 12 Card notes | Text |
| Note Forecast error | 12 Card notes | Text |
| Note Limit bars | 12 Card notes | Text |
| Note Limit used | 12 Card notes | Text |
| Note Over limit | 12 Card notes | Text |
| Note Overdue | 12 Card notes | Text |
| Note Pipeline | 12 Card notes | Text |
| Note Receipts after day 79 | 12 Card notes | Text |
| Note Receivables | 12 Card notes | Text |
| Note release from days | 12 Card notes | Text |
| Note release from trace queue | 12 Card notes | Text |
| Note Roll-forward | 12 Card notes | Text |
| Note Suspense | 12 Card notes | Text |
| Note Target basis | 12 Card notes | Text |
| Note Target next month | 12 Card notes | Text |
| Note Terms | 12 Card notes | Text |
| Note Timing | 12 Card notes | Text |
| Note Top 5 | 12 Card notes | Text |
| Note Trace | 12 Card notes | Text |
| Note Trace age | 12 Card notes | Text |
| Note Volume | 12 Card notes | Text |
| Note Weekend | 12 Card notes | Text |
| Note Worklist | 12 Card notes | Text |
| Oldest 90+ due date | 09 Customer page | `mmm yyyy` |
| Open invoices | 02 Balances | `#,0` |
| Opening receivables | 02 Balances | `$#,0` |
| Overdue | 02 Balances | `$#,0` |
| Overdue % | 02 Balances | `0.0%` |
| Overdue % last year | 02 Balances | `0.0%` |
| Overdue 1-30 | 02 Balances | `$#,0` |
| Overdue 31-60 | 02 Balances | `$#,0` |
| Overdue 31-90 | 02 Balances | `$#,0` |
| Overdue 61-90 | 02 Balances | `$#,0` |
| Overdue 90+ | 02 Balances | `$#,0` |
| Overdue 90+ % | 02 Balances | `0.0%` |
| Overdue 90+ change % | 02 Balances | `+0%;-0%;0%` |
| Paid invoice, days late | 09 Customer page | `0` |
| Paid invoice, numbers | 09 Customer page | Text |
| Period start | 01 Dates | `dd mmm yyyy` |
| Receipts after day 79 | 05 Stuck cash | `#,0` |
| Receipts to date | 05 Stuck cash | `#,0` |
| Receivables | 02 Balances | `$#,0` |
| Receivables change % | 02 Balances | `+0.0%;-0.0%;0.0%` |
| Receivables last year | 02 Balances | `$#,0` |
| Report date | 01 Dates | `dd mmm yyyy` |
| Roll share | 05 Stuck cash | `0%` |
| Roll-forward closing | 10 Method | `#,0` |
| Roll-forward difference | 10 Method | `#,0` |
| Roll-forward line | 10 Method | `#,0` |
| Rows tested | 10 Method | `#,0` |
| Sales, last 3 months | 06 DSO | `$#,0` |
| Sales-weighted terms | 06 DSO | `0.0` |
| Sales-weighted terms two years ago | 06 DSO | `0.0` |
| Share of all receivables | 09 Customer page | `0.0%` |
| Suspense cleared, last 12 months | 05 Stuck cash | `$#,0` |
| Suspense receipts, last 12 months | 05 Stuck cash | `#,0` |
| Target | 03 Flows | `$#,0` |
| Target error % | 08 Forecast and queues | `0.0%` |
| Target next month | 08 Forecast and queues | `$#,0` |
| Target next year | 04 Cash vs target | `$#,0` |
| Target YTD | 04 Cash vs target | `$#,0` |
| Target, forecast period | 08 Forecast and queues | `$#,0` |
| Target, next 3 months | 08 Forecast and queues | `$#,0` |
| Timing effect | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Timing effect YTD | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Title Balance by | 11 Titles | Text |
| Title Breach grid | 11 Titles | Text |
| Title bridge | 11 Titles | Text |
| Title Cash vs target | 11 Titles | Text |
| Title Customer | 11 Titles | Text |
| Title customer tooltip | 14 Tooltips | Text |
| Title DSO | 11 Titles | Text |
| Title DSO lines | 11 Titles | Text |
| Title Exposure | 11 Titles | Text |
| Title gap last year | 11 Titles | Text |
| Title gap YTD | 11 Titles | Text |
| Title Method | 11 Titles | Text |
| Title month tooltip | 14 Tooltips | Text |
| Title Outlook | 11 Titles | Text |
| Title Position | 11 Titles | Text |
| Title Stuck cash | 11 Titles | Text |
| Tooltip first month | 14 Tooltips | Text |
| Tooltip last month | 14 Tooltips | Text |
| Tooltip limit history | 14 Tooltips | `0%` |
| Tooltip limit used % | 14 Tooltips | `0%` |
| Tooltip month | 14 Tooltips | Text |
| Tooltip overdue | 14 Tooltips | `$#,0` |
| Tooltip owed | 14 Tooltips | `$#,0` |
| Top 5 share | 07 Exposure | `0.0%` |
| Top 5 share two years ago | 07 Exposure | `0.0%` |
| Trace customers | 05 Stuck cash | `#,0` |
| Trace invoices | 05 Stuck cash | `#,0` |
| Trace queue | 05 Stuck cash | `$#,0` |
| Volume effect | 04 Cash vs target | `$#,0;-$#,0;$0` |
| Volume effect YTD | 04 Cash vs target | `$#,0;-$#,0;$0` |

</details>

## Row-Level Security

No role is defined in this model, so every reader sees all customers. The data is synthetic. A live version would need roles, for example by country or segment, before being shared.

## Design Notes

- **One as-of date drives everything.** `As-of date` reads the disconnected `AsOf` table, and `Report date` caps any axis date at it. No measure uses `TODAY`, so a past month always shows the same figures.
- **Balances are looked up, never added.** `FactBalanceSnapshot` holds month-end balances. `Receivables` removes the date filter and reads a single snapshot date, so a quarter or a year shows its closing balance.
- **The balance is proved a second way.** `Ledger receivables` is all invoices less all receipts and does not touch the snapshot. The sixth data check compares the two at every month end.
- **The gap to target is split by cause.** `Volume effect` is cash that fell due less target. `Timing effect` is cash collected less cash that fell due. Together they equal the gap.
- **DSO uses the last three calendar months of sales.** `Sales, last 3 months` stays blank before March 2024, because the 2023 rows hold only invoices that were still unpaid.
- **Slow payers are not missed.** `Average days late` leaves out the latest four months of invoices. Including them would count only the ones paid quickly.
- **Lateness is tested, not just ranked.** Visual 4.3 marks a customer only when their average is more than three standard errors from the book average, and `Customer lateness, F statistic` tests whether customers differ at all.
- **The forecast uses only what was known at the time.** `PaymentCurve` is rebuilt for each month end from invoices already mature on that date, so `Forecast error %` is a fair test and not hindsight.
- **Titles and axis limits are measures.** Page titles, chart subtitles, reference lines and axis ends change with the data and the slicers.
- **Dates are formatted with a fixed locale.** `FORMAT` calls for month names pass `"en-US"`, so labels do not change with the reader's regional settings.

### Known limits

- The 46-day queue rule in `FactBalanceSnapshot[Queue]` and the 79-day rule in `Receipts after day 79`, which the Position and Stuck Cash titles also rely on, are fixed numbers. They match this data and need review if the data changes.
- The reading that 90+ balances are unmatched cash, not bad debt, is inferred from payment patterns. The suspense ledger is not in the data.
- Credit limits have no history, so past months are compared with today's limit.
- There is no dispute or credit note field, and no sales budget.

## Refresh Behavior

| Table | Refresh |
|---|---|
| `DimCustomer`, `DimDate`, `FactInvoices`, `FactReceipts`, `FactCollectionTarget` | Import. Reloaded in full from the workbook. Incremental refresh is not set up |
| `FactBalanceSnapshot`, `PaymentCurve`, `AsOf`, `HistoryMonth`, `OverdueDay`, `CustomerRank` | Calculated from the imported tables. Rebuilt at every refresh |
| All other calculated tables | Fixed lists written in DAX. They change only when the formula is edited |

Scheduled refresh in the Power BI service needs a gateway if the workbook stays on a local drive.

## Credits

Dataset: DD-ARC-001, by Data Dare. Synthetic data; the customers and amounts do not describe real companies.
