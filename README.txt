# 🌸 Iris Flower Classification

## CodSoft Data Science Internship - Task 3

### 📌 Project Overview

This project is part of the **CodSoft Data Science Internship**.

The objective of this project is to build a machine learning model that can classify Iris flowers into their respective species based on their sepal and petal measurements.

The three Iris species are:

- Setosa
- Versicolor
- Virginica

---

## 🎯 Objective

To develop a supervised machine learning classification model that predicts the species of an Iris flower using:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

---

## 📊 Dataset

The project uses the **Iris Flower Dataset**, a well-known dataset commonly used for introductory machine learning and classification problems.

The dataset contains:

- **150 flower samples**
- **4 numerical features**
- **3 flower species**

### Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |

### Target Classes

- Setosa
- Versicolor
- Virginica

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Algorithm

### Logistic Regression

Logistic Regression was used as the classification algorithm to predict the species of Iris flowers.

---

## 🔄 Project Workflow

The project follows these steps:

1. Import required libraries
2. Load the Iris dataset
3. Explore the dataset
4. Check the dataset dimensions
5. Check for missing values
6. Analyze the distribution of flower species
7. Visualize relationships between features
8. Separate features and target
9. Split the data into training and testing sets
10. Standardize the features
11. Train the Logistic Regression model
12. Make predictions
13. Evaluate model performance
14. Generate a confusion matrix
15. Test the model with a new flower sample

---

## 📈 Model Evaluation

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Result

The Logistic Regression model achieved:

**Accuracy: 93.33%**

### Classification Performance

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Setosa | 1.00 | 1.00 | 1.00 |
| Versicolor | 0.90 | 0.90 | 0.90 |
| Virginica | 0.90 | 0.90 | 0.90 |

---

## 🌸 Sample Prediction

The trained model was tested using the following flower measurements:

```text
Sepal Length = 5.1
Sepal Width  = 3.5
Petal Length = 1.4
Petal Width  = 0.2