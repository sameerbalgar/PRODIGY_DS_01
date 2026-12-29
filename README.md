# Prodigy InfoTech — Data Science Task 01

## Population Distribution Visualization (2024)

This project visualizes both a **categorical variable** (number of countries/territories per World Bank region) and a **continuous variable** (country population in 2024) using Python, Pandas, and Matplotlib.

## Dataset
- **Source:** World Bank Total Population (`SP.POP.TOTL`) — provided in the [Prodigy InfoTech Task 1 dataset repository](https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%201)
- **Files used:**
  - `API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv`
  - `Metadata_Country_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv`

## Data Cleaning Steps
- Skipped the 4 metadata header rows (`skiprows=4`) in the World Bank CSV.
- Merged population records with country metadata on `Country Code`.
- Removed 49 aggregate rows (such as *World*, *High income*, and regional totals) by filtering out rows with missing `Region` values.
- Verified **0 missing 2024 population values** across the remaining **217 real countries/territories**.

## Key Visuals & Insights

### 1. Countries by Region (Bar Chart — Categorical)
![Countries by Region](charts/region_bar_chart.png)
- **Europe & Central Asia** has the most countries/territories (**58**), followed by **Sub-Saharan Africa** (**48**).
- **North America** has the fewest (**3**), and **South Asia** has **6**.

### 2. Country Population Distribution (Histogram — Continuous)
![Country Population Distribution](charts/population_histogram.png)
- The distribution is **heavily right-skewed**: most countries sit below 50M people, while **India** and **China** exceed 1.4B.
- Because of these outliers, the **mean (37.4M)** is nearly **5.7× higher** than the **median (6.6M)**—showing why the median is a better measure of a "typical" country's population.

## Project Structure
```text
PRODIGY_DS_01/
├── charts/
│   ├── region_bar_chart.png
│   └── population_histogram.png
├── data/
│   ├── API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv
│   └── Metadata_Country_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv
├── task_01_analysis.ipynb
├── requirements.txt
└── README.md
