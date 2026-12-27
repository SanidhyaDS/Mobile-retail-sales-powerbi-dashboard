# 📱 Mobile Retail Sales Analytics Dashboard (Power BI)

An interactive, end-to-end **Microsoft Power BI** business intelligence dashboard analyzing **3,835 mobile retail transactions** across major Indian cities (**October 2021 – October 2024**). Engineered with a custom **Neon Shine Dark Theme (`1920×1080`)** and custom-animated KPI icons to uncover revenue drivers, brand market share, regional demand, customer ratings, and digital payment trends.

## 🎥 Interactive Dashboard Demo
<!-- DRAG & DROP YOUR .MP4 VIDEO DEMO ON THE EMPTY LINE BELOW IN THE GITHUB EDITOR -->
https://github.com/user-attachments/assets/67a2e3e8-93a4-4a42-9d5f-3ff25f44f5a0


## 🖼️ Dashboard Preview
<!-- OPTION A: Keep the line below if your screenshot is uploaded at assets/Mobile_sales_dashboard.png -->
<!-- OPTION B: Or delete the line below and drag & drop your .png file directly here in GitHub -->
![Mobile Retail Sales Dashboard Preview](Mobile-Retail-Sales-Dashboard/Assets/Mobile_sales_dashboard.png)

---

## 🎯 Project Overview & Objectives
* **💰 Revenue & Volume Tracking:** Monitor Total Sales (`₹`), Total Units Sold, Total Transactions, and Average Selling Price across multi-year retail operations.
* **🏆 Brand & Model Benchmarking:** Compare revenue and unit share across five leading smartphone manufacturers (**Apple, Samsung, OnePlus, Vivo, and Xiaomi**).
* **📅 Seasonality & Weekly Cadence:** Identify peak buying months and chronological day-of-week sales trends (Monday through Sunday).
* **💳 Payment & Customer Experience:** Evaluate payment mode adoption (**UPI, Cash, Credit Card, Debit Card**) alongside 1–5 star customer satisfaction ratings.

---

## 🏗️ Project Architecture & Workflow

```text
┌──────────────────────────┐     ┌─────────────────────────────┐     ┌──────────────────────────┐
│   1. Raw Data Source     │────▶│   2. ETL & Power Query      │────▶│  3. Data Model & DAX     │
│  Mobile_Sales_Data.xlsx  │     │  • Standardized Day Names   │     │  • Total_Sales (₹769M)   │
│  (3,835 Rows | 11 Cols)  │     │  • Chronological Day Sort   │     │  • Total_Quantity (19K)  │
└──────────────────────────┘     │  • Data Type Validation     │     │  • Average_Price (₹40K)  │
                                 └─────────────────────────────┘     └────────────┬─────────────┘
                                                                                  │
┌──────────────────────────┐     ┌─────────────────────────────┐                  │
│  5. GitHub Portfolio     │◀────│  4. UI/UX & Motion Design   │◀─────────────────┘
│  • Interactive .pbix     │     │  • Custom 1080p JSON Theme  │
│  • Video Demo & Preview  │     │  • Python-Animated KPI GIFs │
└──────────────────────────┘     └─────────────────────────────┘
```

---

## 📂 Dataset Information (`Mobile_Sales_Data.xlsx`)
* **📊 Volume & Granularity:** `3,835` transaction-level retail records (`11` attributes).
* **🗓️ Time Period:** October 2021 – October 2024.
* **🌏 Geographic Coverage:** Major Indian retail hubs including Delhi, Mumbai, Bangalore, Hyderabad, Chennai, Kolkata, and Pune.

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Transaction ID` | Text | Unique identifier for each retail order |
| `Date` | Date | Transaction purchase date |
| `Day Name` | Text | Standardized day of the week (`Monday` – `Sunday`) |
| `Month` / `Year` | Text / Whole Number | Calendar period attributes for seasonal slicing |
| `Brand` | Text | Smartphone brand (`Apple`, `Samsung`, `OnePlus`, `Vivo`, `Xiaomi`) |
| `Model` | Text | Specific device model (e.g., `iPhone SE`, `OnePlus Nord`, `Galaxy Note 20`) |
| `Units Sold` | Whole Number | Quantity of handsets purchased in the order (`19,170` total units) |
| `Price Per Unit` | Currency (`₹`) | Unit retail price in Indian Rupees |
| `City` | Text | Indian city where the sale occurred |
| `Payment Method` | Text | Customer payment mode (`UPI`, `Cash`, `Credit Card`, `Debit Card`) |
| `Customer Rating` | Whole Number | Post-purchase satisfaction rating (`1` to `5` stars) |

---

## 📈 Executive KPI Summary & Business Insights

### 🔢 Headline Metrics
* **💵 Total Sales:** `₹769M` (`₹769,482,630` across all brands)
* **📦 Total Quantity Sold:** `19K` units (`19,170` total devices)
* **🧾 Total Transactions:** `4K` (`3,835` completed orders)
* **🏷️ Average Selling Price:** `₹40K` per handset

### 💡 Key Analytical Findings
1. **🥇 Brand Revenue Leadership:** **Apple** leads overall revenue with **`₹161.62M`** (`3,932` units across `783` transactions), narrowly ahead of **Samsung** at **`₹160.04M`** (`3,923` units across `775` transactions). **OnePlus** (`₹153.72M`), **Vivo** (`₹150.08M`), and **Xiaomi** (`₹143.75M`) maintain strong, balanced market share.
2. **📱 Top-Selling Models:** **iPhone SE** generates the highest model revenue at **`₹60M`**, followed by **OnePlus Nord** (`₹58M`) and **Galaxy Note 20** (`₹56M`).
3. **📆 Seasonality & Weekly Patterns:** Monthly unit sales peak in **July (`1,708` units)**, **March (`1,695` units)**, and **January (`1,672` units)**. Across the week, **Saturday (`₹114.5M`)** and **Monday (`₹113.5M`)** record peak revenue.
4. **💳 Digital Payment Dominance:** **UPI (`26.25%`)**, **Credit Card (`25.03%`)**, and **Debit Card (`22.83%`)** combine for **~74.1%** of all transactions, outpacing **Cash (`25.89%`)**.
5. **⭐ High Customer Satisfaction:** **5-star (`311`)** and **4-star (`185`)** ratings dominate customer feedback, reflecting strong product satisfaction across all five brands.

---

## 🎨 Custom UI/UX & Motion Engineering
* **🌌 Neon Shine Custom Theme (`themes/MobileSales_NeonShine_1080p.json`):** Built a bespoke Power BI JSON theme for `1920×1080` displays pairing an obsidian canvas (`#070913`) and midnight indigo cards (`#10162F`) with glowing neon cyan (`#00F0FF`) borders and brand-mapped accents.
* **🎞️ Python-Generated Animated KPI Icons (`assets/`):** Programmatically generated seamless 32-frame looping `.gif` icons using **Python (`Pillow` & `NumPy`)** matched to the `#10162F` card surface (`total_sales.gif`, `Quantity_DarkTech_Animated.gif`, `Transaction_DarkTech_Animated.gif`, and `AVG_DarkTech_Animated.gif`).

---

## 🧮 Core DAX Measures & Calculated Columns
```dax
Total_Sales = SUMX('Mobile Sales', 'Mobile Sales'[Units Sold] * 'Mobile Sales'[Price Per Unit])

Total_Quantity = SUM('Mobile Sales'[Units Sold])

Transaction = COUNTROWS('Mobile Sales')

Average_Price = AVERAGE('Mobile Sales'[Price Per Unit])

Day Number = SWITCH('Mobile Sales'[Day Name], "Monday", 1, "Tuesday", 2, "Wednesday", 3, "Thursday", 4, "Friday", 5, "Saturday", 6, "Sunday", 7)
```

---

## 🗂️ Repository Structure
```text
├── assets/
│   ├── Mobile_sales_dashboard.png          # High-resolution dashboard screenshot
│   ├── total_sales.gif                     # Animated Total Sales KPI icon
│   ├── Quantity_DarkTech_Animated.gif      # Animated Total Quantity KPI icon
│   ├── Transaction_DarkTech_Animated.gif   # Animated Transaction KPI icon
│   └── AVG_DarkTech_Animated.gif           # Animated Average Price KPI icon
├── themes/
│   └── MobileSales_NeonShine_1080p.json    # Custom Power BI 1080p Neon Shine theme
├── Mobile_Sales_Data.xlsx                  # Source retail dataset (3,835 rows)
├── Mobile_Sales_Dashboard.pbix             # Power BI Desktop report file
└── README.md                               # Project documentation
```

---

## 🚀 How to Explore Locally
1. Click **`Mobile_Sales_Dashboard.pbix`** in this repository and select **Download raw file**.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the **Month Slicer** on the left or click any brand, city, or payment slice to interactively cross-filter the report.

---

## 👤 Author
* * **Sanidhya Shekhar** — [LinkedIn Profile](https://www.linkedin.com/in/sanidhya-shekhar) | [GitHub Profile](https://github.com/SanidhyaDS)




