# Social Media and Productivity Analysis

**This project explores the relationship between social media usage, digital well-being, and productivity through statistical analysis, data visualization, and machine learning.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)](https://jupyter.org/)
[![Data Analysis](https://img.shields.io/badge/Domain-Data%20Analytics-green)](https://pandas.pydata.org/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-blue)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Project-Mini%20Project-purple)]()

**Author:** Lalit Kumer  
**Project:** Data Analytics Mini Project

---

## 1. Project Overview

This project applies data analytics concepts and techniques to the **Social Media vs Productivity dataset** to investigate the relationship between social media usage, digital habits, and productivity.

The analysis explores how daily social media usage and related factors such as notifications, screen time, sleep, stress, work habits, and digital well-being are associated with actual and perceived productivity.

The primary focus is on understanding social media usage patterns, examining productivity-related relationships, comparing actual and perceived productivity, applying statistical techniques, and developing predictive models using Python.

## 2. Dataset Description

**Dataset:** Social Media vs Productivity

**Source:** [Hugging Face – RON2105/Social_Media_vs_Productivity](https://huggingface.co/datasets/RON2105/Social_Media_vs_Productivity)

The dataset contains information about social media behaviour, demographics, work habits, productivity, and digital well-being.

The dataset page describes approximately **30,000 records and 19 fields**. The actual dimensions and available variables are verified during data loading and inspection.

### Major variables analysed

| **Category** | **Variables** |
|---|---|
| Demographics | Age, gender |
| Work Context | Job type, daily work hours |
| Social Media Behaviour | Daily social media usage, preferred platform |
| Digital Activity | Notifications, screen time before sleep |
| Productivity | Actual productivity, perceived productivity |
| Well-being | Stress level, sleep duration, burnout frequency |
| Work Habits | Breaks during work, weekly offline hours |
| Digital Well-being | Focus applications, digital-wellbeing settings |
| Other Factors | Coffee consumption, job satisfaction |

**Data note:** The analysis is observational and depends on the measurements and definitions provided in the dataset. Relationships identified in the analysis should not be interpreted as proof of causation.

## 3. Project Objectives

- Explore and understand social media usage patterns using Python.
- Perform data cleaning, preprocessing, and exploratory data analysis.
- Analyse descriptive statistics and distributions of productivity-related variables.
- Visualize social media usage and productivity patterns.
- Apply probability concepts and statistical distributions.
- Examine relationships between social media usage and productivity.
- Compare actual and perceived productivity.
- Analyse the relationship of sleep, stress, notifications, and work habits with productivity.
- Apply sampling techniques and the Central Limit Theorem.
- Perform hypothesis testing to investigate statistical relationships and differences.
- Build and evaluate regression models for productivity prediction.
- Interpret analytical results and communicate meaningful findings.

## 4. Labs and Analytical Topics Covered

The project covers foundational Python programming and major data analytics concepts through the following topics:

| **Section** | **Topics** |
|---|---|
| 1 | Python Programming and Data Handling |
| 2 | Numerical Computing with NumPy |
| 3 | Pandas, Data Loading, Cleaning and EDA |
| 4 | Data Visualization |
| 5 | Descriptive Statistics and Outlier Detection |
| 6 | Probability, Conditional Probability and Bayes' Theorem |
| 7 | Random Variables and Probability Distributions |
| 8 | Correlation and Covariance Analysis |
| 9 | Feature Engineering and Productivity Analysis |
| 10 | Simple and Multiple Linear Regression |
| 11 | Sampling Techniques and Central Limit Theorem |
| 12 | Statistical Inference and Hypothesis Testing |
| 13 | Perceived vs Actual Productivity Analysis |
| 14 | Predictive Modelling and Model Evaluation |
| 15 | Consolidated Results and Final Project Report |

## 5. Technologies and Libraries

| **Technology** | **Purpose** |
|---|---|
| Python | Main programming language |
| Google Colab / Jupyter Notebook | Notebook development and execution |
| NumPy | Numerical computing and array operations |
| Pandas | Data manipulation and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and heatmaps |
| SciPy | Probability distributions and statistical tests |
| Statsmodels | Statistical analysis and regression summaries |
| Scikit-learn | Machine learning and model evaluation |
| Hugging Face Datasets | Dataset access and loading |

## 6. Key Areas of Analysis

### 6.1 Social Media Usage Analysis

- Distribution of daily social media usage.
- Comparison of preferred social media platforms.
- Analysis of notification patterns.
- Screen time and digital activity.

### 6.2 Productivity Analysis

- Distribution of actual productivity scores.
- Distribution of perceived productivity scores.
- Comparison of actual and perceived productivity.
- Analysis of productivity across different usage groups.

### 6.3 Digital Well-being Analysis

- Relationship between sleep duration and productivity.
- Stress and burnout patterns.
- Screen time before sleep.
- Offline hours and digital-wellbeing practices.
- Use of focus applications.

### 6.4 Correlation and Statistical Analysis

- Correlation between social media usage and actual productivity.
- Relationships among sleep, stress, and productivity.
- Group comparisons across platforms and job types.
- Probability and distribution analysis.
- Sampling and Central Limit Theorem demonstrations.
- Hypothesis testing.

### 6.5 Regression and Predictive Modelling

- Simple linear regression.
- Multiple linear regression.
- Feature preprocessing.
- Training and testing datasets.
- Model performance comparison.
- Evaluation using MAE, RMSE, and R-squared.

## 7. Visualizations

The notebook includes visualizations to support the statistical analysis and interpretation, including:

- Histograms and distribution plots.
- Box plots for identifying outliers.
- Bar charts for categorical comparisons.
- Scatter plots with regression lines.
- Correlation heatmaps.
- Productivity comparison charts.
- Sampling distribution visualizations.
- Regression evaluation and diagnostic plots.

## 8. Repository Structure

```text
social-media-and-productivity-analysis/
│
├── README.md
├── Social_Media_vs_Productivity_Data_Analytics_Mini_Project.ipynb
├── requirements.txt
└── .gitignore
```

*Note: Update the notebook filename above if your uploaded notebook has a different name.*

## 9. How to Run the Project

The project can be executed using Google Colab or a local Jupyter Notebook environment.

### Option 1: Google Colab

1. Clone or download this repository.
2. Open the project notebook in Google Colab.
3. Run the setup cell to install the required libraries.
4. Execute the notebook cells sequentially.
5. The dataset is loaded from its Hugging Face source.
6. Review the generated tables, visualizations, statistical tests, and results.

**Google Colab:** [Open Google Colab](https://colab.research.google.com/)

### Option 2: Local Environment

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/social-media-and-productivity-analysis.git
```

Navigate to the project directory:

```bash
cd social-media-and-productivity-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

## 10. Limitations

- The study uses observational data and cannot establish causal relationships.
- Dataset representativeness and sampling methods may be uncertain.
- Missing values and measurement limitations may affect the findings.
- Productivity measurements depend on the definitions and scales provided in the dataset.
- Machine learning performance depends on the dataset, selected features, and evaluation method.
- Findings should be interpreted within the context of the available dataset.

## 11. Conclusion

This project demonstrates how Python programming, data preparation, statistical analysis, data visualization, and machine learning can be applied to investigate the relationship between social media usage and productivity.

By examining digital habits alongside factors such as sleep, stress, notifications, and work patterns, the analysis aims to identify meaningful associations and productivity-related patterns.

The project also demonstrates the application of foundational statistical concepts, hypothesis testing, sampling methods, and regression modelling in a practical data analytics study.

**Note:** Statistical associations do not necessarily imply causation. All findings should be interpreted in the context of the dataset and its limitations.

## 12. References

- **Dataset:** [Social Media vs Productivity – Hugging Face](https://huggingface.co/datasets/RON2105/Social_Media_vs_Productivity)
- **Python:** [Official Documentation](https://docs.python.org/3/)
- **NumPy:** [Documentation](https://numpy.org/doc/)
- **Pandas:** [Documentation](https://pandas.pydata.org/docs/)
- **Matplotlib:** [Documentation](https://matplotlib.org/stable/)
- **Seaborn:** [Documentation](https://seaborn.pydata.org/)
- **SciPy:** [Documentation](https://docs.scipy.org/doc/scipy/)
- **Statsmodels:** [Documentation](https://www.statsmodels.org/)
- **Scikit-learn:** [Documentation](https://scikit-learn.org/stable/)
- **Hugging Face Datasets:** [Documentation](https://huggingface.co/docs/datasets/)

---

**Developed by Lalit Kumer | Data Analytics Mini Project**

