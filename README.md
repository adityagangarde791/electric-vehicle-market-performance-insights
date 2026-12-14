# Electric Vehicle Market Performance & Insights

An end-to-end Business Intelligence and data visualization project built in **Tableau Public** analyzing global electric vehicle (EV) adoption, battery technologies, pricing tiers, and manufacturing trends from **2018 to 2026**.

---

## Live Project Links
* **Interactive Tableau Public Dashboard:** [View Dashboard](https://public.tableau.com/views/ElectricVehicleMarketPerformanceInsights_17972301814570/EVMarketPerformanceDashboard?:language=en-US&:sid=&:display_count=n&:origin=viz_share_link)
* **11-Point Tableau Public Story:** [View Story](https://public.tableau.com/shared/BKSMKHYR7?:display_count=n&:origin=viz_share_link)
* **Project Walkthrough Demo Video:** [Watch Demo Video](https://drive.google.com/file/d/1j1Myer2GIH2u_aQOUYv1LeqmkoPeih1a/view?usp=drive_link)

---

## Dataset Overview
* **Source File:** `ev_market_train.csv`
* **Scale:** `200,000` rows × `39` columns (`1,99,999` unique EV records)
* **Coverage:** `200` EV manufacturers | `15` vehicle categories | `10` manufacturing countries | Model Years `2018–2026`

---

## Key Analytical Findings
* **Market Scale & Momentum:** Tracks `1,99,999` unique EV records across `200` manufacturers with a fleet-wide average driving range of **324.5 km** and average battery capacity of **78.24 kWh**, maintaining steady annual sales (~166M–177M units/year) with peaks in **2019** and **2024**.
* **High-Volume Segments:** **Two-Wheeler Scooters** (~19,600+ records) lead unit volume, followed closely by **Sedans**, **Hatchbacks**, and **Compact SUVs** (~17,100–17,200 records each).
* **Dominant Battery Chemistries:** **NMC (`67,673`)** and **LFP (`64,036`)** together power over **65%** of all EV models, ahead of **NCA (`34,099`)**, **Sodium-Ion (`20,089`)**, and **Solid-State (`14,103`)**.
* **Balanced Global Manufacturing:** Production is evenly distributed across **10 global hubs**, led by **India (`20,231`)**, **South Korea (`20,138`)**, the **United Kingdom (`20,098`)**, the **United States (`20,086`)**, and **China (`20,052`)**.
* **Battery-to-Range & Pricing:** Linear regression trend lines confirm a strong positive correlation between battery capacity (kWh) and driving range (km), while box-and-whisker plots highlight affordable entry pricing in **Two-Wheelers** and **Micro City Cars** versus high price dispersion in **Electric Buses**, **Trucks**, and **Luxury SUVs**.

---

## Dashboard & Story Architecture
* **4 Executive KPI Cards:** Total EV Records, Total Manufacturers (`COUNTD`), Average Driving Range (`AVG`), and Average Battery Capacity (`AVG`).
* **9 Interactive Visualizations:** Yearly Sales Line Chart, Manufacturer Ranked Bar Chart, Vehicle Category Bar Chart, Battery Technology Donut Chart, Manufacturing Country World Map, Manufacturer vs. Category Heatmap, Battery Capacity vs. Range Scatter Plot with Trend Lines, EV Price Box Plot, and Featured Electric Mobility Insight Card.
* **4 Global Dropdown Filters:** `Manufacturer`, `Category`, `Model Year`, and `Manufacturing Country` synchronized across all views.
* **11-Point Tableau Story (`EV Market Insights Story`):** Sequential narrative guiding stakeholders from the executive overview to strategic recommendations.

---

## Author
* **Name:** Aditya Gangarde
* **Tools Used:** Tableau Public, Microsoft Excel / CSV, GitHub
