# 📊 Derivable Judgement: A Statistical Decision-Making Model

## 📌 Project Overview

This project demonstrates the application of **Inferential Statistics** to analyze health-related data and derive meaningful judgments using statistical testing techniques.

The objective is to identify significant factors affecting disease occurrence by analyzing relationships between demographic, lifestyle, and health variables.

---

## 🎯 Objectives

- Apply inferential statistical techniques on real-world style healthcare data.
- Formulate and test statistical hypotheses.
- Calculate confidence intervals and critical values.
- Perform hypothesis testing using:
  - T-Test
  - Chi-Square Test
  - ANOVA
- Analyze covariance and correlation.
- Visualize data using charts and graphs.
- Interpret results and derive conclusions.

---

## 📂 Dataset Information

The dataset contains **200 health records** with the following fields:

| Column | Description |
|----------|------------|
| record_id | Unique identifier |
| age_group | Age category |
| age | Age of individual |
| weight | Weight in kg |
| gender | Gender |
| region | Geographic region |
| smoking_status | Smoking habit |
| exercise_frequency | Exercise frequency |
| bmi | Body Mass Index |
| blood_pressure | Blood Pressure |
| diabetes | Diabetes diagnosis |
| hypertension | Hypertension diagnosis |
| cholesterol_level | Cholesterol level |
| glucose_level | Glucose level |
| visit_date | Health check-up date |

---

## 🧪 Hypotheses

### Hypothesis 1

**H₀:** Smoking has no effect on Diabetes prevalence.

**H₁:** Smoking affects Diabetes prevalence.

---

### Hypothesis 2

**H₀:** Exercise frequency has no effect on Hypertension prevalence.

**H₁:** Exercise frequency affects Hypertension prevalence.

---

## 📈 Statistical Techniques Used

### 1. Confidence Interval

Used to estimate the range within which the true population mean is expected to lie.

---

### 2. T-Test

Used to compare sample mean age with a population mean.

---

### 3. Chi-Square Test

Used to determine whether smoking status and diabetes are statistically associated.

---

### 4. ANOVA

Used to compare mean ages across different age groups.

---

### 5. Covariance & Correlation

Used to analyze relationships between continuous variables such as Age and BMI.

---

## 📊 Visualizations

The project includes:

- Age Distribution Histogram
- Smoking Status Bar Chart
- Diabetes Distribution Chart
- Age vs BMI Scatter Plot

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

---

## 📁 Project Structure

Derivable-Judgement-Project/
│
├── HealthDataset.csv
├── Derivable_Judgement_Project.ipynb
├── README.md
│
├── charts/
│ ├── age_distribution.png
│ ├── smoking_status.png
│ ├── diabetes_distribution.png
│ └── age_vs_bmi.png
│
└── report/
└── Final_Report.pdf