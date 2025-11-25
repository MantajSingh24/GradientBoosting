# Gradient Boosting Regression with XGBoost

> This project demonstrates how **Gradient Boosting** works using **XGBoost**, one of the most powerful supervised machine learning algorithms for structured data.
>
> The notebook walks through the full workflow of building, training, and evaluating a regression model, showing how the model improves with each boosting round.

---

## 📌 Project Overview

> In this project, I:
>
> * Generated a **synthetic regression dataset**
> * Trained an **XGBoost regression model**
> * Evaluated performance using:
>     * Mean Squared Error (**MSE**)
>     * **R² Score**
> * Visualized:
>     * Actual vs. predicted values after **each boosting round**
>     * How **error decreases** as boosting rounds increase
> * **Logged results** for each boosting iteration (1–10 rounds).
>
> This makes the project a simple but clear demonstration of how boosting gradually improves predictive power.

---

## 🔧 Tech Stack & Libraries

> * **Python 3**
> * **NumPy**
> * **Pandas**
> * **Scikit-Learn**
> * **XGBoost**
> * **Matplotlib**

---

## 📊 What the Model Does

> **Gradient Boosting** builds trees sequentially, where each new tree tries to fix the **errors (residuals)** of the previous one. 
>
> This project shows:
>
> * How predictions **evolve** after each boosting round
> * How residuals **shrink**
> * How metrics **improve** (higher R², lower MSE)
> * Clear scatter plots comparing predicted vs actual values
> * A learning-curve-style trend of model performance over iterations
>
> Great for understanding how boosting works internally.

---

## 📈 Results Summary

> * With each boosting round, the model becomes **more accurate**.
> * **MSE decreases** across rounds.
> * **R² score improves**, showing stronger correlation between predicted and actual values.
> * Visual plots clearly show how **boosting helps fix earlier errors**.

---

## 📁 Repository Contents

> * **`Gradient_Boosting.ipynb`** — main notebook
> * Scripts for:
>     * dataset generation
>     * XGBoost model training
