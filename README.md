# Linear-Regression-From-Scratch
The repository is used for learning linear regression from scratch without using ML frameworks such as Scikit-Learn.

# Linear Regression from Scratch Using NumPy

## Project Overview

This project implements simple linear regression from scratch using Python and NumPy to predict salaries based on years of work experience.

The main objective is to understand how linear regression works mathematically, including the cost function, gradient calculation, gradient descent, and model evaluation, without using prebuilt machine learning algorithms.

## Dataset

**Source:** [Salary Dataset – Kaggle](https://www.kaggle.com/datasets/abhishek14398/salary-dataset-simple-linear-regression)

The dataset contains 30 observations and uses two main features:

- **YearsExperience:** Number of years of work experience (input).
- **Salary:** Corresponding salary (target).

The dataset is divided into 80% training data and 20% testing data.

## Technologies Used

- **Python:** Model implementation and analysis.
- **NumPy:** Mathematical operations and gradient descent.
- **Pandas:** Data loading, cleaning, and manipulation.
- **Matplotlib:** Data visualisation and model evaluation.
- **Jupyter Notebook:** Development and documentation.

## Implementation

The project follows these steps:

1. **Data Preprocessing:** Check for missing values, invalid negative values, and duplicates.
2. **Data Splitting:** Divide the dataset into training and testing sets.
3. **Feature Scaling:** Scale the training target values to support gradient descent.
4. **Model Implementation:** Implement the cost function and calculate gradients for the model parameters.
5. **Gradient Descent:** Update the model parameters over 1,000 iterations to reduce prediction error.
6. **Model Evaluation:** Evaluate predictions using MAE, RMSE, R², and residual analysis.

## Model Performance

The model was evaluated on the test dataset, producing the following results:

| Metric | Result |
|---|---:|
| R² Score | 0.9094 |
| Mean Absolute Error (MAE) | 6,669.42 |
| Root Mean Squared Error (RMSE) | 7,662.09 |

The model explains approximately 91% of the variation in salaries in the test set.

## Visualisations

The notebook includes:

- **Experience vs Salary:** Shows the relationship between work experience and salary.
- **Cost Function Plot:** Shows how training loss changes during gradient descent.
- **Regression Line:** Compares actual salary values with the model's predictions.
- **Residual Plot:** Shows the differences between predicted and actual salaries.

## Conclusion

The linear regression model was successfully implemented from scratch using NumPy to predict salaries based on years of experience. It achieved an R² score of 0.9094, MAE of 6,669.42, and RMSE of 7,662.09 on the test dataset, showing a good fit with some prediction errors. However, the small dataset and use of only one input feature limit its reliability for real-world predictions.

## Limitations and Future Improvements

- The dataset contains only 30 observations, so the test results may vary with different data splits.
- The model considers only years of experience, while actual salaries depend on several factors.
- Cross-validation could provide a more reliable performance estimate.
- The model could be extended to multivariate linear regression using additional features.
- A Streamlit interface could make predictions and results easier to explore.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   `pip install numpy pandas matplotlib notebook`

3. Place `Salary_dataset.csv` in the same folder as the notebook.
4. Open `Linear_Regression_Implementation.ipynb` in Jupyter Notebook.
5. Run the cells in order to train and evaluate the model.
