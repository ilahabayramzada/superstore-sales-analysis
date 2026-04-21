# 🛒 Superstore Sales Analysis — Tableau

An interactive Tableau workbook analyzing sales, profit, customer behavior, and regional performance of a retail superstore. The project combines two data sources and delivers insights through 5 dashboards and 17 worksheets.

---

## 📊 Dashboards

### 1. Superstore Sales Analysis (`Superstore Satış Analizi`)
High-level overview of overall business performance — total sales, profit, and order volume with year-over-year comparisons.

![Superstore Sales Analysis](images/superstore_sales_analysis.png)

---

### 2. Customer Analysis (`Customer Anlyze`)
Deep dive into customer demographics and behavior — age groups (Young / Middle-aged / Senior), gender distribution, loyalty vs. spending patterns, and segment breakdown.

![Customer Analysis](images/customer_analyze.png)

---

### 3. Top 10s
Highlights the top 10 customers by revenue and the top 10 products by sales, useful for identifying key accounts and best-selling items.

![Top 10s](images/top10s.png)

---

### 4. Regional Breakdown by Year (`İllər üzrə bölgülər`)
Year-filterable view (2011–2014) of sales and profit across U.S. regions and states — includes map visualizations and regional KPIs.

![Regional Breakdown](images/regional_breakdown.png)

---

### 5. Story
A guided story point walkthrough combining key charts (Orders by City, Customer Segment) to narrate the overall sales story for stakeholders.

![Story](images/story.png)

---

## 📋 Worksheets

| Worksheet | Description |
|---|---|
| Customer Profile | Age group and gender breakdown of customers |
| Customer Segment | Sales split by Consumer, Corporate, and Home Office segments |
| Do Loyal Customers Spend More? | Correlation between purchase frequency and revenue |
| Monthly Orders Volume | Order trends across months |
| Orders by Category | Furniture, Office Supplies, and Technology comparison |
| Orders by City | Geographic order distribution |
| Profit by Region | Regional profitability heatmap |
| Quantity by State | Units sold per U.S. state |
| Sales & Profit by Years | Annual trend lines for sales and profit (2011–2014) |
| Sales by Region | Revenue breakdown by East, West, Central, South |
| Sales by Ship Mode & Segment | Shipping preference analysis by customer segment |
| Sales by Sub-Category | Sub-category level revenue performance |
| Top 10 Customers | Highest revenue customers |
| Top 10 Products by Sales | Best-selling products |
| Total Orders | KPI card — total number of orders |
| Total Products | KPI card — total distinct products |
| Total Sales | KPI card — overall revenue |

---

## 🗄️ Data Sources

The workbook connects two Excel files via a **left join** on `Customer ID`:

| Source | File | Records | Key Fields |
|---|---|---|---|
| **Superstore** | `Superstore Sales.xlsx` | ~9,994 rows | Order ID, Order/Ship Date, Category, Sub-Category, Sales, Profit, Quantity, Discount, Region, State |
| **Customers** | `SalesCustomers.xlsx` | ~793 rows | Customer Name, Age, Birth Date, Gender |

**Key calculated field:** Age Group (Young / Middle-aged / Senior) derived from the `Age` field.

**Parameter:** `Select Year` — filters all year-based views between 2011–2014.

---

## 🗂️ Project Structure

```
superstore-sales-tableau/
│
├── Superstore_Sales_Project.twbx   # Packaged Tableau workbook
├── README.md
└── images/
    ├── superstore_sales_analysis.png
    ├── customer_analyze.png
    ├── top10s.png
    ├── regional_breakdown.png
    └── story.png
```

---

## 🚀 How to Open

1. Download and install [Tableau Public](https://public.tableau.com/en-us/s/download) (free) or Tableau Desktop.
2. Clone this repository:
```bash
git clone https://github.com/your-username/superstore-sales-tableau.git
```
3. Open `Superstore_Sales_Project.twbx` in Tableau.
4. Use the **Select Year** parameter to filter dashboards by year (2011–2014).

> ⚠️ The workbook uses embedded data — no external files needed to open it.

---

## 🛠️ Tools & Version

![Tableau](https://img.shields.io/badge/Tableau-2026.1-E97627?style=flat&logo=tableau&logoColor=white)

- **Tool:** Tableau Desktop 2026.1
- **Data Join:** Left join (Superstore ← Customers on Customer ID)
- **Interactivity:** Year parameter, cross-dashboard filters, map drill-downs

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
