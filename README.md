#  Task 1: Data Cleaning and Preprocessing

##  Dataset
- **Original Dataset:** `sales_data.csv`
- **Cleaned Dataset:** `cleaned_sales_data.csv`

##  Objective
To clean and preprocess the sales dataset using Python (Pandas) by handling missing values, removing duplicates, standardizing formats, and preparing it for analysis.

##  Cleaning Steps Performed
- Removed duplicate records using `.drop_duplicates()`
- Converted `Sale_Date` to datetime format using `pd.to_datetime()`
- Standardized all text values to lowercase and removed extra spaces using `.str.lower().str.strip()`
- Renamed all column headers to lowercase with underscores for easy access
- Verified and corrected data types using `.dtypes` and `astype()`

##  Tools Used
- Python
- Pandas
- Google Colab

##  Skills Practiced
- Data cleaning
- Null and duplicate handling
- Date formatting
- Column name cleaning
- Exporting cleaned data
