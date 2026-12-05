# 🛍️ Olist E-commerce Analysis — Power BI & Excel

End-to-end analysis of **~100,000 orders** from Olist, a Brazilian e-commerce marketplace, built as interactive dashboards in **Power BI** and **Excel**. The goal: understand sales, payments and delivery performance, and how delivery speed affects customer satisfaction.

**Tools:** Power BI (Power Query, DAX, data modelling) · Excel · SQL

---

## 📊 Power BI Dashboard

![Olist Power BI Dashboard demo](PowerBI-Dashboard/Olist_PowerBI_Dashboard_Demo.gif)

📥 **[Download the Power BI file (.pbix)](https://github.com/Ameya-DA17/Excel_Olist-Store-Analysis/releases/download/v1.0/Power.BI.Olist.E-commerce.Project.Dashboard.pbix)** — one click, opens in Power BI Desktop

## 📈 Excel Dashboard

![Olist Excel Dashboard demo](Excel-Dashboard/Olist_Excel_Dashboard_Demo.gif)

📥 **[Download the Excel workbook (.xlsx)](https://github.com/Ameya-DA17/Excel_Olist-Store-Analysis/releases/download/v1.0/Excel_Group_Project_Olist.xlsx)** — KPI sheets, pivot tables, Power Pivot data model and dashboard

🎥 [Watch the Excel dashboard walkthrough (video)](Excel-Dashboard/Olist_Excel_Dashboard_Demo.mp4)

📑 [Project presentation](Presentation/Olist_Store_Analysis.pptm)

---

## 🎯 Business questions

1. How is payment value split between weekdays and weekends?
2. Which payment methods do customers use most?
3. Does delivery time affect review scores?
4. How long do deliveries take for a given product category (e.g. pet shop)?
5. How do average price and payment value compare for customers in São Paulo?

## 🗂️ Data & approach

- **Dataset:** Brazilian E-Commerce Public Dataset by Olist — 9 CSV files (orders, customers, payments, reviews, products, sellers, items, geolocation, category translation)
- **Cleaning & modelling:** cleaned and merged the 9 tables with Power Query, built relationships in a star-style data model
- **Measures:** DAX measures for total price, freight, order counts, delivered orders and average shipping days
- **Interactivity:** slicers for year, review score, product category, customer city and payment type, plus a scrolling ticker of payment value by city

## 📌 Key KPIs

| Metric | Value |
|---|---|
| Total orders | 99,441 |
| Orders delivered | 96,478 (~97%) |
| Total price (sales) | 13.59M |
| Total freight | 2.25M |

## 💡 Key insights

- **Faster delivery = happier customers.** Orders rated 1★ took **21.3 days** on average to ship, while 5★ orders took **10.7 days** — delivery speed is one of the strongest drivers of review scores.
- **Weekdays drive most revenue.** About **77%** of payment value comes on weekdays and **23%** on weekends.
- **Credit card is the dominant payment method**, far ahead of boleto, vouchers and debit cards.
- **São Paulo customers pay more than the item price** (avg. payment 172.85 vs avg. price 120.82), showing the impact of freight and instalment payments.

## ✅ Recommendations

- Cut delivery times on slow routes first — it's the clearest lever for better reviews.
- Run weekend promotions to lift the smaller weekend share of sales.
- Keep credit-card checkout (and instalments) smooth, since most orders depend on it.

---

## 📁 Repository structure

```
├── PowerBI-Dashboard/
│   ├── Olist_PowerBI_Dashboard_Demo.gif
│   └── Olist_PowerBI_Dashboard.png   (.pbix file → see Releases)
├── Excel-Dashboard/
│   ├── Olist_Excel_Dashboard_Demo.gif
│   └── Olist_Excel_Dashboard_Demo.mp4
├── Presentation/
│   └── Olist_Store_Analysis.pptm
└── README.md
```

👤 **Ameya Vaidya** — Data Analyst · [LinkedIn](https://www.linkedin.com/in/vaidya-ameya) · [GitHub](https://github.com/Ameya-DA17)
