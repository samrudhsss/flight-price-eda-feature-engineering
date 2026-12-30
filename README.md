# Flight Price EDA & Feature Engineering

Exploratory Data Analysis (EDA) and Feature Engineering on the Indian Flight Price dataset (`flight_price.xlsx`) using Python.

## Dataset Overview
- **File:** `flight_price.xlsx` (`Sheet1`)
- **Shape:** 10,683 rows × 11 columns
- **Target Variable:** `Price` (`int64`)
- **Features:** `Airline`, `Date_of_Journey`, `Source`, `Destination`, `Route`, `Dep_Time`, `Arrival_Time`, `Duration`, `Total_Stops`, `Additional_Info`
- **Missing Values:** 1 in `Route`, 1 in `Total_Stops`

## What's Inside
- Data inspection & missing value handling
- Date/time feature extraction (`Date_of_Journey`, `Dep_Time`, `Arrival_Time`)
- Duration parsing into numeric hours/minutes
- Encoding categorical features (`Airline`, `Source`, `Destination`, `Total_Stops`)
- Exploratory visualizations & price driver analysis

## Tech Stack
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Jupyter Notebook

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/samrudhsss/flight-price-eda-fe.git](https://github.com/samrudhsss/flight-price-eda-fe.git)
   cd flight-price-eda-fe
