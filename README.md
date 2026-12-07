# 2022-COVID-19-Deaths-Comparison-
## Editor's Question
How did reported COVID-19 deaths compare across Sudan, Egypt, Kenya, and South Africa during 2022, and what should readers consider when interpreting these comparisons?
## Dataset
The dataset was obtained from [Our World in Data (OWID)](https://ourworldindata.org/covid-deaths).
It covers four countries: Sudan, Egypt, Kenya, and South Africa, from January to December 2022.
## Dataset Columns

| Column | Description |
| --- | --- |
| Entity | Country name |
| Code | Country code |
| Day | Date of the record |
| Daily new confirmed COVID-19 deaths per million people (7-day rolling average) | Numeric values |
## Data Cleaning

The dataset was checked for missing values, blank cells, missing dates, and duplicate rows.

- No missing values or blank cells were found in the selected measure.
- No missing dates were identified.
- No duplicate rows were found.
- Zero values were retained because they are valid recorded values and were not treated as missing data.
- No data corrections or deletions were required.
## Chosen Measure 
Daily new confirmed COVID-19 deaths per million people (7-day rolling average).
This measure was selected because it accounts for differences in population size and uses a 7-day rolling average to reduce daily fluctuations and make trends easier to compare across countries
## Key Findings
- South Africa recorded the highest annual average of reported daily COVID-19 deaths per million people (0.52), while Kenya recorded the lowest (0.02).
- 
  ![Annual Comparison Chart](Annual%20Comparison.png)
  
- Sudan and South Africa showed noticeable peaks in their 7-day rolling averages during 2022.

  ![Daily Trends Chart](Daily%20Trends.png)
  
## Limitations

- The dataset includes reported confirmed COVID-19 deaths, which may not represent the actual number of deaths.
- Differences in death registration and reporting systems across countries may affect the comparability of the results.
- Reporting delays and the aggregation of deaths from multiple days may affect the observed trends and peaks. The available data do not confirm the causes of specific peaks.
- The dataset contains many zero values, which may reflect days with no reported deaths or delays in reporting. These values may affect the interpretation of trends and averages.

## Recommendation

Future comparisons should include more information about each country's healthcare system, actual mortality levels, and death registration and reporting practices. This would help provide a fairer and more accurate comparison of the impact of COVID-19 across countries.
