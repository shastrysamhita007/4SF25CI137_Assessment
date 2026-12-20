# US Road Accident Analysis Using PySpark

## Project Overview

This project demonstrates how Apache PySpark can be used to process and analyse a large real-world dataset. The US Road Accidents dataset is loaded, inspected, cleaned, transformed and validated using PySpark. A sample of the cleaned data is then saved in Parquet format and read back to verify the output.

The main objective is to demonstrate practical understanding of large-scale data processing, data cleaning, transformations, validation and efficient storage using Apache Spark.

## Dataset Information

- **Dataset:** US Accidents (2016–2023)
- **Source file:** `US_Accidents_March23.csv`
- **Format:** CSV
- **Original dataset size:** Approximately 7.7 million records
- **Original columns:** 46
- **Dataset source:** [US Accidents dataset on Hugging Face](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)

The original large CSV file is not included in this repository, as instructed. Download it from the source above and place it in the location expected by the notebook.

## Technologies Used

- Python
- Apache PySpark
- Jupyter Notebook / Google Colab
- CSV
- Parquet

## Project Workflow

### 1. Environment Setup

- Install and import PySpark and the required libraries.
- Create a Spark session for distributed data processing.

### 2. Dataset Loading

- Load the US Accidents CSV dataset into a PySpark DataFrame.
- Read the header and infer the schema.
- Inspect the DataFrame structure and sample records.

### 3. Dataset Exploration

- Check the number of records and columns.
- Display column names and data types.
- Examine sample records and descriptive statistics.

### 4. Data Quality Checks

- Check missing values in relevant columns.
- Identify duplicate accident IDs.
- Inspect corrupted or invalid records.
- Examine accident severity and distance values.

### 5. Data Cleaning

The notebook performs cleaning operations such as:

- Handling missing city values.
- Handling missing weather-condition values.
- Removing records missing important fields such as ID, Severity and Start_Time.
- Removing duplicate records based on accident ID.
- Filtering records with valid severity values.

### 6. Data Transformations

The notebook demonstrates the following transformations using PySpark:

1. Remove extra spaces from city names using `trim()`.
2. Extract the accident year using `year()`.
3. Extract the accident month using `month()`.
4. Extract the day of the week using date-formatting functions.
5. Extract the accident start hour using `hour()`.
6. Calculate accident duration in minutes using start and end timestamps.
7. Create severity categories from the severity value.
8. Filter records with valid severity values (1–4).
9. Group accident records by state and calculate accident counts.
10. Calculate average accident severity by state.

### 7. Parquet Output and Verification

For a faster output demonstration, the notebook prepares a limited sample from the cleaned data and saves it in Parquet format.

The saved Parquet data is then read back using PySpark. The notebook checks the record count and displays sample rows to verify that the data was successfully written and retrieved.

**Expected verification message:** `SUCCESS: PARQUET DATA VERIFIED!`

> Note: The Parquet output is a sample for faster verification, not a claim that the complete original dataset has been exported.

## Repository Structure

```text
YOUR_USN_US_Road_Accident_Analysis/
├── US_Road_Accident_Beginner_Project.ipynb
├── README.md
└── screenshots/
    └── parquet_output.png
```

Add the Parquet output screenshot to the `screenshots` folder. Do not upload the original large CSV dataset to GitHub.

## How to Run the Notebook

1. Download the dataset from the source link above.
2. Open the notebook in Google Colab or a local Jupyter environment.
3. Install PySpark if it is not already installed.
4. Make sure the CSV file path in the notebook points to the downloaded dataset.
5. Run the notebook cells in order, from environment setup through data exploration, cleaning and transformations.
6. Run the Parquet saving and verification cells.
7. Confirm that the Parquet verification message appears.

## Conclusion

This project provides practical experience in using Apache PySpark for large-scale data processing. It covers loading a real-world dataset, inspecting data quality, handling missing and duplicate records, applying meaningful transformations, performing aggregations and storing processed data in Parquet format. The Parquet read-back check demonstrates that the saved output can be retrieved and verified successfully.
