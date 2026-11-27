# Sales Operations Dashboard

![Excel](https://img.shields.io/badge/Excel-dashboard-217346) ![JavaScript](https://img.shields.io/badge/JavaScript-interactive-f7df1e) ![Chart.js](https://img.shields.io/badge/Chart.js-4.4-ff6384) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

An analysis of 1,000 sales orders (Jan 2023 to Jan 2024), delivered two ways: a formula-driven Excel dashboard and an interactive web version that runs in any browser.

**[Open the live dashboard](https://YOUR-USERNAME.github.io/sales-operations-dashboard/)**

![Dashboard screenshot](docs/screenshot.png)

## Key findings

| Finding | Value |
|---|---|
| Total sales | $5.02M across 1,000 orders |
| Margin before discount | +9.2% |
| Margin after discount | -7.0% |
| Orders that lose money after discount | 604 of 1,000 |
| Margin at 0% / 1-10% / 11-20% / 21-30% discount | +10.7% / +3.8% / -7.5% / -21.4% |

**Takeaway:** the products are priced profitably, but discounts above 10% erase the margin. Every category and region is negative after discount, so the problem is the discount policy and not one weak segment.

## Features

- Filters for region, sales rep, category, channel, and month range
- Profit basis toggle: before or after discount
- Click-to-filter charts: click a region, category, or rep bar to filter everything else
- Monthly sales and margin trend, discount-band margin, and a sortable orders table
- KPI cards that update with every filter: sales, orders, average order, units, margin, average discount
- The Excel version has the same filters, using dropdowns and `SUMIFS` formulas

## Run it

**Web version:** open `index.html` in a browser. The data is embedded, so no server is needed. An internet connection is needed to load Chart.js and the font.

**Excel version:** open `data/Sales_Operations_Dashboard.xlsx` and use the dropdowns on the Dashboard sheet.

## How the Excel model works

| Sheet | Purpose |
|---|---|
| `Data` | 1,000 orders in a table, with derived columns (month, quarter, revenue, cost, profit, discount band) |
| `Calc` | All aggregations. `SUMIFS` and `COUNTIFS` formulas read the Dashboard dropdowns, with `*` meaning "all" |
| `Dashboard` | KPI cards, 6 charts, rep scorecard, top and bottom 5 products |

## Metric definitions

| Metric | Formula |
|---|---|
| List revenue | Quantity × Unit price |
| Net revenue | List revenue × (1 - Discount) |
| Total cost | Quantity × Unit cost |
| Profit | Revenue (list or net, per the toggle) - Total cost |
| Margin % | Profit ÷ Revenue |
| Sales | `Sales_Amount` column, used as recorded |

## Data dictionary (`data/sales.csv`)

| Column | Description |
|---|---|
| Sale_Date | Order date |
| Region | North, East, West, South |
| Sales_Rep | Alice, Bob, Charlie, David, Eve |
| Product_Category | Clothing, Electronics, Food, Furniture |
| Sales_Channel | Online or Retail |
| Quantity_Sold | Units in the order |
| Unit_Price / Unit_Cost | Price and cost per unit |
| Discount | Fraction from 0 to 0.30 |
| Sales_Amount | Recorded sales value |

## Data notes

- The data is synthetic and used for demonstration.
- `Sales_Amount` does not reconcile with quantity × unit price (correlation about -0.03), so sales and margin are measured separately.
- Each product has about 10 orders, so product rankings are indicative only.
- Three orders are dated 1 Jan 2024. The web version shows them as a separate "Jan 24" month.

## Project structure

```
├── index.html                          Interactive dashboard
├── data/
│   ├── sales.csv                       Raw order data
│   └── Sales_Operations_Dashboard.xlsx Excel model
├── docs/                               Screenshots
├── LICENSE
└── README.md
```

## License

MIT. See [LICENSE](LICENSE).
