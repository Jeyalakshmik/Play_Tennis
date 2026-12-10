# Play_Tennis
Built a machine learning model using Decision Tree, KNN, and Random Forest classifiers to predict tennis-play feasibility based on weather conditions, seasonal factors, and player availability.

 Play Tennis Prediction System
📌 Project Overview

Traditional tennis-playing decisions often depend on manual weather checks and player availability. Unfavourable weather conditions such as high humidity, rainfall, extreme temperatures, and seasonal variations can significantly affect outdoor tennis matches.

This project develops a Machine Learning-based prediction system that determines whether a tennis match can be played based on weather conditions, seasonal factors, and player availability. The model analyzes historical data and predicts the outcome as Play or No Play.

Objectives
Predict whether tennis can be played under given conditions.
Analyze the impact of weather on outdoor sports.
Compare multiple Machine Learning classification algorithms.
Identify the most accurate prediction model.
 Features Used

The model uses the following input features:

Temperature
Humidity
Rainfall
Wind Speed
Season
Player Availability
Target Variable
Play Tennis
Yes
No
Machine Learning Algorithms

The following classification models were implemented and compared:

1. Decision Tree Classifier
Creates decision rules based on feature values.
Easy to interpret and visualize.
2. K-Nearest Neighbors (KNN)
Classifies new instances based on the nearest neighbors.
Simple and effective for small datasets.
3. Random Forest Classifier
Ensemble learning method using multiple decision trees.
Provides improved accuracy and reduces overfitting.
🛠️ Technologies Used
Python
Google Colab
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
📈 Machine Learning Workflow
Data Collection
Data Preprocessing
Exploratory Data Analysis (EDA)
Feature Encoding
Train-Test Split
Model Training
Model Evaluation
Prediction and Comparison
📉 Evaluation Metrics

The models were evaluated using:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix
ROC-AUC Score
✅ Sample Prediction
Input
Temperature: 28°C
Humidity: 65%
Rainfall: No
Wind Speed: Low
Season: Summer
Player Availability: Yes
Output
Play Tennis: Yes
📂 Project Structure
Play-Tennis-Prediction/
│
├── Play_Tennis_Prediction.ipynb
├── Dataset.csv
├── README.md
├── requirements.txt
├── images/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── model_comparison.png
│
└── models/
    └── trained_model.pkl
 Future Enhancements
Mobile application deployment
Tournament scheduling support
Advanced weather forecasting integration
Player performance analysis

📋 Results

The developed models successfully predicted whether tennis could be played based on weather and availability factors. Among the evaluated models, Random Forest Classifier achieved the best overall performance due to its ability to handle feature interactions and reduce overfitting.


📚 Conclusion

This project demonstrates how Machine Learning can assist in sports planning and decision-making. By analyzing weather conditions, seasonal factors, and player availability, the system provides accurate predictions that help players and organizers make informed decisions regarding tennis matches.

