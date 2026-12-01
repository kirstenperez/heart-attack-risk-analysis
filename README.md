# Heart Attack Analysis
Author: Kirsten Perez (@kirstenperez)

## Project Description
This project explores real 2022 CDC survey data to identify which demographic, health, and lifestyle factors are associated with having had a heart attack. Python in Jupyter Notebook will be used to clean and audit the data, handle missing and invalid values, and summarize key findings through descriptive statistics. Statistical tests will be conducted to check which relationships are significant. Findings will be presented through static visualizations and an interactive dashboard designed to be clear, accessible, and easy to understand. Data-cleaning decisions and dataset limitations will also be documented to make sure the interpretation of the results is unbiased and more reliable.

> **Note:** This project originally used the synthetic [Heart Attack Risk Prediction Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/heart-attack-prediction-dataset). It was replaced with real CDC data after the analysis found that the synthetic data had no meaningful relationships between its variables and heart attack risk. The earlier work can be found in the commit history.

## Analysis Question
Who is most likely to have had a heart attack and what is it associated with?

## Dataset Information
- **Name:** Indicators of Heart Disease (2022 UPDATE)
- **Source:** https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease
- **Original data:** CDC Behavioral Risk Factor Surveillance System (BRFSS) 2022
- **File used:** `heart_2022_with_nans.csv`
- **Size:** 445,132 rows, 40 columns
- **Type:** Real survey responses from U.S. adults (self-reported)

| Column | Description |
|---|---|
| State | Where the person lives: 50 U.S. states, 3 U.S. territories (Guam, Puerto Rico, Virgin Islands), and Washington D.C. (54 total) |
| Sex | Female or Male |
| GeneralHealth | How people rate their own health (Poor, Fair, Good, Very good, Excellent) |
| PhysicalHealthDays | Number of days in the past 30 days that physical health was not good (0-30) |
| MentalHealthDays | Number of days in the past 30 days that mental health was not good (0-30) |
| LastCheckupTime | Time since last routine doctor visit (past year, 1-2 years, 2-5 years, 5+ years) |
| PhysicalActivities | Exercised outside of work in the past 30 days (Yes or No) |
| SleepHours | Average hours of sleep per day |
| RemovedTeeth | Adult teeth removed because of decay or gum disease (None, 1 to 5, 6 or more but not all, All) |
| HadHeartAttack | Target: ever told by a doctor they had a heart attack (Yes or No) |
| HadAngina | Ever told they had chest pain from poor blood flow to the heart or heart disease (Yes or No) |
| HadStroke | Ever told they had a stroke (blocked blood flow to the brain) (Yes or No) |
| HadAsthma | Ever told they had asthma which makes breathing hard (Yes or No) |
| HadSkinCancer | Ever told they had skin cancer (Yes or No) |
| HadCOPD | Ever told they had a long-term lung disease that makes breathing hard (Yes or No) |
| HadDepressiveDisorder | Ever told they had depression (Yes or No) |
| HadKidneyDisease | Ever told they had kidney disease (Yes or No) |
| HadArthritis | Ever told they had arthritis which causes joint pain and swelling (Yes or No) |
| HadDiabetes | Ever told they had diabetes which is high blood sugar (Yes, No, pre-diabetes/borderline, or only during pregnancy) |
| DeafOrHardOfHearing | Deaf or has serious trouble hearing (Yes or No) |
| BlindOrVisionDifficulty | Blind or has serious trouble seeing even with glasses (Yes or No) |
| DifficultyConcentrating | Serious trouble concentrating, remembering, or making decisions (Yes or No) |
| DifficultyWalking | Serious trouble walking or climbing stairs (Yes or No) |
| DifficultyDressingBathing | Trouble getting dressed or bathing alone (Yes or No) |
| DifficultyErrands | Trouble doing errands alone like shopping or going to the doctor (Yes or No) |
| SmokerStatus | How often they smoke cigarettes (Never, former, current some days, current every day) |
| ECigaretteUsage | How often they use e-cigarettes or vapes (Never, not right now, some days, every day) |
| ChestScan | Ever had a CT scan of the chest (Yes or No) |
| RaceEthnicityCategory | White, Black, Hispanic, Multiracial, Other |
| AgeCategory | 5-year ranges from 18-24 to 80 or older |
| HeightInMeters | Height in meters |
| WeightInKilograms | Weight in kilograms |
| BMI | Body Mass Index which compares weight to height (higher means heavier for their height) |
| AlcoholDrinkers | Had at least one alcoholic drink in the past 30 days (Yes or No) |
| HIVTesting | Ever tested for HIV (Yes or No) |
| FluVaxLast12 | Got a flu shot in the past 12 months (Yes or No) |
| PneumoVaxEver | Ever got a pneumonia shot (Yes or No) |
| TetanusLast10Tdap | Got a tetanus shot in the past 10 years (No, or Yes with the shot type) |
| HighRiskLastYear | Did something in the past year that raises HIV risk (Yes or No) |
| CovidPos | Ever tested positive for COVID-19 (Yes, No, or positive on a home test only) |

## Project Plan

### Interface Plan
- **Interactive dashboard:** Build a Dash dashboard with charts grouped by category (demographics, health conditions, lifestyle, and health measurements).
- **Interactions:** Include a U.S. map of heart attack rate by state, a category dropdown, hover details, filters for sex, age group, race/ethnicity, and state that work together, and zoom and pan features.
- **Accessibility:** Use clear labels, readable charts, and colorblind-friendly colors so the dashboard is accessible for users with color blindness and sight impairments.
- **Feedback:** Collect peer feedback on the dashboard and make improvements based on their suggestions.

### Data Collection and Storage Plan
- **Source:** Download the Indicators of Heart Disease dataset from Kaggle using `kagglehub`.
- **Data audit:** Check data types, missing values, duplicate rows, outliers, and dataset dimensions.
- **Data cleaning:** Use Python and pandas to drop 7 columns outside the analysis question, remove rows with no heart attack answer, change impossible height, weight, sleep, and BMI values to missing, fill missing number values with the median for people of the same sex and age group, leave missing text and Yes/No answers as missing, convert Yes/No columns to 1/0, drop height and weight since BMI combines them, standardize column names, shorten long labels, and set the correct order for ordered categories.
- **Storage:** Keep the original file unchanged as `data/heart_attack_raw.csv` and save the cleaned data separately as `data/heart_attack_clean.csv`.
- **Documentation:** Record cleaning decisions and explain why each change was made.

### Data Analysis and Visualization Plan
- **Descriptive statistics:** Use pandas to find the overall heart attack rate, compare the heart attack rate across groups (sex, age group, general health, diabetes, and smoking status), and compare average BMI, sleep, and physical and mental health days for people who have and have not had a heart attack.
- **Statistical testing:** Use Welch's t-tests for numeric variables (BMI and physical health days) and chi-square tests for categorical variables (sex, age group, general health, diabetes, and smoking status), with Cramér's V and Cohen's d to measure effect size.
- **Static visualizations:** Create six charts using Matplotlib and Seaborn that together cover every column:
  1. Heart attack rate by age group and sex
  2. Heart attack rate with vs without each health condition (ex: diabetes, stroke, kidney disease)
  3. Heart attack rate with vs without each disability (ex: trouble walking, hearing, or seeing)
  4. Heart attack rate by lifestyle and health care (ex: smoking, alcohol, physical activity, last checkup)
  5. Heart attack rate by self-rated health and body measures (ex: general health, BMI, sleep hours)
  6. Heart attack rate by race/ethnicity and state
- **Chart design:** Explain the choice of chart types and use clear labels, accessible colors, and readable layouts.
- **Interactive dashboard:** Present key findings in Dash and explain how interactive features help users explore the data.
- **Limitations and bias:** Discuss potential sources of bias, including self-reported answers, survivor bias, unequal group sizes, and association vs. causation.

## Repository Structure
```
heart-attack-risk-analysis/
├── heart_attack_risk_analysis.ipynb   # main analysis notebook
└── data/
    ├── heart_attack_raw.csv           # original dataset (not included)
    └── heart_attack_clean.csv         # cleaned dataset (not included)
```

> **Note:** The datasets are not included in this repository because of their size (raw: about 140 MB, cleaned: about 65 MB). Running the notebook downloads the raw data automatically from [Kaggle](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) and creates the cleaned file.