# COVID-19 Mobility Data Exploration

This repository contains a Python notebook exploring mobility changes during the COVID-19 pandemic using the Google COVID-19 Community Mobility Reports.

The project compares mobility trends across selected countries and UK regions, with a focus on how workplace, retail, residential, transit, parks, and grocery/pharmacy mobility changed during lockdown periods.

## Project overview

The notebook includes:

- loading Google COVID-19 Community Mobility data
- reshaping mobility data from wide to long format
- comparing mobility categories across selected Latin American countries
- analysing UK workplace mobility during the first and second lockdown periods
- calculating grouped summary statistics by UK county and mobility category
- visualising confidence intervals with `seaborn.catplot`
- exploring the relationship between retail/recreation and workplace mobility
- comparing mobility trends over time for selected UK counties

## Dataset

The notebook uses the Google COVID-19 Community Mobility Reports dataset.

Original source:

<https://www.google.com/covid19/mobility/>

The notebook loads the public CSV directly from Google:

```python
https://www.gstatic.com/covid19/mobility/Global_Mobility_Report.csv
```

Google's note on the dataset: these reports were intended to help understand responses to COVID-19 and should not be used for medical diagnostic, prognostic, treatment, or personal travel guidance.

## Main notebook

```text
Covid19_data_exploration.ipynb
```

## Methods used

- Python data analysis with `pandas` and `numpy`
- data reshaping with `pandas.melt`
- grouped summary statistics
- categorical visualisation with `seaborn`
- time-series comparison by month and region
- simple linear regression/correlation using `scipy.stats`
- exploratory interpretation of mobility trends

## How to run

Install the dependencies:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook Covid19_data_exploration.ipynb
```

Because the notebook reads the dataset from a public URL, an internet connection is required when running the data-loading cells.

## Repository structure

```text
.
├── Covid19_data_exploration.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Notes

This is an exploratory data-analysis notebook. The focus is on visualising and interpreting mobility changes, not on building a production data pipeline or predictive model.
