# Heart Disease Prediction using Machine Learning

🔗 **Live Web App:** [Heart Disease Prediction Website](https://animesh12.pythonanywhere.com/)

This project aims to predict the likelihood of heart disease in patients using various machine learning algorithms...


This project aims to predict the likelihood of heart disease in patients using various machine learning algorithms. It also includes a web-based interface developed with Django to collect user input and display predictions.



##  Project Overview

Heart disease is one of the leading causes of death globally. Early detection can significantly reduce risks and improve treatment outcomes. In this project, machine learning algorithms are applied to clinical data to predict whether a person is likely to suffer from heart disease.


## Dataset

- **Source:** [Kaggle Heart Disease Dataset](https://www.kaggle.com/)
- **Format:** CSV (`heart.csv`)
- **Attributes:** Age, Sex, Chest Pain Type, Cholesterol, Max Heart Rate, etc.



## Problem Statement

To develop a model that can accurately predict heart disease based on patient data and deploy it via a web application to make it accessible and usable in real-time.


## Machine Learning Algorithms Used

-  Logistic Regression
-  K-Nearest Neighbors (KNN)
-  Naive Bayes
-  Decision Tree
-  Random Forest

**Why multiple algorithms?**
To compare model performance and choose the most accurate one. In this case, **Random Forest** performed best.



## Data Preprocessing

- Handled missing values using `dropna()`.
- No scaling applied since Random Forest and Decision Tree are not sensitive to feature scaling.
- Split data into features and labels.
- Applied `train_test_split` from `sklearn.model_selection` (80:20 ratio)

## Model Evaluation

- **Accuracy Score**
- **Confusion Matrix**
- **Classification Report**

**Libraries used:**

- `sklearn.metrics`: `accuracy_score`, `confusion_matrix`, `classification_report`

## Visualization

- Heatmap of missing values
- Confusion matrix for each model

**Libraries used:**

- `Matplotlib`
- `Seaborn`

---

## Technologies & Tools

| Tool/Library       | Purpose                                 |
|--------------------|------------------------------------------|
| Python             | Programming language                     |
| Pandas, NumPy      | Data handling                            |
| Scikit-learn       | Machine learning models and evaluation   |
| Matplotlib, Seaborn| Visualization                            |
| Django             | Web framework for deployment             |
| joblib             | Model serialization                      |

---

## Web Deployment using Django

###  Key Features:

- HTML form for inputting patient details
- ML model integration using `joblib.load()`
- Real-time prediction and result display

###  Django Structure:

- `views.py`: Prediction logic
- `urls.py`: Routing
- `templates/`: HTML frontend
- `static/`: (optional) CSS/JS if styling is added

###  Testing:

- Local testing using: `python manage.py runserver`
- Model tested with real inputs to validate functionality

---

##  Unique Aspects

- Uses multiple algorithms and compares them
- Model saving (`joblib`) for future use
- Simple Django integration for real-time prediction
- Potential for future integration with user history via database

---

##  Challenges Faced

-  Choosing the best model → Solved via algorithm comparison
-  Handling missing values → Used `dropna()`
-  Model input mismatch in Django → Resolved with input type conversion

---

##  Security & UX

- Django CSRF protection
- Clean and responsive UI using Bootstrap (optional)

---

##  Deployment

- **Local**: via `python manage.py runserver`
- **Cloud** (optional): Heroku or PythonAnywhere
- Requirements tracked in `requirements.txt`

---

##  Future Enhancements

- Add feature scaling for KNN and Logistic Regression
- Integrate SQLite or PostgreSQL to store user predictions
- Deploy the app online for public access

---

##  Developer Role

End-to-end development including:
- Data preprocessing
- Model building and tuning
- Django integration
- Testing and evaluation

---

##  Motivation

Heart disease prediction is a real-world health problem. By applying ML, we aim to assist healthcare systems in early detection and diagnosis, potentially saving lives.

---

## 📎 Sample Inputs for Testing (Features)

