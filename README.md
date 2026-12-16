# 🍽️ Zomato Exploratory Data Analysis (EDA) Project

## Project Overview
This project explores a Zomato restaurant dataset using Python. The analysis focuses on restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people.

##  Objectives
- Understand the structure of the dataset.
- Perform data cleaning and preprocessing.
- Analyze restaurant categories and customer votes.
- Compare average ratings across restaurant types.
- Explore online ordering and table booking availability.
- Analyze restaurant ratings and approximate costs.

## 🛠️ Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

##  Dataset Description

The dataset contains **148 records and 7 columns**.

| Column Name | Description |
|---|---|
| Restaurant Name | Restaurant name |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

##  Data Cleaning
The following data cleaning operations were performed:

- Converted restaurant ratings from string format (4.1/5) into numeric values.
- Standardized column names into lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked missing values.
- Checked duplicate records.

**Data Quality Results:**
- Total Records: 148
- Total Columns: 7
- Missing Values: 0
- Duplicate Records: 0

## Exploratory Data Analysis (EDA)

The project explores the following 10 questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

### Visualization Techniques
- Bar Chart
- Pie Chart
- Scatter Plot
- Histogram
- Box Plot
- Heatmap

##  Key Findings

1. Dining is the most common restaurant category, representing 74.3% of the dataset.
2. Dining restaurants received the highest total votes (20,363).
3. Only 8 restaurants (5.4%) offer table booking.
4. Empire Restaurant received the highest votes (4,884), followed by Meghana Foods (4,401).
5. Restaurant ratings and customer votes have a moderate positive correlation of approximately 0.49.
6. The Other category has the highest average rating (3.91).
7. The overall average rating is 3.63, and the most frequent rating is 3.8.
8. Buffet restaurants have the highest average cost for two people (671.43).
9. Restaurants offering online ordering have a higher average rating (3.86) than those without online ordering (3.49).
10. Dining restaurants have the highest number of records without online ordering (77).

## Conclusion

The analysis shows that Dining is the largest restaurant category and receives the highest total customer votes. Buffet restaurants have the highest average cost for two people, while the Other category has the highest average rating.

Table booking is uncommon in the dataset, and restaurants offering online ordering show higher average ratings.

These findings describe the 148 supplied records and should not be generalized to all Zomato restaurants.

---
**Project:** Zomato Exploratory Data Analysis    
**Language:** Python


