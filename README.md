# Indian-gdp-regression
🇮🇳 India GDP Growth Rate Prediction using Machine Learning
📌 Project Overview

This project develops a Machine Learning Regression Pipeline to predict India's GDP Growth Rate using economic indicators. The notebook demonstrates a complete end-to-end workflow including data preprocessing, exploratory data analysis (EDA), feature selection, model training, evaluation, visualization, and model export.

The objective is to identify the economic factors that influence GDP growth and build an accurate regression model for future predictions.

🎯 Objectives
Load and explore the GDP dataset
Perform data cleaning and preprocessing
Conduct Exploratory Data Analysis (EDA)
Analyze feature correlations
Select important features
Apply feature engineering
Split and scale the dataset
Train multiple regression models
Compare model performance
Visualize prediction results
Save the best-performing model
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Joblib
📂 Project Structure
India GDP Regression/
│
├── India GDP Regression (3).ipynb
├── India_GDP_Dataset.csv
├── best_model.pkl
├── scaler.pkl
└── README.md
📊 Workflow
1. Import Required Libraries
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Joblib
2. Load Dataset
Read CSV dataset
Display dataset shape
View first few records
Inspect data types
3. Exploratory Data Analysis (EDA)

Performed:

Dataset information
Missing value analysis
Statistical summary
Target variable distribution
Feature distributions
Correlation heatmap
4. Feature Selection
Correlation analysis
Selection of relevant economic indicators
Removal of less informative features (if necessary)
5. Feature Engineering
Prepare input features
Separate target variable
Optimize dataset for regression
6. Data Preprocessing
Train-Test Split
Feature Scaling using StandardScaler
7. Model Training

Multiple regression algorithms are trained and compared to identify the best-performing model.

Typical evaluation metrics include:

MAE (Mean Absolute Error)
MSE (Mean Squared Error)
RMSE (Root Mean Squared Error)
R² Score
8. Model Evaluation

Performance is evaluated using:

Actual vs Predicted plots
Error comparison
Regression metrics
9. Model Saving

The best-performing model is saved for future use using Joblib.

Example:

joblib.dump(best_model, "best_model.pkl")
📈 Visualizations

The notebook includes professional visualizations such as:

GDP Growth Distribution
Feature Distribution Plots
Correlation Heatmap
Model Comparison
Actual vs Predicted Values
Regression Performance Charts
📦 Installation

Clone the repository:

git clone https://github.com/yourusername/India-GDP-Regression.git

Install dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn joblib

Run the notebook:

jupyter notebook
🚀 Future Improvements
Hyperparameter tuning using GridSearchCV
Cross-validation
Ensemble regression models
Feature importance analysis
Streamlit deployment
Real-time GDP prediction dashboard
📚 Learning Outcomes

This project demonstrates:

Regression Analysis
Data Cleaning
Exploratory Data Analysis
Feature Engineering
Feature Scaling
Model Training
Model Evaluation
Machine Learning Pipeline Development
Model Serialization
👨‍💻 Author

Shanu Xhanu

Machine Learning | Data Science | Python Developer

📄 License

This project is intended for educational and academic purposes. Feel free to use and modify it for learning and research.
