# 🍷 Wine Quality Prediction using Support Vector Machine (SVM)

## 📌 Overview
This project predicts whether a red wine is of **good** or **bad** quality using a **Support Vector Machine (SVM)** classifier. It demonstrates the complete machine learning workflow, including data preprocessing, feature scaling, model training, and evaluation.

## 🎯 Objective
Build an SVM model to classify wine quality based on its physicochemical properties.

- **Good Wine:** Quality ≥ 7
- **Bad Wine:** Quality < 7

## 📊 Dataset
- **Dataset:** Wine Quality Dataset
- **Source:** https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009
- **Samples:** 1,599
- **Features:** 11
- **Target:** `quality`

## 🛠️ Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 🤖 Machine Learning Model
- Support Vector Machine (SVM)
- RBF Kernel
- StandardScaler for feature scaling

## 📈 Workflow
1. Load the dataset
2. Perform data exploration
3. Preprocess the data
4. Scale the features
5. Split into training and testing sets
6. Train the SVM model
7. Evaluate the model
8. Save the trained model

## 📊 Evaluation Metrics
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

## 📂 Project Structure

```text
Wine-Quality-Prediction-SVM/
│── data/
│── notebooks/
│── models/
│── images/
│── README.md
│── requirements.txt
```

## 🚀 Future Improvements
- Hyperparameter tuning using GridSearchCV
- Compare SVM with other ML algorithms
- Build a Streamlit web application for predictions

## 👨‍💻 Author
**Balaram Reddy**
