# Exoplanet Candidate Classification Using Machine Learning

## Project Overview

This project investigates the use of Machine Learning techniques to distinguish exoplanet candidates from false positives using astronomical data collected by NASA's Kepler mission.

The analysis follows the **CRISP-DM methodology**, with particular emphasis on Data Understanding, Data Preparation, Feature Selection, and Feature Engineering.

The project is developed as part of the university course *Machine Learning and Data Mining*.

## Research Question

**How effectively can machine learning algorithms distinguish exoplanet candidates from false positives using Kepler mission data?**

## Dataset

The dataset is based on observations from NASA's Kepler mission and contains astronomical measurements describing potential exoplanets.

**Source:** [NASA Kepler Exoplanet Search Results — Kaggle](https://www.kaggle.com/datasets/nasa/kepler-exoplanet-search-results/data)

The classification task uses `koi_pdisposition` as the target variable, distinguishing between:

- **CANDIDATE:** Signals classified by the Kepler pipeline as potential exoplanets.
- **FALSE POSITIVE:** Signals classified by the pipeline as false positives.

The objective is to predict the pipeline classifications rather than independently confirm new exoplanets.

## Methodology

The project follows the six phases of CRISP-DM:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

The main focus is the impact of data preparation techniques on classification performance.

## Machine Learning Models

The preliminary models under consideration are:

- Decision Tree
- Multilayer Perceptron (MLP)

The final experimental setup will be defined after exploratory data analysis.

## Tools and Technologies

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- Jupyter Notebook
- Git and GitHub

## Project Status

In progress — initial setup and data understanding.