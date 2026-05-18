# **House Price Prediction using XGBoost**



A machine learning project to predict house prices based on various features such as area, number of bedrooms, bathrooms, furnishing status, and amenities.





##### **Project Overview**



This project implements a **regression model** using **XGBoost** to predict residential property prices. 

The model is trained on a dataset containing 13 features including both numerical and categorical variables.



&#x20; **Key Highlights:**

\- Data preprocessing with Label Encoding

\- Feature selection using correlation analysis

\- XGBoost Regressor with hyperparameter tuning

\- Model evaluation using R² Score and MAPE

\- Model serialization for deployment





##### **Technologies Used**



\- **Language**: Python 3

\- **Data Handling**: Pandas, NumPy

\- **Visualization**: Matplotlib, Seaborn

\- **Machine Learning**: XGBoost, Scikit-learn

\- **Model Saving**: Joblib





##### **Dataset**



\- **Dataset Name**: `Housing.csv`

\- **Rows**: 545

\- **Columns**: 13 (12 features + 1 target)

\- **Target Variable**: `price` (House Price)





##### **Project Structure**



House-Price-Prediction/

├── Housing.csv

├── PROJECT\_4.ipynb         

├── model\_jb                 

├── requirements.txt

├── README.md

└── predict.py           



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



##### **Future Improvements**



\-Implement Scikit-learn Pipeline

\-Hyperparameter tuning using Optuna

\-Target transformation (log(price))

\-SHAP explainability

\-Web app deployment (Streamlit / FastAPI)

\-Better categorical encoding strategy    

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





##### 

##### **----------------------------------------**

##### **Make Predictions when model is saved**





**import joblib**

**import pandas as pd**



**# Load the trained model**

**model = joblib.load('model\_jb')**



**# Example prediction**

**new\_data = pd.DataFrame({**

&#x20;   **'area': \[7420],**

&#x20;   **'bedrooms': \[4],**

&#x20;   **'bathrooms': \[2],**

&#x20;   **'stories': \[3],**

&#x20;   **'mainroad': \[1],**

&#x20;   **'guestroom': \[0],**

&#x20;   **'basement': \[0],**

&#x20;   **'hotwaterheating': \[0],**

&#x20;   **'airconditioning': \[1],**

&#x20;   **'parking': \[2],**

&#x20;   **'prefarea': \[1],**

&#x20;   **'furnishingstatus': \[0]**

**})**



**prediction = model.predict(new\_data)**

**print(f"Predicted House Price: ₹{prediction\[0]:,.2f}")**



**-----------------------------------------------------------------**







