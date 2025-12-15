#  House Price Prediction using Linear Regression

## 📌 Task Overview
This project implements a "Machine Learning model" to predict house prices based on:
- Square Footage
- Number of Bedrooms
- Number of Bathrooms

The model is built using "Linear Regression" from Scikit-learn.


## 🧠 Technologies & Libraries Used
- Python
- Pandas
- Scikit-learn
- Pickle (for model saving)


## 📊 Dataset
The dataset contains the following columns:
- 'square_footage'
- 'bedrooms'
- 'bathrooms'
- 'price' (target variable)


## ⚙️ Model Implementation
Steps followed in this project:
1. Loaded the dataset using **Pandas**
2. Selected input features and target variable
3. Split the data into **training and testing sets** using  
   'train_test_split' from 'sklearn.model_selection'
4. Trained a **Linear Regression** model
5. Evaluated the model using accuracy / R² score
6. Saved the trained model using **Pickle (.pkl)**

---

## 📈 Model Performance
- Model Used: Linear Regression  
- Accuracy / R² Score: **0.75**

The model shows reasonable performance in predicting house prices based on the given features.

---

## 💾 Model Saving
The trained model is saved using Pickle for future use without retraining.

 python
import pickle

with open("model.pkl", "wb") as file:
    pickle.dump(model, file)
