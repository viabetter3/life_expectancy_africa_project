# Predicting Life Expectancy in African Countries Using Public Health Indicators

## Project overview

This project predicts **life expectancy in African countries** using selected public health indicators from the World Bank Indicators API. The project follows a Kujenga-style data science workflow: problem definition, data collection, data cleaning, exploratory analysis, mathematical explanation, model training, evaluation, visualization, and interpretation.

## Research question

**How well can life expectancy in African countries be predicted using public health indicators?**

## Objectives

1. Collect public health indicator data for African countries from the World Bank API.
2. Clean and merge the downloaded indicator datasets.
3. Explore relationships between life expectancy and health-related predictors.
4. Build an interpretable machine learning regression model.
5. Evaluate the model using MAE, RMSE, and R².
6. Interpret the results and discuss limitations.

## Dataset

The dataset is downloaded directly in the notebook from the **World Bank Indicators API**.

Main data source: World Bank Open Data / World Bank Indicators API  
Dataset link: https://data.worldbank.org/

The notebook uses the following indicators:

| Variable | World Bank indicator code | Meaning |
|---|---:|---|
| `life_expectancy` | `SP.DYN.LE00.IN` | Life expectancy at birth, total years |
| `health_expenditure_pct_gdp` | `SH.XPD.CHEX.GD.ZS` | Current health expenditure as percentage of GDP |
| `dpt_immunization` | `SH.IMM.IDPT` | DPT immunization coverage percentage |
| `hiv_prevalence` | `SH.DYN.AIDS.ZS` | HIV prevalence percentage |
| `infant_mortality` | `SP.DYN.IMRT.IN` | Infant mortality rate |

Because the data is downloaded through the API, the raw dataset does not need to be uploaded manually. When the notebook runs successfully, it saves cleaned and prediction output CSV files.

## Repository structure

```text
life_expectancy_africa_project/
│
├── notebooks/
│   └── Predicting_Life_Expectancy_African_Countries.ipynb
│
├── data/
│   └── README_data.md
│
├── outputs/
│   └── README_outputs.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run the project

1. Clone this repository:

```bash
git clone <your-github-repository-link>
cd life_expectancy_africa_project
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open and run:

```text
notebooks/Predicting_Life_Expectancy_African_Countries.ipynb
```

Run all cells from top to bottom.

## Expected outputs

After running the notebook, the project generates outputs such as:

- Cleaned Africa health and life expectancy dataset
- Prediction results CSV file
- Correlation heatmap
- Scatter plots
- Regression line visualization
- Actual versus predicted plot
- Model evaluation metrics: MAE, RMSE, and R²

## Methods used

- Data collection using API requests
- Data cleaning and merging
- Missing value handling
- Exploratory data analysis
- Correlation analysis
- Linear regression
- Train-test split
- Model evaluation using MAE, RMSE, and R²
- Visualization using Matplotlib

## Project files for submission

This repository contains:

- The final Jupyter notebook
- A dataset source link through the World Bank API
- A README explaining the project
- A requirements file for reproducibility
- Supporting folders for data and outputs

## Author

**NYIRIMANA Jean Marie Vianney**  
Rwanda

## Notes

This project is for educational and research purposes. The model is predictive and exploratory; it should not be interpreted as proving direct causality between the selected health indicators and life expectancy.
