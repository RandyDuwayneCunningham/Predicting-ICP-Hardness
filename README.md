# Machine Learning-Based Hardness Prediction in Impact Polypropylene Copolymers

## Overview

This repository contains the data analysis, machine learning workflows, and visualization tools developed for the study:

**Machine Learning-Based Prediction of Ball Indentation and Shore D Hardness in Industrial Impact Polypropylene Copolymers**

The objective of this work was to develop predictive models capable of estimating **Ball Indentation Hardness (BIH)** and **Shore D Hardness (SDH)** from routinely measured quality-control parameters. A dataset consisting of **483 industrial impact polypropylene copolymer samples** was used to investigate the relationship between polymer structure and hardness.

The study compares conventional statistical approaches, machine learning algorithms, neural networks, and foundation models to identify the most suitable framework for industrial hardness prediction.

---

## Dataset

The dataset consists of 483 industrial impact polypropylene copolymer (ICP) samples.

### Structural Parameters (Quality-Control Variables)

- Melt Flow Rate (MFR)
- Total Ethylene Content (C2)
- R21
- Rubber-Phase Ethylene Content (RCC2)

### Mechanical Properties

- Ball Indentation Hardness (BIH)
- Shore D Hardness (SDH)
- Impact Strength
- Tensile Modulus
- Flexural Modulus

---

## Machine Learning Models Evaluated

The following models were implemented and compared:

### Linear Regression (LR)

Used as a baseline statistical model to assess linear structure-property relationships and provide coefficient and significance analysis.

### Random Forest (RF)

Ensemble tree model used to capture nonlinear relationships while providing feature-importance rankings.

### Extreme Gradient Boosting (XGBoost)

Boosted decision tree model used to investigate advanced nonlinear structure-property relationships.

### Support Vector Regression (SVR)

Kernel-based regression model capable of modelling complex nonlinear behaviour in small datasets.

### Artificial Neural Networks (ANN)

Multi-layer feedforward neural networks used to assess the benefit of increased model complexity.

### Tabular Prior-data Fitted Networks (TabPFN)

Transformer-based foundation model specifically designed for tabular datasets.

---

## Key Findings

### Ball Indentation Hardness (BIH)

BIH was highly predictable using only routine quality-control parameters.


SDH was significantly more difficult to predict using only quality-control parameters.



## Visualisation Outputs

The repository includes scripts for generating:

### Exploratory Data Analysis

- Variable distributions
- Boxplots
- Correlation heatmaps

### Model Evaluation

- Training and testing parity plots
- Residual plots
- Learning curves
- Bias-variance plots

### Model Interpretation

- Feature importance plots
- SHAP summary plots
- SHAP bar plots
- SHAP dependence plots

---

## Software Requirements

### Core Libraries

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
shap
xgboost
tensorflow
scikeras
tabpfn
tabpfn-extensions
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels shap xgboost tensorflow scikeras tabpfn tabpfn-extensions
```

---

## Industrial Relevance

The models developed in this work demonstrate the potential for machine-learning-assisted quality control in polypropylene manufacturing.

Key outcomes include:

- Rapid prediction of hardness from existing quality-control measurements
- Reduced dependence on time-consuming mechanical testing
- Enhanced understanding of structure-property relationships
- Foundation for digital quality-control and materials informatics initiatives
- Improved decision-making during product development and manufacturing

