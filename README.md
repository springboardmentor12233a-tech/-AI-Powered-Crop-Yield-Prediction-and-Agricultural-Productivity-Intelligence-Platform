# 🌱 YieldSense AI
### AI-Powered Crop Yield Prediction and Agricultural Productivity Forecasting System

## 1. Project Overview

**YieldSense AI** is a web-based agricultural intelligence platform designed to help farmers estimate crop yield and make better farming decisions using historical agricultural data, machine learning, weather information, and soil-related insights.

The system predicts expected crop yield based on agricultural parameters and provides additional insights through weather analysis, soil analysis, and AI-generated recommendations.

The main objective is to convert agricultural data into useful information that helps farmers understand expected productivity and plan their farming activities.

## 2. Problem Statement

Farmers face uncertainty when estimating crop yield because agricultural productivity is influenced by several factors, including:

- Crop type
- Cultivated area
- Rainfall
- Fertilizer usage
- Pesticide usage
- Weather conditions
- Soil characteristics

YieldSense AI addresses this problem by using machine learning to estimate crop yield and presenting relevant agricultural insights through a centralized web application.

## 3. Project Objectives

- Predict expected crop yield using historical agricultural data.
- Analyze agricultural and environmental information.
- Retrieve weather information using an external API.
- Provide soil-related insights based on available data.
- Generate understandable agricultural recommendations.
- Store application and prediction-related information using PostgreSQL.
- Present predictions and insights through an interactive dashboard.

## 4. System Workflow

```text
             Farmer
                |
                v
       Enter Agricultural Details
                |
                v
        Data Processing
                |
                v
       Machine Learning Model
                |
                v
         Crop Yield Prediction
                |
        +-------+-------+
        |               |
        v               v
   Weather Analysis  Soil Analysis
        |               |
        +-------+-------+
                |
                v
       AI Recommendation Engine
                |
                v
        Risk Assessment
                |
                v
        React Dashboard
                |
                v
        PostgreSQL Database
```

## 5. Dataset Information

**Dataset Name:** India Crop Yield Prediction Dataset

**Source:** Hugging Face

**Dataset Link:**  
https://huggingface.co/datasets/dhyann2815/india-crop-yield-prediction

### Dataset Details

| Description | Details |
|---|---|
| Dataset records after final cleaning | 15,676 |
| Training records | 12,545 |
| Testing records | 3,131 |
| Crop categories | 55 |
| States/regions | 31 |
| Historical period | 2000–2020 |
| Columns | 9 |
| Missing values | 0 |
| Duplicate records | 0 |

### Features Used

| Feature | Description |
|---|---|
| Year | Agricultural year |
| State | State or region |
| Crop | Selected crop |
| Season | Agricultural season |
| Area | Cultivated area |
| Annual_Rainfall | Annual rainfall |
| Fertilizer | Fertilizer usage |
| Pesticide | Pesticide usage |
| Yield | Target variable |

**Target Variable:** Yield

The Production column was excluded from the model inputs to avoid target leakage because production is directly related to cultivated area and yield.

## 6. Data Preprocessing and EDA

Data preprocessing and exploratory data analysis were performed using Python libraries.

### Preprocessing Activities

- Selected historical records from 2000 to 2020.
- Removed unnecessary Production information from the model dataset.
- Removed invalid records with non-positive yield or area.
- Checked and handled missing values.
- Identified and removed duplicate records.
- Removed crop categories with fewer than 50 training records.
- Prepared numerical and categorical features for machine learning.

### Exploratory Data Analysis

The following analyses were performed:

- Crop distribution analysis.
- State-wise agricultural record analysis.
- Seasonal distribution.
- Year-wise analysis.
- Crop yield distribution.
- Correlation analysis.
- Numerical feature statistics.
- Crop-wise yield comparison.
- Outlier analysis.

**Libraries Used:** Pandas, NumPy, Matplotlib and Seaborn.

## 7. Machine Learning Model

YieldSense AI uses machine learning regression algorithms to predict crop yield.

### Algorithms Experimented With

1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor
4. CatBoost Regressor

CatBoost was the strongest model in the earlier experiments.

The final model is evaluated using the finalized dataset before its performance metrics are reported.

### Model Input

```text
Year
State
Crop
Season
Area
Annual_Rainfall
Fertilizer
Pesticide
```

### Model Output

```text
Predicted Crop Yield
```

### Evaluation Metrics

- **MAE:** Mean Absolute Error.
- **RMSE:** Root Mean Squared Error.
- **R² Score:** Measures how well the model explains variations in crop yield.

## 8. Weather Integration

The application integrates the **Open-Meteo Weather API** to retrieve weather information for the selected location.

Weather information includes:

- Temperature
- Rainfall / Precipitation
- Humidity
- Weather conditions
- Wind information

The weather analysis module interprets the available weather information and presents understandable agricultural insights.

Example:

High temperature and low rainfall may increase crop water requirements.

## 9. Soil Analysis

Soil conditions are important for agricultural productivity.

The soil analysis module considers available soil-related information, including:

- Soil pH
- Soil moisture
- Nitrogen
- Phosphorus
- Potassium

Soil-related information can be used to understand the suitability of available soil conditions for the selected crop.

The system uses available data and should identify unavailable measurements rather than treating estimated or missing values as actual measurements.

## 10. AI-Based Recommendation Engine

YieldSense AI uses the **Groq API** as its Large Language Model (LLM) layer.

The recommendation engine receives available information from:

- Predicted crop yield
- Weather analysis
- Soil analysis
- Agricultural conditions

Based on these details, the LLM generates simple, understandable agricultural recommendations.

Example:

If the available information indicates high temperature and low rainfall, the system can suggest reviewing irrigation requirements and water management.

The machine learning model is responsible for yield prediction, while the LLM is used for generating recommendations.

## 11. Rule-Based Yield Risk Assessment

The system uses predefined threshold values to classify predicted crop yield into three risk categories.

| Predicted Yield | Risk Category |
|---|---|
| Below 2 tonnes/hectare | High Risk |
| 2 to below 4 tonnes/hectare | Moderate Risk |
| 4 tonnes/hectare or above | Low Risk |

These thresholds are initial project-level screening rules.

The risk assessment is a rule-based mechanism, not a separate machine learning model.

The current thresholds are not crop-specific and can be improved using crop-wise historical yield data and agricultural references.

## 12. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Frontend | React.js, Vite |
| UI Styling | Tailwind CSS |
| Backend | FastAPI |
| Database | PostgreSQL |
| Authentication | JWT |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost, CatBoost |
| Weather API | Open-Meteo |
| LLM Integration | Groq API |
| Dashboard Charts | Recharts |
| API Testing | Postman |
| Version Control | Git, GitHub |
| Development Environment | Visual Studio Code |

## 13. Database Management and SQL Implementation

### Database Overview

YieldSense AI uses **PostgreSQL** as its relational database management system.

The database is used to organize and manage application-related information.

The backend communicates with PostgreSQL using Python and the `psycopg2` library.

### Database Configuration

| Property | Value |
|---|---|
| Database Management System | PostgreSQL |
| Database Name | yieldsense |
| Backend Connection Library | psycopg2 |
| Backend Framework | FastAPI |
| Database Type | Relational Database |

The database connection is configured in:

```text
backend/database.py
```

Database credentials are configured through environment variables rather than being exposed in the source code.

### Database Tables

The application database includes the following main tables:

**1. users**

Stores user-related information used by the application, including account and authentication-related records.

**2. predictions**

Stores crop prediction-related records and supports the management of prediction history.

### SQL Operations

SQL (Structured Query Language) is used to interact with the PostgreSQL database.

The following are examples of SQL operations relevant to the application.

**1. Create a database**

```sql
CREATE DATABASE yieldsense;
```

**2. Retrieve user records**

```sql
SELECT * FROM users;
```

**3. Retrieve prediction records**

```sql
SELECT * FROM predictions;
```

**4. Retrieve the latest prediction records**

```sql
SELECT *
FROM predictions
ORDER BY id DESC
LIMIT 10;
```

**5. Count stored prediction records**

```sql
SELECT COUNT(*) AS total_predictions
FROM predictions;
```

*Note: These example queries assume the relevant tables and columns exist in the database. Verify the actual schema before executing them.*

### Python and PostgreSQL Connectivity

The backend uses `psycopg2` to establish a connection between Python and PostgreSQL.

Example:

```python
import psycopg2

connection = psycopg2.connect(
    host="localhost",
    database="yieldsense",
    user="postgres",
    password="YOUR_PASSWORD",
    port="5432"
)

cursor = connection.cursor()

cursor.execute("SELECT * FROM predictions")

records = cursor.fetchall()

for record in records:
    print(record)

cursor.close()
connection.close()
```

### Database Integration Workflow

```text
React Frontend
      |
      v
FastAPI Backend
      |
      v
Python Database Connection
      |
      v
PostgreSQL
      |
      v
SQL Query Execution
      |
      v
Database Results
      |
      v
FastAPI Response
      |
      v
React Frontend
```

This integration allows the application backend to communicate with the relational database and manage application information.

## 14. Project Structure

```text
YieldSense-AI/
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   └── package.json
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models/
│   └── requirements.txt
│
├── dataset/
│   ├── cleaned_crop_yield_train.csv
│   ├── cleaned_crop_yield_test.csv
│   ├── final_cleaned_crop_yield_train.csv
│   └── final_cleaned_crop_yield_test.csv
│
├── notebook/
│   ├── Data_Cleaning.ipynb
│   ├── EDA.ipynb
│   └── Model_Training.ipynb
│
└── README.md
```

## 15. Installation and Execution

### Prerequisites

- Python
- Node.js and npm
- PostgreSQL
- Git

### Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd YieldSense-AI
```

### Run the Backend

```bash
cd backend
```

Activate the virtual environment:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### Run the Frontend

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## 16. Future Enhancements

- Improve yield prediction using additional agricultural and soil datasets.
- Develop crop-specific yield risk thresholds.
- Improve weather-based forecasting.
- Add advanced agricultural analytics and reports.
- Improve location-specific soil analysis.
- Enhance dashboard visualizations.
- Deploy the application to a cloud platform.

## 17. Project Outcome

YieldSense AI brings machine learning, agricultural data, weather information, soil insights, and AI-based recommendations together in one web application.

It aims to support farmers and agricultural organizations by providing understandable crop-yield estimates and data-driven agricultural insights.

---

**Project:** YieldSense AI  
**Domain:** Artificial Intelligence and Machine Learning  
**Application Type:** Web-Based Agricultural Intelligence Platform  
**Database:** PostgreSQL  
**Backend:** FastAPI  
**Frontend:** React.js
