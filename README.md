🚀 IBM Data Science Capstone Project
SpaceX Falcon 9 Landing Prediction & Launch Analytics

A complete end-to-end Data Science project focused on predicting the successful landing of SpaceX Falcon 9 boosters using Machine Learning, Data Analytics, SQL, Interactive Dashboards, and Geospatial Visualization.

📌 Project Overview

SpaceX revolutionized the aerospace industry by introducing reusable rockets.
The ability to successfully recover the Falcon 9 first-stage booster dramatically reduces launch costs and increases operational efficiency.

This project analyzes historical Falcon 9 launch data to:

Predict landing success of Falcon 9 boosters
Identify factors affecting successful recovery
Analyze launch trends using SQL & visualization
Build interactive dashboards and geospatial maps
Compare multiple Machine Learning models
🎯 Business Problem

A Falcon 9 launch costs significantly less than traditional rocket launches because SpaceX reuses its first-stage boosters.

Predicting whether the booster will successfully land can help:

Estimate mission costs
Analyze launch reliability
Understand operational patterns
Improve decision-making in commercial aerospace operations
🧠 Project Objectives

✔ Collect real-world SpaceX launch data
✔ Perform data cleaning & preprocessing
✔ Conduct Exploratory Data Analysis (EDA)
✔ Build interactive visual dashboards
✔ Create geospatial launch maps using Folium
✔ Train Machine Learning classification models
✔ Predict Falcon 9 landing outcomes with high accuracy

📂 Project Structure
IBM-DS-PROJECT/
│
├── data/
├── notebooks/
├── images/
├── dashboard/
├── presentation/
├── README.md
│
├── spacex_api_data_collection.ipynb
├── web_scraping_spacex.ipynb
├── data_wrangling.ipynb
├── eda_visualization.ipynb
├── eda_sql.ipynb
├── folium_launch_map.ipynb
├── plotly_dash_dashboard.py
├── predictive_analysis_ml.ipynb
│
└── requirements.txt
🛠️ Technologies Used
📊 Data Analysis & Processing
Python
Pandas
NumPy
📈 Data Visualization
Matplotlib
Seaborn
Plotly
Folium
🗄️ Database & Querying
SQL
SQLite
🤖 Machine Learning
Scikit-learn
Logistic Regression
Support Vector Machine (SVM)
K-Nearest Neighbors (KNN)
Decision Tree Classifier
🌐 Web/Data Collection
SpaceX REST API
BeautifulSoup
Requests
📥 Data Collection
1️⃣ SpaceX REST API

Historical Falcon 9 launch data was collected using the official SpaceX API.

Extracted Features:
Flight Number
Booster Version
Payload Mass
Orbit Type
Launch Site
Landing Outcome
Mission Details
2️⃣ Web Scraping

Additional launch records and mission details were scraped from Wikipedia using BeautifulSoup.

Purpose:
Validate API records
Enrich historical launch information
Improve dataset completeness
🧹 Data Wrangling & Preprocessing

The raw data underwent extensive preprocessing before analysis and modeling.

Key Steps:
Removed missing/null values
Filtered only Falcon 9 launches
Created binary target variable (Class)
Applied One-Hot Encoding
Standardized numerical features
Feature engineering for ML readiness
📊 Exploratory Data Analysis (EDA)

EDA was performed using both visualization techniques and SQL analysis.

Key Insights
🚀 Launch Site Performance
KSC LC-39A achieved the highest success rate (~76.9%)
📈 Success Rate Trend
Landing success improved significantly from 2013 → 2020
📦 Payload Analysis
Payloads between 2000kg – 5000kg showed the highest success frequency
🌍 Orbit Analysis
Certain orbit types achieved near-perfect landing success rates
🔁 Booster Evolution
Falcon 9 Block 5 boosters dominated high-payload successful missions
🗺️ Geospatial Analysis with Folium

Interactive maps were built to analyze launch site geography and infrastructure proximity.

Features

✔ Launch site markers
✔ Success/Failure color coding
✔ Coastline proximity analysis
✔ Highway & railway distance mapping
✔ Interactive zoom & clustering

📈 Interactive Dashboard

A dynamic dashboard was developed using Plotly Dash.

Dashboard Features
Launch site filtering
Payload range selection
Interactive scatter plots
Pie charts for success distribution
Real-time updates via callbacks
🤖 Machine Learning Models

Four classification algorithms were trained and evaluated.

Model	Accuracy
Logistic Regression	83.33%
SVM	83.33%
KNN	83.33%
Decision Tree	88.89%
🏆 Best Performing Model
🌟 Decision Tree Classifier
Performance:
Test Accuracy: 88.89%
Best cross-validation performance
Strong prediction capability for landing success
Why It Performed Best:
Captured nonlinear patterns effectively
Handled categorical interactions well
Performed strongly on engineered launch features
📌 Major Findings

✅ Launch success increases with flight experience
✅ Payload mass strongly influences landing outcomes
✅ KSC LC-39A is the most reliable launch site
✅ Block 5 boosters dominate high-success missions
✅ SpaceX's reusability improved dramatically over time

📸 Project Screenshots
Dashboard Preview

Add dashboard screenshots here

Folium Launch Map

Add map screenshots here

ML Results & Confusion Matrix

Add model result screenshots here

🚀 Future Improvements
Deploy ML model using Streamlit/Flask
Add real-time SpaceX API integration
Implement deep learning models
Perform time-series launch forecasting
Build cloud deployment pipeline
▶️ How to Run the Project
Clone Repository
git clone https://github.com/your-username/IBM-DS-PROJECT.git
Navigate to Project Folder
cd IBM-DS-PROJECT
Install Dependencies
pip install -r requirements.txt
Run Jupyter Notebook
jupyter notebook
Run Dashboard
python plotly_dash_dashboard.py
📚 Learning Outcomes

Through this project, I gained hands-on experience in:

Real-world Data Science workflow
Data preprocessing & feature engineering
SQL analysis
Dashboard development
Geospatial analytics
Machine Learning model development
Hyperparameter tuning
Data storytelling & visualization
👩‍💻 Author
Vaishvi Chaudhari

Data Science | Machine Learning | Analytics Enthusiast

Passionate about solving real-world problems using AI & Data
Interested in Machine Learning, Visualization, and Predictive Analytics
⭐ Acknowledgements
IBM Data Science Professional Certificate
SpaceX REST API
Wikipedia
Scikit-learn Documentation
Plotly & Folium Libraries
📜 License

This project is open-source and available under the MIT License.

🌌 Final Note

This project demonstrates a complete real-world Data Science pipeline - from raw data collection to predictive modeling and interactive analytics - using one of the most innovative aerospace datasets available today.
