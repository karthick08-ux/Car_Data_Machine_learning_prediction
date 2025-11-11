This project is a car price prediction model using linear regression.

Here's a breakdown of the steps performed in the notebook:

1.Data Loading and initial exploration: The car data.csv dataset was loaded into a pandas DataFrame, and initial information about the dataset, including column types and null values, was checked.
2.Categorical Data Analysis: The unique values in the 'Seller_Type', 'Fuel_Type', and 'Transmission' columns were inspected to understand the distribution of categorical data.
3.Data Encoding: Categorical features ('Fuel_Type', 'Seller_Type', and 'Transmission') were encoded into numerical representations to be used in the model.
4.Data Splitting: The dataset was split into input features (X) and the target variable (Y), and then further divided into training and testing sets.
5.Model Training: A Linear Regression model was initialized and trained using the training data.
6.Model Evaluation: The model's performance was evaluated using the R-squared score on both the training and testing data.
7.Predictive System: A predictive system was built to predict the selling price of a car based on new input data.
The model achieved an R-squared score of approximately 0.87 on the training data and 0.93 on the testing data, indicating a good fit and generalization ability.

