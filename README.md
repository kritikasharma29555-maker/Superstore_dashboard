# Superstore Dashboard

Interactive Power BI report analyzing supermarket sales performance, customer and product trends, profitability drivers, and shipping operations.

---

## 📑 Table of Contents
- [Executive Overview](#-executive-overview)
- [Key Features & Report Pages](#-key-features--report-pages)
- [Data Model & Calculated Measures](#-data-model--calculated-measures)
- [Key Business Insights](#-key-business-insights)
- [Tech Stack](#-tech-stack)
- [How to View the Report](#-how-to-view-the-report)

---

## 📊 Executive Overview
The dashboard processes enterprise supermarket data to answer critical executive questions regarding revenue generation, regional performance, cost leaks through discounting, and shipping bottlenecks.

- **Total Sales:** $2.33M
- **Total Profit:** $292.30K
- **Overall Profit Margin:** 13%
- **Total Customers:** 804
- **Total Orders:** 5,111
- **Return Rate:** 6%

---

## 📖 Key Features & Report Pages

### 1. Executive Sales Overview
- **KPI Header Cards:** Quick view of Total Sales, Profit, Margin, Customer count, Orders, and Return Rates.
- **Geographic & Category Performance:** Top 10 States by Sales (led by California at $0.46M and New York at $0.31M) and Top 10 Sub-categories (Chairs, Phones, Storage).
- **Monthly Sales Trend:** Time-series analysis tracking monthly revenue fluctuations across the year.

### 2. Product and Customer Performance
- **Customer Analysis:** Ranks top buyers by volume (led by Zuschuss Carroll at $8.03K).
- **Product Insights:** Top products ranked by sales, highlighted by the *Canon imageCLASS* ($62K).
- **Segment & Category Metrics:** Performance split across Consumer ($1.17M), Corporate ($0.72M), and Home Office ($0.44M) segments, paired with category treemaps (Technology, Furniture, Office Supplies).

### 3. Profitability & Returns
- **Discount Impact Analysis:** Line analysis demonstrating profit decay relative to discount levels.
- **Loss Identification:** Highlights top loss-making products to mitigate revenue leakage.
- **Regional & Category Margins:** Profit distribution across West ($110.80K), East ($94.88K), South ($46.75K), and Central ($39.87K) regions.

### 4. Shipping & Operations
- **Order Distribution:** Shipping days breakdown and volume by shipping mode (Standard Class leading at 3.1K orders).
- **Regional Delivery Timelines:** Tracks fulfillment efficiency, averaging ~4 days across Central, South, West, and East regions.

### 5. Detailed Sub-Category Views
- **Furniture:** Sales split across Chairs ($336K), Tables ($208K), Bookcases ($115K), and Furnishings ($96K).
- **Office Supplies:** Deep dive into Storage ($225K), Binders ($207K), Appliances ($108K), and accessories.
- **Technology:** Individual sub-category analysis for Phones ($332K), Machines ($190K), Accessories ($167K), and Copiers ($151K).

---

## 🛠 Data Model & Calculated Measures
The report utilizes a Star Schema data model consisting of a central fact table (`Orders`) connected to dimension tables:
- `Date_Table` (Calendar dimension for time intelligence functions)
- `Orders` (Transaction details, sales, profit, discount, quantity)
- `People` (Regional leadership / management mapping)
- `Returns` (Returned order logs)

**Key DAX Capabilities:**
- Custom profit margin calculations and time-intelligence YoY metrics.
- Dynamic title measures responsive to regional and category slicers.

---

## 💡 Key Business Insights
- **Discount Sensitivity Threshold:** Profitability drops significantly once discounts exceed 20% (0.2), heavily eroding margins across high-volume categories.
- **Driver Categories:** Technology is the primary profit engine ($147K profit), whereas Furniture struggles significantly at just $20K profit due to high freight costs and steep discounting.
- **Core Segment:** The Consumer segment generates $1.17M—more than Corporate and Home Office combined.
- **Logistics Baseline:** Fulfillment efficiency remains stable nationwide, maintaining a reliable average of 4 shipping days across all regions.

---

## 💻 Tech Stack
- **Business Intelligence:** Power BI Desktop
- **Language:** DAX (Data Analysis Expressions)
- **Data Transformations:** Power Query (M)

---

## 🚀 How to View the Report

### Option 1: Quick View
Review the static previews and screenshots directly within this repository if you do not have Power BI installed.

### Option 2: Open Interactively in Power BI Desktop
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/kritikasharma29555-maker/Superstore_dashboard.git

## 📁 Data Source

* **Source:** Public Supermarket / Superstore Sales Dataset (via Kaggle)
* **Dataset File:** Included in repository (`1.30 MB`)
* **Data Scope:** Contains transactional records detailing order IDs, order dates, customer names, product sub-categories, sales revenue, discounts, profit margins, and shipping logistics.
