<div align="center">

# 🏦 HDFC Bank — Banking Performance Dashboard
### *A 3-Page Interactive Power BI Report for Deposits vs Targets, Loan Portfolio & Branch Performance*

[![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Pages](https://img.shields.io/badge/Report%20Pages-3-2E7D32?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![Model](https://img.shields.io/badge/Model-Star%20Schema%20(7%20Tables)-14238C?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Custom%20Measures-FF6F00?style=for-the-badge&logo=powerbi&logoColor=white)](https://learn.microsoft.com/dax/)
[![Branches](https://img.shields.io/badge/Branches-500-C62828?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)

<br/>

> *"A bank runs on trust and numbers — this dashboard keeps both in plain sight."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🗂️ Data Model](#️-data-model)
- [🔄 Dashboard Workflow](#-dashboard-workflow)
- [🧾 Page-by-Page Explanation](#-page-by-page-explanation)
- [🖥️ Dashboard Screenshots](#️-dashboard-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [⚠️ Known Issues](#️-known-issues)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)
- [🎥 Explanation Video](#-explanation-video)

---

## 📌 Overview

**HDFC Bank — Banking Performance Dashboard** is a Power BI project that turns branch-level banking data into a clean, interactive 3-page report. It answers the questions a regional or branch manager asks every month: *Are we hitting our deposit targets? How healthy is our loan book? Which branches and regions perform best?*

The report has **three pages**, each with KPI cards, slicers, charts, a map, a drill-down table and a **Key Insights** panel:

- **Deposits vs Targets** — total deposits, target, achievement %, YoY growth, monthly actual vs target, product mix
- **Loan Portfolio** — loan book, active loans, EMI collection, NPA %, loan products, loan status and geography
- **Branch Performance** — branch count, transactions, average transaction value, best branch, branch-type comparison

> 📅 **Data as on:** 30 Apr 2025  ·  📆 **Period covered:** FY 2023 – FY 2024-25

This project is designed to:
- Compare **actual deposits against targets** month by month
- Track **YoY deposit growth** and the **deposit mix** (Savings, Current, Fixed Deposit, Salary)
- Monitor the **loan book, EMI collection and NPA %** across products and regions
- Rank **branches, zones and regions** by deposits, loans, transactions and target achievement
- Show **geographic patterns** with map visuals and colour bands (NPA band, deposit band)
- Let users **slice every page** by Financial Year, Quarter, Month, Region, Zone, City, Branch, Branch Type and Product

---

## 🎯 Problem Statement

> **Objective:** Build a multi-page Power BI dashboard that gives bank management an instant, filterable view of deposit mobilisation, loan health and branch productivity — without opening the raw data.

| 📂 Category | 🧩 Page | 🔍 Description |
|-------------|---------|----------------|
| Deposit Mobilisation | Deposits vs Targets | Total deposits, target, achievement %, YoY growth, product split |
| Credit Health | Loan Portfolio | Loan book, active loans, EMI collection, NPA %, loan status |
| Branch Productivity | Branch Performance | Branches, transactions, avg transaction value, best branch, branch types |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📑 **3 Report Pages** | Deposits, Loans and Branches — one business area per page |
| 🧭 **Sidebar Menu** | Left-side menu with icons; the current page is highlighted in red |
| 🔢 **12 KPI Cards** | e.g. **₹715 Cr** deposits, **110.2%** achievement, **₹12,391 Cr** loan book, **2.60%** NPA, **500** branches |
| 🏆 **Best Branch Card** | Dynamic text card showing the top branch, its zone and target achievement |
| 🎛️ **Dropdown Slicers** | Financial Year, Quarter, Month, Region, Zone, City, Branch, Branch Type, Product |
| 🔽 **Drill-Down Visuals** | Year → Quarter → Month (→ Day) trends and Region → Zone → City → Branch hierarchies |
| 🗺️ **Map Visuals** | City/State bubbles coloured by **NPA band** and **deposit band** |
| 📊 **Varied Charts** | Clustered column, bar, line, donut, treemap and map visuals |
| 🧮 **Detail Tables & Matrices** | Branch-wise deposit table, loan matrix and branch scorecard with totals |
| 💡 **Key Insights Panel** | Short written insights on every page |
| 🎨 **Branded Theme** | Deep-blue HDFC-style theme with red highlights, logo and building banner |

---

## 🏗️ Project Structure

```
📦 hdfc-bank-dashboard/
│
├── 📄 HDFC_Bank_Dashboard.pbix          ← Main Power BI report (entry point)
│
├── 🖼️ images/
│   ├── page1_deposits_vs_targets.png    ← Screenshot – Page 1
│   ├── page2_loan_portfolio.png         ← Screenshot – Page 2
│   └── page3_branch_performance.png     ← Screenshot – Page 3
│
└── 📄 README.md                         ← Project documentation
```

**Pages inside `HDFC_Bank_Dashboard.pbix`:**

```
📄 Page 1 : Deposits vs Targets   ← Deposit KPIs, actual vs target, trend, product mix, branch table
📄 Page 2 : Loan Portfolio        ← Loan KPIs, product treemap, EMI trend, loan status, loan matrix
📄 Page 3 : Branch Performance    ← Branch KPIs, best branch, transactions, branch-type comparison
```

---

## 🗂️ Data Model

The report uses a **star schema** with 4 dimension tables, 2 fact tables and a branch-target table. Most DAX measures are stored in the `DimDate` table.

```
                    ┌──────────────┐
                    │   DimDate    │  ← also holds the DAX measures
                    └──────┬───────┘
                           │
┌──────────────┐    ┌──────┴───────────────────┐    ┌──────────────┐
│  DimBranch   │────│        FACT TABLES       │────│  DimProduct  │
└──────┬───────┘    │  FactTransactions        │    └──────────────┘
       │            │  FactLoanRepayments      │
       │            └──────┬───────────────────┘
       │                   │
┌──────┴───────────────┐   │   ┌──────────────┐
│ BranchDepositTargets │   └───│  DimAccount  │
└──────────────────────┘       └──────────────┘
```

| Table | Type | Key Fields Used |
|-------|------|-----------------|
| `DimDate` | Dimension | `FinancialYear`, `FYQuarter`, `MonthLabel`, `MonthYear` |
| `DimBranch` | Dimension | `BranchName`, `Region`, `Zone`, `City`, `State`, `Branch Type`, `NPA Band`, `Deposit Band` |
| `DimProduct` | Dimension | `ProductName` (deposit & loan products) |
| `DimAccount` | Dimension | Customer account details |
| `FactTransactions` | Fact | `TransactionID`, `TransactionType` (ATM, UPI, Deposit, NEFT, Withdrawal …) |
| `FactLoanRepayments` | Fact | `LoanStatus` (Current, Delayed, Closed, NPA) |
| `BranchDepositTargets` | Target Table | `DepositTarget`, `TOTAL BRANCHES` |

**Main DAX measures:**

| Area | Measures |
|------|----------|
| 💰 Deposits | `Total Deposits`, `Deposit Target`, `Achievement %`, `YoY Growth %` |
| 🏠 Loans | `Loan Book (Cr)`, `Loan Book Card`, `Active Loans`, `EMI Collection (Cr)`, `Outstanding (Cr)`, `NPA %` |
| 🏢 Branches | `TOTAL BRANCHES`, `Total Transactions`, `Avg Transaction Value`, `Best Branch Ach Text` |

---

## 🔄 Dashboard Workflow

```
Load Banking Data (Branches, Products, Accounts, Transactions, Loans, Targets)
      │
      ▼
┌──────────────────────────────┐
│   Power Query                │  ← Clean, shape and type the tables
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Star Schema Data Model     │  ← Dim tables + Fact tables + Targets
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   DAX Measures               │  ← Deposits, Achievement %, YoY, Loan Book, NPA %, Transactions
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Slicers & Hierarchies      │  ← FY / Quarter / Month, Region > Zone > City > Branch
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   3 Report Pages             │  ← KPI cards, charts, maps, drill-down tables, insights
└─────────────┬────────────────┘
              │
              ▼
     Banking Insights Ready ✅
```

---

## 🧾 Page-by-Page Explanation

### 💰 Page 1 — `Deposits vs Targets`

**Slicers:** FinancialYear · Quarter · Month · Region · Zone · Branch · Product Type

#### 🔢 KPI Cards

| Card | Value | Meaning |
|------|-------|---------|
| **Total Deposits** | 715.00 (₹ Cr) | Total deposits collected |
| **Sum of DepositTarget** | 493bn | Raw sum of the target column |
| **Achievement %** | 110.2% | Actual deposits ÷ target |
| **YoY Growth %** | 49.0% | Growth over the previous year |

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Actual Deposits vs Target (Monthly)** | Clustered Column | `MonthLabel`, `Total Deposits`, `Deposit Target` | Actual deposits beat the target in most months |
| **Deposit Trend** | Line Chart (drill-down) | `FinancialYear` → `FYQuarter` → `MonthLabel`, `Total Deposits` | Monthly deposits move between ₹18–22 Cr; peak in Mar 24 |
| **Deposits by Product Type** | Donut Chart | `ProductName`, `Total Deposits` | Current, Fixed Deposit, Savings and Salary are close to equal |
| **Geographic Deposit Distribution (₹ Cr)** | Map | `City`, `Total Deposits` | Deposits across Delhi, Ahmedabad, Mumbai, Pune, Hyderabad, Bengaluru, Chennai |
| **Branch Deposit Table** | Table | `Region`, `Zone`, `City`, `BranchName`, `Total Deposits`, `Deposit Target`, `Achievement %`, `YoY Growth %` | Branch-wise target tracking (e.g. HDFC Branch 147 at 155.8%) |

---

### 🏠 Page 2 — `Loan Portfolio`

**Slicers:** FinancialYear · Quarter · Region · Zone · Branch · Loan Product

#### 🔢 KPI Cards

| Card | Value | Meaning |
|------|-------|---------|
| **Total Loan Book** | ₹12,391 Cr | Total value of loans given |
| **Active Loans** | 39K | Loans currently running |
| **EMI Collection (Cr)** | 126.62 | EMI amount collected |
| **NPA %** | 2.60% | Share of non-performing loans |

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Loan Portfolio by Product (₹ Cr)** | Treemap | `ProductName`, `Loan Book (Cr)` | Business Loan (2,513) is the largest, all five products are close |
| **Outstanding Loan Amount by Product (₹ Cr)** | Bar Chart | `ProductName`, `Outstanding (Cr)` | Outstanding amount per loan type |
| **EMI Collection Trend** | Line Chart (drill-down) | `FinancialYear` → `FYQuarter`, `EMI Collection (Cr)` | Peaks in Qtr 2–3, drops in Qtr 4 |
| **Loan Exposure by Geography (₹ Cr)** | Map | `State`, `Loan Book (Cr)`, `NPA Band` | States coloured by NPA band (Below 1% → Above 3%) |
| **Loan Status Distribution** | Donut Chart | `LoanStatus`, `Loan Book (Cr)` | Most loans are **Current**; small Delayed, Closed and NPA slices |
| **Loan Portfolio Matrix** | Matrix (drill-down) | `Region` → `Zone` → `BranchName`, Loan Book, EMI, Outstanding, NPA % | West has the biggest book (₹5,917.82 Cr) and the highest NPA (3.02%) |

---

### 🏢 Page 3 — `Branch Performance`

**Slicers:** FinancialYear · Quarter · Region · Zone · City · Branch Type

#### 🔢 KPI Cards

| Card | Value | Meaning |
|------|-------|---------|
| **Total Branches** | 500 | Branches in the network |
| **Total Transactions** | 166K | Transactions in the selected period |
| **Avg Transaction Value** | 250.15K | Average value per transaction |
| **Best Performing Branch** | Connaught Place Branch, New Delhi Zone | Top branch with its target achievement |

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Branch Network Performance (₹ Cr)** | Map | `State`, `Total Deposits`, `Deposit Band` | States coloured by deposit band (Below 90 → Above 150) |
| **Revenue by Branch Hierarchy** | Bar Chart (drill-down) | `Region` → `Zone` → `City` → `BranchName`, `Total Deposits` | West leads by far (₹113.62 Cr) |
| **Transactions Trend** | Line Chart | `MonthYear`, `Total Transactions` | Steady ~14K transactions a month, dip in Feb 2025 |
| **Transaction Type Distribution** | Donut Chart | `TransactionType`, Count of `TransactionID` | ATM, UPI, Deposit, NEFT and Withdrawal split |
| **Branch Type Performance (₹ Cr)** | Clustered Column (log scale) | `Branch Type`, `Total Deposits`, `Loan Book (Cr)` | Rural, Corporate, Metro, Semi Urban and Retail compared |
| **Branch Performance Scorecard** | Matrix (drill-down) | `Region` → `Zone` → `BranchName`, Deposit, Loan, Transactions, Target Achievement % | Overall achievement 109.4% for FY 2024-25 |

---

## 🖥️ Dashboard Screenshots

<div align="center">

### 💰 Page 1 — Deposits vs Targets
<img width="1327" height="741" alt="page 1 Deposits vs Targets" src="https://github.com/user-attachments/assets/e0c22d32-d96e-4ef5-8f98-bdce296e06d4" />

*Deposit KPIs, monthly actual vs target, deposit trend, product mix, map and branch table*

<br/>

### 🏠 Page 2 — Loan Portfolio
<img width="1321" height="745" alt="page 2 Loan Portfolio" src="https://github.com/user-attachments/assets/4a292ecf-9f9c-42f9-ad74-fda8e89c6a77" />


*Loan KPIs, product treemap, outstanding amount, EMI trend, NPA map, loan status and loan matrix*

<br/>

### 🏢 Page 3 — Branch Performance
<img width="1321" height="741" alt="page 3 Branch Performance" src="https://github.com/user-attachments/assets/51c9dea0-c300-4f95-9096-ad3cd0190893" />


*Branch KPIs, best branch, deposit band map, transactions trend, branch types and scorecard*

</div>

```
Sample Output — Loan Portfolio Matrix (FY 2024-25)
+----------+----------------+---------------+--------+
| Region   | Loan Book (Cr) | EMI Coll (Cr) | NPA %  |
+----------+----------------+---------------+--------+
| North    |      1,676.65  |       17.21   | 0.73%  |
| Central  |      1,663.72  |       17.23   | 1.61%  |
| West     |      5,917.82  |       60.37   | 3.02%  |
+----------+----------------+---------------+--------+
| Total    |     12,390.93  |      126.62   | 2.60%  |
+----------+----------------+---------------+--------+

Sample Output — Deposits by Region (FY 2024-25)
+----------+-------------------+
| Region   | Total Deposits    |
+----------+-------------------+
| West     |     ₹113.62 Cr    |
| North    |      ₹31.97 Cr    |
| South    |      ₹31.68 Cr    |
| Central  |      ₹31.12 Cr    |
| East     |      ₹28.72 Cr    |
+----------+-------------------+
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 📊 **Microsoft Power BI Desktop** | Latest | Building the 3-page report |
| 🔧 **Power Query** | Built-in | Loading, cleaning and shaping the banking tables |
| 🗂️ **Star Schema Modelling** | Built-in | Dimension, fact and target tables with relationships |
| 📐 **DAX** | Built-in | Achievement %, YoY Growth %, NPA %, Avg Transaction Value, best-branch text |
| 🔽 **Hierarchies & Drill-Down** | Built-in | Year > Quarter > Month and Region > Zone > City > Branch |
| 🗺️ **Map Visual (Bing Maps)** | Built-in | City / State bubbles with colour bands |
| 🎛️ **Visuals** | Built-in | Card, Slicer, Column, Bar, Line, Donut, Treemap, Map, Table, Matrix |
| 🎨 **Custom Theme & Icons** | — | Blue/red banking theme, icons, logo and building banner |

---

## 📈 Results & Insights

After opening the dashboard, the following insights are visible:

- 💰 **Deposits** — Total deposits of **₹715 Cr** against a target of **₹648.96 Cr**, giving **110.2%** achievement and **49.0%** YoY growth
- 🏦 **Deposit Mix** — Savings, Current, Fixed Deposit and Salary accounts are almost evenly split; Savings has the highest share (**25.27%**)
- 🏠 **Loan Book** — Loan book of **₹12,391 Cr** with **39K** active loans and **₹126.62 Cr** EMI collection (FY 2024-25)
- ⚠️ **Credit Risk** — Overall NPA is **2.60%**; **West** has the biggest loan book and the highest NPA (**3.02%**), North the lowest (**0.73%**)
- 🌍 **Top Region** — **West** leads deposits with **₹113.62 Cr**, more than three times any other region
- 🏢 **Branch Network** — **500** branches handled **166K** transactions with an average value of **₹250.15K**
- 🏆 **Best Branch** — **Connaught Place Branch (New Delhi Zone)** is the top performer
- 📱 **Digital Banking** — **UPI** is the most-used transaction type (**35.6%** of transactions, as per Key Insights)

---

## ⚠️ Known Issues

| Issue | Detail |
|-------|--------|
| 📥 **Power BI Desktop needed** | The `.pbix` file opens only in Power BI Desktop (Windows) |
| 🧪 **Practice dataset** | The data is a sample banking dataset made for learning — it is **not** official HDFC Bank data |
| 🧭 **Sidebar is visual only** | The left menu highlights the current page, but page switching is done with the page tabs (no navigation buttons linked yet) |
| 🎯 **Target card mismatch** | The *Sum of DepositTarget* card shows **493bn** (raw column), while the table uses the `Deposit Target` measure (**₹648.96 Cr**) |
| 💡 **Static insight text** | Key Insights are typed text, so they do **not** update with slicers, and a few differ from the visuals (e.g. achievement 109.4% vs 110.2% card; best branch 128.40% vs 242.1% card; Home Loan "highest" while the treemap shows Business Loan) |
| 🏷️ **Field / title names** | Region slicer is labelled *"Region 5"*; *"Revenue by Branch Hierarchy"* actually shows Total Deposits |
| 🧮 **Scorecard total row** | The total row in the Branch Scorecard shows text values (*North Zone 1*, *HDFC Branch 1*) instead of blanks |
| 📐 **Measures in DimDate** | DAX measures live inside `DimDate` instead of a separate Measure Table |
| 🔍 **Rounded KPIs** | Cards show shortened values (e.g. **39K**, **166K**) — exact totals are visible only in the tables |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🧩 **Full Banking View** | Covers deposits, loans and branches in one report |
| 🔽 **Drill-Down Analysis** | Go from Region down to a single branch, and from Year down to Month or Day |
| 🎛️ **Fully Interactive** | 6–7 slicers per page update every visual instantly |
| 🗺️ **Risk on the Map** | NPA and deposit colour bands show problem areas at a glance |
| 🎯 **Target Tracking** | Achievement % at branch level makes accountability clear |
| 🎨 **Professional Design** | Consistent banking theme, icons, sidebar menu and insight panels |
| 🧪 **Extensible** | Easy to add customer segments, CASA ratio, forecasting or a live core-banking source |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> ℹ️ *HDFC Bank name and logo are used only for a learning/portfolio project. This project is not affiliated with or endorsed by HDFC Bank.*

---

## 👤 Author

<div align="center">

### Priya Vadsak

[![GitHub](https://img.shields.io/badge/GitHub-23se02ml213--design-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/23se02ml213-design)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priya-vadsak-4347294300/)

> *"Every rupee tells a story — a good dashboard helps you read it."*

**🎓 Role:** Power BI Learner \
**📍 Location:** India \
**🛠️ Skills:** Power BI, DAX, Data Modelling, Data Analysis, Python

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference for visuals and reports
- 📐 [DAX Guide](https://dax.guide/) — Reference for DAX functions
- 🧠 [GeeksForGeeks](https://www.geeksforgeeks.org/) — Concept explanations
- 🔍 [W3Schools](https://www.w3schools.com/) — Beginner reference
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

## 🎥 Explanation Video

A complete walkthrough of this dashboard — data model, pages, slicers and insights — is available here:


🔗 **Link:** https://drive.google.com/file/d/1q-6iN7z_vdkvhmargqZsTqL4tc-B2owM/view?usp=sharing

---

<div align="center">

*Made with ❤️ and ☕ — Last updated: November 2026*

</div>
