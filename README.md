# 🧠 Customer Churn Prediction using Artificial Neural Network (ANN)

## 📘 Project Overview
This project focuses on predicting **customer churn** using a deep learning approach.  
Churn prediction helps businesses identify customers likely to discontinue a service or subscription.  
The model is built using an **Artificial Neural Network (ANN)** implemented with **TensorFlow and Keras**.

---

## 🎯 Objective
To build and evaluate a Machine Learning model that predicts whether a customer will **churn or stay**, based on their profile, account activity, and transaction data.

---

## 📊 Dataset
**Dataset Used:** `Churn_Modelling.csv`

This dataset contains information about customers of a bank, including demographic and financial features.

| Column | Description |
|--------|--------------|
| CreditScore | Customer's credit score |
| Age | Customer’s age |
| Tenure | Number of years as a customer |
| Balance | Account balance |
| NumOfProducts | Number of products used |
| HasCrCard | Whether the customer has a credit card (1/0) |
| IsActiveMember | Whether the customer is active (1/0) |
| EstimatedSalary | Annual salary of the customer |
| Exited | Target variable (1 = Churned, 0 = Stayed) |

---

## ⚙️ Technologies Used
- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**

---

## 🧩 Workflow

### 1. Import Libraries & Load Dataset
Load and explore the `Churn_Modelling.csv` dataset to understand its structure and contents.

### 2. Data Preprocessing
- Handle missing values (if any)
- Perform feature scaling using **StandardScaler**
- Split dataset into training (80%) and testing (20%) sets

### 3. Building the ANN Model
The model is designed using **Sequential API** in Keras.

### 4. ANN Architecture
| Layer | Type  | Units | Activation |
|-------|--------|--------|-------------|
| Input Layer | Dense | 6 | ReLU |
| Hidden Layer 1 | Dense | 4 | ReLU |
| Hidden Layer 2 | Dense | 2 | ReLU |
| Output Layer | Dense | 1 | Sigmoid |

### 5. Model Compilation
- **Optimizer:** Adam  
- **Loss Function:** Binary Crossentropy  
- **Evaluation Metric:** Accuracy

### 6. Training
The model is trained using the training data, and validation accuracy is monitored.

### 7. Evaluation
Performance is evaluated using:
- Accuracy score
- Confusion Matrix
- Graphical visualization of training performance

---

## 🧠 Model Summary
The Artificial Neural Network (ANN) learns to classify whether a customer will churn based on numerical and categorical features after normalization and scaling.

---

## 📈 Results

- ANN model trained successfully on 80% of data.
- Accuracy score achieved after testing.
- Model effectively distinguishes between customers who stay and who churn.

## 🧰 Future Improvements

- Apply hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Add feature engineering for categorical encoding.
- Integrate model deployment using Streamlit or Flask.
- Visualize feature importance for interpretability.
---
## Author 
**umi salma** 🔗 [LinkedIn](https://www.linkedin.com/in/umi-salma-a7066a353/)

---
**⭐ If you like this project, give it a star on GitHub!**
