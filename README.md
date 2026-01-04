# 📊 Multi-Sector Sales Performance & Variance Analytics

![Power BI](https://img.shields.io/badge/Power_BI-Data_Visualization-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Analytics](https://img.shields.io/badge/Analytics-Enterprise_Insights-blue?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Portfolio-Business_Intelligence-green?style=for-the-badge)

## 🖼️ Dashboard Preview
![Dashboard Preview](https://github.com/risvanarahim0203-RIZU/Global-Sales-Performance-Analytics/blob/main/Dashboard%20-%20Sales%20Sector.PNG?raw=true)

> **Note:** This is a fully interactive, filter-driven dashboard designed for executive-level performance tracking and strategic variance analysis.

---

## 💼 Business Problem Statement
In large-scale commercial operations spanning multiple sectors (Healthcare, Education, Energy) and regions, leadership often lacks a unified view of performance against financial targets. Without centralized tracking, identifying which specific categories or divisions are underperforming becomes a manual, error-prone task. 

This analysis is critical for **Sales Directors, Regional Managers, and Operations Leads** to:
* Pinpoint revenue leakage and performance gaps.
* Assess forecast accuracy vs. actual outcomes.
* Reallocate resources to high-growth sectors and high-performing product categories.

## 🎯 Objective of the Analysis
The primary goal of this dashboard is to provide a comprehensive evaluation of sales health across the organization. Specifically, it aims to:
* Measure **Actual vs. Target** achievement to identify specific areas of underperformance.
* Analyze **Year-to-Date (YTD)** and **Prior Year (PY)** trends to assess organizational growth.
* Provide granular visibility into product categories and regional contributions.
* Facilitate data-driven decision-making for budget adjustments and quarterly strategic planning.

## 🔍 Dataset Overview
The analysis is built upon a multi-dimensional enterprise dataset covering the period from **January 2019 to September 2024**.
* **Key Entities:** Regions (North, South, East, West), Sectors (Healthcare, Education, Energy), and Divisions (Aster, Bellis, Calla).
* **Product Categories:** Machine, Projects, Services, Consumables, and Parts.
* **Fact Data:** Integrated records of Actual Sales, Forecasted Sales, and Targeted Sales.
* **Fiscal Logic:** Configured with a custom Fiscal Year starting in **June** to align with corporate reporting cycles.

## 📈 Key KPIs
* **Actual Sales:** Total revenue generated during the selected period.
* **Actual vs. Target %:** A critical variance metric indicating the percentage of the set goal achieved (Organization-wide average: ~96%).
* **Forecast vs. Target %:** A predictive metric measuring the alignment between projected outcomes and organizational goals.
* **YTD Actuals:** Cumulative sales from the start of the fiscal year to the current date.
* **PY Actuals:** Sales performance from the equivalent period in the previous year, used as a growth benchmark.

## 🛠 Analysis Approach & Steps
1.  **Data Preparation & Cleaning:** Structured raw multi-source data into a clean, tabular format, ensuring date consistency and correcting anomalies in sales records.
2.  **Data Modeling:** Implemented a robust **Star Schema**, connecting a central Sales Fact table to specialized Dimension tables (Date, Region, Sector, Division, and Category).
3.  **Fiscal Calendar Engineering:** Developed custom fiscal year logic in Power Query to support reporting requirements (June – May fiscal cycle).
4.  **DAX Development:** Engineered complex DAX measures for Time Intelligence (YTD, PY, YoY Growth) and dynamic variance calculations.
5.  **Visualization & UI/UX:** Designed a high-contrast executive interface using a structured grid layout and intuitive slicers for "Region," "Sector," and "Category."

## 🧩 Dashboard Highlights
* **Executive Summary Cards:** Immediate "at-a-glance" visibility into core metrics and percentage variances.
* **Actual Sales vs. Target Trend:** A combo chart visualizing monthly performance against goals, identifying seasonal volatility and trend shifts.
* **Actual Sales by Category (Treemap):** Highlights the "Machine" category as the primary revenue driver (approx. 740M+).
* **Sector Performance Analysis:** Bar charts showing that while "Education" leads in target achievement (96.8%), "Energy" requires more focused intervention (94.9%).
* **Regional Breakdown:** Visualizes geographic contribution, allowing for localized resource optimization.

## 🔍 Key Findings & Insights
* **Target Achievement:** The organization is operating at **95.97%** of its global target, indicating a slight underperformance that requires strategic review.
* **Category Concentration:** The **Machine** category contributes the vast majority of revenue (over 65% of total sales), making the business highly reliant on capital equipment sales.
* **Sector Growth:** The **Education** sector shows the highest resilience and alignment with targets (96.77%), while the **Energy** sector exhibits the largest variance gap.
* **Predictive Accuracy:** Forecast vs. Target alignment is generally strong, though specific months show significant deviations that suggest a need for better predictive modeling in "Projects" and "Services."

## 💡 Business Impact & Recommendations
* **Strategic Reinvestment:** Increase marketing and sales headcount in the **Energy** sector to bridge the 5% target gap.
* **Product Diversification:** While "Machine" sales are strong, the business should look to grow **Services** and **Consumables** to build more recurring, high-margin revenue streams.
* **Regional focus:** Perform a deep-dive into the "West" region to identify why it lags behind "North" in target achievement despite similar market potential.

## 🛠 Tools & Technologies Used
* **Power BI Desktop:** End-to-end report development and data visualization.
* **DAX (Data Analysis Expressions):** Advanced time intelligence and variance modeling.
* **Power Query (M):** ETL processes and data shaping.
* **Data Modeling:** Star Schema architecture.

## 🏆 Project Outcome
This project demonstrates the ability to transform fragmented raw data into a sophisticated, enterprise-ready analytical tool. It showcases proficiency in:
* Architectural design of scalable data models.
* Advanced business logic implementation via DAX.
* High-impact UI design tailored for executive decision-makers.

---

**Author:** Risvana J A
**Portfolio Note:** This project is part of my professional Data Analytics portfolio, showcasing my expertise in Business Intelligence and strategic performance tracking.
