# Analyzing Global Happiness Indicators (OWID)

## Project Overview
This project uses Python to explore global wellbeing and governance indicators compiled by Our World in Data (OWID). The goal is to understand how **economic prosperity** and **perceived public-sector corruption** relate to **life satisfaction** (happiness) across countries over time.

The analysis is contained in a Jupyter Notebook (e.g., `happiness_indicators_analysis.ipynb`) and focuses on answering:

1) **Do countries with higher GDP per capita tend to be happier?**  
2) **Do countries with lower perceived corruption tend to be happier?**

## Data
The data used in this project is stored in the `datasets/` directory and comes from Kaggle:

- `gdp_vs_happiness.csv`  
- `ti_corruption_perception_index.csv`  

Dataset source (Kaggle):  
https://www.kaggle.com/datasets/erniromauli/global-happiness-indicators-owid

### `gdp_vs_happiness.csv` (GDP vs Happiness)
This dataset pairs **GDP per capita (PPP)** with **life satisfaction** scores (Cantril Ladder) to explore the relationship between prosperity and wellbeing.

Key columns:
- **Entity**: Country or region name  
- **Code**: ISO 3166-1 alpha-3 code (or OWID-specific code)  
- **Year**: Year of observation  
- **Cantril ladder score**: Life satisfaction score from 0 (“worst possible life”) to 10 (“best possible life”)  
- **GDP per capita, PPP (constant 2021 international $)**: GDP per person adjusted for PPP, standardized to constant 2021 international dollars  

### `ti_corruption_perception_index.csv` (Transparency International CPI)
This dataset contains the **Corruption Perceptions Index (CPI)** from Transparency International, harmonized by OWID for cross-country analysis.

Key columns:
- **Entity**: Country or region name  
- **Code**: ISO 3166-1 alpha-3 code (or OWID-specific code)  
- **Year**: Year of CPI assessment  
- **Corruption Perceptions Index**: Score typically ranging from 0 to 100, where **higher values indicate lower perceived corruption**  
- **World regions according to OWID**: OWID regional grouping (may be empty for some rows)

## Method Summary
At a high level, the workflow is:

1) Load both CSVs and clean column names/types
2) Align data by **entity** and **year**
3) Create a merged analysis dataset (GDP + happiness + CPI)
4) Explore relationships using:
   - Correlation metrics (overall and by year)
   - Visual inspection (scatter plots by year)
   - GDP “bands” / quartiles to capture non-linear patterns

## Key Findings / Conclusions
- **Corruption and happiness:**  
  Countries with **higher CPI scores** (i.e., **lower perceived corruption**) tend to have **higher happiness scores**.  
  In other words, people are generally happier where institutions are perceived as cleaner and less corrupt.

- **GDP and happiness (non-linear relationship):**  
  Countries with **higher GDP per capita** tend to have **higher happiness**, but the relationship is **not a simple straight line**.
  - At **lower GDP levels**, an increase in GDP is associated with a **larger increase** in happiness.
  - At **higher GDP levels**, additional GDP tends to translate into **smaller gains** in happiness (the relationship **flattens** over time).
