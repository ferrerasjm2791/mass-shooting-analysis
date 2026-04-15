# Analysis of Mass Shootings in the U.S.

## Overview
This project analyzes a historical dataset of mass shootings in the United States to identify patterns in fatalities, injuries, demographics, and reported mental health information.

The goal is not to explain causation, but to use data analysis to uncover patterns in the frequency and severity of incidents over time. The project includes data cleaning, exploratory analysis, categorical standardization, geographic enrichment, and visual storytelling focused on event impact and recurring trends.

## Analytical Questions
This project was built to explore the following questions:

- How have fatalities and injuries changed over time?
- Which incidents had the highest number of fatalities?
- What demographic patterns appear in the available shooter data?
- How should reported mental health data be interpreted in this dataset?
- What limitations in the data affect responsible interpretation?

## Dataset
Main files used in the project:

- `data/mass_shooting_dataset.csv`: original raw dataset
- `data/mass_shooting_clean.csv`: cleaned dataset exported after preprocessing
- `mass_shooting.ipynb`: main notebook with full analysis

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Folium
- Jupyter Notebook

## Data Cleaning and Preparation
The following steps were applied:

- Reviewed missing values and inconsistent entries
- Standardized the `Race` column by consolidating repeated or fragmented categories
- Standardized the `Gender` column and simplified ambiguous labels
- Preserved "No Data" as its own category in `Mental Health Issues` to avoid false assumptions
- Converted dates into datetime format and extracted year values
- Filled missing geographic coordinates where possible for mapping
- Exported a cleaned dataset for reproducibility

## Key Insights

### 1. Incident severity varies widely across years
The yearly trend in fatalities shows that the impact of mass shootings is not evenly distributed over time. Some years stand out because of a small number of extremely high-casualty events, which means annual totals can be heavily influenced by outliers.

### 2. Injuries often exceed fatalities, which changes how impact should be measured
Looking only at fatalities understates the full human impact of these events. When injuries are included, the scale of harm becomes much larger, making total victims a more complete metric for comparing yearly severity.

### 3. A small number of extreme events drive a large share of total casualties
The top incidents by fatalities demonstrate that a handful of attacks account for a disproportionate share of deaths. This means averages alone can hide how concentrated the deadliest outcomes really are.

### 4. Demographic fields require careful interpretation
Variables such as race and gender contain missing values, inconsistent labels, and simplified categories. These fields can still support descriptive analysis, but they should not be treated as complete or definitive representations.

### 5. Reported mental health data is incomplete and should not be overinterpreted
The dataset includes a large amount of "No Data" in the `Mental Health Issues` field. Because of that, this variable should be used to describe reporting patterns, not to make causal claims about why attacks happen.

## Key Visualizations

### Total Fatalities per Year
Trend showing that yearly impact is heavily influenced by extreme outlier events.
![Fatalities by year](images/total_fatalities_per_year.png)

### Annual Victims of Mass Shootings
Comparing fatalities and injuries shows that total victims provide a more complete measure of event severity.
![Annual victims](images/annual_victims_fatalities_injuries.png)

### Top 10 Mass Shootings by Fatalities
A small number of incidents account for a disproportionate share of total deaths.
![Top incidents by fatalities](images/top_10_mass_shootings_fatalities.png)

### Total Victims by Mental Health Issues
This chart highlights reporting patterns, including the importance of preserving "No Data" as a visible category.
![Victims by mental health reporting](images/total_victims_by_mental_health.png)

### Mass Shootings in the U.S. – Geographic Distribution

To better understand the geographic distribution of mass shootings, this analysis uses latitude and longitude data from the dataset.  
Each incident is plotted on a map, where the **circle size represents the total number of victims (fatalities + injured)**.

This view helps reveal geographic patterns and highlights areas associated with the most severe incidents.

The image below is a **static preview** of the map.

![Mass shootings map preview](images/mass_shootings_map.png)

➡️ [View interactive map online](https://ferrerasjm2791.github.io/mass-shooting-analysis/images/mass_shootings_map.html)

## Interpretation
This analysis shows that the severity of mass shootings is shaped by both frequency and scale. Some years may not contain many more events than others, but a few very large incidents can sharply increase total casualties.

The findings also suggest that descriptive categories in the dataset are useful for summarization, but not strong enough for causal conclusions. In particular, mental health reporting is too incomplete to support simplistic narratives, and demographic fields should be read as limited observational data rather than definitive explanatory variables.

For that reason, the project is best understood as an exercise in exploratory data analysis and responsible interpretation, not as a predictive or policy model.

## Recommendations
Based on the analysis, the following recommendations improve both the project and the interpretation of the results:

### Analytical recommendations
- Use **total victims** alongside fatalities to better represent event severity
- Highlight **outliers separately** so extreme events do not distort broader yearly trends
- Keep "No Data" visible in mental health analysis instead of dropping it silently
- Add annotations for historically significant outlier events in final charts

### Data quality recommendations
- Document missing-value limitations clearly in the notebook and README
- Avoid causal language when discussing demographic or mental health variables
- If the project is expanded, supplement this dataset with more recent or better documented sources

### Portfolio recommendations
- Emphasize this project as a **data cleaning + EDA + responsible interpretation** case study
- Use only the clearest charts in GitHub so the narrative stays focused
- Remove unfinished dashboard components if they do not improve presentation

## Project Structure
```bash
mass-shooting-analysis/
│
├── data/
│   ├── mass_shooting_dataset.csv
│   └── mass_shooting_clean.csv
├── images/
│   ├── total_fatalities_per_year.png
│   ├── annual_victims_fatalities_injuries.png
│   ├── top_10_mass_shootings_fatalities.png
│   ├── total_victims_by_mental_health.png
│   ├── mass_shootings_map.png
│   └── mass_shootings_map.html
├── mass_shooting.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone this repository  
2. Install the dependencies  
3. Open the notebook in Jupyter  
4. Run the analysis from top to bottom  

```bash
pip install -r requirements.txt
jupyter notebook
```

## Final Conclusion

This project highlights how exploratory data analysis can be used to study a sensitive topic with care. The main value of the analysis is not in making causal claims, but in organizing messy data, identifying patterns in severity and reporting, and communicating limitations responsibly.

## Author

Jose Peralta