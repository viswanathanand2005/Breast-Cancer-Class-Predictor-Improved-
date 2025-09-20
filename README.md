# Breast Cancer Prediction using RandomForest Classifier

## 📋 Project Description

This project focuses on building a machine learning model to accurately predict whether a breast cancer tumor is malignant or benign. The project utilizes a `RandomForestClassifier` and demonstrates a complete data science workflow, including data cleaning, exploratory data analysis (EDA), hyperparameter tuning, and model evaluation.

---

## 📊 Dataset

The dataset used is the **Wisconsin Breast Cancer dataset**, sourced from the UCI Machine Learning Repository. It contains 30 numeric, predictive features computed from a digitized image of a fine needle aspirate (FNA) of a breast mass.

---

## ⚙️ Project Workflow

The notebook follows these key steps:

1.  **Data Loading & Initial Exploration**: The dataset is loaded into a pandas DataFrame and inspected for missing values and data types.
2.  **Exploratory Data Analysis (EDA)**:
    - The distribution of the target variable (`diagnosis`) is visualized to check for class balance.
    - A correlation heatmap is generated to understand the relationships between different features.
3.  **Data Preprocessing**:
    - Irrelevant columns (`id`, `Unnamed: 32`) are dropped.
    - The categorical target variable (`M`/`B`) is converted into numerical format (1/0) using `LabelEncoder`.
    - The data is split into training and testing sets.
    - Feature scaling is applied using `StandardScaler` to normalize the data.
4.  **Model Building & Tuning**:
    - A baseline `RandomForestClassifier` is trained with default parameters.
    - `GridSearchCV` is implemented to systematically search for the optimal hyperparameters (`n_estimators`, `criterion`, `max_depth`) to improve model performance.
5.  **Model Evaluation**:
    - The performance of the tuned model is evaluated using multiple metrics.
    - **Accuracy Score**: To get a general measure of correctness.
    - **Confusion Matrix**: To visualize the model's performance in terms of true positives, true negatives, false positives, and false negatives.
    - **Classification Report**: To analyze precision, recall, and F1-score, which are crucial for medical diagnostic models.

---

## 📈 Results

- **Baseline Model Accuracy**: `95.6%`
- **Tuned Model Accuracy**: `97.4%`

After hyperparameter tuning, the model's accuracy improved. The final model demonstrates a high **recall (96%)** for malignant cases, which is critical for minimizing the risk of false negatives in a medical context.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🚀 How to Run

1.  Clone the repository:
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd your-repository-name
    ```
3.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4.  Open and run the Jupyter Notebook:
    ```bash
    jupyter notebook "notebook.ipynb"
    ```
