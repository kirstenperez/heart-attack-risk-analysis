# Heart Attack Analysis
Author: Kirsten Perez (@kirstenperez)

## Project Description
This project explores real 2022 CDC survey data to identify which demographic, health, and lifestyle factors are associated with having had a heart attack. Python in Jupyter Notebook is used to clean and audit the data, handle missing and invalid values, and summarize key findings through descriptive statistics. Statistical tests check which relationships are significant, and a logistic regression model estimates how many people with a given set of answers have had a heart attack. Findings are presented through static visualizations and an interactive dashboard designed to be clear, accessible, and easy to understand. Data-cleaning decisions and dataset limitations are also documented to make sure the interpretation of the results is unbiased and more reliable.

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

### Data Dictionary
1. **State:** Where the person lives: 50 U.S. states, 3 U.S. territories (Guam, Puerto Rico, Virgin Islands), and Washington D.C. (54 total)
2. **Sex:** Female or Male
3. **General Health:** How people rate their own health (Poor, Fair, Good, Very good, Excellent)
4. **Physical Health Days:** Number of days in the past 30 days that physical health was not good (0-30)
5. **Mental Health Days:** Number of days in the past 30 days that mental health was not good (0-30)
6. **Last Checkup:** Time since last routine doctor visit (past year, 1-2 years, 2-5 years, 5+ years)
7. **Physical Activity:** Exercised outside of work in the past 30 days (Yes or No)
8. **Sleep Hours:** Average hours of sleep per day
9. **Removed Teeth:** Adult teeth removed because of decay or gum disease (None, 1 to 5, 6 or more but not all, All)
10. **Had Heart Attack:** Target: ever told by a doctor they had a heart attack (Yes or No)
11. **Had Angina:** Ever told they had chest pain from poor blood flow to the heart or heart disease (Yes or No)
12. **Had Stroke:** Ever told they had a stroke (blocked blood flow to the brain) (Yes or No)
13. **Had Asthma:** Ever told they had asthma which makes breathing hard (Yes or No)
14. **Had Skin Cancer:** Ever told they had skin cancer (Yes or No)
15. **Had COPD:** Ever told they had a long-term lung disease that makes breathing hard (Yes or No)
16. **Had Depressive Disorder:** Ever told they had depression (Yes or No)
17. **Had Kidney Disease:** Ever told they had kidney disease (Yes or No)
18. **Had Arthritis:** Ever told they had arthritis which causes joint pain and swelling (Yes or No)
19. **Had Diabetes:** Ever told they had diabetes which is high blood sugar (Yes, No, pre-diabetes/borderline, or only during pregnancy)
20. **Deaf or Hard of Hearing:** Deaf or has serious trouble hearing (Yes or No)
21. **Blind or Vision Difficulty:** Blind or has serious trouble seeing even with glasses (Yes or No)
22. **Difficulty Concentrating:** Serious trouble concentrating, remembering, or making decisions (Yes or No)
23. **Difficulty Walking:** Serious trouble walking or climbing stairs (Yes or No)
24. **Difficulty Dressing or Bathing:** Trouble getting dressed or bathing alone (Yes or No)
25. **Difficulty Doing Errands:** Trouble doing errands alone like shopping or going to the doctor (Yes or No)
26. **Smoker Status:** How often they smoke cigarettes (Never, former, current some days, current every day)
27. **E-Cigarette Use:** How often they use e-cigarettes or vapes (Never, not right now, some days, every day)
28. **Chest Scan:** Ever had a CT scan of the chest (Yes or No)
29. **Race/Ethnicity:** White, Black, Hispanic, Multiracial, Other
30. **Age Group:** 5-year ranges from 18-24 to 80 or older
31. **Height (m):** Height in meters
32. **Weight (kg):** Weight in kilograms
33. **BMI:** Body Mass Index which compares weight to height (higher means heavier for their height)
34. **Alcohol Drinker:** Had at least one alcoholic drink in the past 30 days (Yes or No)
35. **HIV Testing:** Ever tested for HIV (Yes or No)
36. **Flu Vaccine (Past 12 Months):** Got a flu shot in the past 12 months (Yes or No)
37. **Pneumonia Vaccine (Ever):** Ever got a pneumonia shot (Yes or No)
38. **Tetanus Shot (Past 10 Years):** Got a tetanus shot in the past 10 years (No, or Yes with the shot type)
39. **High HIV Risk (Past Year):** Did something in the past year that raises HIV risk (Yes or No)
40. **COVID-19 Positive:** Ever tested positive for COVID-19 (Yes, No, or positive on a home test only)

## Project Overview

### Data Collection and Storage
- **Source:** The Indicators of Heart Disease dataset is downloaded from Kaggle using `kagglehub`.
- **Data audit:** Checked data types, missing values, duplicate rows, outliers, and dataset dimensions.
- **Data cleaning:** Used Python and pandas to remove duplicate rows, drop 7 columns outside the analysis question, remove rows with no heart attack answer, change impossible height, weight, sleep, and BMI values to missing, fill missing number values with the median for people of the same sex and age group, leave missing text and Yes/No answers as missing, convert Yes/No columns to 1/0, drop height and weight since BMI combines them, standardize column names, shorten long labels, and set the correct order for ordered categories.
- **Storage:** The original file is kept unchanged as `data/heart_attack_raw.csv` and the cleaned data is saved separately as `data/heart_attack_clean.csv`.
- **Documentation:** Cleaning decisions and the reason for each change are recorded in the notebook.

### Data Analysis and Visualization
- **Descriptive statistics:** Used pandas to find the overall heart attack rate, compare the heart attack rate across groups (sex, age group, general health, diabetes, and smoking status), and compare average BMI, sleep, and physical and mental health days for people who have and have not had a heart attack.
- **Statistical testing:** Used Welch's t-tests for numeric variables (BMI and physical health days) and chi-square tests for categorical variables (sex, age group, general health, diabetes, and smoking status), with a Bonferroni correction for 7 tests and Cramér's V and Cohen's d to measure effect size.
- **Static visualizations:** Created five figures using Matplotlib and Seaborn, saved in `figures/`:
  1. Who has had a heart attack? (age, sex, and race/ethnicity)
  2. How healthy do they feel? (self-rated health, bad health days, and BMI)
  3. What conditions do they have? (health conditions and disabilities)
  4. How do they live? (smoking, exercise, sleep, and alcohol)
  5. Which factors matter most? (heatmap of the key findings by age group)
- **Chart design:** Charts use clear labels, colorblind-friendly colors, patterns so color is never the only cue, and readable layouts.
- **Limitations and bias:** Discussed potential sources of bias, including self-reported answers, survivor bias, unequal group sizes, and association vs. causation.

### Machine Learning
- **Model:** Used scikit-learn to compare Logistic Regression and a Decision Tree on 8 questions (sex, age, general health, smoking, diabetes, exercise, angina, and stroke), trained on 80% of people and tested on the other 20%.
- **Results:** Logistic Regression had a ROC AUC of 0.88 (Decision Tree: 0.83), and its predicted rates were within 1 percentage point of the actual rates in every risk group.
- **Figures:** The ROC curve, predicted vs. actual rates, and odds ratios are saved in `figures/` (Figures 6 to 8).
- **Note:** The model shows the heart attack rate for people with the same answers. It is a past rate, not a diagnosis or a prediction of a future heart attack.

### Interactive Dashboard
- **Built with:** HTML, CSS, and JavaScript with Plotly.js, created by the notebook and saved as one file, `dashboard/heart_attack_dashboard.html`, that opens in any browser.
- **Filters:** An age slider, sex buttons, and a race/ethnicity dropdown in a filter bar that stays at the top while scrolling, plus a clickable U.S. map of heart attack rate by state. All filters work together and update every number and chart.
- **Charts:** Demographic charts always show every age group, sex, and race so they can be compared. Four charts with dropdowns cover overall health, health conditions and disabilities, smoking and alcohol, and exercise, sleep, and checkups. Axes stay the same when filtering so changes are easy to compare.
- **Model explorer:** Pick answers to the 8 model questions to see the heart attack rate for people with those answers.
- **Accessibility:** Clear labels, readable charts, hover details, and colorblind-friendly colors with patterns.

## How to Run
1. Clone this repository.
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn scipy scikit-learn kagglehub
   ```
3. Open `notebooks/heart_attack_risk_analysis.ipynb` and run all cells. The notebook downloads the dataset from Kaggle, saves the cleaned data, creates the figures, and builds the dashboard.
4. Open `dashboard/heart_attack_dashboard.html` in a web browser. An internet connection is needed to load Plotly and the map.

## Repository Structure
```
heart-attack-risk-analysis/
├── notebooks/
│   └── heart_attack_risk_analysis.ipynb   # main analysis notebook
├── data/
│   ├── heart_attack_raw.csv               # original dataset (not included)
│   └── heart_attack_clean.csv             # cleaned dataset (not included)
├── figures/                               # static visualizations (Figures 1 to 8)
├── dashboard/
│   └── heart_attack_dashboard.html        # interactive dashboard
├── .gitignore
├── LICENSE
└── README.md
```

> **Note:** The datasets are not included in this repository because of their size. Running the notebook downloads the raw data automatically from [Kaggle](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) and creates the cleaned file.
