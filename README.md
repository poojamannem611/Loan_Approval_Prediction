# 🏦 Loan Approval Prediction Using Machine Learning

## About Me
Hello! I'm **Mannem Pooja**, a Computer Science and Engineering graduate passionate about Artificial Intelligence, Machine Learning.
I have a strong interest in exploring how technology and data-driven approaches can solve real-world problems. My technical interests include Python programming, Data Analytics, Machine Learning, and intelligent software applications.

## 📌 Project Overview
Loan Approval Prediction is a Machine Learning classification project that predicts loan approval outcomes using applicant information.
The project analyzes historical loan application data and applies different Machine Learning algorithms to identify patterns and predict loan approval status.
It includes data preprocessing, exploratory data analysis, visualization, feature encoding, feature scaling, model training, and performance evaluation.

## 🎯 Problem Statement
Financial institutions receive many loan applications and need to evaluate applicants based on several financial and personal factors.
Evaluating applications manually can be time-consuming. Machine Learning techniques can help analyze historical application data and predict possible loan approval outcomes.
This project explores how classification algorithms can be applied to loan approval prediction.

## 🎯 Project Objectives
- Analyze historical loan application data.
- Understand the relationship between applicant details and loan approval.
- Perform data cleaning and preprocessing.
- Handle missing values.
- Visualize important dataset features.
- Apply multiple Machine Learning classification algorithms.
- Compare model performance.
- Predict loan approval outcomes.

## 🛠️ Technologies Used
| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Python           | Programming language      |
| Jupyter Notebook | Development environment   |
| Pandas           | Data manipulation         |
| NumPy            | Numerical operations      |
| Matplotlib       | Data visualization        |
| Seaborn          | Statistical visualization |
| Scikit-learn     | Machine Learning          |
| CSV              | Dataset storage           |

## 📂 Project Structure
```text
Loan-Approval-Prediction/
│
├── Csv/
│   └── Loan approval prediction.csv
│
├── Picture/
│   └── Project screenshots
│
├── Loan approval prediction.ipynb
│
└── README.md
```
## 📊 Dataset Description
The dataset contains 614 loan application records and 12 columns before removing the Loan_ID column.
The dataset includes the following attributes:
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area
- Loan_Status

**Target Variable:** Loan_Status

## 🔄 Project Workflow

### 1. Data Collection
Loaded the loan application dataset using Pandas.

### 2. Data Exploration
Examined dataset structure, data types, unique values, and missing values.

### 3. Data Preprocessing
- Removed the Loan_ID column.
- Identified missing values.
- Applied mean imputation to fill missing values.
- Converted categorical variables using OrdinalEncoder.

### 4. Exploratory Data Analysis (EDA)
Performed visual analysis using:
- Distribution plots
- Line plots
- Count plots
- Box plots
- Bar plots
- Scatter plots
- Correlation analysis
- Heatmaps
- Pair plots

### 5. Feature Scaling
Applied StandardScaler to standardize the input features.

### 6. Train-Test Splitting
Split the dataset into:
- 75% Training Data
- 25% Testing Data

### 7. Model Training
Implemented four Machine Learning classification algorithms.

## 🤖 Machine Learning Algorithms
### 1. Logistic Regression
A classification algorithm used to predict loan approval outcomes.

### 2. Random Forest Classifier
An ensemble learning algorithm that combines multiple decision trees for classification.

### 3. K-Nearest Neighbors (KNN)
A classification algorithm that predicts outcomes based on the nearest data points.

### 4. Support Vector Classifier (SVC)
A supervised Machine Learning algorithm used for classification.

## 📈 Model Performance Comparison
The following testing accuracy values are recorded in the project notebook.
| Algorithm                 | Testing Accuracy |
| ------------------------- | ---------------: |
| Logistic Regression       |           77.27% |
| Random Forest             |           72.73% |
| K-Nearest Neighbors       |           75.97% |
| Support Vector Classifier |           78.57% |

**Best recorded testing accuracy:** Support Vector Classifier (SVC) – 78.57%.

## 📷 Project Screenshots
Project visualizations and screenshots can be viewed in the Picture folder.

## ⚙️ Installation and Execution

### Step 1: Clone the Repository
```bash
git clone https://github.com/poojamannem611/Loan-Approval-Prediction.git
```
### Step 2: Navigate to Project Folder
```bash
cd Loan-Approval-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project
Open the `Loan approval prediction.ipynb` notebook and execute the cells sequentially.

**Note:** Ensure the CSV filename in the notebook matches the actual dataset filename.

## 🚀 Future Enhancements
- Improve model accuracy through hyperparameter tuning.
- Experiment with additional classification algorithms.
- Apply cross-validation for more reliable model evaluation.
- Develop an interactive loan prediction web application.
- Add a user-friendly interface for applicant information.
- Improve model explainability.

## 🎓 Learning Outcomes
Through this project, I gained practical experience in:
- Python programming.
- Data preprocessing and cleaning.
- Exploratory Data Analysis.
- Data visualization.
- Feature encoding and scaling.
- Supervised Machine Learning.
- Classification algorithms.
- Model training and evaluation.
- Comparing Machine Learning model performance.

## 👩‍💻 Project Developer
**Mannem Pooja**
Computer Science and Engineering Graduate
**Areas of Interest:** | Machine Learning | Python Development.
**GitHub:(https://github.com/poojamannem611)
**LinkedIn: (https://linkedin.com/in/mannem-pooja-8a14a733b)

⭐ Thank you for visiting my project!
Feel free to explore the repository and share your feedback.
