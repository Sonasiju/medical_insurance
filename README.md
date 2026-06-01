# Medical Insurance Cost Prediction

## Project Overview
This project uses Machine Learning to predict medical insurance charges based on factors such as age, gender, BMI, number of children, smoking habits, and region.

The goal is to analyze how these features affect insurance costs and build a predictive model using Linear Regression.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Dataset Features

| Feature | Description |
|----------|-------------|
| age | Age of the insured person |
| sex | Gender (Male/Female) |
| bmi | Body Mass Index |
| children | Number of dependent children |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance charges (Target Variable) |

---

## Project Workflow

### 1. Data Collection
- Loaded the insurance dataset using Pandas.

### 2. Data Understanding
- Checked dataset shape
- Inspected data types
- Generated descriptive statistics
- Identified missing values and duplicates

### 3. Data Cleaning
- Removed duplicate records
- Verified dataset quality

### 4. Exploratory Data Analysis (EDA)
- Distribution plots for all features
- Age vs Charges analysis
- BMI vs Charges analysis
- Smoker vs Charges analysis
- Pairplot visualization
- Correlation Heatmap

### 5. Data Preprocessing
- Encoded categorical variables using Label Encoding:
  - Sex
  - Smoker
  - Region

### 6. Model Building
- Split data into training and testing sets
- Trained a Linear Regression model

### 7. Model Evaluation
The model was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 8. Visualization
- Actual vs Predicted Charges
- Linear Regression Trend Lines
- Correlation Heatmap
- Feature Distribution Graphs

---

## Business Insights

- Smokers tend to have significantly higher medical insurance charges.
- Age has a positive relationship with insurance costs.
- Higher BMI can contribute to increased medical expenses.
- Linear Regression provides a reasonable estimate of insurance charges.

---

## Results

The model successfully predicts insurance charges based on customer attributes and demonstrates how machine learning can assist insurance companies in estimating healthcare costs.

---

## Project Structure

Medical-Insurance-Prediction/
│
├── medical_insurance.ipynb
├── insurance.csv
├── README.md
│
└── outputs/
├── distribution_plots
├── correlation_heatmap
├── actual_vs_predicted

## How to Run

1. Clone the repository
git clone https://github.com/your-username/Medical-Insurance-Prediction.git

2. Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn

3. Open Jupyter Notebook
jupyter notebook

5. Run:
medical_insurance.ipynbInstall required libraries
