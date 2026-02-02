# 🎓 Student Placement Salary Prediction (Regression-Based ML)

This project predicts the **expected salary package (LPA)** for a student **only if the student is placed**.
If the student is **not placed**, the predicted salary is **0**.

The solution is built using **pure regression models** and follows real-world business logic.

 Problem Statement

- Predict salary **only when placement_status = 1 (Placed)**
- If placement_status = 0 (Not Placed), salary prediction should not happen
- Entire solution uses **regression models only**

 Dataset Description

| Column Name | Description |
|------------|-------------|
| Student_ID | Unique student identifier |
| placement_status | Placement result (1 = Placed, 0 = Not Placed) |
| salary_lpa | Salary in Lakhs Per Annum |

---

 ML Models Used (Regression Only)

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbors Regressor

---

 Tech Stack

- Python
- Pandas
- NumPy
- matplotlib
- seaborn




Model Evaluation Metrics

Since this is a **regression problem**, the following metrics are used:

- R² Score
- Mean Absolute Error (MAE)

> ⚠️ Accuracy score and confusion matrix are not used as they are meant for classification problems.

---

## 🔑 Business Logic

```text
If placement_status == 1:
    Predict salary using regression model
Else:
    Salary = 0
