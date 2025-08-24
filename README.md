# Bank Marketing ML

A machine learning project using the **UCI Bank Marketing dataset** to predict whether a client subscribes to a term deposit.  
The project includes data preprocessing, training a Decision Tree classifier, and evaluating performance with accuracy, classification report, and confusion matrix.

---

## 📊 Dataset
- Source: [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/ml/datasets/bank+marketing)  
- Features: Customer demographic and campaign data (age, job, marital status, contact, duration, etc.)  
- Target: `y` (whether the client subscribed to a term deposit)

---

## ⚙️ Project Workflow
1. Import dataset from UCI ML Repository  
2. Data preprocessing (handle categorical variables with Label Encoding)  
3. Train/Test split  
4. Model training using **Decision Tree Classifier**  
5. Model evaluation with accuracy, classification report, and confusion matrix  

---

## 🚀 Requirements
- Python 3.x  
- pandas  
- scikit-learn  
- ucimlrepo  

Install dependencies with:
```bash
pip install pandas scikit-learn ucimlrepo
