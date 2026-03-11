# Hospital Readmission Analysis

Exploratory data analysis of hospital readmissions using Python to identify patterns in patient health metrics and understand factors associated with higher readmission risk.

---

## Business Question

Hospital readmissions are costly for healthcare systems and may indicate gaps in patient care.  
This project explores whether patient health metrics such as hospital stay duration, number of diagnoses, and treatment intensity are associated with a higher likelihood of readmission.

The goal is to identify patterns that could help healthcare providers flag higher-risk patients.

---

## Dataset

Source: Kaggle Hospital Readmission Dataset(https://www.kaggle.com/datasets/brandao/diabetes/data)

Key variables used in this analysis:

| Variable             | Description |
|----------------------|-------------|
| `time_in_hospital`   | Number of days the patient stayed in the hospital |
| `num_lab_procedures` | Number of lab tests performed |
| `num_medications`    | Number of medications administered |
| `number_diagnoses`   | Number of diagnoses recorded |
| `readmitted_binary`  | Target variable (0 = not readmitted, 1 = readmitted) |

---

## Tools Used

- Python  
- Pandas  
- NumPy  
- Seaborn  
- Matplotlib  
- SciPy  

---

## Data Preparation

The dataset was cleaned and prepared prior to analysis:

- Converted readmission labels into a binary variable (`readmitted_binary`)
- Selected relevant numeric health metrics for analysis
- Verified data types for visualization and statistical testing

---

## Analysis Workflow

The analysis included the following steps:

1. **Exploratory Data Analysis (EDA)**
   - Count plots and box plots to compare readmitted vs non-readmitted patients

2. **Statistical Testing**
   - Mann–Whitney U tests to compare distributions between patient groups

3. **Correlation Analysis**
   - Heatmap showing relationships between key numeric health metrics

---

## Example Visualization

Correlation heatmap showing relationships between patient health metrics.

![Correlation Heatmap](images/heatmap_correlation.png)

---

## Key Findings

- **Length of hospital stay** shows a small positive association with readmission.
- **Number of diagnoses** has the strongest correlation with readmission among the variables analyzed.
- **Number of medications and lab procedures** show minimal differences between readmitted and non-readmitted patients.
- Overall correlations between variables and readmission are **very weak (r < 0.11)**.

### Key Insight

Although several variables show statistically significant differences between groups, the correlations are very small. This suggests that hospital readmissions are likely influenced by multiple interacting factors rather than a single patient metric.

---

## Limitations

Several limitations should be considered when interpreting the results:

- The analysis focuses primarily on numeric health metrics and excludes many potentially important categorical variables.
- Correlation analysis captures only **linear relationships**.
- Readmissions may be influenced by factors not included in the dataset (follow-up care, patient behavior, socioeconomic conditions).

Future analysis could incorporate additional variables and predictive models.

---

## Future Work

Possible extensions of this project include:

- Incorporating categorical features such as age groups and admission types
- Building predictive models such as:
  - Logistic Regression
  - Decision Trees
  - Random Forests
- Evaluating model performance using accuracy, precision, and recall

---

## Author

**Tarangini Karoor Subrahmanyam**  
Data Analyst | SQL | Python | Data Visualization
