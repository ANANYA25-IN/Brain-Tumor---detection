Brain Tumor Detection using Logistic Regression

This project is a simple machine learning application to predict whether a patient may have a brain tumor based on basic symptoms such as age, headache, and seizures. It uses Python, Pandas, and Scikit-learn to demonstrate how predictive modeling can assist in early detection of medical conditions.

Overview

Brain tumors are serious medical conditions that require timely diagnosis. This project aims to provide a basic predictive tool using a small dataset of patient information. The dataset contains features like age, presence of headache, presence of seizures, and the tumor status (1 for tumor, 0 for no tumor). Using this data, a Logistic Regression model is trained to learn patterns and relationships between symptoms and tumor presence.

How It Works

Data Preparation: A table (DataFrame) is created using Pandas with sample patient data.

Feature Selection: The model uses three input features – age, headache, and seizures – to predict the target variable tumor.

Model Training: Logistic Regression from Scikit-learn is used to train the model on the sample data. Logistic Regression is ideal here because it predicts binary outcomes (tumor or no tumor).

User Input & Prediction: The program asks the user for their age and symptom details. The trained model then predicts whether a tumor is likely present or not.

Output: The result is displayed as either “Tumor Detected” or “No Tumor”.

Features

Simple and beginner-friendly implementation of a medical prediction model.

Demonstrates data handling, model training, and real-time prediction in Python.

Can be extended with larger datasets, additional features, or more advanced machine learning models for higher accuracy.

Technologies Used

Python – main programming language

Pandas – for creating and handling datasets

Scikit-learn – for implementing Logistic Regression

This project is intended for educational purposes and to demonstrate how machine learning can be applied to healthcare prediction tasks. It is not a substitute for professional medical advice.
