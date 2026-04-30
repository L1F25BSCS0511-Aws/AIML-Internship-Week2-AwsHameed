# AIML Internship Week 2 — Titanic Data Analysis

## Student Name
**Aws Hameed**

## Project Title
**Comprehensive Data Analysis — Titanic Survival Dataset**

## Project Overview
This project is part of the AI/ML Internship Week 2 task. The main goal of this project is to perform complete data analysis using **NumPy** and **Pandas** on the Titanic Survival Dataset. In this project, I loaded the dataset, inspected the data, handled missing values, detected outliers, created new features, encoded categorical columns, scaled numerical features, performed GroupBy and pivot table analysis, created a correlation heatmap, and built a professional 6-chart EDA dashboard.

## Dataset Information
The dataset used in this project is the **Titanic Survival Dataset**.

Original dataset columns include:

- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

The target column is **Survived**, where:

- `0` means the passenger did not survive
- `1` means the passenger survived

## Tools and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Missingno
- Scikit-learn
- Google Colab

## Project Steps Completed

1. NumPy warm-up with broadcasting, masking, `np.where`, and dot product
2. Loaded and inspected Titanic dataset
3. Performed missing value analysis
4. Checked and corrected data types
5. Handled missing values professionally
6. Detected and treated outliers
7. Created 7 new engineered features
8. Encoded categorical variables
9. Scaled numerical features and created final ML-ready dataset
10. Performed survival analysis using GroupBy
11. Applied advanced aggregation
12. Created pivot tables and heatmaps
13. Performed correlation analysis
14. Used NumPy for statistical computation
15. Created a 6-chart Titanic EDA dashboard
16. Wrote a complete analysis report

## New Features Created

The following new features were created:

- `family_size`
- `is_alone`
- `fare_per_person`
- `title`
- `age_group`
- `deck`
- `fare_bin`
- `has_cabin`

## Top 3 Survival Insights

### 1. Female passengers had a much higher survival rate
The analysis showed that gender was one of the strongest predictors of survival. Female passengers survived at a much higher rate than male passengers.

### 2. First-class passengers had better survival chances
Passenger class had a strong effect on survival. First-class passengers had the highest survival rate, while third-class passengers had the lowest survival rate.

### 3. Family size affected survival
Passengers traveling with small families had better survival chances than passengers traveling alone or with very large families.

## Dashboard Screenshot

Below is the Titanic EDA dashboard created in this project:

![Titanic Dashboard](titanic_dashboard.png)

## Output Files

This repository contains:

- `AIML_Internship_Week2_Aws_Hameed.ipynb`
- `titanic_cleaned.csv`
- `titanic_dashboard.png`
- `week2_written_report.md`
- `README.md`

## Final Conclusion

This project helped me understand the complete data analysis pipeline. I learned how to clean messy data, handle missing values, engineer useful features, encode categorical data, scale numerical data, and create visual insights. The most important finding was that survival on the Titanic was strongly affected by gender, passenger class, and family size.
