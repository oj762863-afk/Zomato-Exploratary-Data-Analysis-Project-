# Zomato Restaurant Exploratory Data Analysis (EDA) Project

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of Zomato restaurant data to understand restaurant categories, customer ratings, voting patterns, pricing, online ordering, and table booking availability.

The analysis uses Python to explore the dataset, assess data quality, identify patterns, and generate visual insights.

## Objectives
- Understand the distribution of restaurant types.
- Analyze restaurant ratings and customer votes.
- Explore approximate cost for two people.
- Examine online ordering and table booking availability.
- Compare ratings, votes, and pricing across restaurant categories.
- Identify key patterns and insights from the dataset.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- **File:** `zomato_data.csv`
- **Total Records:** 148
- **Total Columns:** 7
- **Distinct Restaurant Names:** 145

### Dataset Columns
- Restaurant Name
- Online_Order
- Book_Table
- Rate
- Votes
- Approx_Cost(For Two People)
- Listed_In(Type)

## Data Cleaning & Preparation
- Standardized column names for consistent referencing.
- Removed unnecessary whitespace from text fields.
- Converted restaurant ratings from text format (e.g., `4.1/5`) into numeric values.
- Standardized categorical values using title case.
- Converted numeric columns into appropriate data types.
- Checked for missing values and duplicate records.
- No missing values or exact duplicate rows were found in the raw dataset.

## Exploratory Data Analysis (EDA)

The project explores the following questions:

1. What are the most common restaurant types?
2. How are restaurant ratings distributed?
3. How are customer votes distributed?
4. What percentage of restaurants offer online ordering?
5. How many restaurants provide table booking?
6. Which restaurant categories receive the highest number of votes?
7. Which restaurant categories have the highest average ratings?
8. Which restaurants receive the most customer votes?
9. What is the distribution of approximate cost for two people?
10. How does pricing vary across restaurant categories?
11. Is there a relationship between restaurant ratings and customer votes?
12. How does online ordering availability vary by restaurant type?
13. Do ratings differ based on online ordering availability?
14. What correlations exist between numerical variables?
15. How does table booking availability vary across restaurant types?

## Key Findings

- **Restaurant Categories:** Dining is the most common category, accounting for 110 restaurants (74.3%).
- **Average Rating:** The overall average restaurant rating is 3.63/5.
- **Customer Engagement:** The dataset contains 39,192 votes, with Empire Restaurant receiving the highest number of votes (4,884).
- **Online Ordering:** 58 restaurants (39.2%) offer online ordering.
- **Table Booking:** Only 8 restaurants (5.4%) provide table booking.
- **Pricing:** The average approximate cost for two people is ₹418, with a median of ₹400.
- **Category Ratings:** The Other category has the highest average rating at 3.91/5, based on 8 restaurants.
- **Vote Distribution:** Customer votes are highly skewed, with a mean of 264.8 and a median of 43.5.

## Conclusion

This exploratory analysis provides insights into restaurant categories, customer engagement, ratings, pricing, and service availability within the dataset.

Dining dominates the restaurant distribution, while online ordering and table booking have comparatively lower availability. Customer voting patterns are highly skewed, highlighting differences in engagement across restaurants.

Overall, the project demonstrates how Python-based EDA can help identify patterns, understand data distributions, and derive meaningful insights from restaurant data.


author
Omkar Joshi


- `zomato_data.csv` – Dataset used for analysis.
- `zomato_data.ipynb` – Jupyter Notebook containing the analysis.

---

**Note:** This analysis is based on a sample of 148 restaurant records. The findings describe the available dataset and should not be generalized to the entire Zomato restaurant market.
