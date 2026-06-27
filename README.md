# DSA 3050A – Business Intelligence & Visualization Practical Examination

* **Student:** *Chiadika Elue*
* **Student Number:** *670280*
# Project Overview

This project demonstrates the application of Business Intelligence techniques using Microsoft Power BI and Power Query.

The objective was to transform a raw real-world dataset into a clean, structured dataset suitable for business analysis and decision-making. After cleaning and transforming the data in Power Query, an interactive Power BI dashboard was developed to visualize key business metrics and provide actionable insights.


# Business Scenario

For this project, I assumed the role of a **Business Intelligence Analyst** for a hotel management company.

Management required an analysis of hotel booking patterns to better understand customer behaviour, booking trends, cancellations, and market performance in order to support strategic decision-making.


# Dataset Information

**Dataset Name**

Hotel Booking Demand Dataset

Number of rows: 119,390 
Number of columns: 32 

**Source**

https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

**Dataset Description**

The dataset contains booking records for both City Hotels and Resort Hotels. It includes information about customer demographics, booking channels, reservation dates, cancellation status, room types, average daily rates, and other booking-related attributes.


# Software Used

* Microsoft Power BI Desktop
* Power Query Editor
* GitHub


# Question 1 – Power Query Data Preparation

The following data preparation tasks were completed:

## Basic Data Cleaning

* Renamed unclear column names.
* Corrected column data types.
* Removed duplicate records.
* Removed blank rows.
* Trimmed and cleaned text fields.
* Replaced inconsistent values.
* Removed unnecessary columns.

## Intermediate Transformations

* Split columns where appropriate.
* Merged related columns.
* Created custom columns.
* Created conditional columns.
* Extracted Year, Month, Quarter, and Day from date fields.
* Filtered records using multiple conditions.
* Sorted data.
* Added an Index column.

## Advanced Power Query Tasks

The following advanced tasks were completed:

* Column Profiling
* Reference Query
* Unpivot Columns
* Parameter Creation
* Business Categories using Conditional Logic


# Question 2 – Dashboard Development

The dashboard contains:

* Three KPI Cards
* Clustered Bar Chart
* Clustered Column Chart
* Line Chart
* Donut Chart
* Table Visual
* Matrix Visual
* Map Visual
* Treemap
* Stacked Column Chart

The dashboard was formatted using consistent colours, titles, labels, and layout to improve readability and usability.



# Question 3 – Dashboard Interactivity

The dashboard includes:

* Hotel slicer
* Arrival Year slicer
* Market Segment slicer
* Drill-down functionality
* Cross-filtering between visuals


# Business Insights

1. City Hotels dominate bookings

City Hotels recorded significantly more bookings than Resort Hotels, with approximately 79,330 bookings compared to 40,060 bookings. This suggests that urban accommodation has stronger demand than resort accommodation.

2. Online travel agencies are the main booking source

The Online TA market segment generated the highest number of bookings, outperforming Direct, Groups, Corporate, and other channels. This indicates that online travel agencies are the hotel's most important customer acquisition channel.

3. Most guests are transient customers

Transient customers account for about 75% of all bookings, making them the largest customer group by a wide margin. This shows that the business relies primarily on individual travelers rather than groups, contracts, or transient-party bookings.



# Repository Contents



HotelBookingBI/
│
├── MidSemExam.pbix
├── dataset.csv
├── README.md
│
└── Screenshots/
    ├── raw_dataset.png
    ├── power_query_editor.png
    ├── applied_steps.png
    ├── applied_steps2.png
    ├── column_profiling.png
    ├── final_cleaned_dataset.png
    ├── unpivot_columns.png
    ├── reference_query.png
    ├── parameter.png
    ├── business_categories.png
    ├── dashboard.png
    ├── cross_visualization.png
    ├── cross_visualization2.png



# Conclusion

This project demonstrates the complete Business Intelligence workflow, beginning with raw data preparation in Power Query and ending with an interactive Power BI dashboard. The dashboard provides meaningful insights into hotel booking trends, customer behaviour, and business performance, enabling data-driven decision-making.


# Academic Integrity

The dataset used in this project is a publicly available real-world dataset obtained from Kaggle. No synthetic, AI-generated, fabricated, or artificially modified data was used.
