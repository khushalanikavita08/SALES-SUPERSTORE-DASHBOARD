# SALES-SUPERSTORE-DASHBOARD
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:052441,50:0B72D7,100:54B5FB&text=SUPERSTORE%20SALES%20DATASET&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=Power%20BI%20Sales%20Analytics%20Report&descSize=22&descAlignY=60&animation=fadeIn" width="100%" alt="Superstore Sales Dataset banner"/>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-094782?style=for-the-badge&logo=powerbi&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-Tidal-0B72D7?style=for-the-badge)
![Records](https://img.shields.io/badge/Records-9,994-098BF5?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report%20Pages-3-54B5FB?style=for-the-badge&labelColor=052441)
![Period](https://img.shields.io/badge/Period-2014--2017-57B956?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-478F48?style=for-the-badge)

*A complete view of sales, profit, quantity and discount across categories and regions.*

[Overview](#-project-overview) · [Home](#-home-page) · [Dashboard](#-sales-dashboard) · [Orders](#-order-details) · [Dataset](#-dataset-details) · [Insights](#-key-insights) · [Conclusion](#-conclusion) · [Feedback](#-feedback)

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Report Structure](#-report-structure)
4. [Home Page](#-home-page)
5. [Sales Dashboard](#-sales-dashboard)
6. [Order Details](#-order-details)
7. [Dataset Details](#-dataset-details)
8. [Data Model and Preparation](#-data-model-and-preparation)
9. [Design and Theme](#-design-and-theme)
10. [Key Insights](#-key-insights)
11. [Recommendations](#-recommendations)
12. [Tools and Features](#-tools-and-features)
13. [How to Use](#-how-to-use)
14. [Project Structure](#-project-structure)
15. [Conclusion](#-conclusion)
16. [Feedback](#-feedback)
17. [Author](#-author)

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:094782,100:54B5FB&text=%F0%9F%93%8C%20Project%20Overview&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Project Overview"/>

This project is an interactive *Power BI report* built on the classic *Superstore* retail dataset. It turns *9,994 order lines* (2014 to 2017) into a clean, easy-to-read analytics story, with a designed home page, a KPI and chart dashboard, and an order-level detail table.

It helps answer questions such as:

- 💰 How much *revenue and profit* is the store generating?
- 🏷️ Which *product categories* sell the most, and which ones actually make money?
- 🗺️ Which *regions* are the most (and least) profitable?
- 🧾 What do the individual *orders* look like (customer, category, sub-category, sales, profit, quantity)?

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B72D7,100:98D3FD&text=%F0%9F%8E%AF%20Objectives&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Objectives"/>

- Build a *professional, themed dashboard* that is simple enough for any business user to read.
- Track the four core measures: *Sales, Profit, Quantity and Discount*.
- Compare performance by *Category* and *Region*.
- Provide an *order-level table* for drill-down and verification.
- Add *navigation and slicers* so the report feels like a small app.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:052441,100:0B72D7&text=%F0%9F%97%82%EF%B8%8F%20Report%20Structure&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Report Structure"/>

| # | Page | Purpose | Main Elements |
|---|---|---|---|
| 1 | 🏠 *HOME* | Landing and navigation hub | Designed background, 2 navigation buttons |
| 2 | 📊 *SALES DASHBOARD* | High-level performance | 4 KPI cards, 3 charts, 2 slicers, custom icons |
| 3 | 🧾 *ORDER DETAILS* | Transaction-level view | Detailed table with sales, profit and quantity |

All pages use a *1920 x 1080* canvas set to Fit to Page.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B72D7,100:98D3FD&text=%F0%9F%8F%A0%20Home%20Page&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Home Page"/>

The landing page gives a quick summary of the report and works as the *navigation hub. Two clickable cards take the viewer to the **Sales Dashboard* and the *Order Details* page.

<div align="center">

<img src="screenshots/01_home_page.png" width="92%" alt="Home page"/>

</div>

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:098BF5,100:54B5FB&text=%F0%9F%93%8A%20Sales%20Dashboard&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Sales Dashboard"/>

The main analysis page. It has four KPI cards, three charts and two slicers, all in the same dark-blue Tidal look.

<div align="center">

<img src="screenshots/02_sales_dashboard.png" width="92%" alt="Sales dashboard"/>

</div>

### 🔹 KPI Cards

| KPI | What it shows | Aggregation |
|---|---|---|
| 💵 *Total Sales* | Overall revenue | Sum of Sales |
| 💰 *Total Profit* | Overall profit earned | Sum of Profit |
| 📦 *Total Quantity* | Units sold | Sum of Quantity |
| 🏷️ *Average of Discount* | Typical discount given | Average of Discount |

### 🔹 Charts

| Chart | Type | Fields | What it tells you |
|---|---|---|---|
| *Sum of Profit by Category* | 🥧 Pie | Category, Profit | Each category's share of total profit |
| *Sum of Sales by Category* | 📊 Bar | Category, Sales (sorted high to low) | Revenue comparison across categories |
| *Sum of Profit by Region* | 📊 Bar | Region, Profit (sorted high to low) | Strongest and weakest regions |

### 🔹 Slicers (Filters)

- 🗺️ *Region* slicer filters the KPI cards and the category charts.
- 🏷️ *Category* slicer filters the region chart.
- The category sales chart is set so that it does not filter the KPI cards (visual interactions are customised).

> 🔎 *Report-level filter:* the whole report is filtered to *Ship Mode = Second Class and Standard Class*. First Class and Same Day orders are excluded from every visual, and all numbers in this README follow that filter.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:052441,100:0B72D7&text=%F0%9F%A7%BE%20Order%20Details&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Order Details"/>

A detailed, order-level table for drilling into individual transactions and checking the numbers behind the dashboard.

<div align="center">

<img src="screenshots/03_order_details.png" width="92%" alt="Order details page"/>

</div>

*Columns shown:* Order Num.1 · Order Num.2 · Ship Date (Year / Quarter / Month / Day) · Category · Sub Category · Customer Name · Sum of Sales · Sum of Profit · Sum of Quantity

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:094782,100:57B956&text=%F0%9F%97%83%EF%B8%8F%20Dataset%20Details&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Dataset Details"/>

| Item | Detail |
|---|---|
| 📁 Table | superstore pr1 (2) |
| 🧮 Total records | *9,994* order lines |
| 📅 Order period | *03 Jan 2014 to 30 Dec 2017* |
| 👥 Unique customers | *793* |
| 📍 States covered | *49* |
| 🗂️ Categories / Sub-categories | *3* / *17* |
| 🧑‍💼 Segments | Consumer, Corporate, Home Office |
| 🚚 Ship modes | Standard Class, Second Class, First Class, Same Day |
| 🌎 Regions | Central, East, South, West |

### 📖 Data Dictionary

| Column | Description |
|---|---|
| Order Date / Ship Date | When the order was placed and shipped |
| Ship Mode | Shipping class used |
| Customer Code / Customer Name | Customer ID and name |
| Segment | Customer segment |
| City / State / Region | Delivery location |
| Product ID / Product | Product identifier and name |
| Category / Sub Category | Product hierarchy |
| Sales | Revenue of the order line |
| Quantity | Units sold |
| Discount | Discount applied (0 to 1) |
| Profit | Profit (can be negative) |
| Order Num.1 / Order Num.2 | Order ID split into two parts (region code and order number) |

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B72D7,100:54B5FB&text=%E2%9A%99%EF%B8%8F%20Data%20Model%20%26%20Preparation&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Data Model and Preparation"/>

- A single fact table (superstore pr1 (2)) feeds every visual.
- The order ID is split into *Order Num.1* and *Order Num.2* to keep it readable in the table.
- Power BI's *auto date tables* are used for Order Date and Ship Date, which gives Year, Quarter, Month and Day for the Order Details table.
- Visual interactions are tuned so that the KPI cards stay stable when a chart is clicked.
- A report-level filter limits the data to *Second Class* and *Standard Class* shipping.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:052441,100:54B5FB&text=%F0%9F%8E%A8%20Design%20%26%20Theme&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Design and Theme"/>

The report uses the built-in *Tidal* theme on a dark navy background with white text and glowing blue cards.

| Colour | Hex | Used for |
|---|---|---|
| 🟦 Deep Navy | #052441 | Backgrounds |
| 🔷 Dark Blue | #094782 | Headers, primary bars |
| 🔹 Royal Blue | #0B72D7 | Cards, accents |
| 💠 Bright Blue | #098BF5 | Highlights, charts |
| 🩵 Sky Blue | #54B5FB | KPI values, secondary charts |
| 🟩 Green | #57B956 | Accent colour in the theme palette |

Custom icons (sales bars, money bag, boxes, discount tag, location pin, category tag, order receipt) were added to every KPI and chart so the dashboard feels friendly and easy to scan.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B72D7,100:57B956&text=%F0%9F%92%A1%20Key%20Insights&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Key Insights"/>

All figures follow the report filter (Second Class and Standard Class).

### 📌 Overall

| Metric | Value |
|---|---|
| Total Sales | *about 1.82M* |
| Total Profit | *about 221.5K* |
| Total Quantity | *30,220 units* |
| Average Discount | *about 15.5%* |
| Unique orders | *3,958* |

### 🏷️ By Category

| Category | Sales | Profit | Avg Discount |
|---|---|---|---|
| Technology | about 636.7K | about 109.3K | about 13.1% |
| Furniture | about 592.1K | about 14.6K | about 17.2% |
| Office Supplies | about 588.6K | about 97.7K | about 15.6% |

### 🗺️ By Region

| Region | Sales | Profit |
|---|---|---|
| West | about 552.1K | about 77.6K |
| East | about 521.9K | about 67.8K |
| Central | about 422.1K | about 34.5K |
| South | about 321.4K | about 41.6K |

### 🔍 What stands out

- 🥇 *Technology* is the star: highest sales and highest profit, with the lowest average discount.
- ⚠️ *Furniture* sells a lot but earns very little profit, and it also gets the *highest discounts*.
- 📉 *Tables* (about -15.2K) and *Bookcases* (about -3.6K) lose money; *Supplies* is also slightly negative.
- 🏆 *Copiers, Phones and Accessories* are the most profitable sub-categories.
- 🌟 *West* leads in both sales and profit. *Central* has more sales than South but *lower profit*, so its margins are weaker.
- 📈 *Profit grew every year*, from about 37.7K in 2014 to about 69.7K in 2017, and sales recovered strongly after a dip in 2015.
- 🧑‍💼 The *Consumer* segment brings the most sales (about 941.6K), followed by Corporate and Home Office.
- 📍 *California* and *New York* are the top states by sales.
- 🔴 About *1,480 of 7,913* order lines (roughly 19%) are loss-making.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:098BF5,100:98D3FD&text=%E2%9C%85%20Recommendations&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Recommendations"/>

1. *Review discounts on Furniture*, especially Tables and Bookcases, because high discounts are linked with losses.
2. *Push Technology* (Phones, Copiers, Accessories) with more marketing because it is the most profitable.
3. *Investigate the Central region* to find out why profit is low compared with its sales.
4. *Protect the West and East* regions, which together bring most of the profit.
5. *Track loss-making orders* using the Order Details page and fix pricing or shipping issues.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:094782,100:0B72D7&text=%F0%9F%9B%A0%EF%B8%8F%20Tools%20%26%20Features&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Tools and Features"/>

- 🟦 *Power BI Desktop* for data modelling, visuals and the report
- 🎨 *Tidal theme* with a custom dark-blue background and white text
- 🖼️ *Custom icons and a designed home page* for a polished, app-like feel
- 🔗 *Page navigation buttons* on the home page
- 🎛️ *Slicers and customised visual interactions* for filtering
- 🗓️ *Auto date tables* for Year, Quarter, Month and Day analysis
- 🔎 *Report-level filter* on Ship Mode

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:052441,100:0B72D7&text=%F0%9F%9A%80%20How%20to%20Use&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="How to Use"/>

1. Download or clone this repository.
2. Open *pr1_power_bi_salesdataset.pbix* in *Power BI Desktop*.
3. Start on the *HOME* page and click a card to move between pages.
4. Use the *Region* and *Category* slicers to explore the data.
5. Open *ORDER DETAILS* to check individual orders.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:0B72D7,100:54B5FB&text=%F0%9F%93%81%20Project%20Structure&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Project Structure"/>

text
📦 Superstore-Sales-Dataset
 ┣ 📜 pr1_power_bi_salesdataset.pbix   ← Power BI report
 ┣ 📂 screenshots
 ┃ ┣ 🖼️ 01_home_page.png
 ┃ ┣ 🖼️ 02_sales_dashboard.png
 ┃ ┗ 🖼️ 03_order_details.png
 ┗ 📜 README.md


---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:094782,100:57B956&text=%F0%9F%8E%AF%20Conclusion&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Conclusion"/>

This project shows how a plain sales table can become a clear, interactive business story in Power BI. The report makes it easy to see that *Technology drives profit, **Furniture needs better pricing and discount control, and **the West region leads while Central needs attention. It also shows steady **profit growth from 2014 to 2017*.

Along the way, the project covered the full Power BI workflow: *data modelling, KPI design, chart selection, slicers, visual interactions, navigation, theming and custom icons. The result is a dashboard that is both **useful for decisions* and *pleasant to use*.

*Future improvements*

- Add a *trend (line) chart* for monthly sales and profit.
- Add *State or map visuals* for deeper location analysis.
- Add a *Segment* slicer and a *Year* slicer.
- Create *DAX measures* for profit margin % and year-over-year growth.

---

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&color=0:57B956,100:0B72D7&text=%F0%9F%92%AC%20Feedback&fontColor=ffffff&fontSize=30&fontAlign=50&fontAlignY=50" width="100%" alt="Feedback"/>

Your feedback helps this project get better. 💙

- ⭐ If you liked the project, please *star the repository*.
- 🐞 Found an issue or a wrong number? *Open an issue* and describe it.
- 💡 Have an idea for a new chart, page or KPI? *Share your suggestion*.
- 🔀 Want to improve it? *Fork the repo and send a pull request*.

Every suggestion, big or small, is welcome. Thank you for taking the time to look at this project! 🙏

---

<div align="center">

### ✍️ Author

![Author](https://img.shields.io/badge/Author-Kavita%20Khushalani-0B72D7?style=for-the-badge&logo=powerbi&logoColor=white)

![Power BI](https://img.shields.io/badge/Built%20with-Power%20BI-094782?style=for-the-badge&logo=powerbi&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-Tidal-0B72D7?style=for-the-badge)
![Made with Love](https://img.shields.io/badge/Made%20with-%F0%9F%92%99-54B5FB?style=for-the-badge&labelColor=052441)
![Feedback](https://img.shields.io/badge/Feedback-Welcome-57B956?style=for-the-badge)

*Made with 💙 using Power BI*

<img src="https://capsule-render.vercel.app/api?type=waving&height=150&color=0:54B5FB,50:0B72D7,100:052441&section=footer&reversal=true" width="100%" alt="footer"/>

</div>
