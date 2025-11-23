# 🛳️ Task 5 – Exploratory Data Analysis on Titanic Dataset

This project performs a complete **Exploratory Data Analysis (EDA)** on the famous **Titanic dataset** using Python, Pandas, Matplotlib, and Seaborn.  
The goal is to understand survival patterns based on demographic, economic, and ticket-related features.

---

## 📁 Dataset Used
**Titanic – Train Dataset (Kaggle)**  
Contains information about passengers such as:

- PassengerId  
- Survived  
- Pclass  
- Name  
- Sex  
- Age  
- SibSp, Parch  
- Fare  
- Cabin  
- Embarked  

---

## 🛠️ Tools & Libraries
- **Jupyter Notebook / VS Code**
- **Python 3**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**

---

## 📌 Steps Performed in EDA

### 🔹 1. Importing Libraries  
Loaded essential Python libraries for data analysis and visualization.

### 🔹 2. Loading the Dataset  
Used Pandas `read_csv()` to load the Titanic dataset.

### 🔹 3. Basic Data Exploration  
- `.info()` → Data types & missing values  
- `.describe()` → Summary statistics  
- `.nunique()` → Unique value count  
- `.isnull().sum()` → Missing data analysis  

### 🔹 4. Data Visualization (Univariate Analysis)
- Histograms for numerical features  
- Count plots for categorical features like:
  - Survived  
  - Sex  
  - Pclass  

### 🔹 5. Bivariate Analysis
- Survival vs Sex (Countplot)
- Survival vs Pclass  
- Fare distribution for survivors and non-survivors  
- Age distribution patterns  

### 🔹 6. Multivariate Analysis
- Correlation heatmap (`sns.heatmap`)  
- Pairplot for key numerical fields  

### 🔹 7. Key Insights (Based on Visuals)
- Females had a significantly higher survival rate than males  
- Passengers in **1st Class** survived more than those in 3rd Class  
- Higher ticket fare indicated higher chances of survival  
- Younger children showed increased chances of survival  
- Age had a weak correlation with survival  

---

## 📊 Visualizations Included
- Histograms  
- Countplots  
- Boxplots  
- Pairplots  
- Correlation Heatmap  

All visualizations were created using Matplotlib and Seaborn.

---

## 📄 Exported Report
The final EDA was exported as a **PDF report** via HTML conversion.

---

## 📂 Project Structure

