# Customer Call List — Data Cleaning in Pandas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Data Cleaning](https://img.shields.io/badge/Data_Cleaning-2E8B57?style=for-the-badge)

## Project Overview:
Raw CRM exports frequently contain duplicate records, inconsistent text formatting, non-standard phone numbers, and unparsed address fields that block outbound sales operations. 

In this project, an end-to-end data wrangling pipeline was built in **Python (Pandas)** to audit, standardize, and filter a raw customer call list (`Customer Call List.xlsx`), transforming 21 messy records into a clean, validated, and actionable call list of **10 reachable customers**.

---

## Data Cleaning Workflow

1. **Deduplication & Schema Pruning:** Removed exact duplicate customer entries, and dropped non-analytical columns (`Not_Useful_Column`).
2. **Text & String Sanitization:** Stripped leading/trailing noise characters (`123`, `.`, `/`, `_`) from `Last_Name` using `.str.strip()`.
3. **Regex Phone Standardization:** Removed non-numeric delimiters (`/`, `|`, `-`, `N/a`) via regular expressions (`[^0-9]`) and standardized valid 10-digit numbers into the `XXX-XXX-XXXX` format.
4. **Address Parsing:** Split composite `Address` strings into structured `Street_Address`, `State`, and `Zip_Code` columns using `.str.split(',', n=2, expand=True)` and trimmed whitespace.
5. **Boolean Normalization & Null Handling:** Standardized inconsistent binary flags (`Yes`/`No` → `Y`/`N`) across `Paying Customer` and `Do_Not_Contact`, replacing missing values (`NaN`, `N/a`) with clean empty strings.
6. **Business Rule Filtering & Re-indexing:** Filtered out customers opted out of contact (`Do_Not_Contact == 'Y'`) or missing phone numbers, resetting the DataFrame index for clean downstream export.

---

## Transformation Summary

| Metric | Raw Dataset | Cleaned Dataset |
| :--- | :---: | :---: |
| **Total Records** | 21 | 10 |
| **Duplicate Rows** | 1 | 0 |
| **Phone Format Consistency** | Mixed (`-`, `/`, `\|`, raw digits, `N/a`) | 100% Standardized (`XXX-XXX-XXXX`) |
| **Address Structure** | Single concatenated string | Split into `Street_Address`, `State`, `Zip_Code` |
| **Actionable Contacts** | Unfiltered (includes opt-outs & nulls) | 100% Opted-in (`N`) with valid phone numbers |

---

## Repository Structure
* [`Data Cleaning Pandas.ipynb`](Data%20Cleaning%20Pandas.ipynb) — Complete Jupyter Notebook with step-by-step code, markdown documentation, and output tables.
* [`Customer Call List.xlsx`](Customer%20Call%20List.xlsx) — Source dataset used for the cleaning pipeline.
---

## Dataset & Acknowledgments
* **Source:** Public CRM practice dataset provided by [Alex The Analyst](https://github.com/AlexTheAnalyst/PandasYouTubeSeries) (*Data Analyst Bootcamp — Pandas Series*).
* **Implementation Note:** Built as a hands-on data wrangling exercise, incorporating modern Pandas 2.0+ vectorized operations, regex sanitization, and explicit `n=` string splitting parameters to avoid deprecation warnings.
