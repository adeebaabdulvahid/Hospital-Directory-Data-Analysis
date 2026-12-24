# Hospital Directory Data Analysis

## Project Overview

This project focuses on analysing the National Hospital Directory dataset to understand hospital distribution, healthcare classifications, geographical coverage, and data quality across India.

Python-based data analytics techniques are used to clean, process, explore, and visualise the dataset. The project includes statistical analysis, outlier detection, geographical coordinate validation, and interactive visualisations.

## Aim

To analyse the National Hospital Directory dataset and identify meaningful patterns in hospital distribution, categories, healthcare services, and geographical coverage.

## Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing and inconsistent data.
- Perform data cleaning and preprocessing.
- Detect and handle unusual hospital bed-count values.
- Validate geographical coordinates.
- Analyse hospital distribution across states and districts.
- Explore hospital categories, care types, and systems of medicine.
- Create meaningful static and interactive visualisations.
- Present findings and recommendations based on the analysis.

## Dataset Description

- **Dataset:** National Hospital Directory
- **Domain:** Healthcare
- **Coverage:** India
- **Format:** CSV
- **Original Dataset Size:** 30,273 rows and 48 columns.
- **Source:** Government of India Open Government Data (OGD) Platform.

The dataset contains hospital information, including hospital names, states, districts, categories, care types, systems of medicine, contact information, geographical coordinates, and other related attributes.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Regular Expressions

## Project Phases

### Phase 1 – Data Understanding

The original dataset was loaded and examined to understand its structure and characteristics.

The following activities were performed:

- Loading the CSV dataset.
- Examining the first and last records.
- Checking the number of rows and columns.
- Reviewing column names and data types.
- Understanding the available hospital information.
- Generating initial descriptive summaries.

### Phase 2 – Data Cleaning and Preprocessing

Data preprocessing was performed to improve the quality and consistency of the dataset.

The following operations were carried out:

- Identifying existing placeholder values such as "Not Available", "NA", and other unavailable-value indicators.
- Handling missing values in selected hospital classification fields using mode imputation.
- Creating imputation indicator columns to distinguish imputed values from source-reported values.
- Checking and removing duplicate records.
- Standardising selected data types.
- Preserving postal codes as text.
- Preparing hospital bed-count data for statistical analysis.
- Separating suspicious bed-count observations for further investigation.
- Extracting latitude and longitude from geographical coordinate values.
- Validating geographical coordinates using accepted latitude and longitude ranges.
- Creating geographical validity indicators.
- Preparing analytical subsets for further exploration.

#### Hospital Bed Count Outlier Detection and Treatment

The Interquartile Range (IQR) method was used to identify unusually high hospital bed-count values.

The calculated values were:

- Q1 = 30
- Q3 = 250
- IQR = 220
- Lower Limit = -300
- Upper Limit = 580

Two exceptionally large values were identified:

1. Vijayashree Hospitals – 9686825522
2. Vittala International Institute Of Ophthalmology – 9449072214

These records were separated into a suspicious bed-count dataset. A separate cleaned analytical dataset was prepared by excluding the identified outliers from bed-count analysis.

The original values were preserved separately for traceability. Their actual bed capacities were not independently verified.

#### Geographical Coordinate Validation

Latitude and longitude values were checked to ensure they were within valid geographical ranges.

- Latitude: -90 to +90 degrees.
- Longitude: -180 to +180 degrees.

A column named `Coordinates_Valid` was created to identify valid coordinates.

Invalid or unavailable coordinate records were retained in the main dataset but excluded from geographical visualisations.

### Phase 3 – Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand patterns and relationships in the hospital directory dataset.

The analysis was divided into three sections.

#### 1. Univariate Analysis

Univariate analysis examines one variable at a time.

The analysis includes:

- Distribution of hospitals across states.
- Distribution of hospital categories.
- Distribution of hospital care types.
- Distribution of systems of medicine.

Visualisations used:

- Lollipop Chart
- Donut Chart
- Treemap
- Pareto Chart

#### 2. Bivariate Analysis

Bivariate analysis examines relationships between two variables.

The analysis includes:

- Hospital category and hospital care type.
- Hospital distribution across states and categories.
- Systems of medicine across hospital categories.
- Hospital care types across different states.

Visualisations used:

- Heatmap
- Stacked Bar Chart
- Comparative Charts

#### 3. Multivariate Analysis

Multivariate analysis examines relationships between three or more variables.

The analysis includes:

- State, hospital category, and hospital care type.
- State, district, and hospital category.
- State, district, and hospital care type.
- Geographical coordinate availability across hospital classifications.

Visualisations used:

- Treemap
- Bubble Chart
- Stacked Horizontal Bar Chart
- Pie Chart

#### Interactive Visualisations

Plotly was used to create interactive visualisations.

The interactive charts include:

- Hospital distribution across states.
- Hospital category distribution.
- Sunburst chart showing state, hospital category, and care type.
- Geographical scatter map using valid coordinates.
- Treemap showing geographical coordinate coverage.

The geographical map uses a sample of up to 2,500 records with valid coordinates.

### Phase 4 – Conclusion and Key Findings

The final phase summarises the major observations obtained from the analysis.

It includes:

- Hospital distribution patterns.
- Hospital category and care-type distribution.
- Systems of medicine distribution.
- Geographical coverage and coordinate availability.
- Hospital bed-count outlier findings.
- Data-quality limitations.
- Recommendations for improving hospital directory information.

## Important Dataframes

| Dataframe | Purpose |
|---|---|
| `df_original` | Original dataset preserved before preprocessing |
| `df` | Main cleaned hospital directory dataset |
| `df_bed_reported` | Reported positive bed-count records |
| `df_bed_suspicious` | Suspicious bed-count records |
| `df_bed_clean` | Cleaned analytical bed-count dataset |
| `df_map` | Records with valid geographical coordinates |

## Installation and Execution

### 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### 2. Prepare the Dataset

Place the downloaded CSV file in the appropriate folder and update the dataset path in the notebook if necessary.

### 3. Open Jupyter Notebook

Start Jupyter Notebook or JupyterLab.

### 4. Open the Project Notebook

Open:

`National_Hospital_Directory_Study_of_Hospital_Distribution_and_Characteristicss.ipynb`

### 5. Execute the Notebook

Run the notebook cells sequentially, starting from Phase 1 and continuing through Phase 4.

## Project Outputs

The project generates analytical outputs such as:

- Cleaned hospital directory dataset.
- State-wise hospital summary.
- Hospital bed-count outlier records.
- Data-quality findings.
- Static visualisations.
- Interactive Plotly charts.
- Geographical hospital distribution map.
- Final key findings and conclusion.

## Limitations

- The analysis depends on the accuracy and completeness of the original dataset.
- Some hospital classification fields contain unavailable information.
- Mode-imputed values are estimates and may not represent the original hospital information.
- Suspicious bed-count values require independent verification.
- Valid geographical coordinate ranges do not guarantee exact hospital locations.
- The geographical map includes only records with valid coordinates.
- The dataset may not represent every currently operating hospital in India.

## Future Improvements

- Verify suspicious bed-count values using reliable official sources.
- Improve missing hospital information.
- Validate hospital locations against authoritative geographical sources.
- Update hospital information periodically.
- Develop an interactive dashboard for hospital directory exploration.

## Conclusion

This project demonstrates the application of Python-based data analytics to the National Hospital Directory dataset. Through data cleaning, preprocessing, statistical analysis, outlier treatment, geographical coordinate validation, and exploratory data analysis, the project provides insights into hospital distribution and healthcare characteristics across India.

The use of different visualisation techniques helps communicate patterns and relationships effectively while highlighting important data-quality limitations and opportunities for improvement.
