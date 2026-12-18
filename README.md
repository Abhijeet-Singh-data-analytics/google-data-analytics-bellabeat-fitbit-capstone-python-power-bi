# 🌿 Bellabeat Fitbit Analytics Capstone Project

> **Google Data Analytics Capstone Project:** An end-to-end analysis of Fitbit fitness tracker data to understand users' **daily activity, steps, calorie expenditure, activity intensity, and sleep behavior** and identify data-driven opportunities to support Bellabeat's fitness and wellness marketing strategy.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/Numerical%20Computing-NumPy-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Power BI](https://img.shields.io/badge/BI-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Project](https://img.shields.io/badge/Project-Google%20Data%20Analytics-4285F4?logo=google&logoColor=white)](https://www.coursera.org/learn/google-data-analytics-capstone)

> **Primary objective:** Transform seven selected raw CSV datasets into cleaned daily and hourly datasets, explore activity and sleep patterns using Python, create an enriched daily dataset, and present the findings through an interactive Power BI dashboard and supporting visualizations.


---

<a name="project-work-completion"></a>
## 📅 Project Work & Completion Timeline

- **Project Execution & Completion:** February – March 2026
- **Work Completed:** Worked with 7 selected Fitbit CSV datasets using Python, Pandas and NumPy. Developed Python scripts and Jupyter Notebook workflows for data inspection, missing-value and duplicate checks, date-time standardization, dataset merging, feature engineering, descriptive statistics and exploratory data analysis. Created analytical visualizations and developed fitness and wellness insights.
- **GitHub Publication:** September – October 2026. Organized and uploaded completed Python scripts, Jupyter Notebooks, supporting datasets, analytical outputs and project documentation to this repository.

> **Data Period:** April 12, 2016 – May 12, 2016. This represents the original Fitbit data coverage, not the project execution period.


---

## 🧭 Quick Navigation

[Project at a Glance](#project-at-a-glance) · [Overview](#overview) · [Problem Statement](#problem-statement) · [Business Questions](#business-questions) · [Dataset](#dataset) · [Tools](#tools-technologies) · [Methodology](#methodology) · [Dashboard](#dashboard-output) · [Key Insights](#key-insights) · [Recommendations](#business-recommendations) · [Results](#results-and-conclusion) · [How to Run](#how-to-run) · [Repository Structure](#repository-structure) · [Limitations](#limitations) · [Future Work](#future-work)

---

<a name="project-at-a-glance"></a>
## 📌 Project at a Glance

| Area | Details |
|---|---|
| **Project Type** | Google Data Analytics Capstone Project |
| **Business Domain** | Fitness, Wellness & Smart Wearable Analytics |
| **Company / Case Study** | Bellabeat |
| **Data Source** | Fitbit Fitness Tracker Data |
| **Selected Data Period** | April 12, 2016 – May 12, 2016 |
| **Selected Raw Datasets** | 7 CSV files |
| **Programming Language** | Python |
| **Data Preparation & Analysis** | Pandas and NumPy |
| **Development Environment** | Jupyter Notebook / Anaconda |
| **Visualization Platform** | Microsoft Power BI |
| **Final Daily Dataset** | **940 rows × 22 columns** |
| **Final Hourly Dataset** | **22,099 rows × 8 columns** |
| **Enriched Daily Dataset** | **940 rows × 24 columns** |
| **Core Analysis** | Daily activity, steps, calories, activity intensity, hourly patterns, sleep duration and sleep efficiency |
| **Final Deliverables** | Two Python notebooks, three CSV output files, an interactive Power BI dashboard, six additional analytical visualizations and a documentation report |

---

<a name="overview"></a>
## 📖 Overview

Bellabeat is a wellness technology company that develops health-focused smart products designed to help women understand their health and lifestyle habits.

As part of the Google Data Analytics Capstone Project, I analyzed publicly available Fitbit fitness tracker data to understand how users track their physical activity, steps, calorie expenditure and sleep.

The project follows an end-to-end data analysis workflow, beginning with dataset selection and initial inspection, followed by data cleaning, transformation, manipulation and merging in Python. The prepared datasets were then used for exploratory data analysis and visualized through an interactive Power BI dashboard.

The analysis focuses on identifying patterns in daily activity, hourly movement, activity intensity and sleep behavior. These findings are translated into practical recommendations that Bellabeat could explore to improve wellness guidance, customer engagement and marketing communication.

**The objective is not simply to analyze fitness data, but to turn the findings into useful business insights and recommendations.**

---

<a name="problem-statement"></a>
## 🎯 Problem Statement

### Business Task

**How can smart-device usage patterns help Bellabeat better understand activity and sleep behavior and identify opportunities for its marketing strategy?**

The analysis explores Fitbit user behavior across daily activity, steps, calorie expenditure, physical activity intensity and sleep.

The findings are intended to help Bellabeat identify opportunities to encourage healthier routines, promote consistent activity and sleep habits, and make its fitness and wellness guidance more engaging.

### Key Stakeholders

- **Urška Sršen** — Bellabeat cofounder and Chief Creative Officer.
- **Sando Mur** — Bellabeat cofounder and member of the executive team.
- **Bellabeat Marketing Analytics Team** — analyzes consumer behavior and develops data-informed marketing strategies.
- **Bellabeat Executive Team** — evaluates the findings and high-level business recommendations.

### Expected Deliverables

1. A clear statement of the business task.
2. Description of the selected data sources and their limitations.
3. Documentation of data cleaning, transformation and manipulation.
4. Exploratory analysis of activity and sleep behavior.
5. Supporting visualizations and key findings.
6. High-level marketing and wellness recommendations.

---

<a name="business-questions"></a>
## ❓ Business Questions

The analysis was structured around the following questions:

1. What patterns can be identified in users' daily steps and calorie expenditure?
2. How does activity vary across the days of the week?
3. Which activity intensity levels account for the largest share of recorded daily activity?
4. During which hours of the day do users appear most active?
5. How is daily distance distributed across different activity intensity levels?
6. How do sleep duration, awake time and total time in bed vary throughout the week?
7. How does average sleep efficiency differ by day of the week?
8. How could these observed patterns inform Bellabeat's fitness and wellness marketing strategy?

---

<a name="dataset"></a>
## 📂 Dataset

### Data Source

This project uses the **FitBit Fitness Tracker Data** dataset available through Kaggle. The project documentation identifies it as a publicly available dataset made available through Möbius under a CC0: Public Domain license.

- **Kaggle Dataset:** https://www.kaggle.com/datasets/arashnic/fitbit
- **Google Data Analytics Capstone:** https://www.coursera.org/learn/google-data-analytics-capstone

The original dataset contains multiple CSV files representing different types of fitness-tracking information, including daily activity, calories, steps, sleep, heart rate and minute-level measurements.

From the available files, I selected **seven datasets** that were most relevant to the objectives of this analysis. The remaining files were excluded from this project's data preparation workflow.

### Data Coverage

The selected daily and hourly records cover approximately one month, from **April 12, 2016, to May 12, 2016**.

The selected datasets capture user activity at daily and hourly levels. These different levels of detail allow the analysis to explore both overall daily behavior and changes throughout the day.

### Selected CSV Files and Their Purpose

| Dataset | Purpose |
|---|---|
| `dailyActivity_merged.csv` | Analyze overall daily activity, steps, distances and activity minutes |
| `sleepDay_merged.csv` | Analyze sleep behavior, total minutes asleep and time spent in bed |
| `hourlySteps_merged.csv` | Analyze step activity throughout the day |
| `hourlyCalories_merged.csv` | Analyze hourly calorie expenditure |
| `hourlyIntensities_merged.csv` | Analyze hourly activity intensity |
| `dailyCalories_merged.csv` | Analyze daily calorie expenditure |
| `dailySteps_merged.csv` | Analyze total daily steps |

**Access the Selected Raw CSV Files:**

[Open Selected RAW Data CSV Files on GitHub](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Selected%20RAW%20Data%20CSV%20Files)

### Dataset Preparation

The seven selected CSV files were loaded into Pandas DataFrames using `pd.read_csv()`. A dictionary named `datasets` was created to organize the DataFrames so they could be inspected and processed more efficiently.

The datasets were reviewed for their structure, data types, missing values, duplicate rows and unique participant IDs before transformation and merging.

---

<a name="tools-technologies"></a>
## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Python** | Main programming language used for data preparation and analysis |
| **Pandas** | Data loading, inspection, cleaning, transformation, manipulation, merging and analysis |
| **NumPy** | Numerical operations and supporting data calculations |
| **Jupyter Notebook** | Interactive environment used to develop and document the Python workflow |
| **Anaconda** | Python environment and Jupyter Notebook setup |
| **Microsoft Power BI** | Interactive dashboard, KPI cards, charts and filters |
| **DAX** | Measures and calculated logic used in the Power BI dashboard |
| **CSV** | Raw datasets and exported cleaned and enriched data |
| **GitHub** | Project repository, notebook storage and access to project files |

---

<a name="methodology"></a>
## 🔄 Methodology

The project follows the **Ask → Prepare → Process → Analyze → Share → Act** workflow used in the Google Data Analytics Capstone case study.

```text
ASK
 ↓
PREPARE
 ↓
PROCESS
 ↓
ANALYZE
 ↓
SHARE
 ↓
ACT
```

### 1. Ask

The business task was to explore Fitbit smart-device usage patterns and use the findings to identify opportunities for Bellabeat's fitness and wellness marketing strategy.

The analysis focused on daily activity, steps, calorie expenditure, activity intensity and sleep behavior.

### 2. Prepare

The Fitbit Fitness Tracker Data was downloaded and extracted. From the available files, seven CSV datasets were selected for the project.

The files were organized in the `Selected RAW Data CSV Files` folder and imported into Python using Pandas. A dictionary named `datasets` was created to store and access all seven DataFrames.

Initial exploration included:

- Previewing the first five rows of each dataset.
- Inspecting rows, columns, data types and non-null counts.
- Checking missing-value counts.
- Counting duplicate rows.
- Comparing unique participant IDs across datasets.

### 3. Process

The first Python notebook performs data exploration, cleaning, manipulation, transformation and merging.

**Notebook 1:**  
`01_Bellabeat_Data_Exploration_Cleaning_Manipulation_and_Wrangling.ipynb`

[Open the Data Preparation Notebook on GitHub](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/blob/main/Python%20Data%20Analysis%20Scripts/01_Bellabeat_Data_Exploration_Cleaning_Manipulation_and_Wrangling.ipynb)

#### Data Exploration and Quality Checks

The selected datasets were inspected using functions such as `head()`, `info()`, `isnull().sum()`, `duplicated().sum()` and `nunique()`.

These checks helped establish the structure of each dataset, identify duplicate records, understand participant coverage and prepare the files for further processing.

#### Duplicate Removal

The `sleep_day` dataset initially contained **413 rows**. Three duplicate rows were identified and removed using `drop_duplicates()`, reducing the dataset to **410 rows**.

The cleaned DataFrame was then updated in the `datasets` dictionary.

#### Column Renaming and Date-Time Transformation

To standardize the datasets and simplify merging:

- `ActivityDate` and `ActivityDay` were renamed to `Date`.
- `SleepDay` and `ActivityHour` were renamed to `DateTime`.
- `StepTotal` was renamed to `TotalSteps`.
- Date and DateTime fields were converted to datetime format.
- Separate `Date` and `Time` columns were extracted from DateTime fields.
- A `DayOfWeek` column was created from the daily activity date.

These transformations made the datasets more consistent and simplified the later daily and hourly analysis.

#### Daily Data Merging

The `daily_activity` dataset was used as the base table. It was merged with `daily_steps`, `daily_calories` and `sleep_day` using the common columns `Id` and `Date`.

**LEFT JOIN operations** were used to preserve daily activity records even when a corresponding record was unavailable in another dataset.

After merging, unnecessary duplicate columns were removed and overlapping column names were standardized.

The resulting daily master dataset contains:

**940 rows × 22 columns**

#### Hourly Data Merging

The `hourly_steps`, `hourly_calories` and `hourly_intensities` datasets were merged using the common columns `Id` and `DateTime`.

**INNER JOIN operations** were used to retain records that matched across all three hourly datasets. Duplicate Date and Time columns created during merging were removed.

The resulting hourly master dataset contains:

**22,099 rows × 8 columns**

#### Exporting the Cleaned Data

The processed daily and hourly datasets were exported as CSV files into the `Final Cleaned Analysis CSV Files` folder.

The export code uses relative folder paths instead of depending on a fixed drive letter or a personal computer location. Existing output files are backed up before being replaced.

The two exported files are:

- `final_daily_data.csv`
- `final_hourly_data.csv`

**[Access the Final Cleaned and Analysis Output CSV Files](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Final%20Cleaned%20Analysis%20CSV%20Files)**

### 4. Analyze

The second Python notebook imports the cleaned daily and hourly CSV files and performs exploratory data analysis.

**Notebook 2:**  
`02_Bellabeat_Exploratory_Data_Analysis.ipynb`

[Open the Exploratory Data Analysis Notebook on GitHub](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/blob/main/Python%20Data%20Analysis%20Scripts/02_Bellabeat_Exploratory_Data_Analysis.ipynb)

The notebook uses summary statistics, grouping and aggregation to identify activity and sleep patterns. It also creates two additional daily columns for a more detailed sleep analysis.

#### Overall Activity Summary

The `describe()` and `agg()` functions were used to review numerical distributions and calculate mean, minimum and maximum values for total steps and calories.

This helped summarize overall activity levels and understand the range of steps and calorie expenditure across daily records.

#### Day-of-Week Activity Analysis

The daily dataset was grouped using `DayOfWeek` to compare step counts, calories and activity minutes across the week.

The analysis covered:

- Average, minimum and maximum daily steps and calories.
- Average very active, fairly active, lightly active and sedentary minutes.
- Average distance across different activity intensity levels.

The weekdays were arranged from Monday to Sunday using `reindex()` to make the results easier to compare.

#### Hourly Activity Analysis

The hourly dataset was grouped using `Time` to compare average steps, calories and total activity intensity throughout the day.

This helped identify periods with relatively higher or lower activity and observe how movement patterns changed between early morning, afternoon and evening.

#### Sleep Duration and Awake Time

A new column named `AwakeTime` was created by subtracting `TotalMinutesAsleep` from `TotalTimeInBed`.

The dataset was then grouped by `DayOfWeek` to compare average awake time, total time in bed and total minutes asleep.

This helped examine the difference between time spent sleeping and total time spent in bed.

#### Sleep Efficiency

A new column named `SleepEfficiency` was created using the formula:

**Sleep Efficiency (%) = (Total Minutes Asleep / Total Time in Bed) × 100**

This measures the percentage of time spent in bed that was recorded as sleep. The new column was then used to calculate average sleep efficiency by weekday.

#### Exporting the Enriched Dataset

After the additional analysis columns were created, the enriched daily dataset was exported as:

`bellabeat_daily_final_enriched.csv`

The export code saves the result in the `Final Cleaned Analysis CSV Files` folder and backs up an existing enriched CSV before replacing it.

The resulting enriched dataset contains:

**940 rows × 24 columns**

### 5. Share

The cleaned and enriched data was used in Microsoft Power BI to create an interactive fitness and wellness analytics dashboard.

The main dashboard combines KPI cards, charts and filters to provide an overview of daily steps, calories, active minutes, sleep duration and sleep efficiency.

Alongside the main dashboard, **six additional analytical visualizations** were created to explore activity and sleep behavior in greater detail.

[Open Power BI Dashboard, Charts and Report Files on GitHub](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Power%20BI%20Dashboard%20%26%20Charts)

### 6. Act

The findings were translated into high-level recommendations for Bellabeat's marketing and wellness strategy.

The recommendations focus on encouraging more daily movement, creating engaging fitness challenges, providing personalized activity guidance, supporting consistent sleep routines and developing community-based wellness engagement.

---

<a name="dashboard-output"></a>
## 📊 Dashboard & Output

### Interactive Power BI Dashboard

The Bellabeat Fitbit Analytics Dashboard presents an overview of activity, calorie expenditure and sleep patterns.

The main dashboard contains KPI cards and charts, along with interactive filters for:

- Date range
- Day of the week
- Time
- Participant ID

These filters allow users to compare patterns across dates, weekdays, hours and participants.

### Dashboard KPIs

The dashboard reports the following approximate summary values:

| KPI | Dashboard Value |
|---|---:|
| **Average Daily Steps** | **7.6K** |
| **Average Daily Calories** | **2.3K** |
| **Average Active Minutes** | **227.5** |
| **Average Sleep Duration** | **419.17 minutes** |
| **Average Sleep Efficiency** | **91.65%** |

These values provide a high-level view of the activity and sleep behavior represented in the selected Fitbit records.

### Main Dashboard Visuals

The interactive dashboard brings together daily activity, calories, physical activity and sleep indicators. It supports day-of-week comparisons and summary-level analysis through KPI cards and charts.

### Six Additional Analytical Visualizations

The following charts were created for more detailed exploration:

1. **Calories vs. Steps Relationship** — explores the relationship between daily steps and calorie expenditure.
2. **Daily Activity Level in Minutes Breakdown by Day of Week** — compares sedentary, lightly active, fairly active and very active minutes.
3. **Hourly Total Steps & Calories Burned Analysis** — examines how steps and calorie expenditure change during the day.
4. **Hourly Activity Intensity & Calories Burned Analysis** — compares hourly intensity and calorie patterns.
5. **Sleep Duration, Awake Time & Total Time in Bed Analysis** — compares sleep duration with awake time and total time in bed.
6. **Sleep Efficiency by Day of Week Analysis** — compares the percentage of time spent asleep across the week.

### Power BI Measures

The Power BI dashboard documentation includes measures and calculated logic for:

- Average Active Minutes
- Average Daily Calories
- Average Daily Steps
- Average Sleep Duration
- Average Sleep Efficiency
- Average, maximum and minimum steps and calories

These calculations support the dashboard's KPI cards and analytical visualizations.

### Project Files

- **Python notebooks:** [Python Data Analysis Scripts](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Python%20Data%20Analysis%20Scripts)
- **Selected raw CSV datasets:** [Selected RAW Data CSV Files](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Selected%20RAW%20Data%20CSV%20Files)
- **Final cleaned and enriched CSVs:** [Final Cleaned Analysis CSV Files](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Final%20Cleaned%20Analysis%20CSV%20Files)
- **Power BI dashboard and charts:** [Power BI Dashboard & Charts](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Power%20BI%20Dashboard%20%26%20Charts)
- **Complete documentation report:** [Bellabeat Google Data Analytics Capstone Project Documentation Report](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/blob/main/Bellabeat%20Google%20Data%20Analytics%20Capstone%20Project%20Documentation%20Report.pdf)

---

<a name="key-insights"></a>
## 🔍 Key Insights

### 1. Daily Steps and Calorie Expenditure

The daily activity summary reported approximately **7,638 average steps** and **2,304 average calories**.

The dataset also contained a maximum recorded daily step count of **36,019** and a maximum calorie value of **4,900**.

These results provide a baseline view of recorded activity and show that activity levels varied considerably across daily records.

### 2. Differences Across Days of the Week

Tuesday and Saturday recorded comparatively higher average step counts, while Sunday showed the lowest average step count in the documented day-of-week analysis.

Daily activity was not identical across the week, suggesting that weekday and weekend routines may influence movement patterns.

### 3. Sedentary and Lightly Active Behavior

The activity-minutes analysis showed that sedentary time accounted for the largest share of recorded daily activity minutes.

The documented breakdown was approximately:

| Activity Level | Average Minutes | Share |
|---|---:|---:|
| **Sedentary** | **991.21** | **81.33%** |
| **Lightly Active** | **193.00** | **15.82%** |
| **Very Active** | **21.16** | **1.74%** |
| **Fairly Active** | **13.56** | **1.11%** |

The results highlight the difference between time spent in low-movement activities and time spent in more active intensity levels.

### 4. Hourly Activity Patterns

Activity rose from the early morning and remained relatively high through the daytime, with particularly high activity during the late afternoon and evening.

The documented analysis identified approximately **5 PM to 7 PM** as a particularly active period. Activity was considerably lower during late-night and early-morning hours.

This pattern can help identify suitable times for activity reminders and wellness prompts.

### 5. Activity Distance by Intensity

Light-intensity activity accounted for most of the recorded daily distance across the days of the week.

Very active and moderately active distances were comparatively lower, suggesting that much of the recorded movement came from lower-intensity activities.

### 6. Sleep Duration, Awake Time and Time in Bed

Sunday recorded the highest average sleep duration, at approximately **452 minutes**, and the highest average total time in bed, at nearly **503 minutes**. Average awake time in bed was also highest on Sunday, at around **50 minutes**.

Thursday recorded the lowest average sleep duration, at approximately **401 minutes**, and total time in bed of around **435 minutes**.

These results show why sleep duration, time in bed and awake time should be considered together.

### 7. Sleep Efficiency by Day of the Week

The calculated weekday sleep-efficiency values were:

| Day | Average Sleep Efficiency |
|---|---:|
| Monday | 91.97% |
| Tuesday | 91.09% |
| Wednesday | 92.13% |
| Thursday | 92.27% |
| Friday | 92.01% |
| Saturday | 91.50% |
| Sunday | 90.51% |

Sleep efficiency remained mostly around **91–92%**. Thursday recorded the highest weekday average at **92.27%**, while Sunday recorded the lowest at **90.51%**.

The difference may reflect changes in sleep schedules or time spent awake in bed. These descriptive results alone do not establish sleep quality or its causes.

---

<a name="business-recommendations"></a>
## 💡 Business Recommendations

### 1. Encourage More Active Lifestyles Through Smart Reminders

The analysis showed that sedentary minutes were substantially higher than other activity intensity levels.

Bellabeat could explore personalized movement reminders, short walking prompts, daily step goals and progress tracking to encourage users to include more movement in their routines.

### 2. Introduce Reward-Based Fitness Challenges

Weekly activity challenges, achievement badges, activity streaks and milestone rewards could help make wellness tracking more interactive.

These features may encourage users to engage more consistently with fitness goals and monitor their progress over time.

### 3. Provide Personalized Activity Guidance

Activity levels were relatively high during the late afternoon and evening. Bellabeat could explore sending activity suggestions and motivational reminders at suitable times based on users' recorded activity patterns.

Personalized guidance should be evaluated using Bellabeat's own user data before being deployed broadly.

### 4. Improve Sleep Tracking and Bedtime Habit Features

The sleep analysis showed differences in sleep duration, total time in bed and sleep efficiency across the week.

Bellabeat could explore bedtime reminders, sleep summaries, relaxation prompts and personalized routine suggestions to help users better understand their sleep habits.

### 5. Support Community-Based Wellness Engagement

Bellabeat could explore fitness challenges, community wellness programs and collaborations with health, fitness or nutrition organizations.

These initiatives may help users share progress, learn about healthier routines and stay engaged with their wellness goals.

---

<a name="results-and-conclusion"></a>
## 📈 Results & Conclusion

The project transformed seven selected raw Fitbit CSV datasets into cleaned daily and hourly datasets and an enriched daily analysis dataset.

The Python workflow made it possible to inspect data quality, standardize date and time fields, remove duplicate sleep records, merge related datasets and explore activity and sleep behavior.

The Power BI dashboard brings the main findings together through KPI cards, interactive filters and supporting analytical charts.

> **The key takeaway is that wearable-device activity and sleep records can reveal meaningful patterns in daily movement, activity intensity and sleep behavior. By translating these findings into targeted activity reminders, engaging fitness challenges and better sleep-routine support, Bellabeat could explore ways to make its wellness products and guidance more useful to its users.**

These findings are descriptive and based on a limited historical dataset. Further analysis with more recent and representative data would be needed before drawing broader conclusions about Bellabeat's customers.

---

<a name="how-to-run"></a>
## ▶️ How to Run / Reproduce the Project

### Prerequisites

Install or have access to:

- **Python 3**
- **Jupyter Notebook or Anaconda**
- **Pandas**
- **NumPy**
- **Microsoft Power BI Desktop** to open and explore the Power BI report

If the required Python libraries are not installed, they can be installed using:

```bash
python -m pip install "pandas>=2.0" numpy jupyter
```

### Step 1 — Download the Repository

Download the project using GitHub's **Code → Download ZIP** option, or clone the repository:

```bash
git clone https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi.git
```

If you download the ZIP file, extract it before opening the notebooks.

### Step 2 — Keep the Project Folder Structure

Keep the following folder names unchanged:

- `Selected RAW Data CSV Files`
- `Final Cleaned Analysis CSV Files`
- `Python Data Analysis Scripts`
- `Power BI Dashboard & Charts`

The Python notebooks use relative paths to locate the required raw and cleaned CSV files within the extracted project folder. They do not require the original developer's drive letter or personal folder path.

### Step 3 — Open Jupyter from the Extracted Project Folder

Open Anaconda Prompt or a terminal in the extracted project root folder and launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks from the `Python Data Analysis Scripts` folder.

**Important:** The notebooks search the current working directory and its parent directories for the required project folders. Starting Jupyter from the extracted project root helps ensure that the folders can be located correctly.

### Step 4 — Run the Data Preparation Notebook

Open:

`01_Bellabeat_Data_Exploration_Cleaning_Manipulation_and_Wrangling.ipynb`

Run the notebook cells sequentially from top to bottom.

This notebook loads the seven selected raw CSV files, performs the documented exploration and cleaning steps, transforms date and time fields, merges the daily and hourly datasets and exports the cleaned output files.

The notebook saves:

- `final_daily_data.csv`
- `final_hourly_data.csv`

Both files are written to the `Final Cleaned Analysis CSV Files` folder.

### Step 5 — Run the Exploratory Data Analysis Notebook

Open:

`02_Bellabeat_Exploratory_Data_Analysis.ipynb`

Run the cells sequentially from top to bottom **after the first notebook has completed successfully**.

This notebook imports the cleaned daily and hourly datasets, performs descriptive and day-of-week analysis, calculates `AwakeTime` and `SleepEfficiency`, and exports:

`bellabeat_daily_final_enriched.csv`

The enriched file is saved in the same `Final Cleaned Analysis CSV Files` folder.

The export cells back up existing output files before replacing the corresponding CSV files.

### Step 6 — Explore the Power BI Dashboard

Open the Power BI report stored in:

`Power BI Dashboard & Charts`

Use the available date, weekday, time and participant filters to explore activity and sleep patterns.

**Important:** If you regenerate the CSV outputs, refresh the Power BI report and verify its KPI cards and charts before publishing updated results.

---

<a name="repository-structure"></a>
## 📁 Repository Structure

```text
google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/
│
├── README.md
├── .gitignore
│
├── Bellabeat Google Data Analytics Capstone Project Documentation Report.pdf
│
├── Selected RAW Data CSV Files/
│   ├── dailyActivity_merged.csv
│   ├── sleepDay_merged.csv
│   ├── hourlySteps_merged.csv
│   ├── hourlyCalories_merged.csv
│   ├── hourlyIntensities_merged.csv
│   ├── dailyCalories_merged.csv
│   └── dailySteps_merged.csv
│
├── Python Data Analysis Scripts/
│   ├── 01_Bellabeat_Data_Exploration_Cleaning_Manipulation_and_Wrangling.ipynb
│   └── 02_Bellabeat_Exploratory_Data_Analysis.ipynb
│
├── Final Cleaned Analysis CSV Files/
│   ├── final_daily_data.csv
│   ├── final_hourly_data.csv
│   └── bellabeat_daily_final_enriched.csv
│
└── Power BI Dashboard & Charts/
    └── Power BI report, supporting charts and report files
```

### Important Folder Roles

- **Selected RAW Data CSV Files** — contains the seven CSV datasets used by the data preparation notebook.
- **Python Data Analysis Scripts** — contains the data preparation and exploratory analysis notebooks.
- **Final Cleaned Analysis CSV Files** — contains the cleaned daily and hourly datasets and the enriched daily output.
- **Power BI Dashboard & Charts** — contains the Power BI report and supporting analytical visualizations.
- **Documentation PDF** — presents the Google Data Analytics case study stages, process screenshots, findings, visualizations and recommendations.

---

<a name="limitations"></a>
## ⚠️ Limitations

- **Historical data:** The selected activity records date from 2016 and may not reflect current wearable-device usage patterns.
- **Limited sample:** The dataset is small and should not be treated as representative of the wider population or all Bellabeat customers.
- **Uneven participant coverage:** The project documentation describes 30 consenting Fitbit users, while the notebook's unique-ID checks reported 33 IDs in most selected datasets and 24 in the sleep dataset. Participant coverage therefore varies across files.
- **Incomplete sleep coverage:** The daily master dataset uses LEFT JOIN operations to preserve daily activity records. Some records may have missing sleep fields when no matching sleep record is available. Missing sleep data should not automatically be interpreted as zero sleep.
- **Limited demographic information:** The selected files do not provide enough demographic context to establish how the observed patterns apply to different groups of people.
- **Descriptive findings:** The analysis identifies associations and patterns, but it does not establish that one behavior causes another.
- **Generalization to Bellabeat:** The analysis uses Fitbit data rather than Bellabeat customer data. The recommendations should be treated as opportunities for further investigation and validated against Bellabeat's own user behavior.

---

<a name="future-work"></a>
## 🔮 Future Work

Potential extensions of this project include:

- Analyzing larger and more recent wearable-device datasets.
- Exploring longer observation periods to compare seasonal and monthly behavior.
- Investigating additional relationships between physical activity and sleep patterns.
- Improving the treatment and documentation of missing sleep records.
- Validating wellness recommendations with more representative customer data.
- Comparing the findings with Bellabeat-specific user behavior, where suitable data is available.
- Automating the Python data preparation and Power BI refresh workflow.

These extensions would help move the project from descriptive analysis toward more comprehensive, decision-oriented wellness analytics.

---

<a name="documentation-and-resources"></a>
## 📚 Documentation & Supporting Resources

- **Full Project Documentation:** [Bellabeat Google Data Analytics Capstone Project Documentation Report](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/blob/main/Bellabeat%20Google%20Data%20Analytics%20Capstone%20Project%20Documentation%20Report.pdf)
- **Python Notebooks:** [Python Data Analysis Scripts](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Python%20Data%20Analysis%20Scripts)
- **Selected Raw Data:** [Selected RAW Data CSV Files](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Selected%20RAW%20Data%20CSV%20Files)
- **Final Cleaned and Enriched CSVs:** [Final Cleaned Analysis CSV Files](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Final%20Cleaned%20Analysis%20CSV%20Files)
- **Power BI Report and Charts:** [Power BI Dashboard & Charts](https://github.com/abhijit-singh-95628/google-data-analytics-bellabeat-fitbit-capstone-python-power-bi/tree/main/Power%20BI%20Dashboard%20%26%20Charts)
- **Original Dataset:** [FitBit Fitness Tracker Data on Kaggle](https://www.kaggle.com/datasets/arashnic/fitbit)
- **Google Data Analytics Capstone Course:** [Complete a Case Study](https://www.coursera.org/learn/google-data-analytics-capstone)

### Important Note About the Documentation Screenshots

Some screenshots in the documentation report show the original local computer paths used during the initial development of the project. The updated Jupyter notebooks use relative paths to locate the required CSV files within the extracted project folder, so the original drive letter and personal folder path do not need to be copied or modified.

---

## 🎓 Project Context

This project was completed as part of the **Google Data Analytics Professional Certificate Capstone Project**.

It demonstrates practical skills in:

- Business problem definition
- Dataset selection and preparation
- Data quality checks
- Python and Pandas
- Data cleaning and transformation
- Duplicate removal
- Date and time manipulation
- Daily and hourly data merging
- Feature creation
- Exploratory data analysis
- Power BI dashboard development
- DAX-based reporting
- Insight generation
- Business recommendation development
- Data storytelling

---

<a name="author"></a>
## 👤 Author & Contact

**Abhijeet Singh**

Data Analytics | Python | Pandas | NumPy | Power BI | DAX

- **Professional Portfolio:** [View Portfolio](https://overjoyed-rifle-e18.notion.site/Professional-PORTFOLIO-98290254d3fb83668b1f0131ebc430a1?pvs=74)
- **Email:** [abhijeetsingh7564256@gmail.com](mailto:abhijeetsingh7564256@gmail.com)

---

## ⭐ Project Takeaway

> **The key takeaway is that wearable-device activity and sleep records can reveal meaningful patterns in daily movement, activity intensity and sleep behavior. By translating these findings into targeted activity reminders, engaging fitness challenges and better sleep-routine support, Bellabeat could explore ways to make its wellness products and guidance more useful to its users.**

---

### Repository Notes

This README serves as the main entry point to the project. The Python notebooks document the data preparation and analysis workflow, the final CSV folder contains the processed outputs, the Power BI folder contains the dashboard and supporting visualizations, and the documentation PDF provides the detailed case study report.
