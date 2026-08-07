#  Superstore Sales & Scenario Analytics Dashboard

An end-to-end Power BI analytics solution featuring a normalized Star Schema data model, custom DAX measures, and an interactive **What-If Scenario Simulator** designed to identify profit leakage and quantify the impact of discounting strategies.

---

##  Executive Summary
* **Total Revenue:** $2.30M
* **Total Net Profit:** $286.40K (12.47% Profit Margin)
* **Key Finding:** Uncontrolled discounting on sub-categories like **Tables** and **Bookcases** severely impacts profitability. 
* **Scenario Output:** Capping sales discounts at **15%** recovers **+$303.35K** in net profit.

---

##  Project Dashboards

### 1. Executive Summary & What-If Scenario Analysis
![Executive Summary](screenshots/02_executive_dashboard.png)

### 2. Revenue Trends & Regional Analysis
![Revenue Trends](screenshots/03_executive_dashboard.png)

### 3. Data Warehouse Architecture (Star Schema)
![Star Schema Data Model](screenshots/01_star_schema_model.png)

---

##  Data Architecture & Modeling

The raw Superstore dataset was transformed in Power Query and restructured into a normalized **Star Schema** to optimize query performance and reporting scalability:

* **Fact Table:** `FactSales` (Order IDs, Sales, Profit, Quantity, Discount, Foreign Keys)
* **Dimension Tables:** `DimCustomer`, `DimProduct`, `DimLocation`, `DimDate`
* **Relationships:** 1 -> * single-direction filtering centered on `FactSales`

---

##  Dynamic DAX Scenario Simulation

Custom DAX measure designed to dynamically calculate recovered revenue under variable discount caps:

```dax
Simulated Profit = 
VAR SelectedCap = [Discount Cap Parameter Value]
RETURN
SUMX(
    FactSales,
    VAR OrigDiscount = FactSales[Discount]
    VAR EffectiveDiscount = MIN(OrigDiscount, SelectedCap)
    VAR OrigSales = FactSales[Sales]
    VAR AdjustedSales = IF(OrigDiscount < 1, OrigSales * (1 - EffectiveDiscount) / (1 - OrigDiscount), OrigSales)
    RETURN FactSales[Profit] + (AdjustedSales - OrigSales)
)

---

##  Repository Structure

```text
superstore-powerbi-dashboard/
├── Data/	                         # Source raw data
    └── Superstore_dataset.xlsx         
├── pbix/                               # Interactive Power BI report
    └──Superstore_Analytics.pbix        
├── screenshots/                        # Project visual assets
│   ├── 01_star_schema_model.png
│   ├── 02_executive_dashboard.png
│   └── 03_executive_dashboard.png
└── README.md                           # Documentation