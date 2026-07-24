# 🛍️ Purchase Prediction using Logistic Regression

A Machine Learning web application that predicts whether a customer is likely to purchase a product based on demographic and behavioral information. The prediction model is built using **Logistic Regression** and deployed as an interactive **Streamlit** web application.

---

# 📌 Project Overview

Customer purchase prediction helps businesses understand buying behavior and improve marketing strategies. By analyzing customer information such as age, gender, and salary, the model predicts the likelihood of a purchase.

This project demonstrates a complete end-to-end Machine Learning workflow, including:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Training a Logistic Regression model
* Model evaluation
* Model serialization using Pickle
* Interactive web application with Streamlit
* Cloud deployment

---

# 📊 Dataset

The project uses the **Purchase Prediction Dataset**, a binary classification dataset commonly used to demonstrate machine learning classification techniques.

### Features Used

* Gender
* Age
* Estimated Salary

### Target Variable

**Purchased**

* **0** → Customer did **not** purchase the product
* **1** → Customer **purchased** the product

---

# 🤖 Machine Learning Model

**Algorithm:** Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification. It estimates the probability that an observation belongs to one of two classes using the logistic (sigmoid) function.

### Why Logistic Regression?

* Simple and efficient
* Fast training and prediction
* Easy to interpret
* Excellent baseline model for classification tasks
* Performs well with binary classification problems

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* Pickle

---

# 📁 Project Structure

```text
Purchase-Prediction/
│
├── app.py                    # Streamlit application
├── logistic_reg.pkl          # Trained Logistic Regression model
├── Purchase_Prediction.csv   # Dataset
├── requirements.txt
├── README.md
└── assets/
```

---

# 🚀 Live Demo

Try the deployed application here:

**Streamlit App**

https://purchase-prediction-bv4jsvrxuve3pgmvnodrqe.streamlit.app/

---

# 💻 GitHub Repository

Source code is available on GitHub:

https://github.com/Shahzadtextilian/Purchase-Prediction.git

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Shahzadtextilian/Purchase-Prediction.git
```

Navigate to the project folder:

```bash
cd Purchase-Prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app.py
```

---

# 📈 Machine Learning Workflow

1. Load the Purchase Prediction dataset
2. Explore and preprocess the data
3. Encode categorical variables
4. Split the dataset into training and testing sets
5. Train the Logistic Regression model
6. Evaluate model performance
7. Save the trained model using Pickle
8. Develop the Streamlit application
9. Deploy the application to the cloud

---

# 🎯 Prediction Output

The application predicts one of the following outcomes:

* 🟢 **Customer is Likely to Purchase**
* 🔴 **Customer is Unlikely to Purchase**

The prediction is generated instantly based on the values entered by the user.

---

# ✨ Features

* Interactive and user-friendly interface
* Real-time prediction
* Fast and lightweight Logistic Regression model
* Responsive Streamlit web application
* Easy to deploy and reproduce

---

# 📊 Model Evaluation

The model can be evaluated using standard classification metrics such as:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC-AUC Score

---

# 🔮 Future Improvements

* Hyperparameter optimization
* Compare Logistic Regression with Random Forest, Support Vector Machine (SVM), and XGBoost
* Display prediction confidence (probability)
* Feature importance and coefficient visualization
* Interactive analytics dashboard
* Support batch predictions from uploaded CSV files
# 👨‍💻 Author
**Shahzad Mahmood**

**Machine Learning | Data Science | Python Developer**

GitHub Profile:

https://github.com/Shahzadtextilian

# 📄 License

This project is provided for educational and learning purposes. You are welcome to fork, modify, and enhance it for academic or personal use.
