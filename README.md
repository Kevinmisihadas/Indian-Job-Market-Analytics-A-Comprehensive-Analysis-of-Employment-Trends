# Indian Job Market Analytics
### A Comprehensive Analysis of Employment Trends

## Overview

Indian Job Market Analytics is an end-to-end data analytics project that explores employment trends in India using Python. The project applies data preprocessing, exploratory data analysis (EDA), statistical techniques, and data visualization to uncover meaningful patterns in job postings.

The analysis focuses on hiring trends, popular job roles, company recruitment activity, salary distributions, experience requirements, in-demand skills, company ratings, and geographical distribution of job opportunities.

The objective is to transform raw job-posting data into meaningful insights that provide a clearer understanding of the employment patterns represented in the dataset.

## Project Objectives

- Analyze the distribution of job postings across different job roles and companies.
- Identify major employment hubs and geographical hiring patterns.
- Examine salary distributions and compensation trends across experience levels.
- Identify frequently requested technical and non-technical skills.
- Understand experience requirements across job postings.
- Explore company ratings and review information.
- Investigate relationships and correlations between relevant variables.
- Present findings through clear statistical summaries and visualizations.

## Dataset Description

**Dataset:** Indian Job Market Dataset 2025  
**Source:** Kaggle  
**Format:** Excel (.xlsx)

The dataset contains information about job postings, including:

- Job titles and descriptions
- Company names and identifiers
- Salary ranges and currency
- Minimum and maximum experience
- Required skills
- Job locations
- Company ratings and review counts
- Job posting information

| Dataset Metric | Value |
|---|---:|
| Original Records | 97,929 |
| Original Columns | 17 |
| Duplicate Records Removed | 247 |
| Cleaned Records | 97,682 |
| Final Processed Columns | 22 |
| Records with Valid Average Salary | 33,138 |


**Dataset Source:** [Indian Job Market Dataset 2025 – Kaggle](https://www.kaggle.com/datasets/shivamshrivastava21/indian-job-market-dataset-2025-2026)

**Dataset:** [Indian Job Market Dataset 2025 – Google Sheets](https://docs.google.com/spreadsheets/d/1xNny58DSQ2S83gj0vs6JoykWHphtLIyO/edit?usp=sharing)


## Technologies and Libraries

The project uses the following tools and Python libraries:

- **Python** – Primary programming language.
- **Jupyter Notebook** – Development and analysis environment.
- **Pandas** – Data manipulation and preprocessing.
- **NumPy** – Numerical computations.
- **Matplotlib** – Static data visualizations.
- **Seaborn** – Statistical data visualization.
- **Plotly** – Interactive charts and geographical visualization.

## Project Workflow

The project follows a structured data analytics workflow.

### 1. Data Loading and Initial Inspection
- Imported the required Python libraries.
- Loaded the Excel dataset into a Pandas DataFrame.
- Examined the dataset dimensions, column names, data types, and descriptive statistics.

### 2. Data Quality Assessment and Preprocessing
- Identified and removed exact duplicate records.
- Examined missing values and their distribution.
- Assessed data types and handled selected missing values.
- Cleaned textual fields, including skills and job descriptions.
- Preserved original columns while creating cleaned and derived fields.

### 3. Feature Engineering
Created additional analytical features to support the analysis:

- `days_since_posted` – Represents the elapsed time since a job was posted, where derivable.
- `averageSalary` – Calculated using the midpoint of valid minimum and maximum salary values.
- `averageExperience` – Calculated using the midpoint of minimum and maximum experience.
- `tagsAndSkills_cleaned` – Standardized skills information.
- `jobDescription_cleaned` – Cleaned and normalized job descriptions.

A separate salary-specific dataset was created to ensure that salary analysis uses only records with valid calculated salary values.

### 4. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Distribution of job titles and hiring companies.
- Geographical distribution of job postings.
- Experience requirements.
- Salary distribution and potential outliers.
- Frequently mentioned skills.

**Bivariate Analysis**
- Relationship between salary and experience.
- Salary comparisons across locations.
- Job posting counts by experience requirements.
- Company rating comparisons.

**Multivariate Analysis**
- Salary and experience comparisons across selected cities.
- Location-wise salary and experience distributions.
- Relationships among multiple numerical and categorical variables.

### 5. Statistical Analysis
- Descriptive statistical summaries.
- Grouped salary analysis by experience category.
- Median salary comparisons using pivot tables.
- Correlation analysis.
- Potential outlier identification using the Interquartile Range (IQR) method.

### 6. Data Visualization
Created static and interactive visualizations to communicate analytical findings effectively.

The notebook contains **16 visualizations**, including:
- 7 Matplotlib/Seaborn visualizations.
- 9 Plotly visualizations.

These include distribution charts, comparison plots, box plots, correlation heatmaps, and an interactive geographical map.

## Key Findings

The analysis revealed several notable patterns in the dataset:

- **Popular Job Role:** Application Developer was the most frequently advertised job title, with 2,033 postings.
- **Leading Recruiter:** Accenture recorded the highest number of job postings, with 8,193.
- **Major Employment Hub:** Bengaluru led the selected locations with 16,783 job postings, followed by Hyderabad and Pune.
- **Experience Requirements:** A substantial concentration of postings required between 0 and 5 years of experience.
- **Frequently Mentioned Skills:** Sales, Python, Project Management, Customer Service, and SAP were among the most frequently mentioned skills.
- **Salary Trends:** The average disclosed salary was approximately ₹7.57 lakh, while the median was ₹4.25 lakh.
- **Experience and Salary Relationship:** Average salary and average experience showed a moderate positive correlation of approximately 0.53.
- **Experience-Based Compensation:** Median salary increased across the four analyzed experience categories, with senior-level postings recording the highest median compensation.

## Project Limitations

- Salary information was available for only 33,138 of the 97,682 cleaned records. Therefore, salary findings apply only to postings with valid disclosed salary ranges.
- Company ratings and review information were missing for a substantial number of records.
- Some location and experience groups had relatively small sample sizes.
- Potential salary outliers were retained because they may represent genuine high-compensation postings.
- Geographical mapping uses approximate coordinates for selected locations.
- The dataset represents job advertisements and should not be interpreted as a complete representation of the Indian labour market or actual accepted salaries.

## How to Run the Project

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly openpyxl
   ```

4. Download the dataset from the Kaggle source provided above.
5. Place the Excel dataset in the appropriate location and update the dataset path in the notebook if required.
6. Open the Jupyter Notebook included in this repository.
7. Execute the notebook cells sequentially to reproduce the analysis and visualizations.

## Future Enhancements

Potential extensions to this project include:

- Temporal analysis of job-posting activity using reliable posting dates.
- Analysis of skill combinations frequently requested together.
- Predictive modelling of salary ranges.
- More detailed geographical analysis using validated location coordinates.
- Further exploration of hiring trends across industries and experience categories.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from raw data inspection and preprocessing to exploratory analysis, statistical investigation, and visualization.

By examining job roles, hiring organizations, geographical patterns, skills, experience requirements, and disclosed salary information, the project provides data-driven observations about employment trends represented in the Indian job market dataset.

---

**Project Title:** Indian Job Market Analytics – A Comprehensive Analysis of Employment Trends  
**Domain:** Data Analytics  
**Primary Language:** Python  
**Environment:** Jupyter Notebook  
**Dataset Source:** Kaggle
