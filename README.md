# 🛍️ Store Sales Annual Report — Excel Dashboard & Analysis

An Excel-based sales analytics dashboard and written report analyzing a year of e-commerce store transactions across gender, age group, geography, order status, and sales channel — built to surface actionable insights for business strategy.

![Excel](https://img.shields.io/badge/Tool-Excel-217346)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📊 Dashboard Preview

![Store Sales Annual Report Dashboard](exp.png)

Interactive filters (slicers) for **Month**, **Category**, and **Channel** let users drill into any segment of the business directly within Excel.

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `Store_Data_Analysis.xlsx` | Full workbook — raw order data, pivot tables, and the interactive dashboard |
| `exp.png` | Dashboard screenshot |
| `project_summary_insights_and_conclusion.docx` | Written executive summary, insights, and recommendations |
| `README.md` | This file |

---

## 🧱 Workbook Structure

| Sheet | Contents |
|---|---|
| `Store` | Raw order-level transaction data (Order ID, Customer ID, Gender, Age, Date, Status, Channel, SKU, Category, Amount, shipping location, etc.) |
| `Gender` | Pivot: sales amount by gender |
| `Age_gender` | Pivot: order count by age group and gender |
| `States` | Pivot: sales amount by state |
| `Monthly sales` | Pivot: sales amount & order count by month |
| `Order status` | Pivot: order count by delivery status |
| `channels` | Pivot: order count by sales channel |
| `report` | Dashboard sheet combining all visuals into the final report |

---

## 🔍 Key Insights

**1. Sales by Gender**
Women account for **64% of total sales**, versus 36% for men — a clear signal to keep investing in women's categories while exploring growth levers for men's product lines.

**2. Monthly Trends**
Sales peaked in **March–April** (approaching 2M in revenue) before a steady decline, bottoming out in **November–December**. This points to a seasonal pattern and a clear opportunity for targeted Q4 promotions.

**3. Age & Gender Breakdown**
- **Teenagers** are the highest-order segment overall, with women (6,560 orders) far outpacing men (2,855)
- **Adults** are the second-largest segment, again led by women (10,740 vs. 4,803)
- **Seniors** are the smallest segment — a largely untapped market

**4. Sales by State**
**Maharashtra** leads with **2.99M** in revenue, followed by Karnataka (2.65M) and Uttar Pradesh (2.10M). Telangana and Tamil Nadu trail at 1.71M and 1.68M respectively.

**5. Order Status**
**92% of orders were delivered successfully.** Refunds (2%), returns (3%), and cancellations (3%) together make up a 5% return/refund rate — a measurable area for improving product quality and customer satisfaction.

**6. Sales by Channel**
**Amazon leads with 35%** of orders, followed by **Myntra (23%)** and **Flipkart (22%)**. Meesho (5%), Ajio (6%), and other channels make up the remainder.

---

## ✅ Recommendations

- **Double down on the women's market** while testing strategies to grow men's category sales
- **Run targeted Q4 promotions** to counter the seasonal post-April sales decline
- **Expand penetration** in lower-performing states like Tamil Nadu and Telangana, building on the strength in Maharashtra and Karnataka
- **Improve return/refund rates** through better product quality control and customer service
- **Optimize channel investment** — protect the lead on Amazon and Flipkart while growing smaller channels like Ajio and Meesho

---

## 🛠️ Tools Used

- **Microsoft Excel** — data cleaning, PivotTables, PivotCharts, dashboard design, slicers

---

## 🚀 How to Use

1. Download `Store_Data_Analysis.xlsx`
2. Open in Excel
3. Go to the `report` sheet to view the interactive dashboard
4. Use the **Month**, **Category**, and **Channel** slicers to filter the view
5. See `project_summary_insights_and_conclusion.docx` for the full written analysis and recommendations

---

*Feel free to fork this project or reach out with questions/suggestions.*
