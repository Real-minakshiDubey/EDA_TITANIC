# 📊 Titanic Dataset — EDA & Feature Engineering  

## 📌 Project Overview  
This project focuses on **Exploratory Data Analysis (EDA)** and **Feature Engineering** on the famous Titanic dataset.  
The goal is to understand the dataset, clean and preprocess it, and prepare it for machine learning models.  

---

## 🔎 Steps Followed  

### 1️⃣ Data Understanding  
- Loaded dataset using **Pandas**  
- Checked **shape, info, datatypes**  
- Displayed first 5 rows (`.head()`)  
- Checked for missing values (`.isnull().sum()`)  

---

### 2️⃣ Data Cleaning  
- Handled **missing values**:  
  - `Age`: filled with median  
  - `Embarked`: filled with mode  
  - `Cabin`: dropped (too many missing values)  
- Removed duplicates (if any)  

---

### 3️⃣ Univariate Analysis  
- Distribution plots for numerical features (`Age`, `Fare`) using **Seaborn**  
- Count plots for categorical features (`Sex`, `Pclass`, `Embarked`)  
- **Observations**:  
  - More male passengers than female  
  - Majority of passengers were in 3rd class  

---

### 4️⃣ Bivariate Analysis  
- Relationship between **Sex vs Survived**  
- Relationship between **Pclass vs Survived**  
- Scatterplots, boxplots, barplots  
- **Observations**:  
  - Females had higher survival rate  
  - Higher class passengers had better survival chances  

---

### 5️⃣ Multivariate Analysis  
- **Correlation heatmap** using Seaborn (`sns.heatmap`)  
- Pairplots for selected features (`Age`, `Fare`, `Survived`)  
- Observed strong correlation between `Pclass` and `Fare`  

---

### 6️⃣ Feature Engineering  
- **Encoding Categorical Features**:  
  - Converted `Sex` → (0 = Male, 1 = Female)  
  - One-Hot Encoding for `Embarked`  
- **Binning**:  
  - Grouped `Age` into categories (Child, Teen, Adult, Senior)  
  - Grouped `Fare` into ranges (Low, Medium, High)  
- **New Features Created**:  
  - `FamilySize = SibSp + Parch + 1`  
  - `IsAlone = 1 if FamilySize == 1 else 0`  

---

### 7️⃣ Final Processed Dataset  
- Cleaned, imputed, and transformed dataset ready for **ML modeling**  
- No missing values, categorical features encoded  
- Feature engineered dataset saved as `titanic_clean.csv`  

---

## 📂 Files in this Repo  
- `titanic_eda.ipynb` → Jupyter Notebook with full EDA  
- `# 📊 Titanic Dataset — EDA & Feature Engineering  

## 📌 Project Overview  
This project focuses on **Exploratory Data Analysis (EDA)** and **Feature Engineering** on the famous Titanic dataset.  
The goal is to understand the dataset, clean and preprocess it, and prepare it for machine learning models.  

---

## 🔎 Steps Followed  

### 1️⃣ Data Understanding  
- Loaded dataset using **Pandas**  
- Checked **shape, info, datatypes**  
- Displayed first 5 rows (`.head()`)  
- Checked for missing values (`.isnull().sum()`)  

---

### 2️⃣ Data Cleaning  
- Handled **missing values**:  
  - `Age`: filled with median  
  - `Embarked`: filled with mode  
  - `Cabin`: dropped (too many missing values)  
- Removed duplicates (if any)  

---

### 3️⃣ Univariate Analysis  
- Distribution plots for numerical features (`Age`, `Fare`) using **Seaborn**  
- Count plots for categorical features (`Sex`, `Pclass`, `Embarked`)  
- **Observations**:  
  - More male passengers than female  
  - Majority of passengers were in 3rd class  

---

### 4️⃣ Bivariate Analysis  
- Relationship between **Sex vs Survived**  
- Relationship between **Pclass vs Survived**  
- Scatterplots, boxplots, barplots  
- **Observations**:  
  - Females had higher survival rate  
  - Higher class passengers had better survival chances  

---

### 5️⃣ Multivariate Analysis  
- **Correlation heatmap** using Seaborn (`sns.heatmap`)  
- Pairplots for selected features (`Age`, `Fare`, `Survived`)  
- Observed strong correlation between `Pclass` and `Fare`  

---

### 6️⃣ Feature Engineering  
- **Encoding Categorical Features**:  
  - Converted `Sex` → (0 = Male, 1 = Female)  
  - One-Hot Encoding for `Embarked`  
- **Binning**:  
  - Grouped `Age` into categories (Child, Teen, Adult, Senior)  
  - Grouped `Fare` into ranges (Low, Medium, High)  
- **New Features Created**:  
  - `FamilySize = SibSp + Parch + 1`  
  - `IsAlone = 1 if FamilySize == 1 else 0`  

---

### 7️⃣ Final Processed Dataset  
- Cleaned, imputed, and transformed dataset ready for **ML modeling**  
- No missing values, categorical features encoded  
- Feature engineered dataset saved as `titanic_clean.csv`  

---

## 📂 Files in this Repo  
- `titanic_eda.ipynb` → Jupyter Notebook with full EDA  
- `titanic_feature_engineering.csv` → Processed dataset after cleaning & feature engineering  
- `README.md` → This documentation  

---

## 📌 Next Step  
This cleaned dataset will be used for **Machine Learning (Scikit-Learn)** in the next phase 🚀  


---

## 📌 Next Step  
This cleaned dataset will be used for **Machine Learning (Scikit-Learn)** in the next phase 🚀  
