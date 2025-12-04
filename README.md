# COVID-19-Analytics-Forecasting-Dashboard
A Power BI Project Showcasing Data Cleaning, Time-Series Analysis, Forecasting &amp; Insight Storytelling

# 📌 Project Overview

This project analyzes COVID-19 case trends and vaccination progress for a selected country (India).
It demonstrates end-to-end BI workflow skills — from data preparation to advanced DAX, rolling averages, month-over-month analysis, and forecasting using Power BI’s built-in Analytics tools.

A narrative insight section summarizes trend shifts and evaluates forecast reliability, reflecting real-world reporting practices used in business dashboards.

# 🎯 Key Objectives

Clean and filter global COVID-19 data for a target country

Create analytical DAX measures for rolling averages & cumulative metrics

Project future new cases using a 30-day forecast model

Measure month-over-month case growth

Present expert-level insights in a narrative format

Build an interactive, easy-to-understand Power BI dashboard

# 📊 Core Features
✔ Data Cleaning & Transformation

Removed unused columns

Standardized data types

Filtered dataset to India

Prepared dataset for time-intelligence functions

# ✔ Advanced DAX Measures

# 7-Day Rolling Average of New Cases
7DayAvg =
AVERAGEX(
    LAST7DAYS('Covid'[Date]),
    'Covid'[NewCases]
)

# Cumulative Vaccinations
CumVacc =
CALCULATE(
    SUM('Covid'[Vaccinations]),
    FILTER(ALL('Covid'), 'Covid'[Date] <= MAX('Covid'[Date]))
)

# Month-over-Month % Change
MoM =
DIVIDE(
    SUM('Covid'[NewCases]) -
    CALCULATE(SUM('Covid'[NewCases]), DATEADD('Covid'[Date], -1, MONTH)),
    CALCULATE(SUM('Covid'[NewCases]), DATEADD('Covid'[Date], -1, MONTH))
)

# ✔ 30-Day Forecasting (Power BI Analytics Pane)

Added forecast line on time-series visual

Tuned confidence interval (80–95%)

Used rolling average to smooth noise

Evaluated reliability using confidence-band width

🧠 Insights & Interpretation
# 🔹 Trend Analysis

The 7-day rolling average highlights short-term shifts in case numbers, smoothing out reporting irregularities.
Recent observations show [increase/decrease/stability], suggesting a [rising/declining/steady] trend.

# 🔹 Forecast Reliability

The 30-day forecast provides a directional view of expected cases.
Short-term predictions show higher accuracy, while longer-term projections carry wider uncertainty bands.

# 🔹 Narrative Summary (included in dashboard)
The 7-day average indicates a noticeable shift in recent COVID-19 case trends. 
The 30-day forecast suggests expected case movement with moderate reliability. 
Short-term projections remain more accurate, while confidence decreases further into the forecast window.

# 🛠️ Tools & Technologies
Category	                       Tools
Data Visualization	        Power BI Desktop
Data Cleaning	              Power Query (M)
Modeling	                  DAX (Time Intelligence, Rolling Metrics)
Forecasting	                Power BI Analytics → Forecast
Documentation	              Markdown (GitHub)
