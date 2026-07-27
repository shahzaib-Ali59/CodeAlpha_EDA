# CodeAlpha - Exploratory Data Analysis (Task 2)

## Overview
This project is submitted as part of the CodeAlpha Data Analytics Internship.
The task involves performing Exploratory Data Analysis (EDA) on a dataset of
1000 books collected via web scraping (Task 1), to understand its structure,
identify patterns, and test hypotheses using statistics and visualization.

## Objective
- Ask meaningful questions about the dataset before analysis
- Explore the data structure, including variables and data types
- Identify trends, patterns, and anomalies within the data
- Test hypotheses and validate assumptions using statistics and visualization
- Detect potential data issues or problems

## Dataset
The dataset (books_data.csv) contains 1000 books with three columns:
title, price (in GBP), and rating (1-5). It was originally collected via
web scraping in a separate project (CodeAlpha_WebScraping).

## Tools and Libraries
- Python 3
- Pandas - for data exploration and structure analysis
- Matplotlib - for visualizations (histograms, scatter plots)

## Analysis Performed
1. Checked dataset structure (shape, data types) using info() and describe()
2. Checked for missing values and duplicate rows
3. Visualized the distribution of book prices using a histogram
4. Visualized the distribution of book ratings using a histogram
5. Tested the hypothesis that price and rating are related, using both
   a correlation coefficient and a scatter plot

## Key Findings
- The dataset had no missing values and no duplicate rows
- Book prices were roughly uniformly distributed across the £10-£60 range
- Ratings were roughly evenly distributed across all five rating levels
- Price and rating showed no meaningful correlation (correlation coefficient
  of approximately 0.03), and the scatter plot confirmed no visible pattern
- These findings are consistent with the dataset being randomly generated
  for web scraping practice purposes, as stated by the source website

## Files in this Repository
| File | Description |
|------|-------------|
| Task2_data_analytics_internship.ipynb | Notebook with full EDA code and markdown findings |
| README.md | Project documentation |

## How to Run
1. Clone/download this repository
2. Install dependencies:
   pip install pandas matplotlib
3. Open and run Task2_data_analytics_internship.ipynb in Jupyter Notebook or Google Colab

## Key Learnings
- How to systematically explore a new dataset's structure and quality
- Using descriptive statistics and visualizations to understand data distributions
- Forming and testing a hypothesis using correlation analysis
- Interpreting scatter plots to identify (or rule out) relationships between variables

## Internship
This project was completed as part of the CodeAlpha Data Analytics Internship.

---
Author: Shahzaib
