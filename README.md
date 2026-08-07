#  Superstore Sales & Scenario Analytics Dashboard

An end-to-end Power BI analytics solution featuring a normalized Star Schema data model, custom DAX measures, and an interactive **What-If Scenario Simulator** designed to identify profit leakage and quantify the impact of discounting strategies.

---

##  Executive Summary
* **Total Revenue:** $2.30M
* **Total Net Profit:** $286.40K (12.47% Profit Margin)
* **Key Finding:** Uncontrolled discounting on sub-categories like **Tables** and **Bookcases** severely impacts profitability. 
* **Scenario Output:** Capping sales discounts at **15%** recovers **+$303.35K** in net profit.

---

## Detailed Business Analysis & Strategic Recommendations

### 1. Root Cause Analysis: Profit Leakage via Uncontrolled Discounting
While overall company revenue reached **$2.30M**, net profit margins remain compressed at **12.47%** ($286.40K) due to aggressive pricing strategies in specific sub-categories:

* **Severe Margin Erosion:** The **Tables** (-$17.7K net profit) and **Bookcases** (-$3.47K net profit) sub-categories are heavily loss-making. 
* **The Discount Fallacy:** Data reveals that discounting above **20%** on furniture items fails to generate sufficient volume to offset margin degradation. In many instances, items are being sold below cost of goods sold (COGS) and shipping overhead.
* **Top Profit Drivers:** Conversely, **Copiers** ($55.6K profit), **Phones** ($44.5K profit), and **Accessories** ($41.9K profit) maintain healthy margins due to lower price sensitivity and controlled promotional strategies.

### 2. Regional Performance & Seasonal Dynamics
* **Geographic Imbalance:** The **West** ($108.4K profit) and **East** ($91.5K profit) regions generate **69.8%** of total company profits. The **Central** region lags significantly ($39.7K profit) despite reasonable top-line sales, directly tied to higher average discount rates per order.
* **Q4 Demand Spikes:** Multi-year trend analysis highlights a strong revenue concentration in **November** and **December**, driven by annual corporate budget clear-outs and holiday promotional pushes. **Q1 (Jan–Feb)** experiences predictable cyclical troughs.

### 3. Strategic Recommendations & Financial Impact
1. **Implement a Strict Discount Cap (15%):**
   * **Action:** Restrict regional sales reps from applying discretionary discounts above **15%** on Furniture and Office Supplies without managerial sign-off.
   * **Quantified Impact:** As demonstrated by the custom DAX What-If Simulation, capping discounts at 15% recovers **+$303.35K in net profit**, effectively doubling the organization's current bottom-line earnings without sacrificing market share.
2. **Re-evaluate Sub-Category Product Mix:**
   * **Action:** Renegotiate supplier terms or eliminate low-margin SKUs within the **Tables** and **Bookcases** lines. Reallocate marketing budget toward high-margin technology categories (**Copiers**, **Phones**).
3. **Central Region Pricing Overhaul:**
   * **Action:** Audit Central region account management practices to realign discounting protocols with the higher-performing West and East models.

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