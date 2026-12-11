# Hospital Directory Data Analytics Project

## 1. Project Overview

The **Hospital Directory Data Analytics Project** uses Python to analyse hospital directory records across India. The project examines the geographical distribution of hospitals, hospital categories, care types, systems of medicine and the availability of important directory information.

The analysis is performed using Jupyter Notebook and Python libraries. It includes data loading, data preprocessing, exploratory data analysis, statistical visualisation and interactive charts.

The main aim is to understand the patterns present in the available hospital directory records and identify areas where the quality and completeness of the information can be improved.

## 2. Project Objectives

- Understand the structure and characteristics of the Hospital Directory dataset.
- Identify missing values, placeholder values and duplicate records.
- Correct data types and validate important fields.
- Detect potential outliers in numerical data.
- Validate geographical coordinates.
- Calculate information completeness.
- Analyse hospital distribution across states and districts.
- Compare hospital categories, care types and systems of medicine.
- Perform univariate, bivariate and multivariate analysis.
- Create static and interactive visualisations.
- Present findings, limitations and recommendations.

## 3. Dataset Information

**Dataset:** National Hospital Directory – Geo Code and Additional Parameters

**Source:** Government of India – data.gov.in

[Access the Hospital Directory Dataset](https://www.data.gov.in/resource/national-hospital-directory-geo-code-and-additional-parameters-updated-till-last-month)

**Input file:** `hospital_directory.csv`

The dataset contains hospital-related information such as:

- Hospital name
- Hospital category
- Hospital care type
- System of medicine
- State and district
- Subdistrict, town and village
- Pincode
- Geographical coordinates
- Specialties and facilities
- Contact details and website
- Bed capacity and other resource information

The supplied project dataset initially contains **30,273 records and 48 columns**.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and execution environment |
| Pandas | Data loading, cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Static visualisation |
| Seaborn | Statistical visualisation |
| Plotly | Interactive visualisation |
| IPython | Displaying formatted notebook outputs |

## 5. Project Workflow

The project is organised into four main phases.

### Phase 1 – Data Loading and Initial Overview

This phase focuses on understanding the original dataset before performing preprocessing.

Activities:
- Import required Python libraries.
- Load the CSV dataset.
- Preserve an original copy of the data.
- Identify the number of rows and columns.
- Display column names.
- Examine the first and last five records.
- Check data types.
- Generate descriptive statistical summaries.

### Phase 2 – Data Preprocessing

This phase prepares the dataset for further analysis.

Activities:
- Data quality assessment.
- Missing-value analysis.
- Placeholder handling.
- Duplicate investigation and removal.
- Data type correction.
- Outlier detection using the IQR method.
- Establishment-year validation.
- Geographical coordinate validation.
- Feature engineering.
- Information-completeness calculation.
- Data filtering and aggregation.
- Final validation and export.

### Phase 3 – Exploratory Data Analysis (EDA)

This phase examines the processed dataset using analytical questions, summary tables and visualisations.

**Part A – EDA Without Visualization**

Examines dataset dimensions, available hospital details, state and district records, valid hospital categories, care types, medicine systems and information completeness.

**Part B – Univariate Analysis**

Studies individual variables, including:
- Hospital records across states.
- Percentage share of hospital categories.
- Distribution of hospital care types.
- Information-completeness scores.
- Distribution of medicine systems.

**Part C – Bivariate Analysis**

Examines relationships between two variables, including:
- Hospital care types and hospital categories.
- Hospital categories across leading states.
- Systems of medicine and hospital categories.
- Website availability and information completeness.
- Hospital care types across leading states.

**Part D – Multivariate Analysis**

Examines combinations of three or more variables, including:
- State, hospital category and care type.
- State, district and hospital category.
- State, district and care type.
- Hospital care type and system of medicine across hospital categories.
- Hospital record volume, district coverage and town coverage across states.

**Part E – Interactive Visualisation Using Plotly**

Includes five interactive visualisations:

1. State-wise hospital directory records.
2. Private and public/government hospital record share.
3. Relationship between state, category and care type.
4. Geographical locations of records with valid coordinates.
5. Comparison of district coverage, town coverage and hospital record volume across states.

### Phase 4 – Summary, Findings and Conclusion

The final phase presents:
- Project summary.
- Key findings.
- Limitations.
- Recommendations.
- Scope for future improvement.
- Final conclusion.

## 6. Installation and Setup

### Step 1: Install Python

Install Python through [Anaconda](https://www.anaconda.com/download) or another compatible Python environment.

### Step 2: Install Required Libraries

Open Anaconda Prompt or a terminal and execute:

```bash
pip install pandas numpy matplotlib seaborn plotly ipython
```

### Step 3: Prepare the Project Folder

Keep the notebook and input CSV file in the same directory.

Example:

```text
Hospital_Directory_Project/
│
├── Hospital_Directory_Data_Analytics_Main_Project.ipynb
├── hospital_directory.csv
│
└── Hospital_Project_Outputs/
```

### Step 4: Open Jupyter Notebook

Start Jupyter Notebook using Anaconda Navigator or execute:

```bash
jupyter notebook
```

Open the project notebook.

### Step 5: Run the Notebook

Execute the notebook cells sequentially, starting from the first cell.

Make sure the CSV file is available before running the data-loading cell.

## 7. Generated Output Files

After completing preprocessing, the project creates an output folder named `Hospital_Project_Outputs`.

The following files are saved:

| File | Description |
|---|---|
| `hospital_directory_cleaned.csv` | Processed hospital directory dataset |
| `state_wise_summary.csv` | State-wise summary of hospital records |
| `bed_count_outliers.csv` | Records identified as potential bed-count outliers |

The output files are generated during Phase 2 and can be used for further analysis.

## 8. Important Notes

- The original dataset is preserved before preprocessing.
- Missing values and placeholder values are handled carefully.
- A zero value is not automatically treated as missing in every column.
- Only valid geographical coordinates are included in geographical visualisations.
- Potential outliers are identified for review and are not automatically assumed to be errors.
- Some numerical resource fields contain limited usable information.
- The results describe the records available in the supplied dataset. They do not confirm that every operating hospital or healthcare service is represented.

## 9. Limitations

- Hospital information is not equally complete across all columns.
- Hospital category, care type and medicine-system details are available for a smaller subset of records.
- Bed capacity and doctor-count fields contain very few usable positive values.
- Missing geographical coordinates limit map coverage.
- The analysis depends on the quality and accuracy of the source directory.

## 10. Future Improvements

- Add verified geographical coordinates.
- Improve hospital resource information, including bed capacity and doctor counts.
- Maintain updated hospital category and care-type information.
- Develop a searchable dashboard with state and district filters.
- Introduce regular data validation and updates.

## 11. Conclusion

The Hospital Directory Data Analytics Project uses Python to examine hospital directory information and identify patterns in geographical coverage and hospital classifications.

Through data preprocessing, exploratory analysis and visualisation, the project provides an understanding of the available hospital records and highlights differences in information completeness across the dataset.

The project also demonstrates the importance of accurate, complete and regularly updated healthcare directory information.

## 12. Author

**Project:** Hospital Directory Data Analytics  
**Domain:** Data Analytics  
**Programming Language:** Python  
**Environment:** Jupyter Notebook / Anaconda

