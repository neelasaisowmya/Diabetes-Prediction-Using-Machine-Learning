# Diabetes Prediction Using Machine Learning

### **1. Project Overview**

Diabetes is a chronic disease that affects how the human body regulates blood sugar levels. Early prediction can help individuals take preventive measures and seek timely medical assistance.

This project focuses on developing a Machine Learning-based classification system to predict whether a person is diabetic or non-diabetic based on medical attributes such as glucose level, blood pressure, insulin, BMI, age, and other health-related factors.

Multiple Machine Learning classification algorithms are implemented and evaluated to compare their predictive performance.

### **2. Problem Statement**

Diabetes is a major health concern, and early identification plays an important role in preventing complications. The objective of this project is to develop a Machine Learning model that analyzes patient health information and predicts diabetes using historical medical data.

### **3. Project Objectives**

- To analyze and understand the diabetes dataset.
- To perform Exploratory Data Analysis (EDA).
- To identify missing values, invalid values, and outliers.
- To clean and preprocess the dataset.
- To handle class imbalance using Random Over Sampling.
- To implement multiple Machine Learning classification algorithms.
- To evaluate and compare model performance.
- To perform cross-validation.
- To optimize the Random Forest model using hyperparameter tuning.

### **4. Dataset Description**

The project uses the `diabetes.csv` dataset.

| Feature | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skinfold thickness |
| Insulin | Serum insulin level |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age of the patient |
| Outcome | Target variable (0: Non-Diabetic, 1: Diabetic) |

### **5. Technologies and Libraries Used**

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

### **6. Project Workflow**

**Step 1: Data Loading**
- Imported the required Python libraries.
- Loaded the diabetes dataset using Pandas.
- Examined dataset dimensions, columns, and data types.

**Step 2: Exploratory Data Analysis (EDA)**
- Analyzed statistical summaries.
- Checked missing and invalid values.
- Studied feature distributions.
- Used visualizations to understand relationships between variables.

**Step 3: Data Preprocessing**
- Identified invalid zero values in medical attributes.
- Examined outliers using boxplots.
- Applied the Interquartile Range (IQR) method for outlier handling.

**Step 4: Feature Selection**
- Separated independent variables (X) and dependent variable (y).
- Selected medical attributes as input features.
- Used `Outcome` as the target variable.

**Step 5: Handling Class Imbalance**
- Applied Random Over Sampling.
- Balanced the target classes.

**Step 6: Model Building**

Implemented the following Machine Learning algorithms:

1. Decision Tree Classifier
2. Random Forest Classifier
3. K-Nearest Neighbors (KNN)
4. Support Vector Classifier (SVC)
5. Logistic Regression
6. AdaBoost Classifier
7. Gradient Boosting Classifier

**Step 7: Model Evaluation**
- Evaluated models using train-test split.
- Compared classification accuracy scores.
- Applied 20-fold cross-validation.

**Step 8: Hyperparameter Tuning**
- Applied GridSearchCV.
- Applied RandomizedSearchCV.
- Optimized Random Forest hyperparameters.

### **7. Model Performance and Results**

**Model Comparison**

| Machine Learning Algorithm | Accuracy |
|---|---:|
| Decision Tree | 83.00% |
| Random Forest | 91.00% |
| K-Nearest Neighbors | 75.00% |
| Support Vector Classifier | 76.00% |
| Logistic Regression | 79.00% |
| AdaBoost | 80.00% |
| Gradient Boosting | 87.50% |

**Cross-Validation Results**

| Algorithm | Mean CV Score |
|---|---:|
| Decision Tree | 82.90% |
| Random Forest | 86.90% |
| K-Nearest Neighbors | 72.70% |
| Support Vector Classifier | 73.10% |
| Logistic Regression | 74.50% |
| AdaBoost | 77.70% |
| Gradient Boosting | 81.50% |

**Best Performing Model:** Random Forest Classifier achieved 91% accuracy in the recorded train-test split.

### **8. Hyperparameter Tuning**

Random Forest hyperparameters were optimized using GridSearchCV and RandomizedSearchCV.

The parameters considered include:

- `n_estimators`
- `criterion`
- `max_depth`

### **9. Key Findings**

- Random Forest achieved the highest accuracy among the evaluated models.
- Gradient Boosting also demonstrated good classification performance.
- Cross-validation provided an additional comparison of model performance.
- Hyperparameter tuning was performed to optimize the Random Forest classifier.

### **10. Conclusion**

This project demonstrates the application of Machine Learning techniques for diabetes prediction using patient medical attributes.

Different classification algorithms were implemented, evaluated, and compared to identify the best-performing model. Among the evaluated algorithms, Random Forest achieved the highest recorded accuracy of 91%.

The project provides practical experience in data preprocessing, exploratory data analysis, handling imbalanced datasets, classification algorithms, model evaluation, and hyperparameter optimization.

### **11. Future Enhancements**

- Develop an interactive web application using Streamlit or Flask.
- Improve model performance through advanced feature engineering.
- Evaluate models using precision, recall, F1-score, and ROC-AUC.
- Implement leakage-safe preprocessing and model evaluation.
- Integrate the model into a user-friendly diabetes prediction system.

### **12. Author**

Saisowmya Neela

B.Tech Information Technology 

### **13. Disclaimer**

This project is developed for educational purposes only. The predictions generated by this model should not be considered a substitute for professional medical diagnosis or advice.
