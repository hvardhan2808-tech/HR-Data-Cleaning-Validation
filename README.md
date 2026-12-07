
# HR Data Collection, Cleaning & Validation (Week 1)

End-to-end data profiling, cleaning, and statistical validation of a 3,150-record HR dataset (`Messy_HR_Dataset_Detailed.csv`) using Microsoft Excel & Power Query.

## Repository Contents
* **`HR_clean_data_4.xlsx`** — Final cleaned workbook containing `HR_clean_dataset` (3,000 unique records across 38 fields) and `Validation_Summary` (audit checks & formula-driven descriptive statistics).
* **`HR_Data_Cleaning_and_Validation_Report.docx`** — Detailed methodology report covering data quality audit findings, step-by-step Power Query transformations, and validation results.
* **`HR Data Cleaning & Validation Methodology.pdf`** — Visual presentation & PDF summary of the cleaning pipeline.

## Summary of Data Cleaning & Validation
* **Deduplication & Schema:** Removed redundant `Unnamed: 0` index column and eliminated **150 exact duplicate rows** (`3,150 → 3,000` unique employees).
* **Standardization:** Trimmed trailing whitespace across **2,124 rows** (`DepartmentType` & `Title`), unified mixed `DD-MMM-YY` and `DD-MM-YYYY` dates via UK locale parsing, and restored leading zeros across **547 truncated 4-digit US ZIP codes**.
* **Missing & Logical Reconciliation:** Replaced `"Unk"`/null termination placeholders with `"Not Applicable"` and reconciled **1,108 `Active` / `Future Start` records** carrying valid `ExitDate` values into `Voluntarily Terminated` (`1,119`) and `Terminated for Cause` (`328`)[cite: 18].
