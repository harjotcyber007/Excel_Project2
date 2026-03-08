Coffee Sales Excel Dashboard
Project Overview

This project demonstrates an interactive Excel dashboard designed to analyze coffee sales performance across customers, countries, and product categories.

The dashboard allows users to explore trends in sales using interactive filters and visualizations.

Dataset

The dataset contains approximately 1000 sales records distributed across multiple sheets:

Orders

Customers

Products

Lookup tables

Dashboard

The dataset includes attributes such as:

Column	Description
Order Date	Date of purchase
Customer Name	Customer identity
Country	Customer location
Coffee Type	Product category
Roast Type	Coffee roast level
Size	Package size
Unit Price	Price per unit
Sales	Total transaction value
Data Preparation

The following steps were performed to prepare the dataset:

Converted raw data into Excel Tables

Removed duplicate entries

Standardized date and currency formatting

Enriched order data using XLOOKUP and INDEX MATCH

Example lookup formula:

=XLOOKUP(CustomerID, customers!A:A, customers!C:C)
Data Analysis Techniques

The project demonstrates several Excel analytical techniques:

XLOOKUP

INDEX MATCH

Multiple IF logic

Pivot Tables

Pivot Charts

Data formatting

Table transformations

Dashboard Features

The dashboard provides the following insights:

Sales Analysis

Total Sales Over Time

Sales by Coffee Type

Sales by Country

Top Buyers Across Countries

Interactive Filters

Order Date Timeline

Roast Type Slicer

Size Slicer

Loyalty Card Filter

These filters allow dynamic exploration of sales patterns.

Visualization Types

The dashboard includes multiple chart types:

Line chart for sales trends

Column chart for product comparison

Horizontal bar chart for top buyers

Bar chart for country-level sales

Tools Used

Microsoft Excel

Pivot Tables

Pivot Charts

XLOOKUP

INDEX MATCH

Dashboard design

Key Learning Outcomes

This project demonstrates the ability to:

Clean and structure raw datasets

Combine multiple tables using lookup functions

Build interactive Excel dashboards

Communicate business insights through data visualization
