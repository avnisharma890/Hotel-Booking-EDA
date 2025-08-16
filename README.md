# Hotel Booking EDA

This repository contains an exploratory data analysis (EDA) project for hotel booking data using Python and Jupyter Notebook.

## Project Overview

The objective of this project is to analyze hotel booking data to extract meaningful insights regarding booking patterns, cancellations, customer types, and other important business aspects for hotels. The notebook demonstrates data cleaning, exploratory data analysis, and visualization steps to better understand the dataset and its variables.

## Repository Structure

- **Data Analysis (Hotel Booking).ipynb**  
  The primary Jupyter Notebook containing all code, analysis, and visualizations related to the hotel booking dataset.

## Dataset

- The analysis uses a CSV file (not included in this repository) named `hotel_bookings 2.csv` containing 32 columns and over 119,000 rows.
- Key columns include:
  - `hotel`, `is_canceled`, `lead_time`, `arrival_date_year`, `arrival_date_month`, `adults`, `children`, `babies`, `country`, `market_segment`, `distribution_channel`, `reserved_room_type`, `assigned_room_type`, `deposit_type`, `customer_type`, `adr`, `reservation_status`, and `reservation_status_date`.

## Main Steps in the Analysis

1. **Importing Libraries:**  
   Utilizes pandas, matplotlib, seaborn, and warnings for data manipulation and visualization.

2. **Loading the Dataset:**  
   Reads the hotel bookings data into a pandas DataFrame.

3. **Exploratory Data Analysis and Data Cleaning:**  
   - Examines dataset shape, columns, data types, and missing values.
   - Drops columns with excessive missing values (`company`, `agent`), and removes rows with remaining missing data.
   - Converts relevant columns to appropriate data types (e.g., date columns).
   - Explores unique values and frequencies for categorical data.

4. **Visualization & Insights:**  
   (The notebook contains code for generating plots and extracting insights, such as counts, booking statuses, distribution by country, room types, customer types, and more.)

## How to Run

1. Clone this repository or download the notebook.
2. Ensure you have Python and Jupyter Notebook installed.
3. Place the hotel bookings CSV file in your working directory.
4. Open and run `Data Analysis (Hotel Booking).ipynb` in Jupyter Notebook.

## Requirements

- Python (3.x recommended)
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

Install requirements with:
```bash
pip install pandas matplotlib seaborn notebook
```

## Author

[avnisharma890](https://github.com/avnisharma890)
