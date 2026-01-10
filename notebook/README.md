# Population Age Structure Forecasting with LSTM

This project develops a data-driven time-series forecasting framework to predict **quarterly population age structure** using a **Long Short-Term Memory (LSTM)** model.  
The primary objective is to support **government-oriented planning**, particularly **long-term healthcare capacity and hospital bed demand estimation**, under demographic change.

---

## Project Overview

Population aging and demographic transitions pose increasing challenges for public-sector planning.  
Traditional demographic forecasting approaches often rely on explicitly defined transition equations and strong assumptions, which may not fully capture complex temporal dynamics.

In this project, population forecasting is formulated as a **multivariate time-series prediction problem**, where historical population structure and demographic process indicators are jointly used to forecast future age-group distributions.

The model focuses on three age groups:

- **0–15 years**
- **15–64 years**
- **65+ years**

All predictions are performed at a **quarterly time resolution**.

---

## Data Sources and Preprocessing

The project integrates demographic data with **mixed temporal resolutions**:

### Quarterly data
- Population counts by age group (0–15, 15–64, 65+)

### Annual data
- Births / birth rates  
- Deaths / death rates  
- Net migration  

To construct a unified quarterly dataset:

- Annual **count-based variables** (births, deaths, migration) are converted to quarterly values using a uniform within-year distribution assumption.
- Annual **rate-based variables** are converted to quarterly frequency using linear interpolation.
- All variables are aligned on a quarterly timeline and merged into a single clean dataset.

This preprocessing pipeline ensures **temporal consistency**, **reproducibility**, and compatibility with sequence-based learning models.

---

## Exploratory Analysis and Visualization

Exploratory data analysis (EDA) is conducted prior to modeling to:

- Visualize long-term **population growth trends**
- Examine **age-structure shifts** over time
- Identify demographic patterns related to population aging

These visualizations provide interpretability and contextual understanding, and help guide model design decisions such as feature selection and sequence length.

---

## Modeling Approach

The forecasting task is framed as a **supervised multivariate time-series learning problem**.

### Inputs (X)
- Historical population structure (three age groups)
- Demographic indicators (birth rate, death rate, migration)
- Sliding time windows covering multiple past quarters

### Outputs (y)
- Population age structure for the next quarter (0–15, 15–64, 65+)

A **Long Short-Term Memory (LSTM)** neural network is used to learn the implicit dynamic relationship between demographic processes and population structure evolution, without explicitly specifying transition equations.

---

## Project Structure

```text
population-lstm/
│
├── data/
│   ├── raw/                # Original demographic datasets (Excel / CSV)
│   └── processed/          # Cleaned and quarterly-aligned datasets
│
├── notebooks/
│   ├── 01_data_prep.ipynb  # Data preprocessing and frequency alignment
│   ├── 02_explore.ipynb    # Exploratory analysis and visualization
│   └── 03_lstm_model.ipynb # LSTM model training and evaluation
│
├── README.md
