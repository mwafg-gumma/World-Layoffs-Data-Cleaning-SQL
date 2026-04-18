# World Layoffs Data Cleaning Project

## Overview
This project involves a thorough data cleaning process on a global layoffs dataset using **MySQL**. The goal was to transform messy, raw data into a structured and clean format suitable for exploratory data analysis (EDA).

## Data Cleaning Steps Taken
1. **Removing Duplicates:** Identified and removed duplicate records using CTEs and window functions (`ROW_NUMBER`).
2. **Standardizing Data:** - Trimmed whitespace and removed special characters from names.
   - Standardized industry names (e.g., merging "Crypto" variations).
   - Fixed location and country naming inconsistencies.
3. **Handling Null Values:** - Populated missing industry data by joining the table with itself.
   - Managed nulls in numerical columns like `total_laid_off` and `percentage_laid_off` to maintain data integrity.
4. **Data Type Conversion:** Converted the `date` column from text to a proper `DATE` format.
5. **Final Cleanup:** Dropped unnecessary helper columns used during the process.

## Tools Used
- **Database:** MySQL Workbench
- **Language:** SQL
