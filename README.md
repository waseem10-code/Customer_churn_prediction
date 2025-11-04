## 🧠 **Customer Churn Prediction with Explainable AI**

### 📘 **Project Overview**

This project predicts customer churn using machine learning and Explainable AI (XAI) techniques.
Customer churn refers to the loss of clients or subscribers.
By predicting which customers are likely to leave, businesses can take proactive actions to retain them.

This project uses **XGBoost** for model training and **SHAP (SHapley Additive exPlanations)** for explainability — helping understand *why* a customer might churn.

---

### 🗂️ **Dataset**

* **Name:** Telco Customer Churn Dataset
* **Source:** [Kaggle / Blastchar Telecom Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)
* **Features:** Customer demographics, account information, and service usage
* **Target:** `Churn` (Yes / No)

---

### ⚙️ **Project Workflow**

1. **Data Loading & Exploration**

   * Load dataset using Pandas
   * Inspect null values, datatypes, and target balance

2. **Data Preprocessing**

   * Label Encoding for categorical variables
   * Scaling numerical features using `StandardScaler`
   * Handling missing values in `TotalCharges`

3. **Model Building (XGBoost)**

   * Split data into train/test sets (80/20)
   * Train XGBoost Classifier
   * Evaluate using accuracy, confusion matrix, and classification report

4. **Explainable AI (SHAP)**

   * Use SHAP to interpret feature importance
   * Visualize SHAP summary and force plots
   * Understand individual predictions

---

### 🧩 **Tech Stack**

| Category             | Tools / Libraries                                |
| -------------------- | ------------------------------------------------ |
| Programming Language | Python 3.8+                                      |
| Libraries            | Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn |
| ML Algorithm         | XGBoost                                          |
| Explainable AI       | SHAP                                             |
| Environment          | Jupyter Notebook                                 |
| Version Control      | Git + GitHub                                     |

---

### 📊 **Model Evaluation**

* **Accuracy:** ~80–85%
* **Metrics Used:** Accuracy, Precision, Recall, F1-Score
* **Confusion Matrix:** Displays correct vs incorrect predictions

---

### 💡 **Explainable AI Insights**

* SHAP explains which features (like *Contract Type*, *Tenure*, *Monthly Charges*) most influence churn.
* Helps companies understand **why** a customer might leave — enabling better retention strategies.

---

### 🚀 **How to Run the Project**

1. Clone this repository

   ```bash
   git clone https://github.com/YourUsername/Customer_Churn_Prediction.git
   cd Customer_Churn_Prediction
   ```

2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook

   ```bash
   jupyter notebook Customer_Churn_Explainable_AI.ipynb
   ```

---

### 🧑‍💻 **Author**

**Mohammed Waseem.k**
🎓 B.Tech – Artificial Intelligence and Data Science
🏫 Rajalakshmi Institute of Technology
📬 *Aspiring Data Scientist | Passionate about Explainable AI and Predictive Analytics*

---

### 📜 **License**

This project is licensed under the [MIT License](LICENSE).

---
