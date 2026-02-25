# Python Data Science Experiments

This repository contains a collection of data science experiments and machine learning projects implemented in Jupyter Notebooks. Each project focuses on a classic dataset to demonstrate various techniques in data preprocessing, exploratory data analysis (EDA), and predictive modeling.

## Project Summaries

### 1. Iris Species Classification (`iris.ipynb`)
This project utilizes the classic Iris dataset to perform multiclass classification. 
* **Objective:** Predict the species of an iris flower (Setosa, Versicolor, or Virginica) based on sepal and petal measurements.
* **Techniques:** Data cleaning, visualization with Seaborn, and training a **Decision Tree Classifier**.
* **Outcome:** Achieved high accuracy in distinguishing between the three species based on morphological features.

### 2. Chronic Kidney Disease Prediction (`kidney disease.ipynb`)
A healthcare-focused machine learning project aimed at early diagnosis of chronic kidney disease.
* **Objective:** Build a predictive model to classify whether a patient has chronic kidney disease based on clinical parameters like age, blood pressure, and specific gravity.
* **Techniques:** Extensive data preprocessing including handling missing values, label encoding for categorical variables, and training a **Neural Network** (Sequential model) using Keras/TensorFlow.
* **Outcome:** Developed a model capable of high-precision medical diagnosis with evaluation via confusion matrices and accuracy scores.

### 3. Titanic Survival Analysis (`titanic.ipynb`)
An exploration of the famous Titanic passenger manifest to identify factors that influenced survival rates.
* **Objective:** Predict passenger survival based on features such as age, gender, ticket class (Pclass), and fare.
* **Techniques:** Exploratory Data Analysis, feature engineering (handling "Embarked" and "Sex" categories), and implementing a **Decision Tree** model.
* **Outcome:** Identified key survival indicators (like gender and class) and visualized the decision logic used by the classifier.

### 4. Wine Quality Assessment (`wine quality.ipynb`)
This experiment applies regression and classification techniques to determine the quality of wine based on its chemical properties.
* **Objective:** Predict wine quality scores using physicochemical tests such as acidity, residual sugar, chlorides, and alcohol content.
* **Techniques:** Statistical analysis, data scaling using `MinMaxScaler`, and correlation analysis using heatmaps. 
* **Outcome:** Established a relationship between chemical composition and sensory quality ratings.

## Getting Started

### Prerequisites
* Python 3.x
* Jupyter Notebook or Google Colab
* Libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `tensorflow/keras`

### Usage
1.  Clone the repository.
2.  Open the desired `.ipynb` file in a Jupyter environment.
3.  Ensure the corresponding CSV datasets (e.g., `Iris.csv`, `Titanic-Dataset.csv`) are available in the project path to run the cells.