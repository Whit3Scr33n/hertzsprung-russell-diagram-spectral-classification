# Stellar Classification & H-R Diagram using Gaia DR3

This repository contains an astrophysical data analysis project focused on stellar classification using the **Gaia DR3 (Data Release 3)** dataset. The goal is to explore stellar properties through classical astrophysics visualizations and evaluate the performance of tree-based machine learning models.

## Project Workflow

1. **Hertzsprung-Russell (H-R) Diagram**: 
   We construct an H-R diagram by plotting effective temperature in Kelvins (`Teff` on the x-axis) against stellar luminosity (`Lum-Flame` on the y-axis) to visualize the main sequence and other evolutionary stages of stars.

2. **Stellar Classification**: 
   We train and evaluate machine learning models to predict stellar spectral classes (`O`, `B`, `A`, `F`, `G`, `K`, `M`) based on their physical characteristics.

## Models & Evaluation

The project implements and compares two powerful tree-based algorithms:
* **Random Forest Classifier**
* **Gradient Boosting (LightGBM)**

For each model, we calculate overall accuracy metrics and analyze model performance across neighboring spectral classes using **confusion matrices**.

## Technology Stack

The analysis is performed in Python using the following libraries:
* `pandas` — for data loading and preprocessing
* `matplotlib` — for generating the H-R diagram and matrices
* `scikit-learn` — for dataset splitting, random forest modeling, and evaluation metrics
* `lightgbm` — for gradient boosting classification

## Dataset

The dataset used in this project is the **Gaia dataset for stellar classification (DR3)**, which was obtained from Kaggle:
[Gaia Dataset on Kaggle](https://www.kaggle.com/datasets/realkiller69/gaia-data-set-for-stellar-classificationdr3)