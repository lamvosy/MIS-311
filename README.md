# MIS-311
1. Data Overview

The selected dataset contains information on the average monthly income and cost of living across different countries from 2000 to 2023. It consists of 200 rows (observations) and 5 columns (variables): Country, Year, Average_Monthly_Income, Cost_of_Living, and Region. The dataset covers countries from different regions, including Asia, Europe, Africa, North America, South America, and Oceania. It is used to compare income levels and living costs across countries and to explore potential patterns and relationships between these variables.

2. Data Cleaning

Missing values

•	Identify Missing values

<img width="975" height="442" alt="image" src="https://github.com/user-attachments/assets/48bbe737-fe0d-41fb-b764-746da0c0b7f1" />

<img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/e9c6dfda-9ff8-41b3-96de-03ae0e6da46c" />

•	Handle missing values

<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/ac8785f8-6d65-4a44-8f19-6545af6bd43d" />

<img width="975" height="464" alt="image" src="https://github.com/user-attachments/assets/6ff85cda-02e2-4d99-ba64-a30586690794" />

Average_Monthly_Income: Missing values were replaced with the mean of the column to maintain the dataset and avoid losing observations. This method preserves the sample size while minimizing the impact of missing data on the analysis.

<img width="975" height="327" alt="image" src="https://github.com/user-attachments/assets/2b79c320-ff11-4b70-848d-6415de49212f" />

Region: Missing values were filled with "North America" because all records for Mexico belong to this region. This ensures consistency and improves the completeness of the dataset before analysis.

Duplicate rows

<img width="975" height="362" alt="image" src="https://github.com/user-attachments/assets/1380bdc0-031e-42c5-80f0-d6a7dceb9333" />

There are 2 duplicate values found and removed and 199 unique values remain.

3. Descriptive Statistics

<img width="715" height="456" alt="image" src="https://github.com/user-attachments/assets/daee25c7-348f-44e9-9a83-eeb597d59725" />

<img width="746" height="463" alt="image" src="https://github.com/user-attachments/assets/b00ac5cb-6844-4294-9110-a21fa2bb378f" />

Descriptive statistics were calculated to summarise the characteristics of the cleaned dataset. The dataset contains 199 observations after data cleaning. The average monthly income is 4,244.28, while the average cost of living is 3,705.13. The relatively high standard deviations indicate considerable variation in both income and living costs across different countries.

<img width="975" height="594" alt="image" src="https://github.com/user-attachments/assets/76efee68-9a64-4430-ae69-8a895684aa9b" />

The scatter plot shows a weak relationship between average monthly income and cost of living, as the data points are widely dispersed and the trendline is nearly horizontal. This suggests that countries with higher incomes do not necessarily have higher living costs, indicating that other factors may also influence the cost of living.
