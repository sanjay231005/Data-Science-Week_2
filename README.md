# 📌 Week 2 – Data Cleaning & Preprocessing

## 🎯 Objective
Prepare the given raw dataset for advanced data analysis by detecting and fixing common real-world issues such as missing values, outliers, inconsistent data, incorrect data types, and duplicates.

---

## 🔹 Steps Performed

1. **Data Upload & Preview**
   - Loaded dataset into Pandas DataFrame.
   - Checked shape, missing values, and data types.

2. **Handling Missing Values**
   - Filled missing `City` with `"Unknown"`.
   - Replaced empty/NaN `Gender` with most frequent value.
   - Filled missing `Account_Status` with `"Unknown"`.
   - Filled missing `Feedback` with `"No Feedback"`.

3. **Data Consistency & Standardisation**
   - Fixed inconsistent city names (`"los angeles"` → `"Los Angeles"`, `"NYC"` → `"New York"`).
   - Standardised `Gender` values (`"M"` → `"Male"`, `"F"` → `"Female"`).
   - Standardised `Account_Status` with proper casing.

4. **Type Conversion**
   - Converted `Signup_Date` and `Last_Login` to datetime format.
   - Converted `Loyalty_Score` to numeric format.

5. **Outlier Treatment**
   - Removed unrealistic ages (<15 or >100).
   - Removed extreme `Annual_Income` values using IQR method.

6. **Duplicate Removal**
   - Removed duplicate records based on `Customer_ID`.

7. **Final Export**
   - Saved cleaned dataset as `customer_data_cleaned.csv`.

---

## 📊 Before & After Cleaning Summary
| Step                  | Before Cleaning | After Cleaning |
|-----------------------|-----------------|----------------|
| Shape (rows, cols)    | *Original Size* | *After Cleaning Size* |
| Missing Values        | Present         | All handled    |
| Inconsistent Entries  | Present         | Fixed          |
| Outliers              | Present         | Removed        |
| Duplicates            | Present         | Removed        |

---

## ✅ Outcome
The dataset is now **clean, consistent, free of extreme outliers**, and ready for **EDA** or **Machine Learning** tasks.

---

## 📂 Files in this Repository
- **dataset.csv** → Raw dataset provided for Week 2.
- **data_cleaning_week2.ipynb** → Google Colab notebook with cleaning steps.
- **README.md** → Task description & cleaning process summary.

---

## 💻 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/data-cleaning-week2.git
