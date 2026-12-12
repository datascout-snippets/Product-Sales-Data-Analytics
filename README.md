# Superstore Sales Dashboard and Forecast

**Which regions, segments and shipping modes drive revenue, and what will the next two weeks look like?**

An interactive Power BI report on retail sales for 2019–2020, with a 15-day sales forecast.

![Sales dashboard](Analytics%20Dashboard/Data%20Dashboard.jpg)

![Forecast dashboard](Analytics%20Dashboard/Forecast%20Dashboard.jpg)

## Business question

Where does a retailer earn its revenue and profit, and how does it vary by region, customer segment, shipping mode and month?

## Dataset

- **Source:** Superstore sales dataset (`Resources/SuperStore_Sales_Dataset.csv`)
- **Size:** 5,901 order lines, 3,003 orders, 2019–2020
- **Headline numbers:** $1.57M sales, $175K profit, 22K units sold, average shipping time 4 days

## Key findings

- **West (33%) and East (29%) generate 62% of sales.** South is the smallest region at 16%.
- **Standard Class is the dominant shipping mode**, at about 58% of sales.
- **Customers:** Consumers are 48% of sales, Corporate 33%, Home Office 19%.
- **Payment:** Cash on delivery is the most used mode (43%), ahead of online (35%) and cards (22%).
- **Trend:** monthly sales and profit climb through late 2020.

## Tools

Power BI (data model, DAX measures, forecasting).

## Approach

1. Prepared the data and built the Power BI data model.
2. Wrote DAX measures for the KPIs (sales, profit, units, shipping time).
3. Built the dashboard pages with region, segment and category filters.
4. Added a 15-day sales forecast.

<!-- Replace these four steps with exactly what you did, so you can explain each one in an interview. -->

## Repository structure

```
Analytics Dashboard/
  Data Dashboard.jpg
  Forecast Dashboard.jpg
  Dashboard/Dashboard (PSDA).pbix     open in Power BI Desktop
  Dashboard/Dashboard (PSDA).pdf      static export
Resources/
  SuperStore_Sales_Dataset.csv
```

## Limitations

The forecast covers only 15 days and uses two years of history, so treat it as a short-term guide, not a plan.

## Author

Gyan Prakash Patra · [LinkedIn](https://www.linkedin.com/in/gyan-prakash-patra-037671141/) · patra.gyanprakash@gmail.com

<!--
BEFORE PUBLISHING, fix these in the dashboard and re-export the screenshot:
1. The "Orders" card shows 22K, but that is the total quantity (units). There are 3,003 unique orders. Rename the card "Units sold" or use DISTINCTCOUNT of Order ID.
2. The Ship Mode and Category charts appear to show 2019 only ($0.55M total instead of $1.57M). Clear the year filter, or label them "2019".
-->
