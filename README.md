# Analysis of global emissions and climate change (R)

![R](https://img.shields.io/badge/R-%23276DC3.svg?style=for-the-badge&logo=r&logoColor=white)
![Tidyverse](https://img.shields.io/badge/tidyverse-%23143157.svg?style=for-the-badge&logo=tidyverse&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-%2375AADB.svg?style=for-the-badge&logo=rstudio&logoColor=white)

## Project description
This project carries out a comprehensive analysis and statistical transformation of historical time series of greenhouse gas emissions and their relationship with changes in surface temperature. The aim is to consolidate, restructure and clean complex data to identify pollution patterns by country and industrial sector.

**Dataset:** the analysis is based on data from the World Bank (Climate Knowledge Portal), previously filtered and published on Kaggle as *‘Factors of Global Yearly Temperature Change’*.

## Technologies and libraries
* **R**: base language for statistical analysis.
* **R Markdown (`.Rmd`)**: for creating dynamic and reproducible reports.
* **Tidyverse ecosystem (`tidyr` and `dplyr`)**: joining, advanced filtering and restructuring of datasets.
* **Plotly / Ggplot2**: generation of dynamic time series and interactive visualisations.

## Key points of the analysis

### 1. Data restructuring and pivoting
* **Data source normalisation**: transformation of the original dataset from a wide format (multiple annual columns from `F1970` to `F2021`) to a long format with explicit variables using `pivot_longer()`.
* **Data type cleaning**: removal of unnecessary prefixes from time variables and conversion of the year column to an integer data type.

### 2. Quality control and sector filtering
* **Handling of missing values**: assessment and management of the impact of missing values (`NA`) following the restructuring of variables.
* **Removal of duplicates**: identification and strategic exclusion of aggregated industrial categories (such as *Energy* or *Other*) to isolate specific sources of pollution without duplicating the totals.

### 3. Feature engineering
* **Geographical analysis (Spain)**: filtering and calculation of aggregated annual average emissions by gas type at national level.
* **Level segmentation**: creation of the discrete variable `LEVEL_EMISSIONS`, segmented into three strategic categories (LOW, MED and HIGH) to classify the historical volume of environmental harm.

## How to run it?
1. Ensure you have **R** and **RStudio** installed on your computer.
2. Download the original dataset and place it in your working directory. (The original source where the filtered data is published on Kaggle is
as follows: https://www.kaggle.com/datasets/rafsunahmad/global-yearly-temperature-change-in-the-surface)
3. Install the dependencies by running the following in your R console:
   ```R
   install.packages(c(‘tidyverse’, ‘plotly’))
