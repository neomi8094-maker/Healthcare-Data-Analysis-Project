# Healthcare Data Analysis and Dashboard | Power BI

## Project Overview

For this project, I used Power BI to analyse a healthcare data set and create a dashboard showing patterns in health conditions, treatment costs, treatment outcomes, gender, age groups and regions.
The goal was to transform raw data into meaningful insights using data cleaning, DAX calculations and visualizations.

## Tools Used
- Power BI Desktop: Data analysis and dashboard creation.
- Power Query: Data cleaning and preparation.
- DAX: Creating calculations and measures.
- CSV: Dataset format.
- GitHub: Project documentation and portfolio.

## Dataset Overview

The data set contains 100 healthcare records covering January to June 2025.
It includes eight columns:
- Date
- Gender
- Health Condition
- Age Group
- Region
- Treatment
- Outcome
- Treatment Cost

## Data Cleaning and Preparation

I imported the CSV file into Power BI and prepared it for analysis.

The steps included:
1. Checking the data set and its columns.
2. Checking for missing values.
3. Correcting the date format.
4. Ensuring the treatment cost column was numeric.
5. Reviewing the data types.
6. Renaming the data table to "Health".

The data set had no missing values.

## DAX Measures

I created four DAX measures to calculate the key figures used in the dashboard.

### Total Records

Total Records = COUNTROWS('Health')

### Total Treatment Cost

Total Treatment Cost = SUM ('Health'[Treatment Cost])

### Average Treatment Cost

Average Treatment Cost =AVERAGE ('Health'[Treatment Cost])

### Total Conditions

Total Conditions = DISTINCTCOUNT ('Health'[Health Condition])

I tested all four measures using Card visuals to confirm that they returned the correct results.

## Dashboard Development

I created two analytical pages with eight charts and four KPI cards.

## Dashboard
<img width="912" height="539" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/49e1c74b-0a35-4a46-aa6a-f16504a8e561" />

Dataset used
<a href="https://github.com/neomi8094-maker/Healthcare-Data-Analysis-Project/blob/main/Health_Dataset%20(1).csv">Power BI Data</a>

Page 1: Healthcare Overview

This page presents the general findings from the data set.

## KPI Cards
I created four cards to display:
- Total Records: 100
- Total Treatment Cost: 5,138,198
- Average Treatment Cost: 51,381.98
- Total Conditions: 7

Chart 1: Patient Records by Health Condition

 Visual: Clustered Bar Chart.
 I compared the number of records across the seven health conditions.
 Key Insight: Diabetes had the highest number of records (20), while Hypertension had the lowest (10).

Chart 2: Health Conditions by Gender

Visual: Clustered Column Chart.
I compared health conditions across male and female records.
Key Insight: The data set had 50 male and 50 female records. Obesity appeared in 11 female records and 6 male records.

Chart 3: Healthcare Records by Region

 Visual: Donut Chart.
 I examined how healthcare records were distributed across the three regions.
 Key Insight: Rural accounted for 37% of records, Suburban 35% and Urban 28%.

Chart 4: Treatment Outcomes by Treatment Type

Visual: 100% Stacked Bar Chart.
I compared Improved, Stable and Worsened outcomes across treatment types.
Key Insight: Monitoring had the highest number of Improved records (9), Therapy had the highest number of Worsened records (9), and Lifestyle Change had the highest number of Stable records (11).

Chart 5: Average Treatment Cost by Health Condition

Visual: Clustered Bar Chart.
I compared the average treatment cost across the seven health conditions.
Key Insight: Arthritis had the highest average treatment cost (66,020.36), while Asthma had the lowest (38,365.27).


### Page 2: Healthcare Insights
This page focuses on Health conditions across age groups, regional costs and treatment outcomes across age groups.

### Dashboard
<img width="899" height="497" alt="Screenshot (22)" src="https://github.com/user-attachments/assets/65dd8341-a193-460a-a5b0-21ec9b09af30" />


Chart 6 : Health Conditions by Age Group

Visual: Stacked Column Chart.
I compared the total number of healthcare records across five age groups to identify which age groups had the highest and lowest number of recorded cases.
Key Insight: The 0–17 age group had the highest number of healthcare records, with 29 records. The 36–50 age group had 20, followed by 18–35 with 19. The 51–65 and 66+ age groups had the lowest numbers, with 16 records each.

Chart 7: Average Treatment Cost by Region

Visual: Clustered Column Chart.
I compared average treatment costs across Rural, Urban and Suburban regions.
Key Insight: Rural had the highest average treatment cost (56,535.86), followed by Urban (48,889.68) and Suburban (47,927.43).

Chart 8: Treatment Outcomes Across Age Groups

Visual: 100% Stacked Column Chart.
I compared Improved, Stable and Worsened outcomes across different age groups.
Key Insight: The 18–35 age group had a higher proportion of Worsened outcomes (47.4%) compared with the 51–65 age group (18.8%).

## Overall Key Insights
The analysis revealed that:

  - Diabetes was the most frequently recorded health condition.
  - Male and female records were equally distributed.
  - Rural areas accounted for the largest share of healthcare records.
  - Monitoring had the highest number of Improved outcomes.
  - Arthritis had the highest average treatment cost.
  - The 0–17 age group had the highest number of healthcare records (29), while the 51–65 and 66+ age groups had the lowest (16 each)
  - Rural records had the highest average treatment cost.
  - The 18–35 age group had a higher proportion of Worsened outcomes than the 51–65 age group.

These findings describe patterns within the data set and do not establish causes or prove treatment effectiveness.

## What I Learned
Through this project, I gained practical experience in:
  - Data cleaning and preparation.
  - Creating DAX measures.
  - Building KPI cards and charts.
  - Analyzing trends and comparing categories.
  - Identifying and communicating data insights.
  - Developing multi-page dashboards using Power BI.

## Conclusion
This project helped me develop my Power BI and data analysis skills by taking a raw healthcare data set, preparing it, analyzing it and presenting the results through visualization.
It gave me practical experience in turning data into insights that are easy to understand.

### Tools: Power BI Desktop | Power Query | DAX | GitHub
### Dataset Period: January – June 2025


