# Task 2 – Exploratory Data Analysis (EDA)

## 1. Objective

The purpose of this task is to explore the cleaned employee dataset using descriptive statistics, distributions, relationships, outlier detection, and summary statistics.

## 2. Dataset Overview

- Rows: 24
- Columns: 8
- Numeric variables: Employee_ID, Age, Salary
- Categorical variables: Name, Email, Gender, City
- Date variable: Join_Date

The dataset contains employee information including employee ID, name, email, age, gender, city, salary, and joining date.

## 3. Data Quality Check

- Missing values after Task 1 cleaning: 0 in every column.
- Duplicate rows: 0.
- Gender values: Male and Female.
- Age range: 22.0 to 32.0.
- Salary range: ₹42,000 to ₹75,000.

## 4. Descriptive Statistics

### Age
- Mean: 26.67 years
- Median: 26.50 years
- Standard deviation: 2.61
- Minimum: 22.00
- Maximum: 32.00

### Salary
- Mean: ₹57,541.67
- Median: ₹57,000.00
- Standard deviation: ₹8,129.28
- Minimum: ₹42,000
- Maximum: ₹75,000

## 5. Gender Analysis

- Male employees: 12
- Female employees: 12

The dataset has an equal number of male and female employees.

Average salary:
- Male: ₹57,250.00
- Female: ₹57,833.33

## 6. City Analysis

There are 11 distinct cities.

Employee counts:
City
Delhi         7
Mumbai        4
Pune          2
Kolkata       2
Jaipur        2
Kochi         2
Bangalore     1
Chandigarh    1
Ahmedabad     1
Lucknow       1
Chennai       1

The city with the largest number of employees is **Delhi**, with 7 employees.

The highest average salary by city is in **Chennai**, at approximately ₹75,000.00. This city-level average should be interpreted cautiously because some cities have only one employee.

## 7. Relationship Analysis

The correlation between Age and Salary is **0.897**, indicating a strong positive linear relationship in this small dataset: older employees generally have higher salaries.

The correlation between Employee_ID and Salary is **0.108**, which is weak.

Correlation does not prove causation, especially with only 24 observations.

## 8. Outlier Detection

Using the 1.5 × IQR rule:

- Age outliers: none detected.
- Salary outliers: none detected.

The maximum salary of ₹75,000 is high relative to the minimum but does not fall outside the IQR-based outlier boundary.

## 9. Key Business Insights

1. The workforce is evenly split between male and female employees.
2. The average employee age is about 26.7 years.
3. The average salary is about ₹57,542.
4. Delhi has the largest employee representation in the dataset.
5. Age and salary have a strong positive correlation in this sample.
6. No IQR-based outliers were detected in age or salary.
7. City-level salary comparisons should be treated carefully where a city has very few employees.

## 10. Conclusion

The cleaned employee dataset is suitable for exploratory analysis. The EDA shows a balanced gender distribution, a relatively young workforce, a moderate salary spread, and a strong positive relationship between age and salary. No major missing-value, duplication, or IQR-based outlier problems remain after the Task 1 cleaning process.
