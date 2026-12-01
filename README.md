# Heart Attack Analysis
Author: Kirsten Perez (@kirstenperez)

## Project Description
This project explores real 2022 CDC survey data to identify which demographic, health, and lifestyle factors are associated with having had a heart attack. Python in Jupyter Notebook will be used to clean and audit the data, handle missing and invalid values, and summarize key findings through descriptive statistics. Statistical tests will be conducted to check which relationships are significant. Findings will be presented through static visualizations and an interactive dashboard designed to be clear, accessible, and easy to understand. Data-cleaning decisions and dataset limitations will also be documented to make sure the interpretation of the results is unbiased and more reliable.

> **Note:** This project originally used the synthetic [Heart Attack Risk Prediction Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/heart-attack-prediction-dataset). It was replaced with real CDC data after the analysis found that the synthetic data had no meaningful relationships between its variables and heart attack risk. The earlier work can be found in the commit history.

## Analysis Question
Who is most likely to have had a heart attack, and what is it associated with?

## Dataset Information
- **Name:** Indicators of Heart Disease (2022 UPDATE)
- **Source:** https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease
- **Original data:** CDC Behavioral Risk Factor Surveillance System (BRFSS) 2022
- **File used:** `heart_2022_with_nans.csv`
- **Size:** 445,132 rows, 40 columns
- **Type:** Real survey responses from U.S. adults (self-reported)

| Column | Description |
|---|---|
| State | 50 U.S. states, 3 U.S. territories (Guam, Puerto Rico, Virgin Islands), and Washington D.C. (54 total) |
| Sex | Female or Male |
| GeneralHealth | Poor, Fair, Good, Very good, Excellent |
| PhysicalHealthDays | Number of days in the past 30 days that physical health was not good (0-30) |
| MentalHealthDays | Number of days in the past 30 days that mental health was not good (0-30) |
| LastCheckupTime | Time since last routine checkup |
| PhysicalActivities | Exercised outside of work in the past 30 days (Yes or No) |
| SleepHours | Average hours of sleep per day |
| RemovedTeeth | None, 1 to 5, 6 or more but not all, All |
| HadHeartAttack | Target: Yes or No |
| HadAngina | Yes or No |
| HadStroke | Yes or No |
| HadAsthma | Yes or No |
| HadSkinCancer | Yes or No |
| HadCOPD | Yes or No |
| HadDepressiveDisorder | Yes or No |
| HadKidneyDisease | Yes or No |
| HadArthritis | Yes or No |
| HadDiabetes | Yes, No, pre-diabetes/borderline, or only during pregnancy |
| DeafOrHardOfHearing | Yes or No |
| BlindOrVisionDifficulty | Yes or No |
| DifficultyConcentrating | Yes or No |
| DifficultyWalking | Yes or No |
| DifficultyDressingBathing | Yes or No |
| DifficultyErrands | Yes or No |
| SmokerStatus | Never, former, current some days, current every day |
| ECigaretteUsage | Never, not right now, some days, every day |
| ChestScan | Ever had a CT scan of the chest (Yes or No) |
| RaceEthnicityCategory | White, Black, Hispanic, Multiracial, Other |
| AgeCategory | 5-year ranges from 18-24 to 80 or older |
| HeightInMeters | Height in meters |
| WeightInKilograms | Weight in kilograms |
| BMI | Body Mass Index |
| AlcoholDrinkers | Yes or No |
| HIVTesting | Ever tested for HIV (Yes or No) |
| FluVaxLast12 | Flu vaccine in the past 12 months (Yes or No) |
| PneumoVaxEver | Ever had a pneumonia vaccine (Yes or No) |
| TetanusLast10Tdap | No, or Yes with the shot type |
| HighRiskLastYear | High HIV risk in the past year (Yes or No) |
| CovidPos | Yes, No, or positive on a home test only |

## Project Plan

### Interface Plan
- **Interactive dashboard:** Build a Dash dashboard with charts grouped by category (demographics, health conditions, lifestyle, and health measurements).
- **Interactions:** Include a category dropdown, hover details, filters for sex, age group, race/ethnicity, and state that work together, and zoom and pan features.
- **Accessibility:** Use clear labels, readable charts, and colorblind-friendly colors so the dashboard is accessible for users with color blindness and sight impairments.
- **Feedback:** Collect peer feedback on the dashboard and make improvements based on their suggestions.

### Data Collection and Storage Plan
- **Source:** Download the Indicators of Heart Disease dataset from Kaggle using `kagglehub`.
- **Data audit:** Check data types, missing values, duplicate rows, outliers, and dataset dimensions.
- **Data cleaning:** Use Python and pandas to handle missing values column by column, remove rows with no heart attack answer, validate extreme height, weight, BMI, and sleep values, standardize column names, shorten long category labels, and set the correct order for ordered categories.
- **Storage:** Keep the original file unchanged as `data/heart_attack_raw.csv` and save the cleaned data separately as `data/heart_attack_clean.csv`.
- **Documentation:** Record cleaning decisions and explain why each change was made.

### Data Analysis and Visualization Plan
- **Descriptive statistics:** Use pandas to summarize the data and compare people who have and have not had a heart attack.
- **Statistical testing:** Use t-tests for numeric variables (ex: BMI, sleep hours) and chi-square tests for categorical variables (ex: age group, smoking status, diabetes).
- **Static visualizations:** Create at least five charts using Matplotlib and Seaborn, including:
  1. Heart attack rate by age group and sex
  2. Heart attack rate by smoking status
  3. Heart attack rate by other health conditions (ex: diabetes, stroke, kidney disease)
  4. Heart attack rate by general health
  5. BMI and sleep distributions by heart attack group
- **Chart design:** Explain the choice of chart types and use clear labels, accessible colors, and readable layouts.
- **Interactive dashboard:** Present key findings in Dash and explain how interactive features help users explore the data.
- **Limitations and bias:** Discuss potential sources of bias, including self-reported answers, survivor bias, unequal group sizes, and association vs. causation.

## Repository Structure
```
heart-attack-risk-analysis/
├── heart_attack_risk_analysis.ipynb   # main analysis notebook
├── README.md
├── LICENSE
├── .gitignore
└── data/
    └── heart_attack_raw.csv           # not included
```

> **Note:** The raw dataset is not included in this repository because of its size (about 140 MB). Running the notebook downloads it automatically from [Kaggle](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) and saves it as `data/heart_attack_raw.csv`.