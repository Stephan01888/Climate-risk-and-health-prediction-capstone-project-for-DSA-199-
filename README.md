# Climate Risk and Health Prediction

A data science capstone project exploring the relationship between climate and environmental conditions and climate-sensitive mortality.

## Repository contents

| File | Description |
|---|---|
| Train (1).csv | Training dataset with the binary target column is_climate_sensitive. |
| Test.csv | Test dataset without the target column. |
| data_dictionary.csv | Descriptions of the original dataset columns. |
| downloaded_climate_features_data_dictionary.csv | Descriptions, units, and source datasets for additional climate and environmental features. |
| project description.txt | Original project-description file. Currently empty. |

## Dataset overview

The records include demographic and geographic attributes alongside weather observations such as average, maximum, and minimum temperature and precipitation.

The target in the training file is is_climate_sensitive:
- 1: climate-sensitive
- 0: not climate-sensitive

The additional feature dictionary documents variables derived from CHIRPS Daily, ERA5-Land, MODIS MOD13Q1, and SRTM. Check the actual CSV columns before assuming every documented feature is present in the supplied train and test files.

## Getting started

Clone this repository, create a Python virtual environment, and install the packages needed for your analysis. For example:

    pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Load the data with pandas:

    import pandas as pd
    train = pd.read_csv("Train (1).csv")
    test = pd.read_csv("Test.csv")
    print(train.shape, test.shape)

## Suggested workflow

1. Inspect data types, missing values, duplicates, and class balance.
2. Explore demographic, geographic, and climate variables.
3. Prepare features without leaking information from the target or test set.
4. Establish a baseline classifier, then compare suitable models.
5. Evaluate with precision, recall, F1-score, and ROC-AUC where appropriate.
6. Document limitations and avoid interpreting predictions as medical diagnoses or proof of causation.

## Data and responsible use

The supplied files are included as provided. Confirm the dataset's license, provenance, and permissions before redistribution or use beyond the intended project. The data appears to concern mortality and location; handle it responsibly and do not attempt to identify individuals.
