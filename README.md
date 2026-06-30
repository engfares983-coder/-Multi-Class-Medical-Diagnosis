# 🏥 Multi-Class Medical Diagnosis using Biomechanical Features

This repository contains a Machine Learning project focused on classifying patient health status into multiple medical categories based on clinical and biomechanical features.

## 📌 Project Overview
Medical diagnosis automation using AI can significantly assist clinicians in early detection and decision-making. This project implements and compares multiple Machine Learning models to accurately classify patient data into distinct orthopedic or neurological health states.

## 📊 Dataset & Features
The dataset includes critical biomechanical and clinical features extracted from patient examinations, such as:
* Pelvic tilt & Pelvic incidence
* Lumbar lordosis angle
* Sacral slope
* Biomechanical alignment metrics

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** 
  * `pandas` & `numpy` (Data manipulation)
  * `scikit-learn` (Model training, evaluation, and preprocessing)
  * `matplotlib` & `seaborn` (Data visualization)

## 🤖 Models Implemented
The project explores and evaluates several classification algorithms:
1. **Support Vector Machines (SVM)**
2. **K-Nearest Neighbors (KNN)**
3. **Random Forest Classifier**

## 📈 Methodology
1. **Data Preprocessing:** Handling missing values, feature scaling (Standardization), and exploratory data analysis (EDA).
2. **Model Training:** Training multiple classifiers on the preprocessed biomechanical data.
3. **Evaluation:** Comparing models using metrics such as **Accuracy, Precision, Recall, and F1-Score**.

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Install required dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run the Jupyter Notebook:
   ```bash
   jupyter notebook "NeuroOrtho ML.ipynb"
   ```

