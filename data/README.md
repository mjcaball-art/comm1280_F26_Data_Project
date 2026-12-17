## Data files for COMM1280 Final Data Project

* This folder contains the data files I used in my analysis of US healthcare spending and life expectancy.

* All data comes from https://ourworldindata.org/. I downloaded each file as a CSV and did not change the raw files.

### Folders

* [**raw**](https://github.com/mjcaball-art/comm1280_F26_Data_Project/tree/1eb2057f0b57653e46527b0d19dc67491aec1be1/data/raw): The five original files without any changes.
* [**clean**](https://github.com/mjcaball-art/comm1280_F26_Data_Project/tree/1eb2057f0b57653e46527b0d19dc67491aec1be1/data/clean): Merged data (was merged during the data analysis)

### Files in raw
* **health_spending_raw.csv**: Current health expenditure per capita, by country and year. This is how much is spent on healthcare per person.
* **life_expectancy_raw.csv**: Life expectancy at birth, in years, by country and year.
* **public_share_raw.csv**: The share of health spending paid by the government, by country and year. 
* **oop_share_raw.csv**: The share of health spending paid directly out of pocket by patients, by country and year.
* **insurance_coverage_raw.csv**: The percentage of the population covered by health insurance. There is only one value per country (from 1995-2011).

### Notes on the data
* Each file has the columns Entity (country name), Code (country code) and Year, plus one column with the measure.
* The first four files cover 2000-2023. After removing regions and keeping only countries, there are 193 countries (192 in 2022).
* The files are loaded and merged in `data_analysis/1_data_prep.ipynb`.
