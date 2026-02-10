# RFM Customer Segmentation

## Project Description
This project focuses on segmenting FLO’s omnichannel customers using RFM (Recency, Frequency, Monetary) analysis in order to develop data-driven marketing strategies. The goal is to understand customer purchasing behavior, identify high-value and at-risk customer groups, and support targeted marketing decisions.

## Dataset

The dataset contains purchase history of 19,945 omnichannel customers who made transactions between 2020 and 2021. It includes both online and offline shopping behavior and consists of 12 variables such as order dates, total order counts, total spending amounts, sales channels, and product category interests.

## Methodology

The project follows these main steps:

1. Exploratory Data Analysis (EDA) to understand the data structure and quality.
2. Data preprocessing including date conversions and creation of total order and total spending variables.
3. Calculation of RFM metrics at the customer level.
4. Scoring of RFM metrics using quantile-based segmentation.
5. Creation of customer segments based on RF scores.
6. Analysis of segments and generation of customer lists for targeted marketing actions.
