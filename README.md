# National Hospital Directory: A Study of Hospital Distribution and Characteristics

## Project Overview

This project examines India's National Hospital Directory dataset to understand the distribution, classification and recorded characteristics of hospitals across the country.

The study focuses on hospital locations, categories, healthcare types, systems of medicine, specialties, facilities and the completeness of available directory information.

Using Python and exploratory data analysis techniques, the project processes the dataset, identifies data quality issues, explores patterns and presents findings through statistical summaries and visualizations.

## Project Objectives

- Understand the structure and characteristics of the National Hospital Directory dataset.
- Examine the completeness and quality of hospital information.
- Identify and handle missing values, duplicate records and inconsistent entries.
- Analyse hospital distribution across states and geographical regions.
- Examine hospital categories, care types and systems of medicine.
- Explore the availability of facilities, specialties and contact information.
- Identify unusual values and potential data quality issues.
- Present findings through meaningful charts and interactive visualizations.
- Provide recommendations for improving hospital directory information.

## Dataset Description

| Attribute | Details |
|---|---|
| Dataset Name | Hospital Directory |
| File Name | `hospital_directory.csv` |
| Data Format | CSV |
| Domain | Healthcare |
| Geographical Coverage | India |
| Number of Records | 30,273 |
| Number of Features | 48 |
| Data Source | Government of India – Open Government Data (OGD) Platform |

**Official Dataset Reference:** National Hospital Directory – Geo Code and Additional Parameters.

**Dataset URL:**  
https://www.data.gov.in/resource/national-hospital-directory-geo-code-and-additional-parameters-updated-till-last-month

### Important Dataset Attributes

The dataset includes information such as:

- Hospital name and category
- Hospital care type
- Discipline and systems of medicine
- State, district, subdistrict, town and village
- PIN code and geographical coordinates
- Specialties and facilities
- Emergency services and AYUSH information
- Establishment year
- Doctor and bed-related information
- Accreditation and contact details

## Project Methodology

The project is organised into four major phases.

### Phase 1 – Data Loading and Initial Overview

- Importing the hospital directory dataset.
- Understanding the dataset structure and dimensions.
- Examining column names and data types.
- Generating initial statistical summaries.
- Identifying the characteristics of the original dataset.

### Phase 2 – Data Preprocessing and Quality Engineering

- Identifying missing and duplicate records.
- Handling placeholder values such as `0`.
- Standardising inconsistent entries.
- Correcting data types.
- Validating establishment years and geographical coordinates.
- Examining unusual numerical values and potential outliers.
- Creating data completeness indicators.
- Preparing cleaned data for further analysis.

### Phase 3 – Exploratory Data Analysis and Visualization

The exploratory analysis covers descriptive, univariate, bivariate and multivariate techniques.

Key areas include:

- Hospital distribution across states and districts.
- Hospital category comparisons.
- Distribution of hospital care types.
- Systems of medicine recorded in the directory.
- Relationships between hospital categories and care types.
- Geographical distribution using available coordinates.
- Completeness and availability of directory information.
- Interactive visualizations using Plotly.

### Phase 4 – Summary, Findings and Conclusion

- Summarising the results of the analysis.
- Identifying important patterns in the available records.
- Documenting data quality limitations.
- Providing recommendations for improving directory information.
- Discussing possible future improvements.

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and execution environment |
| Pandas | Data loading, cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Statistical visualization |
| Seaborn | Statistical charts |
| Plotly | Interactive visualizations |
| IPython | Rich notebook output and HTML rendering |

## Project Structure

```text
National-Hospital-Directory/
│
├── Hospital_Directory_Data_Analytics_Main_Project.ipynb
├── hospital_directory.csv
├── README.md
├── SRS_DATA_ANALYSTCS.pdf
│
└── Hospital_Project_Outputs/
    ├── hospital_directory_cleaned.csv
    ├── state_wise_summary.csv
    └── bed_count_outliers.csv
```

*Note: The output folder and its files are generated when the relevant notebook cells are executed.*

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/adeebaabdulvahid/Hospital-Directory-Data-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Hospital-Directory-Data-Analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

1. Open the project notebook.
2. Ensure `hospital_directory.csv` is available in the notebook's working directory.
3. Execute the notebook from the first cell.
4. Run all four phases in sequence.
5. Review the generated summaries, charts and output files.

## Key Areas of Analysis

The project explores:

- State-wise and district-wise hospital record distribution.
- Hospital category and care-type patterns.
- Systems of medicine represented in the directory.
- Relationships between different hospital characteristics.
- Geographical coverage of records with valid coordinates.
- Availability and completeness of hospital information.
- Data quality issues affecting the interpretation of results.

## Limitations

- Some hospital records contain missing geographical coordinates, limiting map-based analysis.
- Placeholder values such as `0` occur in several fields and must be distinguished from genuine values.
- Bed and doctor information is incomplete, limiting comparisons involving these resources.
- Some emergency service, facility and contact fields have limited recorded information.
- The dataset represents the available directory records and may not contain every hospital or the latest information.

Therefore, the findings describe patterns within the available dataset and should not be interpreted as a complete measurement of India's healthcare infrastructure.

## Future Scope

- Integrating regularly updated hospital directory data.
- Improving the completeness and validation of hospital records.
- Developing more detailed geographical analysis.
- Building an interactive dashboard for exploring hospital information.
- Extending the analysis when more complete healthcare resource data becomes available.

## Conclusion

This project provides a structured examination of India's National Hospital Directory. Through data preprocessing, exploratory analysis and visualization, it identifies patterns in hospital distribution and characteristics while highlighting gaps in the available information.

The study demonstrates how Python-based data analysis can help understand healthcare directory records and identify opportunities to improve data quality and information accessibility.

---

**Project Title:** National Hospital Directory: A Study of Hospital Distribution and Characteristics

**Dataset Source:** Government of India – Open Government Data (OGD) Platform

**Project Domain:** Healthcare Data Analysis
