# Analysis of Diabetic Patient Hospital Readmissions

A data analysis project exploring 10 years of clinical data from 130 US hospitals to identify patterns associated with early hospital readmission among diabetic patients. Using Python, SQL, and data visualization, this project investigates which patient characteristics are most associated with readmission within 30 days of discharge.

---

## Project Overview

Early hospital readmission is considered a negative clinical outcome — it suggests a patient's condition was not adequately stabilized before discharge. In the US, hospitals can face financial penalties for high 30-day readmission rates, making early identification of at-risk patients a priority for both clinical and operational reasons.

This analysis asks: **what patient characteristics are most associated with early readmission among diabetic patients, and how can that information help hospitals intervene before discharge?**

---

## Tools & Technologies

- **Python** (pandas, matplotlib, sqlite3)
- **SQL** (SQLite — aggregations, subqueries, CASE WHEN logic)
- **Jupyter Notebook** for reproducible, documented analysis
- **GitHub** for version control

---

## Dataset

This project uses the [Diabetes 130-US Hospitals Dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) from the UCI Machine Learning Repository, containing over 100,000 patient records collected across 130 US hospitals between 1999 and 2008.

---

## Data Cleaning

The raw dataset contained significant missing data represented by `?` placeholders rather than standard null values. After profiling the data:

- **Dropped columns** with excessive missing values: `weight` (97% missing), `payer_code` (~40% missing), `medical_specialty` (~49% missing)
- **Dropped rows** with missing values in key diagnostic columns (`diag_1`, `diag_2`, `diag_3`, `race`)
- **Retained** the `max_glu_serum` column after confirming that "none" values indicate the test was not taken — a clinically meaningful distinction, not missing data

After cleaning: **98,053 records** across **47 columns**

---

## Key Findings

### 1. Readmission Distribution
![Readmission Counts](https://raw.githubusercontent.com/jillian-chamberlain/hospital-readmissions-analysis/main/readmission_counts.png)

About 11% of patients were readmitted within 30 days, while 35% were readmitted after 30 days and 53% were not readmitted at all. At a glance, the bar chart shows just how small the early readmission group is — yet understanding this group is critical for improving clinical outcomes.

---

### 2. Average Days in Hospital by Readmission Group
![Average Days in Hospital](https://raw.githubusercontent.com/jillian-chamberlain/hospital-readmissions-analysis/main/avg_days_in_hospital.png)

Early readmission patients had longer average hospital stays (4.79 days) compared to those readmitted after 30 days (4.51 days) or not readmitted at all (4.29 days). This suggests early readmission patients had more complex conditions during their initial stay — not that they were discharged too soon.

---

### 3. Early Readmissions by Age Range
![Early Readmissions by Age Range](https://raw.githubusercontent.com/jillian-chamberlain/hospital-readmissions-analysis/main/early_readmissions_age_range.png)

Early readmissions are heavily concentrated in older patients. The 70-80 age group had the highest count, and there is a clear upward trend beginning around age 50. Younger patients showed dramatically lower early readmission rates.

---

### 4. Early Readmission Rate by Race
![Early Readmission Rate by Race](https://raw.githubusercontent.com/jillian-chamberlain/hospital-readmissions-analysis/main/early_readmission_race_rate.png)

When accounting for sample size, early readmission rates are remarkably consistent across racial groups — all falling between 9.5% and 11.4%. Race does not appear to be a significant predictive factor in early readmission risk for this dataset.

---

### 5. Average Emergency Visits by Readmission Group
![Average Emergency Visits](https://raw.githubusercontent.com/jillian-chamberlain/hospital-readmissions-analysis/main/avg_emergency_visits.png)

Early readmission patients had significantly more prior emergency visits on average (0.36) compared to those not readmitted (0.11). A history of emergency visits appears to be a meaningful signal for early readmission risk.

---

## Conclusions & Recommendations

Across all metrics examined, early readmission patients consistently showed higher values — longer stays, more medications, more emergency visits — suggesting they have more complex underlying conditions rather than receiving inadequate care during their initial hospitalization.

**Recommendations for providers:**
- Give extra attention to diabetic patients **over age 50**, particularly those in the 70-80 age range
- Implement a flagging process for patients with a **history of multiple emergency visits**
- Consider additional discharge planning and follow-up care for patients with **complex hospital stays or high medication counts**

---

## Project Structure

```
hospital-readmissions-analysis/
├── analysis.ipynb                    # Full Jupyter notebook analysis
├── hospital.db                       # SQLite database
├── readmission_counts.png            # Visualization 1
├── avg_days_in_hospital.png          # Visualization 2
├── early_readmissions_age_range.png  # Visualization 3
├── early_readmission_race_rate.png   # Visualization 4
├── avg_emergency_visits.png          # Visualization 5
└── README.md
```

---

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/jillian-chamberlain/hospital-readmissions-analysis.git
   cd hospital-readmissions-analysis
   ```
2. Install required packages
   ```bash
   pip install pandas matplotlib
   ```
3. Download the dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) and place `diabetic_data.csv` in the project folder
4. Open `analysis.ipynb` in Jupyter or VS Code and run all cells

---

## About

This project was built to develop and demonstrate practical data analysis skills including SQL querying, Python data cleaning, and data visualization — skills directly applicable to healthcare data analyst roles. The dataset reflects real clinical data and the analysis was approached with that context in mind.
