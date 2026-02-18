# Sales Prediction

This notebook demonstrates an implementation of **Linear Regression from scratch using Gradient Descent** to predict sales based on spending data.

The focus is on understanding the mathematical foundation of regression and manually implementing the optimization process without using external machine learning libraries such as scikit-learn.

---

## Notebook Overview

The objective of this notebook is to estimate sales values based on spending data using a manually implemented linear regression model.

Unlike library-based implementations, this notebook includes:

* Custom Mean Squared Error (MSE) loss function
* Manual gradient computation
* Parameter updates using Gradient Descent
* Iterative training over multiple epochs
* Prediction function for new inputs

The purpose is to clearly understand how Linear Regression works internally.

---

## Dataset

The notebook uses a CSV dataset (`sales.csv`) containing:

* `spendings` — Input feature
* `sales` — Target variable

The dataset is structured for supervised regression modeling.

---

## Mathematical Foundation

The model follows the mathematical formulation of Linear Regression:

**Hypothesis Function**

ŷ = wX + b

Where:

* w → Weight (slope)
* b → Bias (intercept)
* X → Input spending
* ŷ → Predicted sales

Model parameters are optimized by minimizing Mean Squared Error using:

* Learning rate (alpha)
* Predefined number of epochs

---

## Workflow

1. Import required libraries
2. Load dataset
3. Separate feature (`spendings`) and target (`sales`)
4. Initialize model parameters (w, b)
5. Define loss function
6. Implement Gradient Descent
7. Train the model over defined epochs
8. Predict sales for new spending input

---

## Technologies Used

* Python
* NumPy
* Pandas

---

## Training Credit

This notebook was completed as part of the Machine Learning training conducted by Codinza.

**Learning Outcome**

* Developed a strong understanding of Linear Regression mathematics
* Implemented Gradient Descent manually
* Learned how model parameters are optimized step-by-step
* Strengthened foundational knowledge of supervised learning

---

## Author

Kavya Garlapati || Developer || [LinkedIn ↗](https://www.linkedin.com/in/kavya-garlapati/)
