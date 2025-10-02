# Cardiovascular Disease Risk Prediction & Reporting

## Project Overview

This project is a comprehensive job simulation focused on predictive analytics in the healthcare sector. Using a large Electronic Health Record (EHR) dataset, this project develops a machine learning model to predict patients at high risk of cardiovascular disease. The project encompasses the full data analytics lifecycle: from data cleaning and exploratory data analysis to predictive modeling, patient segmentation, and final reporting in an interactive Power BI dashboard.

The primary goal was to provide a partner hospital with actionable insights to facilitate proactive patient intervention and improve health outcomes.

---

## Key Achievements & Findings

* **Predictive Modeling**: Developed a Decision Tree classifier to predict patient risk. A key challenge was a significant class imbalance (only 8.1% of patients had heart disease), which was successfully addressed by tuning the model with a `class_weight='balanced'` parameter to improve its ability to identify at-risk individuals.
* **Feature Importance**: The model identified that **BMI, weight, and diet-related factors (fruit/vegetable consumption)** are the most significant predictors of cardiovascular disease.
* **High-Risk Patient Segmentation**: Using data analysis techniques, we identified a high-risk patient segment (e.g., older, high BMI, and reporting poor/fair health). This segment has a **30.3% prevalence of heart disease**, over 3.5 times higher than the general patient population.
* **Interactive Dashboard**: Created a comprehensive Power BI dashboard to allow hospital stakeholders to visually explore patient demographics, key risk factors, and the high-risk segment analysis.

---

## Technologies & Tools Used

* **Data Analysis & Modeling**: Python (Pandas, Scikit-learn, Seaborn, Matplotlib)
* **Data Visualization & Dashboarding**: Power BI
* **Development Environment**: Google Colab

---

## Repository Contents

This repository contains the main deliverables of the project:

1.  **Final Project Report (`Healthcare Data – Disease Risk Prediction.docx`)**: A comprehensive document detailing the project's objectives, methodology, key findings, and strategic recommendations for the partner hospital.
2.  **Jupyter Notebook (`.ipynb` file)**: The complete Python code for data cleaning, EDA, and model building.
3.  **Power BI File (`.pbix` file)**: The interactive dashboard for data exploration.
4.  **Dataset**: The cleaned CSV files (`full_patient_dataset.csv`, `high_risk_patient_segment.csv`) used for the analysis and dashboard.
