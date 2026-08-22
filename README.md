# IMDb-Movie-Data-Analysis
Exploratory analysis of  a messy IMDb movie dataset using Microsoft Excel, uncovering patterns in revenue, ratings, votes, genre, country and movie duration.

# Overview
 An exploratory data analysis project using an IMDb movie dataset to investigate the factors associated with movies commercial performance and audience reception.
 The project was completed entirely in Microsoft Excel, covering data cleaning, exploration, PivotTable analysis and visualization.

## Data Source
https://www.kaggle.com/datasets/davidfuenteherraiz/messy-imdb-dataset - David Fuente Herraiz

## Business Questions
1. Do higher-earning movies receive higher IMDb rating?
2. Are higher-earning movies more popular based on IMDb votes?
3. Which movie genres generate the highest average income?
4. Which genres receive the highest IMDb ratings?
5. Which countries have the highest average movie income?
6. Do longer movies perform better commercially?

## Data cleaning
 The original dataset contained several quality issues. The cleaning process included:
 - Handling missing values
 - Correcting encoding issues
 - Correcting formatting/data-type issues
 - Validating the cleaned values

## Analysis
### 1. Income and IMDb Score
 High-income movies recorded the highest average IMDb score (8.42) while low-income movies averaged 8.01.
 This suggests that stronger audience rating may be associated with higher commercial performance in the dataset, however the difference across the income level is relatively small.

## 2. Income and Audience Engagement
 High-income movies received approximately 1.22 million IMDb votes on average compared with approximately 436,000 for low-income movies.
 This suggest a strong association between commercial performance and audience engagement.

## 3. Genre and Commercial Performance
 Action movies recorded the highest average income at approximately $768 million followed by Animation at approximately $519 million. Genres with fewer than five movies were excluded from comparison to avoid drawing conclusion from very small samples.

## 4. Genre and IMDb rating
 Action had the highest average IMDb score of 8.43 then followed by Crime with 8.34 and Biography with 8.32.
 Highly rated genres were not necessarily the highest-earning genres, suggesting that factors beyond audience ratings may influence commercial performance.

## 5. Country and Commercial Performance
 Among the countries represented by at least five movies, the USA recorded the highest average income at approximately $351 million.
 However, the dataset is heavily dominated by US movies, so this result may partly reflect the composition of the dataset.

## 6. Movie Duration and Income
 Short movies  generated the highest average income of $440 million while long movie generated the lowest($187 million).
 This suggests that longer movies did not perform better commercially in this dataset.

## Key Takeaways
 - Higher-income movies received more IMDb votes on average.
 - Action movies performed strongly across both income and IMDb rating.
 - Highly rated genres were not necessarily the highest-earning genres.
 - Shorter movies generated higher average income than longer movies.
 - Country-level comparisons should be interpreted cautiously because of uneven representation in the dataset.

## Tools
 - Microsoft Excel
 - PivotTables
 - PivotChart
 - Data cleaning
 - Exploratory data analysis

## Files
 - messy_IMDB_dataset.csv - Original dataset before cleaning
 - Cleaned_IMDB_dataset.csv - Cleaned dataset
 - IMDb_Analysis.xlsx - Excel analysis, PivotTables and dashboard
 - README.md -Project documentation

## Dashboard
- Dashboard_A.png
- Dashboard_B.png
- Dashboard_C.png
  IMDb Movie Analysis Dashboard
  
## Conclusion
 This project demonstrates how Excel can be used to clean a messy dataset, investigate business questions, identify patterns and communicate insights  through data visualization.
