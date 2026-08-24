# 💰 Age & Income (Salary) Predictor

An interactive end-to-end Machine Learning web application built to estimate an individual's **Salary / Income** based on demographic and professional inputs such as **Age**, **Years of Experience**, and job attributes.

---

## 📌 Project Overview

Understanding salary distribution and wage factors is crucial for HR analytics, compensation planning, and job seekers. This project leverages a supervised machine learning regression model to learn historical compensation patterns and deliver instant salary estimates through a clean user interface.

---

## 📥 Model Input (What You Enter)

| Input Variable | Data Type | Description | Unit / Range |
| :--- | :--- | :--- | :--- |
| **Age** | Continuous | Age of the individual | Years (e.g., 18 – 65) |
| **Years of Experience** | Continuous | Total professional work experience | Years (e.g., 0 – 40) |
| **Education Level** | Categorical | Highest completed qualification | High School, Bachelor's, Master's, PhD |
| **Job Title / Designation** | Categorical | Current or targeted job position | E.g., Software Engineer, Analyst, Manager |

---

## 📤 Model Output (What You Get)

- **Predicted Income / Salary:** The estimated numeric earnings for the individual based on inputs (e.g., `$85,000 / year` or `₹9,20,000 / year`).
- **Real-Time Prediction Feedback:** Instant visual rendering of results on the web interface.

---

## 🧠 How the Model Predicts Salary

1. **Preprocessing & Encoding:** Categorical variables (e.g., Education Level, Job Role) are mapped to numeric values using One-Hot Encoding or Label Encoding.
2. **Mathematical Mapping:** Algorithms like **Multiple Linear Regression**, **Decision Trees**, or **Random Forest** compute specific feature weights ($\beta$) to establish relationships:
   $$\text{Salary} = \beta_0 + \beta_1(\text{Age}) + \beta_2(\text{Experience}) + \dots + \epsilon$$
3. **Inference Pipeline:** Inputs submitted via the web app are passed into the pre-trained serialized model (`model.pkl`), which executes the mathematical formula to compute the expected output.

---

## 🌐 App Features

- **User-Friendly Interface:** Intuitive form sliders and selection dropdowns for data entry.
- **Instant Processing:** Real-time inference output upon form submission.
- **Input Validation:** Error prevention logic to enforce logical constraints (e.g., experience cannot exceed total age).
- **Responsive Layout:** Optimized display across desktop and mobile screens.

---

## 🛠️ Technologies Used

- **Programming Language:** Python 3.x
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning Engine:** `scikit-learn`
- **Serialization:** `pickle` / `joblib` (`model.pkl`)
- **Web App Framework:** Streamlit

---

## 📁 Project Structure

```text
├── Data/
│   └── Salary_Data.csv                      # Historical age, experience, and salary dataset
├── Notebooks/
│   └── Salary_Prediction_Training.ipynb     # Model building, EDA, and preprocessing notebook
├── app.py                                   # Streamlit frontend web application script
├── model.pkl                                # Serialized trained Machine Learning model
└── requirements.txt                         # Required Python libraries and dependencies
