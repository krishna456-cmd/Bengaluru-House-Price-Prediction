# Bengaluru House Price Prediction

## Project Overview
This project predicts house prices in Bengaluru using Machine Learning regression algorithms.

The dataset contains property details such as location, total square feet, BHK, bathrooms, and area type.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Data Preprocessing
7. Model Training
8. Model Evaluation
9. Model Improvement
10. House Price Prediction

## Machine Learning Algorithms
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## Initial Model Evaluation
Gradient Boosting achieved the following initial results:

- MAE: 34.59
- RMSE: 81.01
- R² Score: 0.6753

## Sample Prediction
For a 2 BHK house with 1,200 sqft in Whitefield, the model predicted approximately ₹64.18 lakhs.

## Final Model Evaluation

The Gradient Boosting Regressor was tuned using GridSearchCV with 5-fold cross-validation.

**Best Hyperparameters:**
- n_estimators: 200
- learning_rate: 0.05
- max_depth: 4

**Final Test Results:**
- MAE: 33.44
- RMSE: 79.20
- R² Score: 0.6896

The final model explains approximately 69% of the variation in house prices on the test dataset.

## Sample Prediction

For a 2 BHK house with 1,200 sqft in Whitefield, the tuned model predicted approximately **₹63.20 lakhs**.

## Project Structure
The project contains separate folders for datasets, notebooks, source code, trained models, reports, and the application.

## How to Run
1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open the notebooks using Jupyter Notebook.
4. Run the notebooks in sequence.

## Project Objective
To understand and implement an end-to-end Machine Learning regression workflow for house price prediction.