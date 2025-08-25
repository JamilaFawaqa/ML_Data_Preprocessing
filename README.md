# Electric Vehicle Population Data Analysis

## Overview
This project is a data analysis assignment that explores a real-world dataset of electric vehicles (EVs) registered in the State of Washington. The goal of this assignment is to practice **data preprocessing**, **exploratory data analysis (EDA)**, and **effective communication of insights**. This assignment can be completed by a group of up to two students.

## Dataset
**Source:** [Data.gov - Electric Vehicle Population Data](https://catalog.data.gov/dataset/electric-vehicle-population-data)  
**Provider:** Washington State Department of Licensing  

The dataset contains information about **battery electric vehicles (BEVs)** and **plug-in hybrid electric vehicles (PHEVs)** registered in Washington. Key details include:

- VIN
- County and city of registration
- Make and model
- Electric type (BEV or PHEV)
- Electric range
- Model year (2013–current)
- Other vehicle metadata

The dataset is routinely updated and contains 17 columns in total.

## Project Requirements
This project focuses on answering key questions about the dataset while applying data preprocessing and EDA techniques:

### 1. Data Cleaning and Feature Engineering
- **Document Missing Values:** Identify missing values and their distribution.
- **Handle Missing Values:** Apply strategies like mean/median imputation or row removal, and compare impacts.
- **Feature Encoding:** Encode categorical features (e.g., Make, Model) using methods like one-hot encoding.
- **Normalization:** Normalize numerical features if necessary for analysis.

### 2. Exploratory Data Analysis (EDA)
- **Descriptive Statistics:** Calculate summary statistics (mean, median, standard deviation) for numerical features.
- **Spatial Distribution:** Visualize EV distribution across locations (cities, counties) using maps.
- **Model Popularity:** Analyze the popularity of different EV models and identify trends.
- **Feature Relationships:** Investigate correlations between numeric features and explain results.

### 3. Visualization
- **Data Exploration Visualizations:** Use histograms, scatter plots, and boxplots to explore relationships between features.
- **Comparative Visualizations:** Compare EV distributions across different locations using bar charts or stacked bar charts.
