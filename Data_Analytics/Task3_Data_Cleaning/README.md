# Task 3: Data Cleaning – Netflix Dataset

## Project Overview
This project focuses on cleaning and preparing the Netflix Movies and TV Shows dataset using Python and Pandas. The goal is to improve data quality, handle missing values, remove duplicate records, standardize data, and prepare the dataset for further analysis.

## Dataset
- **Dataset:** Netflix Movies and TV Shows
- **Source:** [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Original file:** `netflix_titles.csv`

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Data Cleaning Steps
1. Loaded and explored the original dataset.
2. Generated a data quality report.
3. Identified and handled missing values.
4. Detected and removed duplicate records.
5. Standardized text values and formatting.
6. Corrected data types.
7. Detected potential outliers using the IQR method.
8. Compared data quality before and after cleaning.
9. Exported the cleaned dataset as a CSV file.

## Missing Value Handling
- Filled missing director, cast, country, rating, and duration values with `Unknown`.
- Removed records with missing titles.
- Kept unavailable dates as missing rather than inventing dates.

## Outlier Detection
The Interquartile Range (IQR) method was used to identify potential outliers in numerical columns. Valid records were retained rather than automatically removed.

## Project Files
- `Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
- `cleaned_netflix_data.csv` – Final cleaned dataset.
- `README.md` – Project documentation.

## Conclusion
The project demonstrates essential data-cleaning techniques, including missing-value treatment, duplicate removal, standardization, data type correction, and outlier detection. The cleaned dataset is prepared for further data analysis.

---
**Internship:** OASIS INFOBYTE (OIBSIP)  
**Domain:** Data Analytics  
**Task:** Level 1 – Task 3: Data Cleaning
