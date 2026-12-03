# SALES-SUPERSTORE-DASHBOARD
<a id="top"></a>
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=290&color=0:031B3A,45:0B4F9E,100:2EC4FF&text=SUPERSTORE%20SALES&fontColor=ffffff&fontSize=62&fontAlignY=36&desc=POWER%20BI%20%C2%B7%20SALES%20ANALYTICS%20REPORT&descSize=20&descAlignY=58&animation=twinkling" width="100%" alt="Superstore Sales banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=22&duration=3200&pause=900&color=54B5FB&center=true&vCenter=true&width=720&lines=9%2C994+orders+turned+into+one+clean+story;Sales+%C2%B7+Profit+%C2%B7+Quantity+%C2%B7+Discount;Analyze+%E2%80%A2+Visualize+%E2%80%A2+Grow" alt="Typing animation"/>

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-0B4F9E?style=for-the-badge&logo=powerbi&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-Tidal%20Dark-031B3A?style=for-the-badge&labelColor=0B72D7)
![Records](https://img.shields.io/badge/Records-9,994-0B72D7?style=for-the-badge)
![Pages](https://img.shields.io/badge/Pages-3-2EC4FF?style=for-the-badge&labelColor=031B3A)
![Period](https://img.shields.io/badge/Orders-2014%20--%202017-54B5FB?style=for-the-badge&labelColor=031B3A)
![Status](https://img.shields.io/badge/Status-Completed-2EC4FF?style=for-the-badge&labelColor=0B4F9E)

<img src="https://capsule-render.vercel.app/api?type=rect&height=4&color=0:031B3A,50:2EC4FF,100:031B3A" width="80%" alt="divider"/>

<br/>

<a href="#overview"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20OVERVIEW-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Overview"/></a>
<a href="#home"><img src="https://img.shields.io/badge/%F0%9F%8F%A0%20HOME-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Home"/></a>
<a href="#dashboard"><img src="https://img.shields.io/badge/%F0%9F%93%8A%20DASHBOARD-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Dashboard"/></a>
<a href="#orders"><img src="https://img.shields.io/badge/%F0%9F%A7%BE%20ORDERS-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Orders"/></a>
<a href="#dataset"><img src="https://img.shields.io/badge/%F0%9F%97%83%EF%B8%8F%20DATASET-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Dataset"/></a>
<a href="#insights"><img src="https://img.shields.io/badge/%F0%9F%92%A1%20INSIGHTS-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Insights"/></a>
<a href="#conclusion"><img src="https://img.shields.io/badge/%F0%9F%8E%AF%20CONCLUSION-031B3A?style=for-the-badge&labelColor=0B72D7" alt="Conclusion"/></a>

<br/><br/>

<img src="screenshots/01_home_page.png" width="92%" alt="Home page of the report"/>

<sub>🏠 The HOME page: click a card to jump to the Sales Dashboard or Order Details</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=rect&height=60&color=0:031B3A,100:0B72D7&text=%E2%9A%A1%20REPORT%20AT%20A%20GLANCE&fontColor=ffffff&fontSize=24&fontAlignY=50" width="92%" alt="Report at a glance"/>

<table>
<tr>
<td align="center" width="25%"><h2>💵</h2><h3>1.82M</h3><sub><b>TOTAL SALES</b></sub></td>
<td align="center" width="25%"><h2>💰</h2><h3>221.5K</h3><sub><b>TOTAL PROFIT</b></sub></td>
<td align="center" width="25%"><h2>📦</h2><h3>30,220</h3><sub><b>UNITS SOLD</b></sub></td>
<td align="center" width="25%"><h2>🏷️</h2><h3>15.5%</h3><sub><b>AVG DISCOUNT</b></sub></td>
</tr>
<tr>
<td align="center">🧾 <b>3,958</b><br/><sub>unique orders</sub></td>
<td align="center">👥 <b>793</b><br/><sub>customers</sub></td>
<td align="center">📍 <b>49</b><br/><sub>states</sub></td>
<td align="center">🗂️ <b>3 / 17</b><br/><sub>categories / sub-categories</sub></td>
</tr>
</table>

<sub>Figures follow the report filter: Ship Mode = Second Class and Standard Class</sub>

</div>

<br/>

> [!IMPORTANT]
> 🥇 **Technology is the star.** It has the highest sales, the highest profit (about 109.3K) and the lowest average discount (about 13.1%).

> [!WARNING]
> ⚠️ **Furniture needs attention.** It sells about 592.1K but earns only about 14.6K profit, and it gets the highest discounts (about 17.2%).

> [!TIP]
> 🌟 **West is the top region** in both sales (about 552.1K) and profit (about 77.6K). Profit also grew every year, from about 37.7K in 2014 to about 69.7K in 2017.

<details>
<summary><b>📑 Table of Contents (click to open)</b></summary>

<br/>

1. [Project Overview](#overview)
2. [Home Page](#home)
3. [Sales Dashboard](#dashboard)
4. [Order Details](#orders)
5. [Dataset Details](#dataset)
6. [Key Insights and Recommendations](#insights)
7. [Conclusion](#conclusion)

</details>

<br/>

<a id="overview"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:031B3A,100:0B72D7&text=PROJECT%20OVERVIEW&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Project Overview"/>

This is an interactive **Power BI report** built on the classic **Superstore** retail dataset. It converts **9,994 order lines (2014 to 2017)** into an easy-to-read analytics story with three parts: a designed home page, a KPI and chart dashboard, and an order-level detail table.

**Questions this report answers**

| | Question |
|:-:|---|
| 💰 | How much **revenue and profit** is the store generating? |
| 🏷️ | Which **categories** sell the most, and which ones really make money? |
| 🗺️ | Which **regions** are the strongest and the weakest? |
| 🧾 | What do the individual **orders** look like (customer, category, sales, profit, quantity)? |

### 🎯 Objectives

- Build a **professional, themed dashboard** that any business user can read.
- Track the four core measures: **Sales, Profit, Quantity and Discount**.
- Compare performance by **Category** and **Region**.
- Give an **order-level table** for drill-down and verification.
- Add **navigation and slicers** so the report feels like a small app.

### 🗂️ Report Flow

```mermaid
flowchart LR
    H["🏠 HOME<br/>Landing and navigation"]:::home --> D["📊 SALES DASHBOARD<br/>4 KPIs · 3 charts · 2 slicers"]:::dash
    H --> O["🧾 ORDER DETAILS<br/>Transaction-level table"]:::ord
    classDef home fill:#031B3A,stroke:#2EC4FF,color:#ffffff,stroke-width:2px
    classDef dash fill:#0B72D7,stroke:#98D3FD,color:#ffffff,stroke-width:2px
    classDef ord fill:#0B4F9E,stroke:#54B5FB,color:#ffffff,stroke-width:2px
```

| # | Page | Purpose | Main Elements |
|:-:|---|---|---|
| 1 | 🏠 **HOME** | Landing and navigation hub | Designed background, 2 navigation cards |
| 2 | 📊 **SALES DASHBOARD** | High-level performance | 4 KPI cards, 3 charts, 2 slicers, custom icons |
| 3 | 🧾 **ORDER DETAILS** | Transaction-level view | Detailed table with sales, profit and quantity |

> All pages use a **1920 x 1080** canvas set to *Fit to Page*.


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="home"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:0B72D7,100:031B3A&text=HOME%20PAGE&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Home Page"/>

The landing page gives a quick summary and works as the **navigation hub**. Two clickable cards take the viewer to the **Sales Dashboard** and the **Order Details** page.

<div align="center">
<img src="screenshots/01_home_page.png" width="92%" alt="Home page"/>
</div>


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="dashboard"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:031B3A,100:2EC4FF&text=SALES%20DASHBOARD&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Sales Dashboard"/>

The main analysis page: four KPI cards, three charts and two slicers, all in the same dark-blue Tidal look.

<div align="center">
<img src="screenshots/02_sales_dashboard.png" width="92%" alt="Sales dashboard"/>
</div>

### 🔹 KPI Cards

| KPI | What it shows | Aggregation |
|---|---|---|
| 💵 **Total Sales** | Overall revenue | Sum of Sales |
| 💰 **Total Profit** | Overall profit earned | Sum of Profit |
| 📦 **Total Quantity** | Units sold | Sum of Quantity |
| 🏷️ **Average Discount** | Typical discount given | Average of Discount |

### 🔹 Charts

| Chart | Type | Fields | What it tells you |
|---|---|---|---|
| **Profit by Category** | 🥧 Pie | Category, Profit | Each category's share of total profit |
| **Sales by Category** | 📊 Bar | Category, Sales (high to low) | Revenue comparison across categories |
| **Profit by Region** | 📊 Bar | Region, Profit (high to low) | Strongest and weakest regions |

### 🔹 Slicers

- 🗺️ **Region** slicer filters the KPI cards and the category charts.
- 🏷️ **Category** slicer filters the region chart.
- The category sales chart is set so that it does not filter the KPI cards (custom visual interactions).

> 🔎 **Report-level filter:** the whole report is filtered to **Ship Mode = Second Class and Standard Class**. First Class and Same Day orders are excluded from every visual, and all numbers in this README follow that filter.


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="orders"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:0B4F9E,100:031B3A&text=ORDER%20DETAILS&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Order Details"/>

A detailed, order-level table for drilling into individual transactions and checking the numbers behind the dashboard.

<div align="center">
<img src="screenshots/03_order_details.png" width="92%" alt="Order details page"/>
</div>

**Columns shown:** Order Num.1 · Order Num.2 · Ship Date (Year / Quarter / Month / Day) · Category · Sub Category · Customer Name · Sum of Sales · Sum of Profit · Sum of Quantity


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="dataset"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:031B3A,100:0B72D7&text=DATASET%20DETAILS&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Dataset Details"/>

| Item | Detail |
|---|---|
| 📁 Table | superstore pr1 (2) |
| 🧮 Total records | **9,994** order lines |
| 📅 Order period | **03 Jan 2014 to 30 Dec 2017** |
| 👥 Unique customers | **793** |
| 📍 States covered | **49** |
| 🗂️ Categories / Sub-categories | **3** / **17** |
| 🧑‍💼 Segments | Consumer, Corporate, Home Office |
| 🚚 Ship modes | Standard Class, Second Class, First Class, Same Day |
| 🌎 Regions | Central, East, South, West |

<details>
<summary><b>📖 Data Dictionary (click to expand)</b></summary>

<br/>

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

</details>

<details>
<summary><b>⚙️ Data Model and Preparation (click to expand)</b></summary>

<br/>

- A single fact table (`superstore pr1 (2)`) feeds every visual.
- The order ID is split into **Order Num.1** and **Order Num.2** to keep it readable in the table.
- Power BI's **auto date tables** are used for Order Date and Ship Date, giving Year, Quarter, Month and Day.
- Visual interactions are tuned so the KPI cards stay stable when a chart is clicked.
- A report-level filter limits the data to **Second Class** and **Standard Class** shipping.

</details>

### 🎨 Design and Theme

The report uses the built-in **Tidal** theme on a dark navy background with white text and glowing blue cards.

| Swatch | Colour | Hex | Used for |
|:-:|---|---|---|
| 🟦 | Midnight Navy | `#031B3A` | Backgrounds |
| 🔷 | Deep Blue | `#0B4F9E` | Headers, primary bars |
| 🔹 | Royal Blue | `#0B72D7` | Cards, accents |
| 💠 | Electric Cyan | `#2EC4FF` | Highlights, glow |
| 🩵 | Sky Blue | `#54B5FB` | KPI values, secondary charts |

Custom icons (sales bars, money bag, boxes, discount tag, location pin, category tag, order receipt) are added to every KPI and chart so the dashboard is friendly and easy to scan.


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="insights"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:0B72D7,100:2EC4FF&text=KEY%20INSIGHTS&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Key Insights"/>

### 📌 Overall

| Metric | Value |
|---|---|
| Total Sales | **about 1.82M** |
| Total Profit | **about 221.5K** |
| Total Quantity | **30,220 units** |
| Average Discount | **about 15.5%** |
| Unique orders | **3,958** |

### 🏷️ By Category

| Category | Sales | Profit | Avg Discount |
|---|---:|---:|---:|
| 🥇 Technology | about 636.7K | about 109.3K | about 13.1% |
| 🪑 Furniture | about 592.1K | about 14.6K | about 17.2% |
| 📎 Office Supplies | about 588.6K | about 97.7K | about 15.6% |

### 🗺️ By Region

| Region | Sales | Profit |
|---|---:|---:|
| 🌟 West | about 552.1K | about 77.6K |
| East | about 521.9K | about 67.8K |
| Central | about 422.1K | about 34.5K |
| South | about 321.4K | about 41.6K |

### 🔍 What Stands Out

> 🥇 **Technology is the star:** highest sales and highest profit, with the lowest average discount.

> ⚠️ **Furniture sells a lot but earns very little profit**, and it gets the highest discounts.

- 📉 **Tables** (about -15.2K) and **Bookcases** (about -3.6K) lose money; **Supplies** is also slightly negative.
- 🏆 **Copiers, Phones and Accessories** are the most profitable sub-categories.
- 🌟 **West** leads in both sales and profit. **Central** has more sales than South but **lower profit**, so its margins are weaker.
- 📈 **Profit grew every year**, from about 37.7K in 2014 to about 69.7K in 2017, and sales recovered strongly after a dip in 2015.
- 🧑‍💼 The **Consumer** segment brings the most sales (about 941.6K), followed by Corporate and Home Office.
- 📍 **California** and **New York** are the top states by sales.
- 🔴 About **1,480 of 7,913** order lines (roughly 19%) are loss-making.

### ✅ Recommendations

| # | Action |
|:-:|---|
| 1 | **Review discounts on Furniture**, especially Tables and Bookcases, because high discounts are linked with losses. |
| 2 | **Push Technology** (Phones, Copiers, Accessories) with more marketing because it is the most profitable. |
| 3 | **Investigate the Central region** to find out why profit is low compared with its sales. |
| 4 | **Protect the West and East** regions, which together bring most of the profit. |
| 5 | **Track loss-making orders** using the Order Details page and fix pricing or shipping issues. |

<br/>

<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:031B3A,100:0B4F9E&text=TOOLS%20%26%20HOW%20TO%20USE&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Tools and How to Use"/>

### 🛠️ Tools and Features

- 🟦 **Power BI Desktop** for data modelling, visuals and the report
- 🎨 **Tidal theme** with a custom dark-blue background and white text
- 🖼️ **Custom icons and a designed home page** for a polished, app-like feel
- 🔗 **Page navigation cards** on the home page
- 🎛️ **Slicers and customised visual interactions** for filtering
- 🗓️ **Auto date tables** for Year, Quarter, Month and Day analysis
- 🔎 **Report-level filter** on Ship Mode

### 🚀 How to Use

1. Download or clone this repository.
2. Open **`pr1_power_bi_salesdataset.pbix`** in **Power BI Desktop**.
3. Start on the **HOME** page and click a card to move between pages.
4. Use the **Region** and **Category** slicers to explore the data.
5. Open **ORDER DETAILS** to check individual orders.

### 📁 Project Structure

```text
📦 Superstore-Sales-Dataset
 ┣ 📜 pr1_power_bi_salesdataset.pbix   ← Power BI report
 ┣ 📂 screenshots
 ┃ ┣ 🖼️ 01_home_page.png
 ┃ ┣ 🖼️ 02_sales_dashboard.png
 ┃ ┗ 🖼️ 03_order_details.png
 ┗ 📜 README.md
```


<div align="right"><a href="#top">⬆️ Back to top</a></div>

<br/>

<a id="conclusion"></a>
<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:0B72D7,100:031B3A&text=CONCLUSION&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Conclusion"/>

This project shows how a plain sales table can become a clear, interactive business story in Power BI. The report makes it easy to see that **Technology drives profit**, **Furniture needs better pricing and discount control**, and **the West region leads while Central needs attention**. It also shows steady **profit growth from 2014 to 2017**.

Along the way the project covered the full Power BI workflow: **data modelling, KPI design, chart selection, slicers, visual interactions, navigation, theming and custom icons**.

**🔭 Future improvements**

- Add a **trend (line) chart** for monthly sales and profit.
- Add **State or map visuals** for deeper location analysis.
- Add a **Segment** slicer and a **Year** slicer.
- Create **DAX measures** for profit margin % and year-over-year growth.

<br/>

<img src="https://capsule-render.vercel.app/api?type=slice&height=90&color=0:031B3A,100:2EC4FF&text=FEEDBACK&fontColor=ffffff&fontSize=28&fontAlign=50&fontAlignY=50" width="100%" alt="Feedback"/>

Your feedback helps this project get better. 💙

- ⭐ Liked it? **Star the repository.**
- 🐞 Found a wrong number? **Open an issue.**
- 💡 Have an idea for a new chart, page or KPI? **Share a suggestion.**
- 🔀 Want to improve it? **Fork the repo and send a pull request.**

<br/>

<div align="right"><a href="#top">⬆️ Back to top</a></div>

<div align="center">

![Author](https://img.shields.io/badge/Author-Kavita%20Khushalani-0B72D7?style=for-the-badge&logo=powerbi&logoColor=white)
![Built with](https://img.shields.io/badge/Built%20with-Power%20BI-031B3A?style=for-the-badge&labelColor=0B4F9E)
![Made with love](https://img.shields.io/badge/Made%20with-%F0%9F%92%99-54B5FB?style=for-the-badge&labelColor=031B3A)

<sub>Made with 💙 using Power BI</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:2EC4FF,50:0B4F9E,100:031B3A&section=footer&reversal=true" width="100%" alt="footer"/>

</div>
