## Data analysis notebooks for COMM1280 Final Data Project
 
Research Question: Research question: How does the US compare to other wealthy countries in healthcare spending per person and life expectancy, and how has that gap changed since 2000?

(Notebooks are numbered in the order they should be read) 

Notebooks: 

[1_data_prep.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/1_data_prep.ipynb) 
    * Loads the five CSV files from "data/raw/", renames the long column names to short ones, and merges the four yearly tables by country 
      and year.
    * Removes regions like "world" so only specific countries remain (193 countries, ranging from 2000 to 2023) and checks fro missing 
      values to ensure that the data is usable. 
    * Creates the public majority and private majority group, using a 50% cut off. Checks the limits of the data. 

[2_all_countries.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/2_all_countries-Copy1.ipynb)
    * Looks at all countries in 2022: summary tables and histograms of spending, life expectancy, and public share.
    * Compares the US with the mean and median of all countries, and shows a scatter plot of spending vs. life expectancy with the US 
    highlighted.
    * Calculates the correlation between spending and life expectancy.

[3_who_pays.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/3_private_vs_public-Copy1.ipynb)
    * Compares public majority and private majority countries in 2022 using summary tables, bar charts, a boxplot, and a scatter plot 
      colored by group.
    * Checks which group the 25 biggest spenders (more than $5,000 per person) belong to and where the US sits.

[4_us_vs_peers.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/4_us_vs_peers-Copy1.ipynb)
     * Compares the US with the 25 biggest spenders. This is sorted by life expectancy.
     * Compares the US with an average of 16 peer countries from 2000 to 2023, using line charts of spending and life expectancy. The gap
       in 2000 vs in 2022 is also explored. 

[5_out_of_pocket.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/5_out_of_pocket-Copy1.ipynb)
     * Looks at the share of health spending that people pay directly. Includes a scatter plot exploring life expectancy and correlations
       with the other variables.
     * Compares high out of pocket groups with low out of pocket (following a 30% cutoff). This comparison is repeated for countries with
       similar spending ($1000 to $5000). 
     * Compares the US out of pocket share with the peer average over time.

[6_insurance.ipynb](https://github.com/mjcaball-art/comm1280_F26_Data_Project/blob/1eb2057f0b57653e46527b0d19dc67491aec1be1/data_analysis/6_Insurance.ipynb)
     * Adds the insurance coverage values to the 2022 data.
     * Creates high and low coverage groups (following a 90% cutoff), compares them, and looks at all combinations of payment group and
       coverage group.
     * Checks the insurance coverage of the 25 biggest spenders.

