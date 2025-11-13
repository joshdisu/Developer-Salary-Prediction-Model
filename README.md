# Developer Salary Prediction Model

## Project Overview
This project aims to predict developer salaries based on a comprehensive developer survey dataset. Using demographic information, technical skills, experience, and job-related attributes, the model estimates annual compensation. The workflow includes extensive data cleaning, feature engineering, exploratory data analysis, and regression modeling using Python libraries such as Pandas, scikit-learn, and LightGBM.

## Features
- Data preprocessing with handling of missing values and outliers.
- Feature engineering for categorical (ordinal and one-hot encoding) and numeric variables.
- Creation of binary skill indicators from multi-select technology fields.
- Multicollinearity diagnosis and feature selection to improve model robustness.
- Model training and evaluation using train/test split with linear regression and LightGBM regressors.
- Visualizations of feature correlations, residual plots, and distribution of salary.

## Data
The dataset is sourced from a large-scale developer survey dataset https://www.kaggle.com/datasets/stackoverflow/stack-overflow-2023-developers-survey. It contains over 48,000 responses and 30+ columns related to demographics, skills, job roles, and compensation.

## Installation
Clone the repository and setup the environment:

git clone https://github.com/joshdisu/Developer-Salary-Prediction-Model.git
cd Developer-Salary-Prediction-Model
pip install -r requirements.txt

## Usage
Run the main notebook or script to replicate the analysis and model training:

Tech salaries ml.ipynb


## Results
- Achieved test R² scores around 0.63 indicating that the model explains 63% of salary variation.
- Mean Absolute Error around $24,000 representing typical prediction error margin.
- Key predictors include age, company size, experience, and specific technology skills like Terraform, AWS, and Kubernetes.

## Future Work
- Implement hyperparameter tuning and more advanced ensemble models.
- Explore embeddings or hashing for high-cardinality categorical data like rarely used tools.
- Extend with time-based or recent skill acquisition features.

## License
This project is licensed under the MIT License.

Feel free to customize and extend this template to suit your project needs.




