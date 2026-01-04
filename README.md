# Hospitality Booking & Revenue Performance Analytics 
#### Exploratory Data Analysis (EDA) using Python & Interactive Dashboards in Power BI

## Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Client Requirements](#client-requirements)
- [Dataset Details](#dataset-details)
- [Tools Used 🛠️](#tools-used-🛠️)
- [Data Cleaning and Exploratory Data Analysis (EDA)](#data-cleaning-and-exploratory-data-analysis-eda)
- [Dashboard](#dashboard)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [How to Run This Project](#how-to-run-this-project)
- [Author & Contact](#author--contact)


---

## Overview
The Hotel Booking Performance Analysis project delivers comprehensive insights into hotel operations by examining revenue trends, occupancy patterns, cancellation behavior, customer segmentation, and channel performance across City and Resort hotels.The analysis uncovers high-performing segments (Corporate, Groups) and problem areas (high cancellation channels, short-stay patterns), seasonal occupancy cycles, pricing effectiveness (ADR), stay length distribution (week vs weekend nights), and customer booking preferences by lead time, deposit type, and market segment,providing actionable guidance for data-driven business decision-making.

## Problem Statement
This project focuses on analyzing hotel booking operations using a comprehensive hotel booking dataset (119K+ records) containing realistic revenue, occupancy, cancellation, customer, channel, and stay patterns across City and Resort hotels. The dataset captures common hospitality challenges such as monitoring RevPAR performance, managing cancellation rates (37%), evaluating distribution channels, understanding customer booking behavior, and optimizing stay length distribution.

The core problem addressed is how to transform complex, multi-dimensional hotel booking data into a structured, interactive Business Intelligence solution that enables hotel managers, revenue teams, and executives to Support data-driven decision-making for pricing strategy, cancellation prevention, channel optimization, and stay extension programs

## Client Requirements

1. Revenue & Booking Trend Analysis Dashboard (Executive Overview)

Design an interactive dashboard that displays key KPIs such as Total Revenue, Total Bookings, Occupancy Rate (%), Cancellation Rate (%), Average Daily Rate (ADR), and Revenue per Available Room (RevPAR), along with Booking Trend Analysis by Weekly, Monthly, and Quarterly periods.
Also include Slicers for Hotel Type, Distribution Channel, Reservation Status, and Customer Type.

2. Revenue Performance Analysis by Categories

Develop a Revenue Performance Analysis by Categories dashboard featuring charts for Revenue by Top 10 Countries, Revenue by Distribution Channel, and Revenue by Hotel Type, along with KPIs such as Total Revenue, Total Bookings, Occupancy Rate (%), Cancellation Rate (%), ADR, and RevPAR, analyzed Year-wise.

3. Cancellation and Occupancy Analysis Dashboard

The dashboard should include Cancellation Rate (%) by Monthly and Quarterly, Cancellation Rate (%) for Week Nights and Weekend Nights analyzed Weekly, Monthly, and Quarterly, Cancellation Rate (%) by Customer Type, Market Segment, and Lead Time, and ADR by Repeated Guest.

4 Booking and ADR Trend Analysis Dashboard

Design an interactive dashboard that includes Total Bookings by Repeated Guest and Reservation Status, Occupied Room Nights, ADR, and Average RevPAR, along with Quarterly and Monthly Trends, Stays in Week Nights and Stays in Weekend Nights by Monthly Trend, and ADR by Weekly and Monthly Trend ($).

## Dataset Details
Source of data: GitHub                                                                                                                                                       

Source Size of Dataset:(119291 rows x 31 column)

Cleaned Dataset Size: (112593 rows x 39 column)     


Key fields/variables: Room Id, Revenue, Adr, Hotel Type, Reservation Status, Is Canceled, Total days, Arrival Date, Lead Time, Distribution Channel, Market Segment, Customer Type, Country, Stays in Week Nights, Stays in Weekend Night etc.

## Tools Used 🛠️

- Python 🐍 (Pandas, NumPy, Seaborn, Matplotlib) – used for Exploratory Data Analysis, correlation and statistical visualizations.

- Power BI 📊 – used for interactive data visualization: Dashboard building, KPI cards, Charts, Slicers, Visualizations

## Data Cleaning and Exploratory Data Analysis (EDA)

- Reviewed data types and dataset shape
- Analyzed descriptive statistics to understand distributions and variability
- Cleaned data by removed negative Adr, Revenue values, Missing values of Agent and Children column filled with zero, missing country with frequent country, and invalid coluumn name with proper names.
- Executed data type conversions to ensure analytical accuracy

-  Performed Exploratory data Analysis (EDA)by analyzing univariate, bivariate, numerical, correlation and statistical analysis to understand data distributions, relationships, trends, outliers, and key drivers.
- Applied time-series analysis to identify trends and seasonal patterns over time for better forecasting and decision-making. 

## Dashboard
POWERBI Dashboard Shows:

1️⃣ Executive Summary & Trend Analysis Dashboard:
Provides a consolidated view of key KPIs (Total Bookings, Total Revenue, ADR, RevPAR, Occupancy, and Cancellation Rate) and their weekly, monthly, and quarterly trends for quick performance assessment.

2️⃣ Revenue Performance Analysis by Categories Dashboard:
Analyzes revenue contribution across hotel type, room type, booking channel, and customer segment to identify high- and low-performing categories.

3️⃣ Cancellation & Occupancy Analysis Dashboard:
Examines cancellation rates and occupancy patterns by lead time, customer type, and booking channel to uncover demand volatility and revenue leakage.

4️⃣ Booking & ADR Trend Analysis Dashboard:
Tracks booking volume and Average Daily Rate trends over time to evaluate demand behavior, pricing effectiveness, and seasonality impact.

![Executive Summary](snapshots/Excecutive%20Summary.png)
![Revenue by Categories](snapshots/Revenue%20by%20Categories.png)
![Cancellation and Occupancy Analysis](snapshots/Cancellation%20and%20Occupancy%20Analysis.png)
![Booking and ADR Trend Analysis](snapshots/Booking%20and%20ADR%20Trend%20Analysis.png)
![Key Insights and Recommendations](snapshots/Key%20Insights%20and%20Recommendations.png)

## 💡Key Insights
1️⃣ Revenue seasonality hides occupancy weakness – Mid-year sees ADR & RevPAR spikes from leisure demand, but high lead-time cancellations cut realized occupancy, causing revenue leakage despite strong topline.

2️⃣ Lead time inflates demand but erodes realization – Bookings made 30+ days early boost forecast visibility but show high cancellation rates, while short lead-time stays convert better and sustain occupancy.

3️⃣ Pricing power depends on booking certainty – ADR peaks in last-minute, in-season bookings; yet RevPAR drops when cancellations rise, proving realized bookings matter more than price levels.

4️⃣ OTA dominance drives volume, not profitability – OTAs fuel booking counts but add volatility, cancellations, and lower margins, reducing control over demand quality and forecast accuracy.

5️⃣ Business base stabilizes, leisure drives swings – Weekday corporate stays anchor occupancy, while weekend leisure spikes seasonally but cancels often, creating uneven revenue flow.


## 🎯Business Recommendations
1️⃣ Enforce lead-time–based cancellation rules – Add prepayment or shorter cancellation windows for 30+ day bookings to plug realization gaps.

2️⃣ Redefine metrics to booking quality – Track net check-outs and realized room nights instead of raw bookings to guide accurate forecasting and pricing.

3️⃣ Cut OTA dependence via direct perks – Offer loyalty rewards, late checkout, or room upgrades on direct channels to build commitment and protect margins.

4️⃣ Link dynamic pricing with booking behavior – Charge premiums for short-lead, high-demand stays and give limited early-bird offers only where risk is low.
5️⃣ Boost off-season with business demand – Use long-stay, MICE, and corporate rate plans to stabilize occupancy and revenue consistency year-round.

 ## Tools Used 🛠️


- Python 🐍 (Pandas, NumPy, Seaborn, Matplotlib) – used for Exploratory Data Analysis, correlation and statistical visualizations.

- Power BI 📊 – used for interactive data visualization

## How to Run This Project

1. Clone the Repository:
```bash
git clone https://github.com/Anjaneyak24/hospitality-booking-revenue-analytics.git
```
2. Click the links below to open the Python scripts:
- [data_cleaning_and_eda](python_script/data_cleaning_and_eda.ipynb)


3. Click the link below to view the POWERBI Dashboards
 - [hospitality_booking_revenue_analytics.pbix](dashboards/hospitality_booking_revenue_analytics.pbix)

4. Click the link below to view Dataset
 - [hotel data1](dataset/hoteldata1.csv)

 5. Click the link below to view all eda and dashboard snapshots
 - [dashboards](dataset/dashboards)

## Author & Contact

**Anjaneya K**  
_Data Analyst_  | Business Analyst

📧 Email: anjaneya.data@gmail.com

📞 Phone No. : 8123499976