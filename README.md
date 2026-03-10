# Housing Price Prediction

Predicts Boston house prices using Multiple Linear Regression with Python and Scikit-learn. The model uses rooms, population status, and pupil-teacher ratio to forecast median home values. Includes data preprocessing, model evaluation (R2, RMSE metrics), and Matplotlib visualizations of actual vs predicted prices to assess model accuracy.

📊 Dataset
The dataset is loaded directly from a raw CSV file and represents housing data from Boston suburbs. 

**Selected Features (X):**
* `rm`: Average number of rooms per dwelling.
* `lstat`: Percentage of lower status of the population.
* `ptratio`: Pupil-teacher ratio by town.

**Target Variable (y):**
* `medv`: Median value of owner-occupied homes (in $1000s).

🛠️ Prerequisites
To run this project, you will need Python installed on your machine along with the following libraries:
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn`

You can install these dependencies using pip:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn


🚀 How to Run
* Clone this repository to your local machine.
* Ensure you have the required libraries installed.
* Run the Python script:

#Bash
python your_script_name.py

📈 Project Workflow
* Data Loading: Imports the dataset using pandas.
* Data Inspection: Checks for missing values using isnull().sum().
* Data Splitting: Divides the dataset into training (80%) and testing (20%) sets using train_test_split.
* Model Training: Fits a LinearRegression model to the training data.
* Evaluation: Calculates R² Score, Mean Squared Error (MSE), and Root Mean Squared Error (RMSE) to evaluate the model's performance.
* Visualization: Plots a scatter graph comparing Actual vs. Predicted home values.

📉 Results Interpretation
* When you run the script, the console will output three metrics:
* R2 Score: Explains how much variance in the housing prices is explained by our chosen features.
* MSE & RMSE: Quantifies the average error in our predictions.

