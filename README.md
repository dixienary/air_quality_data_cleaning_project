# Air Quality Data Cleaning Project (Excel)

## Project Overview
This project demonstrates the data cleaning process for an Air Quality dataset using Microsoft Excel. The goal was to transform a messy, raw dataset into a structured, analysis-ready format by handling inconsistencies, standardizing categorical data, and creating new time-based features.

## Dataset Description
The dataset contains 158 observations of air quality measurements including Ozone levels, Solar Radiation, Wind speed, and Temperature, along with date and weather information.

- **File Name:** `air_quality_data_cleaning.xlsx`
- **Sheets:**
    - `raw_data`: The original, unedited data.
    - `cleaned_data`: The final processed data.

## Data Cleaning Steps Performed

### 1. Handling Inconsistent Data Types
- **Month Column:** Discovered mixed data types where some months were numeric (e.g., `5`) and others were text (e.g., `May`). Standardized all values to numeric format (1-12) to ensure consistent data types across the column.

### 2. Standardization of Categorical Values
- **Weather Column:** The raw data used abbreviations (`S`, `C`, `PS`). To improve readability for reporting, these were mapped to their full descriptions:
    - `S` → `Sunny`
    - `C` → `Cloudy`
    - `PS` → `Partially Sunny`

### 3. Feature Engineering (Date Creation)
- Created a new `date` column by concatenating the `Year`, `Month`, and `Day` columns. 
- Used the formula: `=DATE(F2, D2, E2)` and formatted the result as `YYYY-MM-DD`. This allows for easier time-series analysis in the future.

### 4. Column Renaming & Formatting
- Renamed columns to follow a consistent `snake_case` naming convention for better compatibility with data tools (e.g., Python/SQL):
    - `Solar.R` → `solar_radiation`
    - `Temp` → `temperature`
    - `Ozone` → `ozone`
- Removed unnecessary periods and standardized casing.

### 5. Data Integrity Check
- Identified missing values (`NaN`/`NA`) in the `Ozone`, `Solar.R`, and `Weather` columns. 
- *Note: These were kept as nulls to avoid biasing future statistical analysis, rather than filling them with arbitrary values.*

## Tools Used
- **Microsoft Excel:** Power Query (or basic formulas) for data transformation.
- **GitHub:** For version control and project documentation.

## How to View
1. Download the `air_quality_data_cleaning.xlsx` file.
2. Open the `cleaned_data` sheet to see the final results.
