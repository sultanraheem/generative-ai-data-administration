# Generative AI Data Administration

This repository contains work on data preprocessing and cleaning for a laptop dataset.  
The data was publicly available on [Kaggle](https://www.kaggle.com) under the **CC BY 4.0 license**. No proprietary data was used.

---

## Project Overview
The goal of this project was to clean and prepare laptop datasets for further analysis or modelling.  
We worked with two files:

- `laptops_test.csv`  
- `laptops_train.csv`  

Both files were processed using a Jupyter Notebook pipeline.

---

## Steps Performed

1. **Handle Missing Entries**  
   - Numerical columns → filled with mean values  
   - Categorical columns → filled with mode values  

2. **Remove Duplicate Entries**  
   - Checked for duplicate rows and removed them  

3. **Outlier Detection and Removal**  
   - Used the IQR (Interquartile Range) method to detect outliers in numerical columns  
   - Removed rows outside the acceptable range  

4. **Export Cleaned Data**  
   - Saved results as:  
     - `laptops_test_cleaned.csv`  
     - `laptops_train_cleaned.csv`  

---

## How to Use

Clone this repository:
git clone https://github.com/sultanraheem/generative-ai-data-administration.git
Open the Jupyter Notebook:

jupyter notebook
Run the notebook cells to:

Load the raw CSV files

Apply the cleaning steps

Generate the cleaned CSV outputs

Results
After cleaning:

Missing values were filled

Duplicate rows were removed

Outliers were detected and removed

Cleaned datasets were saved for further analysis

## Dataset

The dataset is publicly available on Kaggle and is used here for demonstration and educational purposes.
The data is not sensitive and is fair to use.
