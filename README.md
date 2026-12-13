# Coffee Shop Sales Analysis (Microsoft Excel)

<div align="center">

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-Pivot%20Tables%20%26%20Slicers-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Records](https://img.shields.io/badge/Transactions-149%2C116-0F766E?style=for-the-badge)
![Pivot Tables](https://img.shields.io/badge/Pivot%20Tables-12-1D4ED8?style=for-the-badge)

**Interactive retail sales & store operations dashboard built on 149,116 coffee shop transactions across 3 NYC store locations (January–June).**

</div>

---

## 📊 Executive Dashboard Preview

![Coffee Shop Sales Dashboard](./Screenshot%202024-02-15%20143928.png)

---

## 🎯 Business Objectives

Built around the analytical requirements in [`Coffee Shop Sales Analysis.pdf`](./Coffee%20Shop%20Sales%20Analysis.pdf), this workbook answers operational and merchandising questions for store leadership:

1. How do order quantities fluctuate by **hour of the day** and **day of the week**?
2. Which **peak hours** require concentrated barista staffing and shift coverage?
3. How do revenue and customer footfall compare across **store locations**?
4. What is the **average bill and average items per customer**?
5. Which **product categories, drink sizes, and SKUs** drive the highest unit volume and revenue?

---

## 📈 Key Verified Findings (6-Month Store Summary)

| Metric / Segment | Value | Operational Insight |
| :--- | :--- | :--- |
| **Total Sales Revenue** | **$698,812.33** | 6-month cumulative revenue (January–June) |
| **Total Footfall (Transactions)** | **149,116** | High-frequency store order volume across 3 branches |
| **Average Bill / Person** | **$4.69** | Baseline transaction value metric (`SUM(Total_bill) / COUNT(transaction_id)`) |
| **Average Order Qty / Person** | **1.44** | Opportunity for pastry/add-on upselling at checkout |
| **Peak Ordering Window** | **8:00 AM – 10:00 AM** | Morning commuter rush accounts for peak hourly volume (>25K units/hr) before tapering sharply after 11 AM |

### Store Location Breakdown
- **Hell's Kitchen:** `50,735` transactions · `$236,511.17` revenue
- **Astoria:** `50,599` transactions · `$232,243.91` revenue
- **Lower Manhattan:** `47,782` transactions · `$230,057.25` revenue

### Category & Product Performance
- **Category Revenue Share:** Coffee (`39%`), Tea (`28%`), Bakery (`12%`), Drinking Chocolate (`10%`), Coffee Beans (`6%`), Branded (`2%`), Flavours / Loose Tea / Packaged Chocolate (`~1%` each)
- **Top 5 Product Types by Sales:** Barista Espresso (`$91,406.20`), Brewed Chai Tea (`$77,081.95`), Hot Chocolate (`$72,416.00`), Gourmet Brewed Coffee (`$70,034.60`), Brewed Black Tea (`$47,932.00`)
- **Size Mix by Orders:** Regular (`31%`), Large (`30%`), Not Defined / packaged (`30%`), Small (`9%`)

---

## 🛠️ Workbook Architecture (`coffee shop sales.xlsx`)

| Sheet | Contents |
| :--- | :--- |
| `Sheet1` | Raw transactional dataset (`149,116` records, 12 schema fields: `transaction_id`, `transaction_date`, `transaction_time`, `store_id`, `store_location`, `product_id`, `transaction_qty`, `unit_price`, `product_category`, `product_type`, `product_detail`, `Size`) |
| `Pivot` | **12 Pivot Tables** & **6 embedded charts** aggregating hourly demand, weekday mix, store footfall/sales, category/size distributions, and KPI summary measures |
| `Dashboard` | Interactive executive dashboard connected via synchronized **Month Name** and **Day Name** Excel slicers |

---

## 📁 Repository Files

```text
Coffee-Sales-Analysis-Ms-Exce-l/
├── coffee shop sales.xlsx              # Complete Excel workbook (Data, 12 Pivot Tables, Slicer Dashboard)
├── Coffee Shop Sales Analysis.pdf      # Problem statement & recommended analytical questions
├── Screenshot 2024-02-15 143928.png    # Executive dashboard export
└── README.md
```

---

## 🚀 How to Explore

1. Clone or download `coffee shop sales.xlsx`:
   ```bash
   git clone https://github.com/Ravisudo/Coffee-Sales-Analysis-Ms-Exce-l.git
   ```
2. Open `coffee shop sales.xlsx` in **Microsoft Excel**.
3. Use the **Month Name** (January–June) and **Day Name** (Sunday–Saturday) slicers on the `Dashboard` sheet to dynamically filter all KPIs and charts.

---

## 👤 Author & Connect

**Ravi Kumar** — AI / ML Engineer & Data Analyst  
- **GitHub:** [@Ravisudo](https://github.com/Ravisudo)
- **LinkedIn:** [linkedin.com/in/ravi-kumar-1217b8321](https://www.linkedin.com/in/ravi-kumar-1217b8321/)
- **Email:** raviyadav96440@gmail.com
